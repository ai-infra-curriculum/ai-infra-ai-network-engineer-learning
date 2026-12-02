# exercise-03: NVIDIA Network Operator + SR-IOV CNI Build

**Estimated effort:** 3 hours

## Objective

Deploy the NVIDIA Network Operator on a Kubernetes cluster so that a pod can get a fabric-attached SR-IOV VF as a secondary interface, with the right pKey (IB) or VLAN (RoCE) membership and reachable IPAM. Prove it works end-to-end with a two-pod RDMA test and the two-rank NCCL hello-world. Produce the `NicClusterPolicy` + `SriovNetworkNodePolicy` + `NetworkAttachmentDefinition` configuration as deployable YAML plus the operational runbook.

This is the heaviest-hands-on exercise in the module. It is the Kubernetes-side analogue of exercise-02 and is the workload most AI-fabric Kubernetes clusters either get right or struggle with for months.

## Prerequisites

- Chapter `03-topology-aware-kubernetes-and-network-operator.md`.
- Chapter `04-pkey-aware-sriov-and-rdma-shared-device-plugin.md`.
- Chapter `06-mpi-launchers-and-env-plumbing.md`.
- `mod-110-fabric-security-and-multi-tenant-isolation` Chapter 2 — pKey / VLAN partition design.
- Access to:
  - A Kubernetes cluster (≥ 2 worker nodes) with ConnectX-5 / ConnectX-6 / ConnectX-7 (or BlueField) HCAs.
  - Cluster-admin credentials.
  - Either an IB subnet (OpenSM or UFM-managed) or a RoCE / Ethernet fabric with reachability between worker nodes.
  - A primary CNI already working (Calico, Cilium, Flannel — any).
  - A container image with `ib_write_bw` and the NCCL hello-world binary.

A simulator option (`kind` + openvswitch bridging) is viable for the control-plane shape but will not exercise the hardware-level VF attach / pKey enforcement; see Stretch goals.

## Problem statement

### Target

Two tenant-isolated pods, one on each worker node, each with:

- The cluster CNI's default interface (e.g., Calico's `eth0`).
- An SR-IOV VF as a secondary interface (`net1`) attached via Multus.
- VF on the correct pKey (IB) or VLAN (Ethernet) — one tenant partition.
- An IPoIB (IB) or regular IPv4 (Ethernet) address from Whereabouts.

Running `ib_write_bw` between the two pods on the secondary interface should succeed and approach line rate. The NCCL hello-world must show `NET/IB` in its debug log.

### Deliverables

Commit to `exercise-03/` in your paired solutions repo:

- `operator/` — the `NicClusterPolicy`, `HelmRelease` or `kubectl apply` manifests to deploy the operator.
- `networks/` — the `SriovNetworkNodePolicy`, `SriovIBNetwork` / `SriovNetwork`, `NetworkAttachmentDefinition` manifests.
- `test-pods/` — two test pod manifests with the Multus annotation and the SR-IOV resource request.
- `test-results.md` — captured verification: `rdma link show`, `ibv_devinfo -v` (pKey check), `show_gids`, `ib_write_bw` throughput, NCCL log excerpt.
- `runbook.md` — operational runbook: how to add a new tenant pool, how to change pKey / VLAN, how to roll OFED, how to debug `Insufficient nvidia.com/...` errors.
- `topology-labels.md` — the label plan for rail / leaf / rack labels and how they are populated (NFD hook, separate reconciler, or manual with a path to automation).

## Requirements

### 1. Operator deployment

- Install the NVIDIA Network Operator on the cluster. Prefer the Helm chart or the upstream install manifests referenced from the operator's GitHub repo.
- Submit a `NicClusterPolicy` CR that declares:
  - The OFED driver image + version (matched to the worker kernel).
  - The SR-IOV Network Device Plugin + config.
  - Multus + Whereabouts secondary networking.
  - `rdmaSharedDevicePlugin` optional; include if your plan includes a shared-RDMA pool.
- Verify all operator-managed DaemonSets are Running on every worker node (`kubectl -n nvidia-network-operator get pods -o wide`).
- Confirm the OFED driver loads cleanly (`dmesg | grep mlx5_core` on a worker, or check a validation pod the operator itself ships).

### 2. SR-IOV policy

Submit a `SriovNetworkNodePolicy` that:

- Selects worker nodes by label (the operator default or a label you add).
- Sets `numVfs` to a count that makes sense for the hardware (e.g., 8 or 16 VFs per HCA; cite the HCA's documented max).
- Sets `isRdma: true` and the `nicSelector` referencing the correct PF names and PCI vendor / device IDs.
- Names a `resourceName` that will be consumed by workload pods (e.g., `nvidia.com/rail0_tenantA`).

After the policy applies, verify on a worker node:

- `ip link show` shows the VFs present (`ibs1f0v0` ... `ibs1f0v7` or similar).
- `ls /sys/class/infiniband/mlx5_0/device/sriov/` shows the VF directories.
- `kubectl describe node <worker>` shows the extended resource (`nvidia.com/rail0_tenantA: 8`).

### 3. Partition / VLAN mapping

- **If IB:** add the VF GUIDs to `partitions.conf` on the SM host for the target pKey. Use `SriovIBNetwork` to tie the resource to the pKey. Reload OpenSM; verify via `ibv_devinfo -v` (inside a test pod) that the pKey table includes the target pKey.
- **If Ethernet:** configure the matching leaf-switch VLAN; use `SriovNetwork` with the `vlan` field. Verify that the pod's VF receives frames tagged with the correct VLAN.

### 4. NAD + IPAM

- Author a `NetworkAttachmentDefinition` referencing the SR-IOV CNI, with Whereabouts IPAM, over a subnet that is routable between the two workers.
- The NAD's `k8s.v1.cni.cncf.io/resourceName` annotation must point at the SR-IOV pool's resource name.

### 5. Test pods and verification

Deploy two pods (one per worker; use `nodeSelector` or `nodeName`), each with:

- The Multus annotation requesting the NAD.
- A resource request for `nvidia.com/rail0_tenantA: 1`.
- An image with OFED utilities + `ib_write_bw`.

Then, *inside each pod*, run and capture:

- `rdma link show` — expect the VF as ACTIVE.
- `ibv_devinfo -v` — expect the tenant pKey in the pKey table.
- `show_gids` — expect the RoCEv2 GID (Ethernet) or the IB GIDs for IPoIB.
- `ib_write_bw` — pod-to-pod bandwidth test; expect close to line rate.
- NCCL hello-world — expect `NET/IB` in `NCCL_DEBUG=INFO` output.

Record the output verbatim in `test-results.md` with annotations.

### 6. Topology labels

Pick one of:

- Install Node Feature Discovery and add a custom hook that labels each node with rail / leaf / rack identifiers.
- Deploy a small reconciler (CronJob + script) that reads `ibnetdiscover` / LLDP output and labels nodes.
- Manually label nodes for this exercise, documented in `topology-labels.md`, with the automation plan called out as a follow-up.

The target labels (from Chapter 3):

- `topology.network.ai/rack=<rack>`
- `topology.network.ai/leaf-rail0=<leaf>` ... per rail
- `topology.network.ai/rail-count=4` (or whatever applies)

### 7. Runbook

`runbook.md` covers:

- **Add a new tenant pool.** The exact sequence: new `SriovNetworkNodePolicy`, new `SriovIBNetwork` / `SriovNetwork`, new NAD, update `partitions.conf` or leaf VLAN, verification.
- **Change pKey / VLAN for an existing pool.** Rollback path if the change breaks running workloads.
- **Roll the OFED driver.** Window selection, rolling vs. simultaneous, validation gate.
- **Debug `Pod pending: Insufficient nvidia.com/<resource>`.** Four-step diagnosis: node has the pool? pool capacity used up? device plugin running? operator reconciliation stalled?
- **Debug `NCCL fallback to Socket` inside the Kubernetes pod.** Chapter 6 ladder.

## Starter guidance

- **Match OFED to the worker kernel.** Mis-pinning the OFED driver image to a kernel version the operator cannot find is the top failure. The operator's docs publish a kernel-compatibility matrix; consult it before deploying `NicClusterPolicy`.
- **One pool before many.** Get one `SriovNetworkNodePolicy` working end-to-end before adding tenants. Two is a stretch goal, not the baseline.
- **Avoid hand-written IPAM.** `whereabouts` is strongly preferred. Attempts to use `host-local` on a cluster-wide secondary network produce duplicate IPs; debugging is miserable.
- **The Multus / NAD / resourceName pointer is load-bearing.** If the NAD does not point at the resource, SR-IOV plugin bookkeeping falls out of sync and VFs look "allocated" without being used, or vice versa. `kubectl describe nad` + `kubectl describe node` is the cross-check.
- **Validate the pKey from inside the pod, not from the host.** The host PF is on the default partition; the pod VF should not be. `ibv_devinfo -v` *in the pod* is the authoritative check.
- **If `ib_write_bw` hangs, check routing first.** Whereabouts gave both pods IPs but they may be on different VLANs / subnets with no fabric reachability. `ping` first; `ib_write_bw` second.
- **The topology-label plan can be deferred to Stretch, but write it.** Future exercises (exercise-04) assume labels exist; call out what is manual today vs. what you plan to automate.

## Acceptance criteria

You pass if `exercise-03/` contains:

- [ ] Operator deployment manifests (`operator/`) and evidence all DaemonSets are Running on every worker.
- [ ] `SriovNetworkNodePolicy` deployed; VFs visible on the host; node extended resource advertised.
- [ ] pKey (IB) or VLAN (Ethernet) membership correctly reflected in the VF — verified from inside a test pod via `ibv_devinfo -v`.
- [ ] NAD + Whereabouts IPAM deployed; test pods receive routable IPs.
- [ ] Two test pods running, one per worker, each with VF + primary CNI interface.
- [ ] `ib_write_bw` between the two pods succeeds and the throughput (recorded in `test-results.md`) is within a reasonable fraction (e.g., ≥ 50%) of the HCA's documented line rate. If significantly below, include a one-paragraph root-cause note.
- [ ] NCCL hello-world completes with `NET/IB` in the debug log.
- [ ] `runbook.md` covers the five operational tasks above.
- [ ] `topology-labels.md` names the labelling mechanism; nodes have the labels or a time-boxed plan to add them.
- [ ] Any factual claim the operator docs do not confirm is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Two tenant pools, both working.** Add a second `SriovNetworkNodePolicy` + `SriovIBNetwork` / `SriovNetwork` with a different pKey / VLAN; two tenant pods per tenant; verify cross-tenant reachability is **zero** (fabric-level drop, pKey violation counter, VRF-ingress drop). This is the on-ramp to `mod-110` Chapter 2's isolation drill.
- **DRA migration path.** Author a `DeviceClass` + `ResourceClaimTemplate` for the SR-IOV pool. Deploy against a Kubernetes release that supports DRA; verify a pod can claim via the new API. Compare with the extended-resource path in a one-page memo.
- **BlueField in DPU mode.** Deploy the Network Operator against a BlueField-3 worker configured in DPU mode. Document the control-plane differences vs. ConnectX-only hosts. See also `mod-110` Chapter 3.
- **Node Feature Discovery custom hook.** Write the NFD hook that runs `ibnetdiscover` on every node and emits the rail / leaf labels. Commit the hook; show one node where it works and one where it fails (and why).

## Submission format

Commit to your paired solutions repo as `mod-111/exercise-03/`:

- `operator/` — operator install manifests + `NicClusterPolicy`.
- `networks/` — `SriovNetworkNodePolicy`, `SriovIBNetwork` / `SriovNetwork`, NAD.
- `test-pods/` — the two test pods.
- `test-results.md` — captured verification output.
- `runbook.md` — operational runbook.
- `topology-labels.md` — labelling plan.
- Optional: `stretch/`.
