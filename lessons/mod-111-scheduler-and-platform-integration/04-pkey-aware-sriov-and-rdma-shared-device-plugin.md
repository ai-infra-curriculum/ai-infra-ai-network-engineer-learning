# Exposing InfiniBand Partitions and RoCE VFs to Workloads — pKey-Aware SR-IOV, Shared RDMA, GID Selection

Chapter 3 wired the plumbing: the Network Operator, the SR-IOV CNI, Multus, Whereabouts. A pod can now get a dedicated VF. The next question is the one tenancy, security, and live-migration all converge on: *which partition is that VF a member of, and how does the pod talk to the right GID when the HCA has several?*

This chapter is the substance behind the plumbing. Three decisions:

1. **pKey membership per VF** on an InfiniBand fabric — how the SM-side partition design from `mod-110` gets reflected into a VF the SR-IOV Network Operator creates.
2. **Shared RDMA vs exclusive VF** — when the RDMA Shared Device Plugin is correct (many small jobs on one HCA) and when a dedicated VF is correct (one large bandwidth-hungry job on one HCA).
3. **GID index selection and RoCE** — RoCEv2 picks a GID from the HCA's table; the wrong GID index means the wrong VLAN / VRF / pKey and silent misrouting.

The implication for live migration and workload placement — the final section — follows from the three.

Primary references:

- IBTA, *InfiniBand Architecture Specification Vol 1, Release 1.5*, Chapter 10 ("Partitioning"), Chapter 4 ("Addressing") — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/).
- RDMA Shared Device Plugin — [github.com/Mellanox/k8s-rdma-shared-dev-plugin](https://github.com/Mellanox/k8s-rdma-shared-dev-plugin).
- SR-IOV Network Operator — [github.com/k8snetworkplumbingwg/sriov-network-operator](https://github.com/k8snetworkplumbingwg/sriov-network-operator).
- NVIDIA DOCA / MLNX_OFED — SR-IOV + VF configuration — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/).
- NVIDIA MOFED user manual, "SR-IOV VF Configuration" and "RDMA CM over VF" sections.
- IETF RFC 8906, *Various Issues with Terminology and Formatting in RFC 8402* — not directly relevant; the relevant RoCE-UDP spec is IBTA Annex A17 on RoCEv2 (UDP port 4791).
- OFED `rdma(8)`, `ibv_devinfo(1)`, `show_gids` utility (part of MLNX_OFED).
- Kubernetes device plugin framework — [kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/).

## Partition membership on a VF — the IB case

Recall from `mod-110` Chapter 2: a pKey is a 15-bit tag + membership flag; the SM owns the pKey table on every port; packets with a pKey the port is not a member of are dropped. For physical HCAs, partition membership is declared in `partitions.conf` by GUID.

SR-IOV complicates this: an SR-IOV-enabled HCA has one *physical* port but *N+1* port GUIDs — one per VF plus the PF. The SM must know all of them so it can set the pKey table on each VF's view of the port.

Two realities:

1. **VF GUIDs are configured on the host**, not discovered. By default MLNX_OFED generates random VF GUIDs; for persistent pKey mapping you must pin them.
2. **`partitions.conf` enumerates VF GUIDs explicitly**, the same way it does PF GUIDs.

On the host — pinning VF GUIDs:

```
# Pin VF 0 GUID for mlx5_0 (port 1)
echo 0x0002c90200fff001 > /sys/class/infiniband/mlx5_0/device/sriov/0/node
echo 0x0002c90200fff001 > /sys/class/infiniband/mlx5_0/device/sriov/0/port
```

The SR-IOV Network Operator automates this via the `SriovNetworkNodePolicy` when `linkType: ib` is set — but the *allocation* of GUID ranges to VFs is a cluster-wide design decision, not a per-node one. Pick a range, encode it in the operator CR or a GitOps repo, and guard it against drift.

Once pinned, the SM sees the VFs by GUID and `partitions.conf` can enumerate them:

```
tenantA=0x0a01, ipoib, mtu=5, defmember=full:
    0x0002c90200fff001,     # host-01 rail0 VF-0 → tenant A pod
    0x0002c90200fff002,     # host-01 rail0 VF-1 → tenant A pod
    ...;
tenantB=0x0b01, ipoib, mtu=5, defmember=full:
    0x0002c90200fff081,     # host-01 rail0 VF-8 → tenant B pod
    ...;
```

The operator encoding — in the `SriovIBNetwork` custom resource:

```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovIBNetwork
metadata:
  name: rail0-tenantA
  namespace: nvidia-network-operator
spec:
  resourceName: rail0_tenantA
  networkNamespace: tenant-a-workload
  pkey: "0x0a01"
  linkState: enable
  ipam: |
    { "type": "whereabouts", "range": "10.100.10.0/24" }
```

The operator writes the right sysfs entries, the SR-IOV CNI consumes the `SriovIBNetwork`, Multus delegates to the CNI, and the pod ends up with a VF whose pKey membership matches the SM-side `partitions.conf`.

The invariant: **the operator's SR-IOV CR and OpenSM's `partitions.conf` are two views of the same policy.** If they disagree, the pod either cannot talk (good — fail closed) or talks on the default partition (bad — fail open to pKey 0x7FFF).

### What can go wrong

- **Default-partition leak**. If `defmember=full` is set on `Default=0x7fff` in `partitions.conf` and the VF is *also* a default-partition member, two pods on different tenants can both reach anything on the default partition — effectively defeating tenant isolation. Enforce `defmember=limited` on the default partition (see `mod-110` Chapter 2).
- **PF still in the default partition**. The *host* (PF) talks on the default partition for management; the *pods* (VFs) must not. The operator CR controls VF pKey only.
- **Dynamic VF count changes**. Increasing `numVfs` after `partitions.conf` is written orphans the new VFs on the default partition until the SM reconfigure. Treat VF count as a static cluster property.

## Partition membership on a VF — the RoCE / Ethernet case

On RoCEv2 fabrics the partition analogue is a combination:

- **VLAN tag** — per-VF VLAN assignment; carried in the Ethernet header.
- **DSCP / TC** — per-VF default DSCP or PCP bits, mapping to a traffic class.
- **VRF on the leaf switch** — the VLAN-to-VRF mapping that gives the tenant its routing domain (see `mod-110` Chapter 2).

The SR-IOV Network Operator exposes VLAN via the `vlan` field in `SriovNetwork`:

```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetwork
metadata:
  name: rail0-tenantA-roce
spec:
  resourceName: rail0_tenantA_roce
  networkNamespace: tenant-a-workload
  vlan: 100
  vlanQoS: 3
  linkState: enable
  trust: "on"   # VF trusts tag from guest; see note below
  ipam: |
    { "type": "whereabouts", "range": "10.100.100.0/24" }
```

The leaf switch is configured with VLAN 100 trunking on the tenant's leaf ports, mapped into the tenant VRF (per `mod-110`). No fabric-side change is required when a new pod is created — the VLAN is static per-pool.

**`trust: on` is dangerous without controls**. A trusted VF lets the guest OS set its own 802.1p priority. Use it only when the guest is in your trust domain (which, for a tenant-isolated multi-tenant cluster, it is *not*). Default to `trust: off` and set `vlanQoS` from the host side.

## Shared RDMA — when exclusive VFs are the wrong answer

Not every workload wants a dedicated VF. A BERT fine-tuning job that uses one GPU and a handful of MB/s to copy weights does not need to own 1/16 of the HCA; it needs *some* RDMA access. For that case the **RDMA Shared Device Plugin** exposes one HCA to multiple pods.

Config — one entry per HCA, with a per-HCA cap:

```json
{
  "configList": [
    { "resourceName": "rdma_shared_rail0", "rdmaHcaMax": 63, "selectors": { "ifNames": ["ibs1f0"] } }
  ]
}
```

What that gives each pod:

- Access to the HCA's character devices (`/dev/infiniband/uverbs<n>`, `/dev/infiniband/rdma_cm`).
- Up to `rdmaHcaMax` concurrent QPs per HCA across all pods (the plugin treats this as a counting resource).
- *No* isolation of pKey, GID, or bandwidth. All pods on the HCA share its state.

Compare to exclusive VF:

| Axis | Exclusive VF | Shared HCA |
|---|---|---|
| Pod scheduling unit | 1 VF per pod | A slot from the HCA's counted pool |
| Hardware isolation | pKey / VLAN / GID per VF | None — one pKey / VLAN for all pods on this HCA |
| Bandwidth isolation | Limited by VF rate-limiting (vendor-specific) | None at HCA level — fabric-side ETS or policer required |
| Live migration | VF is portable with care (see below) | Not portable |
| Appropriate for | Latency-sensitive, bandwidth-hungry, tenant-separated workloads | Many small jobs on a trusted shared tenancy |

**Rule of thumb**: production training = exclusive VF. Interactive notebooks, data-prep jobs, non-RDMA-critical work = shared HCA. The two can coexist on different HCAs of the same node: rail 0 as a dedicated VF pool, rail 1 as a shared pool. Advertise them as different device-plugin resources.

### Admission of a shared pool into a tenant-isolated cluster

A shared HCA is one pKey. If two tenants share the HCA, the pKey is the same, and the tenants can see each other at the fabric level. Shared RDMA is therefore **intra-tenant only** — the pool belongs to one tenant. Multi-tenant clusters run one shared pool per tenant per HCA (if at all).

## GID selection on RoCE

RoCEv2 end-points are addressed by GID (128 bits). An HCA port has a GID table, visible via `show_gids` (MLNX_OFED) or `/sys/class/infiniband/<hca>/ports/<n>/gids/<idx>`. A typical table on a dual-stack RoCE+IB VF (abridged):

```
DEV     PORT  INDEX  GID                                       IPv4            VER     DEV
mlx5_0  1     0      fe80::...                                                 IB/RoCE v1  ibs1f0
mlx5_0  1     1      fe80::...                                                 RoCE v1     ibs1f0
mlx5_0  1     2      0000:0000:0000:0000:0000:ffff:0a00:0001   10.0.0.1        RoCE v2     ibs1f0
mlx5_0  1     3      0000:0000:0000:0000:0000:ffff:0a64:0001   10.100.0.1      RoCE v2     ibs1f0.100
```

Two things the application has to choose:

1. **GID index**. RoCEv2 goes with index 2 or 3 in the example. The wrong index — picking a RoCEv1 GID, or picking the GID of a different VLAN — sends traffic out the wrong queue pair / wrong VRF / wrong tenant.
2. **GID type** — RoCEv1 is deprecated for new deployments; RoCEv2 is the UDP-encapsulated form over a routable IP underlay. Any new cluster is RoCEv2 only; RoCEv1 GIDs in the table are dead weight.

Selection mechanisms:

- `RDMA_CM` — the connection manager abstracts GID selection by resolving an IP address to its GID via `/sys/class/net/<if>/`. Use it when the application connects by hostname or IP. This is the default pattern for NCCL and UCX.
- Explicit `NCCL_IB_GID_INDEX=<n>` — forces NCCL to use a specific index on all HCAs. Useful when `rdma_cm` cannot be used or has latency implications; fragile across heterogeneous VFs.
- `UCX_IB_GID_INDEX=<n>` — the UCX equivalent.

The modern default — rely on `rdma_cm` and let the kernel pick. Override only when the resolution is wrong (which happens when a VLAN sub-interface has multiple GIDs and the kernel picks the non-RoCEv2 one). Chapter 6 lists the env variables; the point here is: **know which index you expect before you debug a "pod talks but slowly" symptom.**

## Live migration and placement implications

A VF is a stateful hardware resource. Three implications:

### 1. SR-IOV VFs are **not** cleanly migratable

You cannot checkpoint-restore a running RDMA workload across hosts the way you can migrate a Linux VM. The HCA queue pairs, completion queues, and memory registrations are tied to specific physical hardware. For an AI training workload this is usually fine — jobs are restart-from-checkpoint by design — but it rules out kube-native "drain-and-reschedule" patterns for RDMA pods.

Operational consequence: **node drains for maintenance require job-level coordination**, not pod-level kubectl drains. Chapter 5's gang-scheduling layer owns this.

### 2. VF-to-pod binding is strict

When the scheduler places a pod on a node and the SR-IOV Network Device Plugin advertises `nvidia.com/rail0_tenantA: 8`, the plugin decides *which* of the 8 VFs the pod gets. The CNI injects that VF into the pod's net namespace. The pod does not pick its VF. Consequently:

- **Per-pod bandwidth guarantees** must be an HCA-level property (rate-limit on the VF via sysfs), not something the pod negotiates.
- **Per-pod pKey membership** is fixed by the pool's `SriovIBNetwork`, not by a per-pod annotation.

This is intentional: it makes the pod's network identity a scheduler-managed property, not a user-controlled one. A tenant pod cannot ask to be on tenant B's pKey.

### 3. Placement across the fabric is limited by VF pool availability

A pod requesting `nvidia.com/rail0_tenantA: 1` can only land on nodes where that pool is defined and has capacity. If tenant A has 64 reserved VFs across the fleet, tenant A can run at most 64 pods — even if there are thousands of idle GPUs under other tenants' pools. Over-subscription of the HCA via multiple SR-IOV pools per rail (one pKey per tenant) is the standard answer; see `mod-110` Chapter 2's "multiple pKeys per fabric" policy.

This means the **tenant-to-pool mapping is a capacity plan**, not an on-demand decision. The `ai-infra-ml-platform` peer (Chapter 7) owns the request→quota mapping; this module owns the capacity plan on the fabric side.

### 4. BlueField DPU complication

If the "NIC" is a BlueField DPU running in DPU mode, the host sees a virtual device, and the "VF" is actually a representor. The pKey / VLAN / rate-limit enforcement lives on the DPU, not on the host. The DeviceClass abstraction that scheduler uses to pick the "NIC" is still a Kubernetes construct; the operator has to be configured to talk to the DPU control plane. See `mod-110` Chapter 3 for the DPU trust boundary. On the orchestration side, NVIDIA's current Kubernetes-native story for provisioning and managing BlueField DPUs as cluster nodes is the **DOCA Platform Framework (DPF)**, which runs alongside (and composes with) the Network Operator — see [networking-docs.nvidia.com/doca/archive/3-6-1/doca-platform-framework-dpf](https://networking-docs.nvidia.com/doca/archive/3-6-1/doca-platform-framework-dpf). The exact CR shapes evolve release-to-release, so treat the Network Operator / DPF version pair as a single moving target and track their release notes together.

## Debugging the VF → pKey → GID chain

When a pod's RDMA traffic "goes somewhere wrong," walk the chain:

1. **Pod sees the VF?** `kubectl exec -- rdma link show`, `ibv_devinfo`. Expect to see the VF's HCA name (e.g., `mlx5_0`), port state ACTIVE, correct `active_mtu`.
2. **VF is on the expected pKey?** `ibv_devinfo -v | grep -i pkey`. The pKey table should show the tenant pKey (plus `0x7FFF` as limited member, if configured that way).
3. **VF has the expected GID?** `show_gids` or `/sys/class/infiniband/<hca>/ports/<n>/gids/`. The RoCEv2 GID for the expected VLAN should be present and resolvable from `rdma_cm`.
4. **Connection manager picks the right GID?** `NCCL_DEBUG=INFO` or UCX log level; the init trace prints the chosen `gid_index` and `pkey_index`.
5. **Fabric accepts the traffic?** Run a loopback `ib_write_bw` between two pods on different nodes same tenant — should succeed. A cross-tenant pair — should fail with `PKeyViolation` counter increment on the leaf (IB) or VRF-mis-mapped drop (Ethernet).

Each step gates the next; every failure mode above leaves fingerprints at one of these layers.

## Summary

- An SR-IOV VF inherits its *fabric identity* — pKey on IB, VLAN + VRF on Ethernet — from the SR-IOV Network Operator CR. The operator CR and the SM-side `partitions.conf` (IB) or leaf VLAN config (Ethernet) must be two views of one policy.
- VF GUIDs on IB must be *pinned*, not auto-generated, so SM-side pKey mapping is stable across reboots. The operator automates pinning once the GUID plan is declared.
- Shared RDMA (via the RDMA Shared Device Plugin) is appropriate for intra-tenant many-small-jobs workloads; dedicated VFs are for latency-sensitive, bandwidth-hungry, tenant-separated workloads. One shared pool per tenant per HCA at most.
- GID index selection matters on RoCEv2; `rdma_cm` is the default, but explicit `NCCL_IB_GID_INDEX` / `UCX_IB_GID_INDEX` override is sometimes required when VLAN sub-interfaces confuse automatic resolution.
- VFs are not cleanly live-migratable; node drains require job-level coordination (Chapter 5). VF-to-pod binding is scheduler-controlled, not pod-controlled — the capacity plan per tenant pool is the handle, not per-pod negotiation.
- Debugging chain: pod sees VF → VF on right pKey → VF has right GID → CM picks right index → fabric accepts the traffic. Each layer gates the next.
