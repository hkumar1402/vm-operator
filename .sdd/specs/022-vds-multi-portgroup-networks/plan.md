# Implementation Plan: VDS Networks Backed by Multiple Portgroups

- **Spec**: [spec.md](./spec.md)
- **Epic**: vmop-37691
- **Stories**: vmop-3716
- **Date**: 2026-12-18
- **Status**: In Progress

## Summary

Bump `net-operator-api` to pick up `NetworkInterfaceSpec.Filter` and the `AmbiguousPlacement` and `NoCandidateNetwork` reasons. In the create path, mark a VDS interface **pending placement** when the provider reports `AmbiguousPlacement`, or when VM Operator already set a cluster filter on it and it is still unbound. Build its NIC without a backing and leave it out of the placement request. After placement picks the cluster, set `spec.filter.clusterMoID` and return not-ready. The existing `NetworkInterface` watch requeues the VM, and the interface goes through the normal bound path. In the update path, set the filter from the VM's cluster on interfaces that are not yet bound. Evidence and rejected alternatives are in [research.md](./research.md). States and conditions are in [model.md](./model.md).

## Design overview

Create path for a VM with one interface on a multi-portgroup VDN. The "Reconcile N" notes mark where each reconcile starts. Every reconcile after the first is triggered by a `NetworkInterface` watch event; `ErrNetworkInterfaceNotReady` never causes a rate-limited retry.

```mermaid
sequenceDiagram
    autonumber
    participant VMOP as VM Operator
    participant NIF as NetworkInterface
    participant NETOP as net-operator
    participant DRS as DRS placement
    participant VC as vCenter

    Note over VMOP: Reconcile 1
    VMOP->>NIF: Create (no spec.filter)
    Note over VMOP: Not ready yet

    NETOP->>NIF: Failure=AmbiguousPlacement
    NIF-->>VMOP: Watch event

    Note over VMOP: Reconcile 2 (D3-D6)
    Note over VMOP: NIC built with no backing<br/>(PendingPlacement)
    VMOP->>DRS: Place VM without the pending NIC (D5)
    DRS-->>VMOP: Cluster C
    VMOP->>NIF: Set spec.filter.clusterMoID=C<br/>(only if unset, never moved)
    Note over VMOP: NetworkReady=False/NotReady,<br/>stop until the next event

    alt net-operator binds the interface
        NETOP->>NIF: status.networkID=P (portgroup on C), Ready
        NIF-->>VMOP: Watch event
        Note over VMOP: Reconcile 3 (D6a)
        VMOP->>DRS: Place VM with the NIC backed by P
        DRS-->>VMOP: A cluster that has P
        VMOP->>VC: CreateVM
        alt P is on the selected host
            VC-->>VMOP: VM created, NetworkReady=True
        else P is missing (A1 or D2a wrong)
            VC-->>VMOP: CannotAccessNetwork, no VM (AC4)
        end
    else C has no portgroup of the network
        NETOP->>NIF: Failure=NoCandidateNetwork
        Note over VMOP: Filter kept, VM waits (AC8)
    end
```

VM Operator's own filter patch in step 6 also fires a watch event. That reconcile runs placement again, finds the interface still pending, and leaves the filter as it is (spec decision D6). With FastDeploy off, reconcile 3 does not call DRS: the zone label written in reconcile 2 resolves to cluster C (spec decision D2a). Under `NoCandidateNetwork`, the VM continues once an admin makes a portgroup of the network available on C or fixes the VDN's `portGroupIDs`, or once the `NetworkInterface` is deleted and placement starts over.

On the update path (D7), the VM already runs on a cluster, so a new interface gets that cluster in `spec.filter` when it is created, and VM Operator waits for the provider to bind it as it does today.

## Technical context

| Area | Value |
|---|---|
| Go | Root module go directive unchanged; toolchain 1.27.x |
| VM API | No change (`v1alpha6` untouched) |
| Dependency | `github.com/vmware-tanzu/net-operator-api` → `v0.0.0-20261006035602-1356d2743223` (root and `test/e2e`) |
| Modules touched | Root, `test/e2e` |
| Packages touched | `pkg/providers/vsphere/network`, `pkg/providers/vsphere` (create path), `config/crd/external-crds` (generated) |
| Related specs | [004 remove network interface result](../004-remove-network-interface-result/), [008 NIC unit numbers](../008-nic-unit-numbers/), [016 BYO network interface](../016-byo-network-interface/) |

## Constitution check

| Rule | Status | Notes |
|---|---|---|
| API compatibility | OK | No `vmoperator.vmware.com` API change. The net-operator change is additive. |
| Generated artifacts | OK | Regenerate external CRDs with `make generate-external-manifests`. |
| Thin controllers | OK | No controller change. The existing `NetworkInterface` watch is enough. All logic is in `pkg/providers/vsphere/...`. |
| vSphere boundary | OK | The new cluster `network` property read is in `pkg/providers/vsphere/network`. |
| Fan-out uses `CreateOrPatch` | OK | The filter is set inside the existing `createNetOPNetworkInterface` `CreateOrPatch` mutate function. VM Operator is the only writer of `spec.filter` on interfaces it owns. |
| Conditions | OK | Reuse `NetworkReady`. One new reason, `PendingPlacement`. |
| Feature flags | OK | No capability (spec decision D1). Behavior stays unchanged unless the provider reports the new reason. |
| Testing | OK | Extend existing test files with Ginkgo labels, no new suite files. E2E in the same PR as cluster-observable behavior, depending on OQ3. |
| Ticket and wiki masking | OK | No internal URLs. |

## Project structure

| Path | Change |
|---|---|
| `go.mod`, `go.sum`, `test/e2e/go.mod`, `test/e2e/go.sum` | Bump `net-operator-api`. |
| `config/crd/external-crds/netoperator.vmware.com_*.yaml` | Regenerate (`filter`, `portGroupIDs`). The bump also pulls in upstream changes made between the two pins (`NetworkInterface.spec.requestedIPs`, `WorkloadNetworkConfiguration` fields); VM Operator does not use them. |
| `pkg/providers/vsphere/network/network.go` | `Device.PendingPlacement` and `PendingMessage`; classification; `createNetOPNetworkInterface` takes a cluster MoID; new `BindPendingNetworkInterfaces` and `PendingPlacementMessage` helpers; `ReasonPendingPlacement` constant. |
| `pkg/providers/vsphere/network/external.go` | Pass `allowPending=false` for BYO interfaces on the update path. |
| `pkg/providers/vsphere/network/devices.go` | `CreateVirtualEthernetCard` and `UpdateVMClassEthCardFromDevice` accept a pending device (nil `Backing`). New `IsPendingEthCard` predicate. |
| `pkg/providers/vsphere/vmprovider_vm.go` | `vmCreateDoNetworking` conditions; `vmCreateDoPlacement` strips pending NICs; new step `vmCreateBindNetworkInterfaces` after `vmCreateGetFolderAndRPMoIDs`. |
| `pkg/providers/vsphere/session/session_vm_update.go` | None; the cluster already flows through `CreateAndWaitForNetworkInterfaces`. |
| `pkg/providers/vsphere/network/network_test.go`, `pkg/providers/vsphere/network/devices_test.go`, `pkg/providers/vsphere/vmprovider_vm_network_test.go`, `pkg/providers/vsphere/vmprovider_vm_group_test.go` | Unit and vcsim tests. |
| `test/e2e/vmservice/vmservice/virtualmachine/` | E2E (OQ3). |
| `docs/concepts/services-networking/guest-net-config.md` | Short note on multi-portgroup VDS networks. |

## Detailed design

### D1 — Dependency and generated CRDs

Bump the module in both `go.mod` files and run `make generate-external-manifests` so envtest's `NetworkInterface` CRD accepts `spec.filter`. Without the regeneration, envtest prunes the field and the tests cannot see it.

### D2 — `Device` gains a pending state

```go
type Device struct {
    ...
    // PendingPlacement is true when the interface's backing network
    // cannot be chosen until the VM's cluster is known. Backing and
    // NetworkID are unset.
    PendingPlacement bool
    // PendingMessage is the provider's failure reason and message for a
    // pending interface (e.g. "NoCandidateNetwork: ..."), or "" for
    // AmbiguousPlacement. It is surfaced on the NetworkReady condition.
    PendingMessage string
}
```

### D3 — Classify NetOP interfaces (create path)

In `getNetOPNetworkInterfaceDevice`, before the not-ready error is returned:

```go
if netIf.Status.NetworkID == "" && isPendingPlacement(netIf) {
    return Device{
        ProviderType:     pkgcfg.NetworkProviderTypeVDS,
        InterfaceObj:     netIf,
        InterfaceName:    interfaceSpec.Name,
        MacAddress:       strings.ToLower(interfaceSpec.MACAddr),
        PendingPlacement: true,
    }, nil
}
```

`isPendingPlacement` is true when the `Failure` condition is True with reason `AmbiguousPlacement`, **or** `spec.filter.clusterMoID != ""`. The second case covers a filter set on an earlier attempt that the provider has not bound yet, including `NoCandidateNetwork`. Only the create path (`CreateNetworkDevices`, `clusterMoRef == nil`) may return a pending device. On the update path the cluster is always set, so the filter is set before the wait (D7). If an interface is still pending there, that is an error, as it is today.

`ExternalID` is empty for a pending device. It is filled in at bind time, because only a bound interface has `status.externalID`.

### D4 — Building the ConfigSpec with pending devices

`vmCreateGenConfigSpecZipNetworkInterfaces` keeps its device matching and NIC order unchanged:

- `CreateVirtualEthernetCard` with a pending device creates the vmxnet3 card with `Backing == nil` and does not dereference `dev.Backing` in error messages.
- `UpdateVMClassEthCardFromDevice` with a pending device sets `ethCard.Backing = nil`, so no class-supplied backing leaks into the create, and leaves MAC handling unchanged.
- The zip step does not need to record the card. D5 finds pending NICs by their nil backing, and D6 uses `Device.Backing`. Once the interface is bound, the next reconcile rebuilds the ConfigSpec from scratch, so no card is patched in place. (An earlier draft stored the card in `Device.EthCard` and added an `ApplyDeviceToEthCard` helper; neither turned out to be needed.)

### D5 — Leave pending NICs out of placement

In `vmCreateDoPlacement`, after `CreateConfigSpecForPlacement` returns `placementConfigSpec` (a copy), remove every `DeviceChange` entry whose `Device` is a NIC with nil backing. After zip, only pending devices have nil backings (every other card either got a backing or was removed). The predicate lives in `network.IsPendingEthCard(dev)` so the rule is in one place. The group-placement path needs no change, because it already strips NICs (research).

**Connectable (research R10).** DRS confirmed the portgroup guarantee for a NIC with no `connectable`, which is how VM Operator builds every NIC it creates. A VM class NIC that explicitly sets `startConnected=false` would weaken it, because `UpdateVMClassEthCardFromDevice` keeps the class's `Connectable`. VM classes are not expected to do that, so no handling is added (spec decision D5).

### D6 — Bind after placement: `vmCreateBindNetworkInterfaces`

This new step in `getCreateArgs` runs right after `vmCreateGetFolderAndRPMoIDs`. Only then is `createArgs.ClusterMoRef` known.

```
for each device i in createArgs.NetworkDevices:
  if dev.PendingPlacement:
     patch NetworkInterface spec.filter.clusterMoID = cluster (merge patch,
       only when no filter is set; a set filter is never changed,
       spec decision D6)
     pending = true
if pending:
  mark NetworkReady=False/NotReady; return ErrNetworkInterfaceNotReady
```

- **Cluster check.** `BindPendingNetworkInterfaces` needs a cluster only when some device is pending, so the step is a no-op for VMs with nothing pending.
- **Non-blocking.** No poll is needed (research R3). `ErrNetworkInterfaceNotReady` is a `pkgerr.NoRequeueError`, so the reconcile ends without a rate-limited retry, and only watch events requeue the VM. The provider's status update triggers the existing watch. So does VM Operator's own filter patch; that attempt runs placement again but leaves the filter as it is (spec decision D6). On the next reconcile, D3 classifies the interface as Bound. Its DVPG backing is in the DRS request, so placement selects a compatible cluster (D6a, AC3).
- **No backing check.** VM Operator does not check that a bound DVPG is on the selected cluster. vCenter's create-time check fails the create with `CannotAccessNetwork` if it is not (spec decision D7, research R5, AC4).
- With nothing pending, the ConfigSpec is final and the create continues as it does today.

### D6a — Later placement after binding (no new placement code)

Spec decision D3: the existing flow already keeps the VM on a compatible cluster once the interface is bound.

- **FastDeploy on (normal on the latest Supervisor).** DRS runs again across all candidate zones. The ConfigSpec now contains the bound NIC with its DVPG backing, and `CreateConfigSpecForPlacement` passes NICs through unchanged, so DRS selects a cluster where the DVPG is available (assumption A1, confirmed by the user as expected DRS behavior). The cluster may differ from `spec.filter.clusterMoID`. That is fine: the provider ignores the filter once `status.networkID` is set, and VM Operator does not rewrite it (G3).
- **FastDeploy off.** The first placement wrote the zone label. With one active cluster per zone in a namespace (spec decision D2a), the next attempt's pre-assigned zone resolves to the same cluster, which the DVPG was bound for. This assumes the label was saved before the filter took effect. It is not guaranteed today; see spec OQ5 and research R11.
- **Group placement and instance storage.** Their stored group result or host annotation keeps the same cluster.
- **Safety net.** If A1 or D2a is wrong, vCenter fails the create with `CannotAccessNetwork` instead of creating a VM with an unusable NIC (AC4, research R5).

### D7 — Update path (existing VMs, added NICs)

`createNetOPNetworkInterface(ctx, vm, client, interfaceSpec, clusterMoID string)`:

- `CreateNetworkDevices` passes `""`, so it never sets or clears the filter.
- `CreateAndWaitForNetworkInterfaces` passes `clusterMoRef.Value` when it is non-nil.
- Inside the mutate function: `if clusterMoID != "" && netIf.Status.NetworkID == "" { netIf.Spec.Filter = &NetworkInterfaceFilter{ClusterMoID: clusterMoID} }`. This leaves bound interfaces untouched (AC6) and lets the existing `waitForReadyNetworkInterface` poll pick up binding (AC5).
- `BindPendingNetworkInterfaces` (D6) uses the same `setNetOPClusterFilter` helper, but only on an interface that has no filter yet. The update path still moves the filter of an unbound interface to the VM's current cluster, because that cluster is where the VM actually runs.

### D8 — Conditions

- `vmCreateDoNetworking`: if any device is pending, `MarkFalse(NetworkReady, network.ReasonPendingPlacement, network.PendingPlacementMessage(devices))`, for example `interface "eth0" waiting for placement to select a cluster`. Otherwise, today's behavior. Because `vmCreateBindNetworkInterfaces` runs later in the same reconcile and overwrites the condition, `PendingPlacement` stays on the VM only when the reconcile stops between networking and binding (for example, placement fails).
- `vmCreateBindNetworkInterfaces`: on success with nothing pending, `MarkTrue(NetworkReady)`. On a pending or patch error, `MarkError(NetworkReady, "NotReady", err)`, the same as today's `vmCreateDoNetworking` failure reason.
- `NoCandidateNetwork` (AC8): a pending device carries the provider's failure reason and message in `Device.PendingMessage`. A pending device returns no error, so this field is the only way the message reaches the user. `vmCreateDoNetworking` appends it to the `PendingPlacement` message, and `vmCreateBindNetworkInterfaces` includes it in its not-ready error, so it stays visible until the interface binds.

### D9 — What does not change

- NSX-T, VPC, named networks, and BYO `externalRef` interfaces. BYO interfaces go through `getExternalNetworkInterfaceDevice`, whose NetOP branch calls `getNetOPNetworkInterfaceDevice` with a nil cluster. **They must not return pending.** Gate D3 with an `allowPending` parameter that only the managed create path sets.
- Reconcile of existing NICs (`ReconcileNetworkInterfaces`), bootstrap and guest customization, status: by the time these run, all devices are bound.

## Test strategy

- **Unit and vcsim (`network_test.go`, existing `Describe` blocks labelled `testlabels.VCSim`)**
  - `isPendingPlacement` truth table: `AmbiguousPlacement`; filter set and unbound; filter set and `NoCandidateNetwork`; bound with filter set (not pending); other failure (not pending).
  - `CreateNetworkDevices` returns a pending device for `AmbiguousPlacement`, and an error for any other not-ready interface. A BYO NetOP interface with `AmbiguousPlacement` returns an error, not pending.
  - `createNetOPNetworkInterface`: sets the filter when the cluster is given and the interface is unbound; leaves it alone when bound; never clears it when the cluster is `""`.
  - `CreateVirtualEthernetCard` and `UpdateVMClassEthCardFromDevice` with a pending device: nil backing, no panic.
  - `CreateAndWaitForNetworkInterfaces` with a cluster: a new interface gets the filter (AC5).
- **vcsim (`vmprovider_vm_network_test.go`, `testlabels.VCSim`)**: a fake provider flips the `NetworkInterface` status.
  1. Reconcile 1: `AmbiguousPlacement` → placement runs without the NIC → filter = placed cluster → not-ready error, `NetworkReady` reason `NotReady`, no VM created.
  2. Fake provider binds to a DVPG on that cluster → reconcile 2 creates the VM with that backing (AC1).
  3. Mixed single- and multi-portgroup interfaces (AC2).
  4. Bound DVPG not on the selected cluster → the create task fails (vcsim: `InvalidArgument`; vCenter: `CannotAccessNetwork`), no VM (AC4).
  5. Single-portgroup-only VM: no filter written (G5).
  6. VM group member with a multi-portgroup interface (AC10).
- **envtest**: the regenerated CRD round-trips `spec.filter`, which the unit tests above already cover when they use envtest.
- **E2E**: depends on OQ3. Create a VM on a multi-portgroup VDN, check that the NIC's DVPG is in `portGroupIDs` and available on the VM's cluster, and check `spec.filter.clusterMoID` (AC1). Add a NIC to a powered-off VM (AC5). Skip if the testbed lacks a multi-portgroup VDN.

## Rollout / migration

- No feature flag (spec decision D1). The behavior turns on when the provider starts reporting `AmbiguousPlacement`.
- No schema upgrade or backfill. Existing bound interfaces are not patched (AC6).
- Release note: "VM Operator supports VDS networks backed by multiple portgroups: it selects the portgroup for the VM's cluster via `NetworkInterface.spec.filter.clusterMoID`."
- The network provider must ship the matching CRD and controller support before VDNs with more than one portgroup are created. VM Operator needs no particular rollout order.

## Risks

| Risk | Mitigation |
|---|---|
| Placement picks a cluster with no portgroup of the network (assumed not to happen; spec decision D2) | `NoCandidateNetwork` is shown and the create waits; the filter is not changed (spec AC8, D6). Recovery: make a portgroup available on that cluster, fix the VDN's `portGroupIDs`, or delete the `NetworkInterface` so placement starts over. The D4 follow-up prevents this case. |
| Placement picks a different cluster before binding (placement A, filter=A, provider slow, placement B ...) | The filter stays A (spec decision D6), so the provider is never asked to bind for a cluster that has since changed. Once bound, the DVPG constrains DRS (D6a). |
| Cluster changes after binding (research R6) | Allowed. DRS picks a cluster with the bound DVPG (A1); vCenter fails the create on a violation (R5). |
| DRS does not honor the NIC backing (A1 is wrong). Confirmed it does, under the conditions in research R10. | vCenter fails the create with `CannotAccessNetwork` on each retry, and no broken VM is created. E2E (T014) validates A1. Fallback if needed: constrain to the filter cluster's zone (research R6, alternative 1). |
| FastDeploy off: the filter is patched before the zone label is saved, and saving the label then fails; or the zone has more than one cluster (spec OQ5, research R11) | **Open.** Today: every create fails with `CannotAccessNetwork`. Recovery: delete the VM's `NetworkInterface`. The window is narrow, because a status conflict alone does not drop the label patch, and the cluster mismatch needs D2a to be broken. Options A–D are in research R11, pending a decision by the leads. |
| No cluster with the bound DVPG has capacity | The VM waits, as it would today with a single-portgroup network. To release the binding, delete the VM's `NetworkInterface` before the VM is created. |
| Extra placement call for multi-portgroup VMs | One more `PlaceVmsXCluster` per VM create, only for multi-portgroup VMs. |
| Pending NIC accidentally reaches `CreateVM` with a nil backing | D6 always returns before the create while anything is pending. Unit test asserts it. |

## Complexity tracking

None. No constitutional deviations.
