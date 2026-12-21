# Tasks: VDS Networks Backed by Multiple Portgroups

- **Spec**: [spec.md](./spec.md)
- **Plan**: [plan.md](./plan.md)
- **Epic**: vmop-37691

Shipping-code tasks are tracked by story vmop-3716 under epic vmop-37691.

## Phase 1 — Setup

- [x] T001 Bump `github.com/vmware-tanzu/net-operator-api` to `v0.0.0-20261006035602-1356d2743223` and run `go mod tidy` (`go.mod`, `go.sum`).
- [x] T002 [P] Same bump in the E2E module (`test/e2e/go.mod`, `test/e2e/go.sum`).
- [x] T003 Regenerate external CRDs with `make generate-external-manifests` and check that `spec.filter` and `spec.portGroupIDs` appear. The VDN CRD already had `portGroupIDs`; only the `NetworkInterface` and `WorkloadNetworkConfiguration` CRDs changed (`config/crd/external-crds/netoperator.vmware.com_networkinterfaces.yaml`, `config/crd/external-crds/netoperator.vmware.com_vspheredistributednetworks.yaml`).

## Phase 2 — Foundational (network package)

- [x] T004 [US1] [vmop-3716] Add `Device.PendingPlacement` and `Device.PendingMessage`. Add `isPendingPlacement(netIf)` and an `allowPending` parameter on `getNetOPNetworkInterfaceDevice`. Only the managed create path sets `allowPending`; BYO stays strict (plan D2, D3, D9) (`pkg/providers/vsphere/network/network.go`).
- [x] T005 [US2] [vmop-3716] Add a `clusterMoID` parameter to `createNetOPNetworkInterface`. Set `spec.filter` only when the cluster is given and `status.networkID` is empty. `CreateNetworkDevices` passes `""`; `CreateAndWaitForNetworkInterfaces` passes `clusterMoRef.Value` (plan D7) (`pkg/providers/vsphere/network/network.go`).
- [x] T006 [US1] [vmop-3716] Make `CreateVirtualEthernetCard` and `UpdateVMClassEthCardFromDevice` accept pending devices (nil backing, no nil dereference in errors). Add `IsPendingEthCard`. `ApplyDeviceToEthCard` was dropped as unneeded (plan D4, D5) (`pkg/providers/vsphere/network/devices.go`).
- [x] T007 [US1] [vmop-3716] Add `BindPendingNetworkInterfaces(ctx, client, devices, clusterMoID)` (plan D6). `VerifyDeviceBackingsOnCluster` was added and later removed: vCenter enforces the rule at create (spec D7, research R5) (`pkg/providers/vsphere/network/network.go`).
- [x] T008 [P] [US1] [US2] [vmop-3716] Unit and vcsim tests for T004–T007: the pending truth table, the BYO strictness case, setting and not clearing the filter, nil-backing NIC construction (`pkg/providers/vsphere/network/network_test.go`).

## Phase 3 — US1: create on a multi-portgroup network

- [x] T009 [US1] [vmop-3716] `vmCreateDoNetworking`: allow pending devices and set `NetworkReady=False/PendingPlacement` with `PendingMessage` (plan D8) (`pkg/providers/vsphere/vmprovider_vm.go`).
- [x] ~~T010~~ Dropped: storing the card in `createArgs.NetworkDevices[i].EthCard` is not needed (plan D4) (`pkg/providers/vsphere/vmprovider_vm.go`).
- [x] T011 [US1] [vmop-3716] `vmCreateDoPlacement`: remove pending NICs from `placementConfigSpec` (plan D5) (`pkg/providers/vsphere/vmprovider_vm.go`).
- [x] T012 [US1] [vmop-3716] New step `vmCreateBindNetworkInterfaces` after `vmCreateGetFolderAndRPMoIDs` in `getCreateArgs`: bind pending interfaces, set conditions, return `ErrNetworkInterfaceNotReady` while anything is pending (plan D6, D8) (`pkg/providers/vsphere/vmprovider_vm.go`).
- [x] T013 [P] [US1] [US5] [vmop-3716] vcsim create-flow tests (the group member case is in `vmprovider_vm_group_test.go`. The pass-2 placement ConfigSpec is not inspected directly, and the AC4 case runs with placement (vcsim DRS does not filter clusters by NIC backing, so the create task is what fails); AC3 is covered by the successful pass-2 create with the bound backing): the two-reconcile bind, mixed interfaces, the create failure on a cluster without the bound DVPG, the single-portgroup no-op, and a group member (plan test strategy items 1–6, plus: the bound NIC's DVPG backing is present in the pass-2 placement ConfigSpec (AC3); the create fails when the selected cluster lacks the DVPG (AC4); with FastDeploy off, pass 2 resolves to the same cluster through the zone label) (`pkg/providers/vsphere/vmprovider_vm_network_test.go`).
- [x] T020 [US1] [US4] [vmop-3716] `BindPendingNetworkInterfaces`: set the filter only when none is set, and never move it, including under `NoCandidateNetwork` (spec D6, AC8). Tests: a set filter is kept when placement picks another cluster, with and without `NoCandidateNetwork`; the error does not cause a rate-limited requeue; the create flow keeps the filter on the reconcile before binding (`pkg/providers/vsphere/network/network.go`, `network_test.go`, `pkg/providers/vsphere/vmprovider_vm_network_test.go`).
- [ ] T014 [US1] [vmop-3716] E2E: create a VM on a multi-portgroup VDN and check the NIC's DVPG, the cluster, and `spec.filter` (AC1). Also validate assumption A1 on real DRS: the VM's final cluster always has the bound DVPG. Specs added to `vm_networking.go` with helpers in `vm_networking_helpers.go`, labeled `experimental`, skipped unless `E2E_VDS_MULTI_PORTGROUP_IDS` lists two or more portgroups. Validated by hand on a two-zone testbed on 2026-12-18: the domain-c9 VM bound the portgroup that is only on domain-c9, the test-zone VM bound the portgroup that is only on its cluster, and each VM's host has its portgroup (A1 held). The Go specs have not yet run through the suite; remove `experimental` once they pass on hardware (`test/e2e/vmservice/vmservice/virtualmachine/vm_networking.go`, `vm_networking_helpers.go`).

## Phase 4 — US2: add a NIC to an existing VM

- [x] T015 [P] [US2] [vmop-3716] vcsim test: `CreateAndWaitForNetworkInterfaces` with a cluster sets the filter on a new interface and leaves bound ones alone (AC5, AC6) (`pkg/providers/vsphere/network/network_test.go`).
- [ ] T016 [US2] [vmop-3716] E2E: add a multi-portgroup NIC to a powered-off VM with mutable networks. Spec added next to T014's, same label and skip. Validated by hand on 2026-12-18: the new interface was created with `filter.clusterMoID` already set and bound directly, without `AmbiguousPlacement` (AC5). Not yet run through the suite (`test/e2e/vmservice/vmservice/virtualmachine/vm_networking.go`).

## Phase Final — Polish

- [x] T017 [P] [vmop-3716] Add a short section on multi-portgroup VDS networks, including the `NetworkReady` reasons (`docs/concepts/services-networking/guest-net-config.md`).
- [ ] T018 Resolve OQ3, and flip spec status to `In Progress` (done) and then `Implemented` (`.sdd/specs/022-vds-multi-portgroup-networks/spec.md`, `.sdd/INDEX.md`).
- [ ] T021 [US1] [vmop-3716] Resolve OQ5 with the leads (research R11), then carry out the chosen option. If the decision is A, document the limitation and the recovery (`docs/concepts/services-networking/guest-net-config.md`). If it is B, C or D, change the create path and add vcsim tests with FastDeploy off. For B, those tests are: the pass that writes the zone label does not set the filter; the next pass sets the filter to the owner cluster of the zone's `PoolMoIDs[0]`; and a failed label patch leaves no filter set (`pkg/providers/vsphere/vmprovider_vm.go`, `pkg/providers/vsphere/vmprovider_vm_network_test.go`). In every case, turn OQ5 into a resolved decision in spec.md.
- [ ] T019 [vmop-3716] Follow-up spec (spec decision D4, research R8, R9): filter clusters on the first placement with candidate portgroups through `PlaceVmsXCluster`'s `candidateNetworks`. This removes the interim D2 assumption and completes story vmop-3716. Out of scope for this spec.
