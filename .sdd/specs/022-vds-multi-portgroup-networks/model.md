# Data Model: VDS Networks Backed by Multiple Portgroups

- **Spec**: [spec.md](./spec.md)
- **Plan**: [plan.md](./plan.md)

This feature changes no `vmoperator.vmware.com` API. This document describes the net-operator API that VM Operator now uses, and the internal states that VM Operator derives from it.

## Consumed net-operator API (`netoperator.vmware.com/v1alpha1`)

Introduced in `vmware-tanzu/net-operator-api` commit `1356d274`. All of it is additive and optional.

### `VSphereDistributedNetworkSpec`

| Field | Type | Notes |
|---|---|---|
| `portGroupID` | `string`, required | Unchanged. Primary portgroup. |
| `portGroupIDs` | `[]string`, optional, atomic, max 32, item max length 64 | Ordered list. `portGroupIDs[0]` must equal `portGroupID`; no duplicates. If empty, the network is backed only by `portGroupID`. |
| `EffectivePortGroupIDs()` | method | Returns `portGroupIDs`, or `[portGroupID]` if empty. |

VM Operator **does not read** the VDN object for this feature (see [research.md](./research.md) R2). The provider reports multi-portgroup behavior through `NetworkInterface` status.

### `NetworkInterfaceSpec.filter`

```go
type NetworkInterfaceFilter struct {
    // +optional, MinLength=1, MaxLength=64
    ClusterMoID string `json:"clusterMoID,omitempty"`
}
```

- Mutable, but changing it has no effect once `status.networkID` is set.
- If unset and the network has more than one portgroup: `Ready=False`, `Failure=True` with reason `AmbiguousPlacement`.
- If unset and the network has one portgroup: that portgroup is used, which is today's behavior.

### New `NetworkInterfaceConditionReason` values

| Reason | Meaning | What VM Operator does |
|---|---|---|
| `AmbiguousPlacement` | Multiple portgroups and no `filter.clusterMoID`. | Treat the interface as **pending placement**. |
| `NoCandidateNetwork` | No portgroup of the network is available on `filter.clusterMoID`. | Show it on `NetworkReady`. The interface stays pending placement and its filter is not changed (spec decision D6); the VM continues once the provider binds it (spec AC8). |

## VM Operator interface binding states (create path)

VM Operator classifies each VDS (`NetworkInterface`) interface every time it reconciles a create:

| State | Condition on the `NetworkInterface` | Device result | In placement request? |
|---|---|---|---|
| **Bound** | `Ready=True`, `status.networkID` set | Device with DVPG backing (today's path) | Yes, with the DVPG backing |
| **PendingPlacement** | `status.networkID` empty **and** (`Failure` reason is `AmbiguousPlacement`, **or** `spec.filter.clusterMoID` is set) | Device with no backing, marked pending | **No.** The NIC is left out. |
| **NotReady** | Anything else that is not Ready | Error `ErrNetworkInterfaceNotReady` (today's path) | n/a (create waits) |

State changes over successive reconciles of one VM create:

```
           create NetworkInterface (no filter)
                         |
                         v
   NotReady --(provider: AmbiguousPlacement)--> PendingPlacement
       |                                             |
 (single-PG: Ready)            placement picks cluster C; set filter=C;
       |                       return not-ready; watch triggers requeue
       v                                             |
     Bound  <------(provider: Ready, networkID)------+
       |                                             |
       |                 (provider: NoCandidateNetwork, still unbound)
       |                         -> stays PendingPlacement, filter kept
       v
 DRS sees bound DVPG backing (D6a); verify DVPG on selected cluster
```

## `NetworkReady` condition on the VM (create path)

| Situation | Status | Reason | Message (example) |
|---|---|---|---|
| All interfaces bound | `True` | — | — |
| At least one interface is pending placement, before placement runs | `False` | `PendingPlacement` | `interface "eth0" waiting for placement to select a cluster` |
| Filter was just set, provider has not bound the interface yet | `False` | `NotReady` | `interface "eth0": network interface is not ready: waiting for the network provider to select a backing network on cluster domain-c8` |
| Provider reports `NoCandidateNetwork` (interface still unbound, so still pending) | `False` | `PendingPlacement` until a placement succeeds, then `NotReady` | `interface "eth0" waiting for placement to select a cluster: NoCandidateNetwork: ...`, then `interface "eth0": network interface is not ready: waiting for the network provider to select a backing network on cluster domain-c8: NoCandidateNetwork: ...` |

`NotReady` matches today's reason string for `vmCreateDoNetworking` errors (`pkgcond.MarkError(..., "NotReady", err)`). `PendingPlacement` is the only new reason.

## Example

The VDN is created by the platform:

```yaml
apiVersion: netoperator.vmware.com/v1alpha1
kind: VSphereDistributedNetwork
metadata:
  name: workload-vdn
spec:
  portGroupID: dvportgroup-11
  portGroupIDs: [dvportgroup-11, dvportgroup-21]
  ipAssignmentMode: staticpool
  # gateway, subnetMask, ipPools ...
```

The `NetworkInterface` written by VM Operator after placement chose `domain-c8`:

```yaml
apiVersion: netoperator.vmware.com/v1alpha1
kind: NetworkInterface
metadata:
  name: my-vm-workload-net-eth0
  labels:
    vmoperator.vmware.com/vm-interface-name: eth0
spec:
  networkName: workload-net  # Network whose providerRef is workload-vdn
  type: vmxnet3
  filter:
    clusterMoID: domain-c8
status:
  networkID: dvportgroup-21
  conditions:
  - type: Ready
    status: "True"
```
