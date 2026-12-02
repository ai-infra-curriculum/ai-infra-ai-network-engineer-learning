# The AI Cluster Fabric Stack, End-to-End

A GPU cluster is not a single network. It is a **stack of overlapping fabrics**, each with its own hardware, protocol, performance envelope, and ownership boundary. Before you can reason about InfiniBand vs. RoCEv2 vs. the Ultra Ethernet Transport (UET), before you can place a NIC, pick a topology, or tune NCCL, you need the mental model of which fabric carries which traffic and who talks to it.

This chapter builds that model. Every subsequent module (`mod-102` through `mod-113`) deep-dives one slice of it.

## Motivation: traffic classes have different physics

A single training step on a 1024-GPU job touches **every fabric in the stack** within a few milliseconds:

1. The job launches over a management / control fabric (BMC, SSH, Slurm RPC, Kubernetes API).
2. Data loaders pull shards from a parallel filesystem over a storage fabric.
3. The forward pass runs on each GPU — and the moment a layer finishes, GPUs inside the same node exchange activations over an **intra-node** fabric (NVLink / NVSwitch) at TB/s scale.
4. At gradient-sync time (DDP / FSDP / tensor-parallel boundaries), GPUs across nodes exchange data over the **inter-node** fabric (InfiniBand or RoCEv2 Ethernet) at hundreds of GB/s.
5. Periodically, a checkpoint flushes to the storage fabric.
6. A service fabric (gRPC, Prometheus scrape, logging) ships telemetry out the whole time.

Each of those arrows has a different bandwidth, latency, loss-tolerance, and failure mode. The same packet-drop that is "retry on the application layer" on the management fabric is "a 70,000-GPU-second stall" on the collective fabric. The job's wall-clock time is a straight sum of (compute + the slowest fabric's contribution); miss one and you lose the cluster.

## The five fabrics

### 1. Intra-node GPU fabric — NVLink, NVSwitch, PCIe, GPUDirect (`mod-102`)

Inside a single server (or, at Blackwell/NVL72 scale, inside a single rack treated as one logical node), GPUs talk to each other over **NVLink** and, at scale, through one or more **NVSwitch** chips. The NVLink Switch System (NVLS) extends this fabric from a single chassis to a 72-GPU rack (GB200 NVL72) where all 72 GPUs share flat NVLink-5 bandwidth.

- **What it carries.** Tensor-parallel partials, expert-parallel exchanges, any traffic where latency and bandwidth dominate. On H100/H200 DGX nodes, each GPU has 18 NVLink-4 lanes giving 900 GB/s bidirectional; on GB200 the per-GPU NVLink-5 budget is roughly 2× that again.
- **Why it matters.** The intra-node fabric is one to two orders of magnitude faster than the inter-node fabric. The job plan (tensor/pipeline/expert parallel degrees) is chosen in large part to keep the hottest exchanges on NVLink and the cold exchanges on InfiniBand/RoCE. Getting NVLink wrong is a 2–10× slowdown nobody sees in a port-level diagram.
- **Adjacent technology.** PCIe Gen5/Gen6 host-to-GPU lanes; CPU↔GPU memory coherence via NVLink-C2C on Grace Hopper / GB200; CXL for host-memory extension; GPUDirect RDMA (NIC ↔ GPU memory over PCIe, bypassing the CPU).
- **Owned here.** Yes — this is a core module (`mod-102`).

### 2. Inter-node compute fabric — InfiniBand or RoCEv2 (lossless Ethernet) (`mod-103`, `mod-104`, `mod-107`)

The **compute fabric** (sometimes called the "east-west", "scale-out", or "RDMA" fabric) is what connects the GPU rails of different nodes together. Choice is binary-and-a-half:

- **InfiniBand** — IBTA standard, NVIDIA Quantum switches, ConnectX HCAs, OpenSM/UFM subnet manager, SHARP in-network reduction. This is still the default at DGX SuperPOD-class deployments; it is the lowest-friction path to a working cluster.
- **RoCEv2 on lossless Ethernet** — IBTA RDMA frames carried over UDP/IP/Ethernet, requires PFC (IEEE 802.1Qbb) + ECN (RFC 3168) + a congestion-control algorithm (DCQCN is the canonical starting point). Vendor stacks include NVIDIA Spectrum-X, Arista AI Spines, Cisco Silicon One, and Juniper QFX. This is the path hyperscalers take at 10K+ GPU scale because it slots into the existing Ethernet operational model.
- **Ultra Ethernet Transport (UET)** — the vendor-neutral successor path. [UEC Specification v1.0](https://ultraethernet.org/specifications/) was ratified in June 2025; silicon is shipping into 2026. Think of UET as "RoCEv2 fixed": modern congestion control, packet spraying, selective ACK, multipath, and no PFC dependency in the long-run.

Either way, this fabric is **lossless or near-lossless, RDMA-first, high-bandwidth** (currently 400 GbE per port headed to 800 GbE / 1.6 TbE), and tuned specifically for the collective-communication patterns (`AllReduce`, `AllGather`, `ReduceScatter`, `AllToAll`) emitted by NCCL / RCCL / MSCCL.

Everything about why these fabrics exist — bandwidth, flow control, routing, and telemetry — is the heart of this curriculum. Chapter 4 of this module drills the decision; `mod-103`, `mod-104`, and `mod-107` build the engineering depth.

### 3. Management / control / out-of-band fabric

Every cluster also runs a boring classical Ethernet fabric for:

- **BMC / IPMI / Redfish** access to each server for power control and firmware updates.
- **Provisioning** — PXE, DHCP, kickstart, Image deploy, OS lifecycle.
- **Scheduler control plane** — Slurm `slurmctld`/`slurmdbd` RPC, Kubernetes API server, etcd, kubelet health.
- **SSH / admin access**, syslog, NTP, PTP (if PTP is not carried on the compute fabric).

This is almost always a separate L2/L3 Ethernet pod with its own switches, VLANs, VRFs, and IP plan. It is explicitly **out of scope** for this track at the engineering-depth level — those skills live at `ai-infra-engineer` (level 20) and we assume them. But you still own the **boundaries**: pKey assignment and tenant mapping on the compute fabric, PTP distribution for event correlation, Redfish hooks that your qualification runbooks call.

### 4. Storage fabric (`mod-108`)

The storage fabric is the path between GPU memory and durable data: training shards on the way in, checkpoints on the way out. Two designs dominate:

- **Dedicated storage fabric** — a separate RDMA (IB or RoCEv2) fabric with its own NICs and switches. Lustre, WEKA, VAST, DAOS, and CephFS all run this way at scale. [NVIDIA GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/) lets GPU memory DMA directly from an NVMe or RDMA source without a CPU copy.
- **Shared compute + storage fabric** — one physical fabric carries both compute and storage, isolated by pKey (IB) or VLAN/VRF (Ethernet). Simpler cabling, but the storage burst (checkpoint flush at the end of every N steps) can starve the compute collective. Most mature designs reject this pattern for 4K+ GPU clusters.

`mod-108` handles GPUDirect Storage, parallel-FS integration, NFS-over-RDMA ([RFC 8166](https://www.rfc-editor.org/rfc/rfc8166)), and the dedicated-vs-shared budget.

### 5. Service / tenant / overlay fabric

Finally, there is the "normal cloud" fabric — the one that looks like a classical datacenter: pod-to-pod TCP, service meshes, load balancers, user traffic, external APIs. On a K8s-native cluster this lives on the CNI (typically Calico, Cilium, or a vendor CNI) and is layered over a separate NIC family (often a simple 2×25 GbE or 2×100 GbE bond). On a Slurm-native cluster it is minimal.

Think of this as "the fabric that answers `kubectl exec`" — necessary, but not performance-critical to the training workload.

## The reference diagram

```text
                          ┌──────────────────────────────────────┐
                          │   Management / OOB fabric            │   BMC, PXE, syslog, Slurm/K8s control
                          │   1–25 GbE Ethernet, separate pod    │
                          └──────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────┐
│                                   AI NODE                                        │
│  ┌──────┐  ┌──────┐   ...   ┌──────┐                                             │
│  │ GPU0 │  │ GPU1 │         │ GPU7 │  ◄── NVLink/NVSwitch (intra-node, TB/s)     │
│  └──┬───┘  └──┬───┘         └──┬───┘                                             │
│     │          │                 │                                               │
│     └──────────┴────── NVSwitch ─┘                                               │
│                         │                                                        │
│                      PCIe Gen5/6                                                 │
│                         │                                                        │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐                   │
│   │ Rail-0   │    │ Rail-1   │    │ Rail-...│    │ Rail-7   │   ConnectX HCA /   │
│   │   NIC    │    │   NIC    │    │   NIC    │    │   NIC    │   SuperNIC per    │
│   └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘   GPU (rail)      │
└────────┼───────────────┼───────────────┼───────────────┼─────────────────────────┘
         │               │               │               │
         ▼               ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│          Inter-node compute fabric — InfiniBand / RoCEv2 / UET      │
│          Rail-optimised fat-tree (one leaf per rail across pod)     │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│   Storage fabric — dedicated IB/RoCE or shared, GPUDirect Storage   │
│   Lustre / WEKA / VAST / DAOS / CephFS / NFS-RDMA                   │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────┐
│   Service / tenant / overlay fabric  │   CNI, service mesh, k8s services, APIs
│   25–100 GbE, VXLAN/EVPN or CNI      │
└──────────────────────────────────────┘
```

Read it top-to-bottom: management is the lowest-bandwidth, lowest-criticality plane; intra-node NVLink is the highest-bandwidth plane; everything else is sized against the inter-node compute fabric, which is where this role spends most of its day.

## Traffic-class summary

| Fabric | Bandwidth per endpoint (today) | Latency class | Dominant protocol | Primary module |
|---|---|---|---|---|
| Intra-node (NVLink/NVSwitch) | 900 GB/s (H100) → ~1.8 TB/s (GB200) bidirectional | hundreds of ns | NVLink / NVLS | `mod-102` |
| Inter-node compute | 400 GbE (NDR/RoCE) → 800 GbE (XDR/UEC) per NIC, one NIC per GPU rail | low-single-digit µs tail | InfiniBand verbs, RoCEv2, UET | `mod-103`, `mod-104`, `mod-107` |
| Storage | 100–400 GbE per host | 10s of µs | NVMe-oF, LNET, WEKA RDMA, DAOS libdaos, NFS-RDMA | `mod-108` |
| Management / OOB | 1–25 GbE | ms | TCP, IPMI, Redfish | out of scope, assumed from `ai-infra-engineer` |
| Service / overlay | 25–100 GbE | ms | TCP, HTTP, gRPC, CNI | out of scope |

Exact per-generation numbers evolve. Confirm against vendor spec sheets whenever a design decision depends on them; [NVIDIA Quantum](https://www.nvidia.com/en-us/networking/) and [Spectrum-X](https://www.nvidia.com/en-us/networking/spectrum-x/) product pages are the canonical source for current line rates.

## Concrete walk-through: one AllReduce step on a 1024-GPU job

Follow one `AllReduce` across the stack:

1. **Trigger.** PyTorch DDP reaches the backward-pass boundary of a tensor-parallel group. NCCL (`mod-105`) decides the algorithm — e.g. ring vs. double-binary tree vs. NVLS — and emits a sequence of send/recv pairs.
2. **Intra-node phase.** On each 8-GPU node, GPUs exchange partial sums over NVLink / NVSwitch. For an 8-GPU H100 node, each GPU writes to and reads from the NVSwitch mesh with hundreds of GB/s.
3. **Inter-node phase.** The resulting per-node partials go out the ConnectX HCAs. Each GPU owns one NIC rail; the NIC posts an RDMA `send` using the verbs API (`ibv_post_send`) directly from GPU memory via GPUDirect RDMA.
4. **Fabric.** The compute switch fabric (`mod-106`, `mod-107`) carries those RDMA packets through two to three switch hops, using adaptive routing on InfiniBand or packet spraying + per-flowlet ECMP on UET. PFC pauses are rare if congestion control is tuned (`mod-107`).
5. **Reduction, if SHARP enabled.** On IB with SHARP (`mod-103`), the switch *itself* performs the summation in-network — the AllReduce's O(N) per-GPU traffic collapses to O(1).
6. **Return path.** The reduced tensor is scattered back along the same path.
7. **Telemetry.** UFM / NetQ / DOCA Telemetry / DCGM (`mod-109`) record PFC pauses, ECN marks, CRC errors, link-flap events, NCCL stall signatures.
8. **Wall-clock impact.** For a GPT-scale training step, step time is `T_compute + T_allreduce`; a mis-sized inter-node fabric (too much oversubscription, bad congestion tune, wrong NCCL algorithm) can make `T_allreduce` the dominant term.

Every chapter of every module in this track is engineering depth on one of those lines.

## Summary

- A GPU cluster runs **five overlapping fabrics**: intra-node, inter-node compute, storage, management, service.
- Intra-node (NVLink/NVSwitch) is 10–100× the bandwidth of inter-node. Keep the hottest exchanges on it.
- Inter-node compute (InfiniBand or RoCEv2, soon UET) is the hard problem and the focus of this track.
- Storage, management, and service are in scope **at the boundary** — pKey/VLAN mapping, PTP distribution, GPUDirect Storage integration — but engineering depth lives elsewhere.
- The next chapter walks the five reference architectures (DGX SuperPOD, Spectrum-X Cloud, Meta RSC, AWS UltraCluster, Oracle Supercluster) through this stack so the model is grounded in real builds, not just a diagram.
