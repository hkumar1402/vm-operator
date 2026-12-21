# Feature Specification: VDS Networks Backed by Multiple Portgroups

- **Feature branch**: `feature/vds-multi-portgroup-networks`
  - **Fork**: TBD
  - **PR target**: `vmware-tanzu/vm-operator`
- **Created**: 2026-12-18
- **Status**: In Progress
- **Epic**: vmop-37691
- **Stories**: vmop-3716
- **Design docs**: WIKI page 2425361412 — "One-Pager: Multi subnet support for Supervisor workload network on VDS"
- **Upstream API change**: `vmware-tanzu/net-operator-api` commit `1356d274322320c8bc91403449fa8eddfdd30cc5` ("Add portGroupIDs to VDN and filter.clusterMoID to NetworkInterface")

---

## Summary

A `VSphereDistributedNetwork` (VDN) can now be backed by an ordered list of vSphere distributed portgroups (DVPGs) on the same subnet, typically one per vSphere cluster or VDS. The network provider (net-operator) can only choose a DVPG for a `NetworkInterface` after it is told which vSphere cluster the VM runs on. If it is not told, it reports the interface as failed with reason `AmbiguousPlacement`.

Today VM Operator does two things that do not work for these networks:

1. It waits for each VDS interface to be bound to a DVPG **before** placement, and puts that DVPG into the placement request. A multi-portgroup interface cannot be bound before placement, so VM creation stalls.
2. It never tells the network provider which cluster the VM is on.

This feature changes VM creation, and the addition of interfaces to existing VMs, so that multi-portgroup VDS networks work. Single-portgroup networks keep their current behavior.

## Scope relative to story vmop-3716

This spec delivers part of story vmop-3716: binding through `filter.clusterMoID`, and correct placement once the interface is bound. Until the D4 follow-up lands, it assumes that every cluster eligible for the VM has a portgroup of the network (D2). The story's requirement to make no such assumption is met by the follow-up, which uses candidate portgroups to filter clusters on the first placement.

## Goals

- **G1 (MUST)**: A DevOps user can create a VM with one or more interfaces on a multi-portgroup VDS network. The VM is created and each such NIC is backed by the DVPG that the network provider selected for the VM's cluster.
- **G2 (MUST)**: Until a multi-portgroup interface has been bound to a DVPG, no specific DVPG constrains placement. Such NICs are excluded from the placement request.
- **G3 (MUST)**: Once placement has chosen a cluster, VM Operator records that cluster on every interface that is not yet bound to a backing network. VM Operator never changes the cluster recorded on an interface that the provider has already bound.
- **G4 (MUST)**: After an interface is bound, any later create attempt places the VM on a cluster where the bound DVPG is available. That may be a different cluster from `spec.filter.clusterMoID`, which is harmless because the provider ignores the filter once the interface is bound. If the selected cluster does not have the DVPG, the VM reports a clear error and is not created with an unusable NIC.
- **G5 (MUST)**: VMs that use only single-portgroup VDS networks, NSX-T, VPC, or named networks see no change in behavior, API calls, or number of reconciles.
- **G6 (MUST)**: When a NIC on a multi-portgroup network is added to an existing VM, its interface is bound using the VM's current cluster.
- **G7 (MUST)**: VMs placed through a `VirtualMachineGroup` can use multi-portgroup networks.
- **G8 (MUST)**: VM Operator keeps working with network providers that predate this API change. It sends the new cluster field only on interfaces that are not yet bound, and it never relies on new provider behavior unless the provider reports it.
- **G9 (SHOULD)**: The VM's `NetworkReady` condition says when an interface is waiting for placement, waiting for the provider to bind it, or cannot be bound on the selected cluster (`NoCandidateNetwork`).

## Non-goals

- Changing the `vmoperator.vmware.com` API. There is no new VM field. The behavior follows from the network the user already references.
- Narrowing first-pass placement to the clusters that actually have one of the VDN's portgroups. This spec assumes every cluster eligible for the VM in the namespace has a portgroup of the network (resolved decision D2). A planned follow-up does this narrowing using candidate portgroups that the provider reports with `AmbiguousPlacement` (resolved decision D4).
- Moving an existing NIC to a different DVPG when the VM later moves to another cluster (cross-cluster vMotion, infra migration, restore to another cluster).
- Setting the cluster on interfaces that the user brings (`externalRef`, spec 016). Their creator owns their spec, including `filter`.
- Creating, validating, or reconciling `VSphereDistributedNetwork` objects. That is the network provider's job.
- NSX-T stretched networks. They already resolve per-cluster backings through opaque networks.

## User stories and acceptance criteria

### US1 — DevOps user creates a VM on a multi-portgroup network

- **AC1**: **Given** a VDN whose `portGroupIDs` lists DVPGs on clusters C1 and C2, and a namespace whose zones include C1 and C2, **when** a DevOps user creates a VM with one interface on that network, **then** its `NetworkInterface` has `spec.filter.clusterMoID` set to the cluster chosen by the first placement, its `status.networkID` is a DVPG from `portGroupIDs`, the VM is created on a cluster Cx where that DVPG is available (normally the same cluster), and the VM's ethernet card is backed by that DVPG.
- **AC2**: **Given** the same VM with two interfaces, one on a multi-portgroup VDN and one on a single-portgroup VDN, **when** it is created, **then** both NICs are backed correctly, and the single-portgroup interface has no `spec.filter` set by VM Operator before placement.
- **AC3**: **Given** a VM whose multi-portgroup interface was bound to DVPG P for cluster C1 on an earlier create attempt that did not finish, **when** VM Operator retries the create, with FastDeploy on or off, **then** the VM is placed on a cluster where P is available (C1, or another cluster that has P), and the interface's `spec.filter` is not changed.
- **AC4**: **Given** a VM whose interface is bound to DVPG P, **when** the cluster selected for the VM does not have P available, **then** vCenter fails the create with a `CannotAccessNetwork` fault that names P, the failure is reported on the VM's `Create` event and `Created` condition, and no vSphere VM is created. VM Operator adds no check of its own (decision D7).

### US2 — DevOps user adds a NIC to an existing VM

- **AC5**: **Given** a powered-off VM on cluster C2 with mutable networks enabled, **when** the user adds an interface on a multi-portgroup VDN, **then** the new `NetworkInterface` has `spec.filter.clusterMoID` = C2, becomes Ready, and the added ethernet card is backed by its DVPG.

### US3 — CSP admin upgrades or runs mixed versions

- **AC6**: **Given** an existing VM whose interfaces are already bound, **when** VM Operator is upgraded to this version, **then** VM Operator does not patch those `NetworkInterface` objects (no `spec.filter` is added).
- **AC7**: **Given** a network provider that does not know the `filter` field, **when** VMs on single-portgroup networks are created or updated, **then** they behave exactly as before.

### US4 — DevOps user diagnoses a failure

- **AC8**: **Given** placement selects a cluster with no portgroup of the network, **when** the provider reports `NoCandidateNetwork`, **then** the VM's `NetworkReady` condition shows that reason and message, VM Operator does not change the interface's `spec.filter`, and the create does not go ahead. The VM continues once the provider binds the interface, for example after an admin makes a portgroup of the network available on that cluster or fixes the VDN's `portGroupIDs`. Deleting the `NetworkInterface` also recovers: VM Operator recreates it without a filter, and placement starts over. Until the D4 follow-up, VM Operator does not choose another cluster by itself: placement leaves the pending NIC out, so DRS has nothing that steers it away from the cluster without a portgroup (decision D6).
- **AC9**: **Given** a multi-portgroup interface that has not been placed yet, **when** the user inspects the VM before creation, **then** `NetworkReady` is `False` with a reason that says the interface is waiting for placement, not a generic error.

### US5 — DevOps user creates VMs through a VM group

- **AC10**: **Given** a `VirtualMachineGroup` whose members use a multi-portgroup VDN, **when** the group is placed and its members are created, **then** each member's interface is bound for that member's cluster, as in AC1.

## Resolved decisions

- **D1 — No capability gate (2026-12-18)**: The feature is not behind a Supervisor capability. The new create-path code runs only when the provider reports `AmbiguousPlacement`, or when VM Operator already set the filter on an unbound interface. The update-path change only touches unbound interfaces.
- **D2 — Every eligible cluster has a portgroup (2026-12-18)**: Every cluster on which a VM in the namespace can be placed is assumed to have a portgroup of every multi-portgroup VDN the namespace uses. If that assumption is broken, the VM shows `NoCandidateNetwork` and waits for the inventory to be fixed (AC8). There is no work to narrow placement by portgroup coverage. **This is an interim assumption.** Story vmop-3716's acceptance criteria rule it out, so this spec delivers only part of that story. The story stays open until the D4 follow-up removes the assumption (confirmed by the user, 2026-12-18).
- **D2a — One active cluster per zone (2026-12-18)**: In a namespace, only one cluster in a zone is considered active (confirmed by the user). A zone label or zone constraint therefore identifies a single cluster.
- **D3 — Rely on the bound NIC for later placement (2026-12-18)**: No new placement constraint is added (confirmed by the user). With FastDeploy on, the next attempt's DRS request already contains the bound NIC and its DVPG backing, so DRS selects a cluster where the DVPG is available. That cluster may differ from `spec.filter.clusterMoID`, which is harmless. With FastDeploy off, the zone label written by the first placement identifies the same cluster (D2a), provided the label was saved before the filter took effect (open question OQ5). If the selected cluster lacks the DVPG anyway, vCenter fails the create (AC4, D7). Alternatives considered and dropped as unnecessary: a zone constraint, pinning to the filter cluster, filtering by the clusters' `network` property, and `candidateNetworks` (research R6, R9).

- **D4 — Follow-up: candidate portgroups from the provider (2026-12-18)**: Later, the provider will report the candidate portgroups along with the `AmbiguousPlacement` reason, so the first placement can choose correctly. That needs a net-operator API change and is out of scope here. The follow-up would pass the candidates to DRS through `PlaceVmsXCluster`'s `candidateNetworks` input (vSphere 9.1; research R9). Scope (confirmed by the user, 2026-12-18): the first placement will eventually use `candidateNetworks` to filter clusters. That is deliberately out of scope for this spec and is tracked under the same story, vmop-3716.

- **D5 — VM class NICs that start disconnected (2026-12-18)**: VM classes are not expected to set `connectable.startConnected=false` on NICs, so no handling is added. That setting would weaken DRS's portgroup check to a warning (research R10).
- **D6 — The create path never moves a cluster filter (2026-12-20)**: Once VM Operator sets `spec.filter.clusterMoID` on an unbound interface during create, it does not change it, even under `NoCandidateNetwork` (confirmed by the user). Every attempt runs placement again, including the one that VM Operator's own filter patch triggers through the `NetworkInterface` watch. Moving the filter each time could leave the provider binding to a cluster that has already changed. Moving it under `NoCandidateNetwork` would not fix anything either: placement leaves the pending NIC out, so DRS can choose the same cluster again, and with no change there is no event that would bring another try. The update path still sets the filter to the cluster the VM runs on (plan D7).
- **D7 — No VM Operator check that the bound DVPG is on the selected cluster (2026-12-20)**: An earlier draft read the selected cluster's `network` property before the create and failed with its own error. It was removed (confirmed by the user). vCenter's create-time compatibility check `NetworksAccessibleCreateVm` already fails the create with `CannotAccessNetwork` when the host is not on the DVS or the DVS lacks the portgroup, whatever the NIC's `connectable` setting. The check only guarded against assumptions A1 and D2a being wrong. Cost of relying on vCenter: the error shows on the `Created` condition, not `NetworkReady`, and in FastDeploy direct mode the disks are copied before `CreateVM` fails (the VM folder is then deleted). Evidence: research R5.

## Open questions
- **OQ3** Partially resolved (2026-12-18). Topology: a two-zone Supervisor with one cluster per zone, and two VDSes with one portgroup each, each available only on one cluster. The test creates the VDN with `portGroupIDs` itself as cluster admin, so the E2E specs do not depend on who fills in `portGroupIDs`. [NEEDS CLARIFICATION: whether WCP or net-operator fills in `portGroupIDs` for product-created VDNs. Owner: networking.]
- **OQ4** Resolved: epic vmop-37691, story vmop-3716.
- **OQ5** Open (raised 2026-12-21). With FastDeploy off, the create path sets the interface's `spec.filter.clusterMoID` in the same reconcile in which placement chooses the zone, before the VM's zone label has been saved. If saving the label fails, the next attempt can choose another zone, and every create then fails with `CannotAccessNetwork` until someone deletes the `NetworkInterface`. Separately, the binding cluster and the create cluster are derived in different ways, and they agree only because of D2a. FastDeploy on is not affected. Options: (A) accept and document; (B) defer the bind until the zone label is saved, FastDeploy off only; (C) constrain placement to the filter cluster's zone; (D) save the zone label with a direct patch before binding. Analysis, trade-offs and the author's lean are in research R11. [NEEDS CLARIFICATION: which option to take. Owner: VM Operator leads.]
