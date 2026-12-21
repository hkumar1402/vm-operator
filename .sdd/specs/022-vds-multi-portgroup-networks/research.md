# Research: VDS Networks Backed by Multiple Portgroups

- **Spec**: [spec.md](./spec.md)
- **Plan**: [plan.md](./plan.md)

## Upstream API change

`vmware-tanzu/net-operator-api` commit `1356d274322320c8bc91403449fa8eddfdd30cc5` (2026-10-06):

- Adds `VSphereDistributedNetworkSpec.PortGroupIDs` and `EffectivePortGroupIDs()`.
- Adds `NetworkInterfaceSpec.Filter *NetworkInterfaceFilter{ClusterMoID}`.
- Adds `NetworkInterfaceFailureReasonNoCandidateNetwork` and `NetworkInterfaceFailureReasonAmbiguousPlacement`.
- Adds VDN `PortGroupFailure` reasons `PortGroupNotFound` and `PortGroupConfigMismatch`, which are not used by VM Operator.

The root `go.mod` at the time of writing pins `v0.0.0-20260619161849-aeb1b9769d4b`, which predates this commit. `test/e2e/go.mod` pins the same older version. The external CRD `config/crd/external-crds/netoperator.vmware.com_networkinterfaces.yaml` is generated from the pinned module by `make generate-external-manifests`, and envtest uses it.

## How VM Operator handles VDS interfaces today

### Create path (`pkg/providers/vsphere/vmprovider_vm.go`)

`getCreateArgs` runs in this order:

1. `vmCreateGetArgs`
   1. `vmCreateGetPrereqs`
   2. `vmCreateDoNetworking` → `network.CreateNetworkDevices`: create or patch one `NetworkInterface` per interface; if **every** interface is Ready, return a `Device` with a DVPG `Backing`, otherwise return `ErrNetworkInterfaceNotReady` (a `NoRequeueError`; the VM controller watches `NetworkInterface`, `controllers/virtualmachine/virtualmachine/virtualmachine_controller.go:252`).
   3. `vmCreateGenConfigSpec` → `vmCreateGenConfigSpecZipNetworkInterfaces`: merge devices into the class NICs, or add NICs. This needs `dev.Backing` (`network.CreateVirtualEthernetCard` and `network.UpdateVMClassEthCardFromDevice` dereference it).
2. `vmCreateDoPlacement` → `virtualmachine.CreateConfigSpecForPlacement` → `placement.Placement` → `PlaceVmsXCluster` / `PlaceVm`. `CreateConfigSpecForPlacement` only rewrites PCI passthrough devices and disks; every other device, including NICs, passes through unchanged. So the DRS request carries each NIC with a `VirtualEthernetCardDistributedVirtualPortBackingInfo` (`switchUuid` and `portgroupKey`). This is the only way a portgroup affects placement. VM Operator has no code that maps a portgroup to clusters or narrows candidates by network. **Assumption A1:** DRS rejects clusters and hosts where that portgroup is not available. **Confirmed by the DRS team (2026-12-18), with conditions; see R10.** vcsim does not model it. The portgroup is **not** considered at all when DRS is not called (implied placement, or a pre-assigned zone with FastDeploy off) or for VM group placement (NICs are stripped).
3. `vmCreateGetFolderAndRPMoIDs`: the **cluster becomes known here** (`createArgs.ClusterMoRef`).
4. Path name, `vmCreateIsReady`.

`getCreateArgs` runs while a concurrent-create slot is held (`vmCreateConcurrentAllowed`, around line 236). So a long inline wait in this path would block other creates.

`processPlacementResult` writes the zone label onto the VM when placement picks a zone (non-FastDeploy path too), so the zone persists across reconciles even if the create does not finish. The instance-storage host is persisted as an annotation the same way.

### Update path (`pkg/providers/vsphere/session/session_vm_update.go`)

`reconcileNetworkInterfaces` → `network.CreateAndWaitForNetworkInterfaces(..., &s.ClusterMoRef, ...)`. The cluster is known here. It is passed to backing resolution only for NSX-T (`searchNsxtNetworkReference`); `createNetOPNetworkInterface` ignores it.

### Group placement (`pkg/providers/vsphere/vmprovider_vmgroup.go`)

`vmGroupGetVMCreatePrereqs` skips networking ("TODO: Networking"). `vmCreateGenConfigSpec` therefore runs with an empty `NetworkDevices`, and the zip step removes every class NIC. **Group placement already leaves NICs out of the placement request.** After group placement, each member is created through the normal create path (`vmCreateDoPlacementByGroup`), which still runs `vmCreateDoNetworking`.

### Prior art: NSX-T stretched networks

`getNetworkInterfaceBacking` returns an opaque backing (`newNSXOpaqueNetwork`) when `clusterMoRef == nil` (placement and create), and searches for the cluster's DVPG once the cluster is known. vCenter resolves the opaque network per host, so this works for NSX-T. There is no VDS equivalent: a VDS NIC needs a concrete DVPG `port.switchUuid` and `portgroupKey`. So we cannot reuse that trick.

## Design alternatives considered

### R1 — Where to put the DVPG for placement

| Option | Result |
|---|---|
| A. Use the primary DVPG (`portGroupID`) for placement | Rejected. DRS would only consider clusters with the primary portgroup, which defeats the feature. |
| B. Leave pending NICs out of the placement request | **Chosen.** Precedent: group placement already does this. Risk: placement can pick a cluster with no portgroup (assumed not to happen; spec decision D2), which then shows up as `NoCandidateNetwork`. |
| C. Work out which clusters have one of the VDN's DVPGs and narrow placement candidates to them | Deferred to a follow-up (spec decision D4, research R8). Every eligible cluster is assumed to have a portgroup (spec decision D2). |

### R2 — How to detect that an interface needs a cluster

| Option | Result |
|---|---|
| A. Read the VDN behind the `Network` and check `len(EffectivePortGroupIDs()) > 1` | Rejected. It means resolving `Network` → `providerRef` → VDN for every interface (including the namespace default network, where `spec.networkName` is empty until the provider fills it in), new RBAC and watches, and copying provider logic into VM Operator. |
| B. React to the provider's `AmbiguousPlacement` failure | **Chosen.** It does not depend on the provider's internals, and does nothing on providers that never report it (G5, G8). Cost: one extra reconcile on the first create of a multi-portgroup interface, which the existing watch triggers. |
| C. Always set `filter.clusterMoID` before placement | Not possible. The cluster is not known yet. |

### R3 — When to bind after placement

| Option | Result |
|---|---|
| A. After placement, set the filter and poll until Ready (`waitForReadyNetworkInterface`, up to 15 s) | Rejected for the create path. It holds a concurrent-create slot. |
| B. After placement, set the filter and return `ErrNetworkInterfaceNotReady`. The watch requeues the VM, and on the next reconcile the interface is **Bound** and goes through the normal path. | **Chosen.** Placement runs one extra time, and this time the bound DVPG constrains DRS, which is exactly G4. It uses only existing mechanisms. |

`ErrNetworkInterfaceNotReady` is a `pkgerr.NoRequeueError`, so `ResultFromError` turns it into a `TerminalError`: no rate-limited retries, only watch events. Those events include the update caused by VM Operator's own filter patch, and every attempt runs placement again while the interface is unbound. An earlier draft moved the filter to each new placement's cluster, which could keep changing it while the provider was binding. The filter is therefore set once and kept (spec decision D6, 2026-12-20).

### R4 — Setting the filter on the update path

Set `filter.clusterMoID` only when `status.networkID` is empty, which means a new or never-bound interface. This avoids patching every existing `NetworkInterface` on upgrade (AC6). The provider ignores filter changes after binding anyway. Providers that predate the field drop it because the CRD schema is structural, and the server's default field validation does not reject unknown fields (AC7).

### R5 — Checking a bound DVPG against the chosen cluster

Even if assumption A1 holds, placement is skipped when the zone is already set and neither FastDeploy nor instance storage placement is needed (`placement.Placement` returns early). In that case the cluster comes from the zone's resource pool. With one active cluster per zone (spec decision D2a), that is the cluster the DVPG was bound for.

**Decision (2026-12-20): VM Operator does not check this itself (spec decision D7).** An earlier draft read the cluster's `network` property and failed with its own error. vCenter already enforces the rule at create time (vpxd source, `bora/vpx/vpxd/vmcheck/`):

- Create runs the CREATE compatibility check family, and any error fails the operation.
- `NetworksAccessibleCreateVm` (`vmCompatTestFunctions.cpp`) checks each NIC with a DVPG backing on the destination host. If the host is not on the DVS, or the DVS lacks the portgroup, it records `CannotAccessNetwork` ("network [...] is missing on the destination host") through `HandleErrorDeviceBacking`.
- `HandleErrorDeviceBacking` (`vmCheckUtil.cpp`) always records an error, never a warning, whatever the NIC's `connectable` setting.

So a create on a cluster without the DVPG fails, and no VM with an unusable NIC is created. vcsim also fails such a create (with `InvalidArgument`), which the AC4 vcsim test relies on.

Costs: the error shows on the `Created` condition and `Create` event, not `NetworkReady`. In FastDeploy direct mode the disks are copied before `CreateVM` fails, and the VM folder is then deleted. Both happen only when A1 or D2a is wrong.

A related finding from the same source: a NIC with **no** backing gets only a `CannotUseNetwork` warning in the COMPAT checks that DRS runs (`NetworksAccessible`), and warnings do not affect placement. Leaving pending NICs out of placement (plan D5) is therefore not needed to avoid a fault; it avoids the warning and relying on DRS-side code that is not in the checked-out source.

### R6 — Can the attempt after binding land on a different cluster?

Yes, without pinning. Pass 1 places the VM with the pending NIC left out, on cluster C, and binds the interface for C. Pass 2 then decides the cluster again:

When placement calls DRS (`placement.Placement`, `getPlacementRecommendation`):

- It returns early with no DRS call when the VM already has a zone label and needs neither datastore placement (FastDeploy) nor an instance-storage host.
- Otherwise, if an instance-storage host is still needed, it calls `PlaceVm` once per candidate cluster.
- Otherwise, if there is **more than one candidate zone** or FastDeploy is on, it calls `PlaceVmsXCluster`. Note that `len(candidates)` counts zones, not resource pools.
- Otherwise there is no DRS call: "implied placement" takes the first candidate resource pool, even when one zone has several clusters.

So DRS is called on the second pass only when FastDeploy is on:

| Configuration | Pass 1 | Pass 2 | Same cluster as pass 1? |
|---|---|---|---|
| FastDeploy on | DRS (`PlaceVmsXCluster`). The zone goes into `createArgs.ZoneName` only; no label is written to the VM. | **DRS again, over all candidate zones**, with the bound DVPG in the request | **No guarantee.** Under assumption A1, DRS only considers clusters where the DVPG is available. If the DVPG is on more than one cluster, it can pick another one, even in another zone. The NIC still works, but `filter.clusterMoID` no longer matches where the VM runs. |
| FastDeploy off, no zone label, more than one zone | DRS (`PlaceVmsXCluster`); the zone label is written | No DRS: early return, then `vmCreateGetFolderAndRPMoIDs` uses the zone's `PoolMoIDs[0]` | **Yes**, because a namespace has one active cluster per zone (spec decision D2a). Without that, it would be the zone's first cluster, not necessarily DRS's choice. |
| FastDeploy off, no zone label, one zone | No DRS: implied placement, first candidate resource pool; the zone label is written | No DRS: `PoolMoIDs[0]` | Yes, assuming the candidate order matches `PoolMoIDs` order. |
| FastDeploy off, zone pre-assigned | No DRS: `PoolMoIDs[0]` | No DRS: `PoolMoIDs[0]` | Yes |
| VM group member | No DRS in the member's path; uses the group's stored result | Same stored result | Yes, unless the group is placed again |
| Instance storage (FastDeploy always off) | DRS (`PlaceVm`) picks the host, which is stored as an annotation | No DRS: host taken from the annotation | Yes for the host |

Given one active cluster per zone in a namespace (spec decision D2a), the only row that can change clusters is **FastDeploy on**: DRS runs again across all zones. That is acceptable (spec decision D3, confirmed by the user). The bound NIC's DVPG backing is in the request, so DRS only selects clusters where the DVPG is available (A1). If it does not, vCenter fails the create (R5). A different cluster from `filter.clusterMoID` is harmless once the interface is bound. Alternatives considered and dropped as unnecessary: (1) constraining pass 2 to the filter cluster's zone through `placement.Constraints.Zones`, which remains the fallback if A1 turns out to be wrong; (2) pinning to the cluster's resource pool; (3) filtering candidate clusters by their `network` property; (4) sending the bound DVPG as `candidateNetworks` (R9); (5) storing the chosen resource pool on the VM.

#### When FastDeploy is off

**On the latest Supervisor the FastDeploy switch is always on** (confirmed by the user, 2026-12-18). So the usual case is the first row of the R6 table: DRS runs again on the second pass, across all zones. The FastDeploy-off rows still apply to older Supervisors and to the per-VM opt-outs below.

`Features.FastDeploy` comes from the Supervisor feature switch `FSS_WCP_VMSERVICE_FAST_DEPLOY` (`pkg/config/env.go`, value templated by WCP in `config/wcp/vmoperator/manager_env_var_patch.yaml`). When the switch is on, the VM controller still turns it off for a single VM's reconcile (`controllers/virtualmachine/virtualmachine/virtualmachine_controller.go`, `Reconcile`) when any of these is true:

- The VM's fast-deploy annotation, or the global `FastDeployMode` if there is no annotation, is not `direct` or `linked`.
- The VM's storage policy (StorageClass or VolumeAttributesClass) is encrypted and `BringYourOwnEncryptionKey` is off.
- The VM has instance storage and `InstanceStorage` is on.

The FastDeploy-off rows of R6 do not change clusters, given one active cluster per zone in a namespace (spec decision D2a).

#### Existing multi-pass create flows (prior art)

VM create already spans several reconciles in these places. Plan D6a follows the instance-storage pattern: store something on the first pass (here, the provider's binding), then honor it on the later pass. It constrains on the portgroup rather than storing a fixed placement.

| Flow | First pass stores | Later pass | Is the placement choice pinned? |
|---|---|---|---|
| VDS, NSX-T and VPC interfaces (`CreateNetworkDevices`) | Interface CRs created | Wait until every interface is Ready (watch requeues) | n/a: before placement. **Every VDS VM already takes at least 2 reconciles; this feature adds one more for multi-portgroup VMs** (create CR → `AmbiguousPlacement`, so place and bind → bound, so create). |
| Placement without FastDeploy (`processPlacementResult`) | Zone label on the VM | Zone treated as pre-assigned; placement skipped; zone's `PoolMoIDs[0]` used | Zone only, not cluster. This causes R6. |
| Instance storage (`processPlacementResult`, `vmCreateIsReady`) | Selected host annotations | Wait for instance-storage PVCs to bind; placement reuses the annotated host (`doesVMNeedPlacement`) | **Yes (host).** Closest precedent. |
| FastDeploy image cache (`vmCreateGetSourceFilePaths`) | `VirtualMachineImageCache` location for the chosen datastore | `VMICacheNotReadyError` until cached; placement runs again | No. Drifting is harmless: the cache gets another location. |
| VM groups (`vmCreateDoPlacementByGroup`) | Group places members and stores the result in group status | Member waits for group link and placement result (`ErrVMNotLinkedToGroup`) | Yes (group status). |
| Cluster modules (`vmCreateIsReady`) | — | Wait for the `VirtualMachineSetResourcePolicy` cluster module | n/a |
| Async create (`createVirtualMachineAsync`) | Create task started in a goroutine | Status patched when the task finishes | n/a |

### R7 — How much the design relies on assumption A1

After binding with FastDeploy on, keeping the VM on a cluster with the bound DVPG relies on A1. The DRS team has confirmed A1 under the conditions in R10. The plan meets them: no NIC in the placement request starts disconnected (plan D5). If inventory changes between placement and create, vCenter's create-time check fails the create (R5, R10 condition 2). E2E (T014) should still observe it on real DRS, because vcsim does not model it.

### R8 — Follow-up: candidate portgroups reported by the provider

User direction (2026-12-18): later, the provider will report the candidate portgroups when it sets `AmbiguousPlacement`, so the first pass can choose correctly. Notes for that follow-up spec:

- **API (net-operator).** It needs a status field on `NetworkInterface`, for example a list of candidate network IDs, filled in while the interface is unbound. A message string is not enough, because VM Operator should not parse condition messages.
- **Constraint (VM Operator).** Pass each pending interface's candidate DVPGs to DRS as `candidateNetworks` (R9). DRS then only considers clusters with at least one candidate for each NIC. `AvailableNetworks` in the result can be checked against what the provider then selects. When placement does not go through `PlaceVmsXCluster` (implied placement, `PlaceVm` for instance storage, or vCenter older than 9.1), VM Operator can instead filter candidate clusters by their `network` property. The pending NIC itself stays out of the ConfigSpec, because a ConfigSpec backing can't express "one of these".
- **Effect.** This removes the reliance on spec decision D2 and on assumption A1 for the first pass. `NoCandidateNetwork` becomes a real misconfiguration signal instead of a retry path.

### R9 — DRS `candidateNetworks` input (vSphere 9.1)

Found in the pinned govmomi (`vim25/types/types.go` and `unreleased.go`; vSphere API `9.1.0.0`). It is not used by VM Operator today; only the neighbouring `CandidateVsphereZone` is sent, behind `VMHardAffinityDuringExecution`.

- **Input:** `PlaceVmsXClusterSpecVmPlacementSpec.CandidateNetworks []PlaceVmsXClusterSpecVmPlacementSpecCandidateNetworks{Networks []ManagedObjectReference}`, with one entry per network interface. Documented: "virtual machines will only be placed on clusters whose hosts are connected to one of the specified network. Only one of the listed network will be used for attaching the virtual NIC."
- **Output:** `ClusterClusterInitialPlacementAction.AvailableNetworks`, the candidates (across all NICs) that are available on the chosen cluster. For example, with NIC 0: [A,B,C], NIC 1: [B,E,F], NIC 2: [B,H,I], and B, F and I available, the result is [B, F, I].
- **Not available on:** `PlaceVm` (instance storage), or the "implied" and pre-assigned paths that don't call DRS. vCenters older than 9.1 may reject the field, so it would need gating the way `CandidateVsphereZone` is.
- **vcsim:** computes `AvailableNetworks` from the chosen cluster's networks, but does not appear to filter clusters by the candidates. Unit tests therefore can't prove the constraint.
- **Open points for the DRS team:** whether entries must line up with the ConfigSpec's NICs in order, including NICs not on multi-portgroup networks, and what backing, if any, the ConfigSpec NIC should carry when candidates are given.
- **Use:** not needed for this spec (spec decision D3). It is the natural vehicle for the D4 follow-up.

### R10 — DRS confirmation of A1 (2026-12-18)

Captured pass-2 request (today's VDS create, vcsim, `-v=4`): `PlaceVmsXClusterSpec{ResourcePools: [namespace RPs], PlacementType: createAndPowerOn, HostRecommRequired: false, DatastoreRecommRequired: true, VmPlacementSpecs: [{ConfigSpec: {..., deviceChange: [..., VirtualVmxnet3{backing: VirtualEthernetCardDistributedVirtualPortBackingInfo{port: {switchUuid, portgroupKey: dvportgroup-N}}, addressType: generated, externalId}]}, CandidateNetworks: null}]}`. The NIC has no `connectable`.

The DRS team confirmed that, for this spec, a resource pool is only recommended after placement succeeds in its cluster. That requires a host whose compatibility set includes the fake VM, and with this NIC a host is only compatible if it can reach the portgroup. The host DRS picks internally must:

- be a member of the DVS with that `switchUuid`;
- see the portgroup on that DVS;
- have a healthy DVS member status (not pending, disconnected or down);
- pass every other check (maintenance, admission, datastore access, policies, and so on).

Conditions:

1. **The NIC must not have `connectable.startConnected=false`.** The fake VM is built from the ConfigSpec without adding defaults, so a NIC with no `connectable` counts as non-removable, and a missing portgroup is an error. With `startConnected=false`, a missing portgroup becomes only a warning, and the guarantee no longer holds. VM Operator never sets `Connectable` on NICs it creates (`CreateVirtualEthernetCard`, govmomi `CreateEthernetCard`). However, `UpdateVMClassEthCardFromDevice` keeps the VM class NIC's `Connectable`, so a class could supply `startConnected=false`. This is not handled: VM classes are not expected to set it (spec decision D5).
2. **The result reflects inventory at the time of the call.** If a host leaves the DVS, or the portgroup is removed, between placement and creation, the create call fails its own compatibility check rather than silently succeeding.
3. **It is enforced per host, not by a cluster-level filter.** To have a cluster without the portgroup rejected up front with an explicit `noValidCandidateNetworkAvailable` fault, also put the portgroup in `CandidateNetworks` (R9). That is optional; it only improves the fault message.

### R11 — FastDeploy off: the filter is set before the zone label is saved (open, spec OQ5)

Found in review on 2026-12-21. Not resolved; options are listed below for the leads to choose from.

#### Where this path applies

FastDeploy is off for a VM when the Supervisor switch `FSS_WCP_VMSERVICE_FAST_DEPLOY` is off (older Supervisors; the code default of `Features.FastDeploy` is also `false`), or when the VM controller turns it off for that VM: an annotation or `FastDeployMode` other than `direct`/`linked`, an encrypted storage policy without BYOK, or instance storage (see "When FastDeploy is off" under R6). So it is reachable on the latest Supervisor too, for VMs that opt out.

With FastDeploy off, the zone label is the saved placement decision. Later attempts treat it as pre-assigned and do not call DRS, so the bound DVPG in the ConfigSpec never steers them (R6). With FastDeploy on, DRS runs on every attempt and the bound NIC steers it (A1), so FastDeploy on is **not** affected.

#### The gap

Within one create reconcile (pass 2, when the interface reports `AmbiguousPlacement`):

1. `processPlacementResult` sets the zone label on the **in-memory** VM.
2. `vmCreateGetFolderAndRPMoIDs` derives the cluster from the resource pool that placement returned.
3. `BindPendingNetworkInterfaces` **immediately** patches `spec.filter.clusterMoID` on the `NetworkInterface`.
4. The zone label reaches the API server only in the VM controller's deferred patch, at the end of the reconcile.

Two ways this can leave the filter and the later create on different clusters:

- **G-a: the label is never saved.** If the metadata patch in step 4 fails (API error, timeout, webhook rejection), the filter is already set, but the VM has no zone label. The next attempt runs placement again with the pending NIC left out (plan D5), so DRS can pick another zone and write that label. D6 keeps the filter on the first cluster, so the provider binds there. From then on, every attempt skips DRS and resolves the new zone label to a cluster without the DVPG, and vCenter fails each create with `CannotAccessNetwork` (R5). The VM does not recover on its own. Recovery: delete the VM's `NetworkInterface`. VM Operator recreates it without a filter, and the next bind uses the cluster from the saved zone label. Note: a status conflict alone does not cause this. With `WithStatusOptimisticLock`, `pkg/patch.Helper` still sends the metadata patch after a failed status patch (`pkg/patch/patch.go`, `Patch`), so only a failure of the metadata patch itself opens the gap. The window is therefore narrow.
- **G-b: the cluster is derived in two different ways.** On the pass where placement runs, the cluster comes from the resource pool placement returned. On later passes (label pre-assigned) it comes from the zone's `PoolMoIDs[0]` (`topology.GetNamespaceFolderAndRPMoID`). These are the same only if the zone has one active cluster for the namespace (spec decision D2a). If D2a does not hold, the filter goes to DRS's cluster and the create goes to the first cluster, and every create fails with `CannotAccessNetwork`. Today this is covered by D2a, not by the code.

#### Prior art

Instance storage uses "decide, save on the VM, act later": the selected host is written as annotations on the VM in `processPlacementResult`, and the PVCs tied to that host are created only by the volume controller, which reads the host from the saved VM (`pkg/util/vmopv1/instancestorage.go`, `ReconcileInstanceStoragePVCs`). The side effect outside the VM therefore happens only after the decision is durable. Nothing in the create path today checks "FastDeploy is off and the zone has been saved" before acting.

#### Options

| Option | What changes | Fixes G-a | Fixes G-b | Cost and risk |
|---|---|---|---|---|
| **A. Accept and document** | Nothing in code. Document the gap, the `CannotAccessNetwork` symptom, and the recovery (delete the `NetworkInterface`). | No | No (relies on D2a) | No code. The window for G-a is narrow, and FastDeploy off is a minority path on the latest Supervisor. A stuck VM needs a person to act. |
| **B. Defer the bind until the zone label is saved (FastDeploy off only)** | Record in `VMCreateArgs` whether the VM had a zone label before this reconcile's placement ran. In `vmCreateBindNetworkInterfaces`, when FastDeploy is off, an interface is pending, the label was not there at the start and placement has just set it: return `ErrNetworkInterfaceNotReady` ("waiting for the VM's zone to be recorded") without patching the filter. The VM's own label patch requeues it (the VM watch has no predicate). The next pass sees the label, skips DRS, derives the cluster from `PoolMoIDs[0]` and binds. | Yes. The filter is only set from a saved zone. If the label patch fails, nothing has been bound, so placement just runs again. | Yes. The filter and the create derive the cluster the same way. | About 20 lines in `vmprovider_vm.go`, plus tests. One more reconcile for FastDeploy-off VMs with a pending interface (instance storage mostly overlaps it with its PVC wait). Must check "label present before placement", not "label present", because placement sets it in memory first. A stale cache read only defers one more pass, which is safe. Does not apply to FastDeploy on, where the label is written only after the create. Follows the instance-storage precedent. |
| **C. Constrain placement to the filter's zone** | Before placement, if any pending interface already has `spec.filter.clusterMoID`, look up that cluster's zone and add it to `placement.Constraints.Zones`. This is R6 alternative 1, applied always instead of only as a fallback for A1. | Yes. A re-placement after a lost label can only pick the filter's zone. | No. The constraint is on the zone, not the cluster. | Small change, and it applies to both FastDeploy modes, so it also makes every DRS call during the pending window agree with the filter. Needs a lookup from cluster to zone. Pins the VM to that zone until the interface is deleted, including under `NoCandidateNetwork` (already true in practice under D6). Note: `Placement` returns early for a pre-assigned zone before it applies `Constraints.Zones`, so this has no effect on the pass after the label is saved. |
| **D. Save the zone label before binding** | In `vmCreateBindNetworkInterfaces`, patch the VM's zone label directly (`client.Patch` on metadata) before patching the filter, and bind only if that patch succeeds. | Yes | No | No extra reconcile. Adds a write outside the deferred `patch.Helper` flow, which the reconcile pattern avoids (operator-best-practices "Reconcile Loop Structure"). The deferred patch then sees the label as unchanged. G-b remains. |

Options B and C can be combined: B closes both gaps for FastDeploy off, and C additionally keeps FastDeploy-on DRS calls during the pending window within the filter's zone. That second effect is not needed for correctness: a choice made while the interface is pending is always thrown away (`BindPendingNetworkInterfaces` returns `ErrNetworkInterfaceNotReady` for every pending device, using the device list read at the start of the reconcile), and after binding A1 keeps DRS on a compatible cluster.

Author's lean (for discussion, not a decision): B, because it closes both gaps, follows the instance-storage precedent, and keeps the change local to the FastDeploy-off path. A is a reasonable alternative given how narrow G-a is, provided D2a holds.
