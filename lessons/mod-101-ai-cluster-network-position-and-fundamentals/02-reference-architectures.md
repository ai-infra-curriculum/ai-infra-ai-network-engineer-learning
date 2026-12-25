# Five Reference Architectures, One Stack

The stack from Chapter 1 is a model. This chapter grounds it in five **public reference architectures** you will be asked about on day one in this role: NVIDIA DGX SuperPOD, NVIDIA Spectrum-X Cloud, Meta's Research SuperCluster (and its 24K-GPU RoCE successor), AWS UltraCluster / EFA, and Oracle Cloud Supercluster. Each of them answers the same five questions differently:

1. Which inter-node fabric do they use (InfiniBand, lossless-Ethernet RoCEv2, or a custom transport)?
2. How many NIC rails per GPU, and what is the topology?
3. What is the storage fabric strategy?
4. What is the collective-communication / in-network reduction story?
5. Who is the target operator profile — enterprise, hyperscaler, neocloud, HPC centre?

Treat this chapter as a side-by-side comparison exercise disguised as a reading. The point is not to memorise every detail; it is to internalise that **the same workload is served by very different fabric designs** and to build the vocabulary used in postings, vendor packets, and architecture-review meetings.

> Where specific numbers appear below, they come from the cited vendor reference. Always re-check against the live document before putting a number in a design packet — generation-over-generation numbers move. When a specific claim could not be verified from the public source at authoring time, it is marked with `<!-- needs-research: ... -->`.

## 1. NVIDIA DGX SuperPOD — the enterprise reference

**Primary reference.** [NVIDIA DGX SuperPOD reference architecture](https://docs.nvidia.com/dgx-superpod/).

**The stack.**

- **Node.** DGX H100 / H200 / B200 / GB200 NVL72, 8× H-series GPUs (or 72× Blackwell GPUs at the rack unit for NVL72) interconnected by NVLink / NVSwitch / NVLS.
- **Inter-node compute fabric.** **InfiniBand.** Quantum-2 NDR (400 Gb/s) at H100/H200 generation; Quantum-X800 XDR (800 Gb/s) on recent generations. OpenSM or NVIDIA UFM subnet manager. [NVIDIA SHARP](https://docs.nvidia.com/networking/display/sharpv340) enabled for in-network reductions on the compute fabric.
- **Rails per GPU.** One NIC per GPU — rail-optimised fat-tree.
- **Storage fabric.** Separate IB fabric; parallel-FS vendor choice is customer-driven (DDN EXAScaler, VAST, WEKA, NetApp among the common certified options). [GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/) is a core assumption.
- **Scheduler.** Slurm for HPC-flavoured sites, Kubernetes with the NVIDIA GPU Operator and Network Operator for cloud-native sites, Base Command Manager for a vendor-integrated turnkey build.
- **Operator profile.** Enterprise, research lab, government HPC. This is the lowest-friction path if you want a working 1024-GPU cluster without inventing operational practice.

**What to take away.** The SuperPOD is the "known-good" baseline you justify *against*. Any RoCE / UET / neocloud build must either match SuperPOD's performance envelope or explicitly accept a documented trade-off.

## 2. NVIDIA Spectrum-X Cloud — the lossless-Ethernet reference

**Primary reference.** [Spectrum-X AI Cloud reference](https://docs.nvidia.com/networking/display/spectrumxaicloud) and the [Spectrum-X product page](https://www.nvidia.com/en-us/networking/spectrum-x/).

**The stack.**

- **Node.** DGX or OEM GPU servers; same intra-node NVLink story as SuperPOD.
- **Inter-node compute fabric.** **RoCEv2 on lossless Ethernet.** NVIDIA Spectrum-4 SN5000-series switches (800 Gb/s class), NVIDIA BlueField-3 SuperNICs or ConnectX-7/8 on the host. Congestion control: NVIDIA's RoCE adaptive routing and congestion control (RTT-based CC + ECN + PFC + fabric-wide packet-spraying telemetry).
- **Rails per GPU.** One SuperNIC per GPU — same rail-optimised pattern as SuperPOD, but delivered over Ethernet.
- **Storage fabric.** Typically a dedicated Spectrum-X slice, often with GPUDirect Storage into VAST / WEKA / DDN.
- **Scheduler.** Kubernetes with the NVIDIA Network Operator is the lead reference; Slurm supported.
- **Operator profile.** **Neocloud** — CoreWeave, Lambda, Crusoe, Nebius, Lepton, Oracle's partner clouds, and the enterprise pattern for "we standardise on Ethernet". It is the practical answer to "we want InfiniBand-grade predictability but we are an Ethernet shop".

**What to take away.** Spectrum-X is the vendor-integrated turnkey for lossless Ethernet AI. The alternative to it is to build the same thing on open-ish components — Arista 7800R, Cisco Silicon One G200, Juniper QFX/PTX, with SONiC or vendor NOS and your own DCQCN tune — which `mod-104` and `mod-107` cover.

## 3. Meta — Research SuperCluster and the 24K-GPU RoCE fabric

**Primary references.** Meta Engineering: [*RDMA over Ethernet for Distributed AI Training at Meta Scale*](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) (2024); background: [Meta Research SuperCluster announcement](https://ai.meta.com/blog/ai-rsc/) (2022).

**The stack.**

- **RSC (2022-era).** 16,000 A100 GPUs, built in two phases. The initial compute fabric was **InfiniBand**, with separate compute and storage fabrics. RSC is the "hyperscaler used InfiniBand first" existence proof.
- **2024 24K-GPU training cluster.** Meta publicly describes **two sibling 24K-GPU clusters**, one built on **RoCEv2 on Arista / Wedge-family switches**, the other on **InfiniBand** — explicitly to compare fabrics at production scale. Both run the same Llama-class training workloads.
- **Rails per GPU.** Rail-optimised; one NIC per GPU.
- **Scheduler and software.** Internal stack on Kubernetes and Meta's training frameworks; PyTorch + NCCL at the application layer.
- **What is novel.** Public, named RoCEv2 at 24K-GPU scale. The Meta blog documents the PFC / ECN / DCQCN tuning path, the routing (ECMP + custom balancing), and the diagnostics they built to catch the "AllReduce tail latency" failure mode that is invisible in link-level metrics.

**What to take away.** Meta is the single most public hyperscaler reference for "lossless Ethernet at hyperscaler scale actually works, and here is what it cost us to make it work". The blog post is required reading; `mod-104` and `mod-107` re-use its tuning narrative as the canonical example.

## 4. AWS UltraCluster / EFA / SRD — the custom-transport reference

**Primary references.** [AWS Elastic Fabric Adapter (EFA) user guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html); Shalev et al., [*A cloud-optimized transport protocol for elastic and scalable HPC*](https://ieeexplore.ieee.org/document/9150418) (SRD, ICPP 2020); [AWS UltraCluster / P5 / P5e announcements](https://aws.amazon.com/ec2/instance-types/p5/).

**The stack.**

- **Node.** P5 / P5e (H100 / H200) and successor Trn / P instance families. 8× GPUs per node, NVLink intra-node.
- **Inter-node compute fabric.** **Custom.** AWS EFA on the wire is Ethernet-framed, but the transport is **SRD (Scalable Reliable Datagram)** — a custom reliable, multipath, out-of-order-delivery transport that takes over from TCP/RDMA for RDMA-style verbs via libfabric. Clusters today scale to the tens of thousands of GPUs at a single UltraCluster.
- **Rails per GPU.** 32× 100 Gb/s EFA interfaces per P5 node (3.2 Tb/s aggregate), per the [AWS P5 product page](https://aws.amazon.com/ec2/instance-types/p5/); P5e and P5en match the same 3.2 Tb/s EFA ceiling.
- **Collective libraries.** [`aws-ofi-nccl`](https://github.com/aws/aws-ofi-nccl) plugs NCCL into libfabric → EFA/SRD. NCCL's algorithmic choices stay the same; the transport under it is AWS-specific.
- **Scheduler.** EKS, ParallelCluster, SageMaker HyperPod — AWS-native control planes.
- **Operator profile.** Hyperscaler (AWS and anybody who buys GPU capacity from AWS at P5-and-up scale).

**What to take away.** AWS demonstrates that a cloud operator at this scale will build a **custom transport** rather than take IBTA RoCEv2 as-is — because TCP/IP tooling and the cloud's multi-tenant blast-radius constraints matter more than compatibility with the IB verbs ecosystem. Oracle, Google (Jupiter / Aquila), and Microsoft's internal fabrics have analogous custom pieces.

## 5. Oracle Cloud Supercluster — the hyperscaler-RoCE reference

**Primary references.** [Oracle Cloud AI Infrastructure overview](https://www.oracle.com/cloud/ai-infrastructure/); OCI Supercluster architecture documentation and blogs.

**The stack.**

- **Node.** BM.GPU4 / BM.GPU.H100 / BM.GPU.H200 / and newer superchip families; same 8-GPU DGX-style topology intra-node.
- **Inter-node compute fabric.** **RoCEv2** on a custom Oracle fabric. Oracle has publicly highlighted both NVIDIA Spectrum-X deployments and partnerships with network vendors for its Supercluster. Clusters at tens of thousands of GPUs.
- **Rails per GPU.** 8 RDMA NICs per GPU server, each at 400 Gb/s on the H100/H200 generation (3.2 Tb/s aggregate per node), per [Oracle's OCI Supercluster overview](https://www.oracle.com/cloud/compute/gpu/) and the [BM.GPU.H100/H200 datasheets](https://blogs.oracle.com/cloud-infrastructure/zettascale-osu-nccl-benchmark-h100-ai-workloads).
- **Scheduler.** OCI-native (Compute + Bare Metal + Networking services) with Slurm / K8s / Ray on top.
- **Operator profile.** Hyperscaler cloud offering its capacity to frontier labs (OpenAI partnership as the headline consumer).

**What to take away.** Supercluster is the second large-scale public RoCEv2 proof-point alongside Meta. Taken together with AWS (custom transport) and Microsoft's Azure NDv5 (also RoCE-family on Ethernet), it is strong evidence that **the hyperscaler consensus at 10K+ GPU scale is Ethernet**, not InfiniBand.

## Side-by-side

| Dimension | DGX SuperPOD | Spectrum-X Cloud | Meta 24K | AWS UltraCluster | Oracle Supercluster |
|---|---|---|---|---|---|
| Compute fabric | InfiniBand | RoCEv2 (lossless Ethernet) | RoCEv2 (and a sibling IB cluster) | SRD on Ethernet | RoCEv2 |
| Switch family | Quantum-2 / X800 | Spectrum-4 | Arista / Meta Wedge | AWS custom | Vendor NICs + custom fabric |
| NIC family | ConnectX-7/8 | ConnectX-7 / BlueField-3 SuperNIC | Vendor NICs | EFA | ConnectX / vendor |
| Rails per GPU | 1 | 1 | 1 | Many (EFA interfaces) | 1 |
| Subnet manager | UFM / OpenSM | n/a (Ethernet) | n/a (Ethernet) | n/a | n/a |
| In-network reduction | SHARP | SHARP-over-Ethernet variants emerging | Collectives at the host | Collectives at the host | Collectives at the host |
| Transport | IB verbs | RoCEv2 (RDMA over UDP) | RoCEv2 | SRD (custom) | RoCEv2 |
| Target operator | Enterprise, HPC | Neocloud, enterprise | Hyperscaler | Hyperscaler | Hyperscaler |
| Single most-public document | docs.nvidia.com/dgx-superpod | docs.nvidia.com/networking/display/spectrumxaicloud | engineering.fb.com (2024 RoCE post) | AWS EFA docs + ICPP 2020 SRD paper | oracle.com/cloud/ai-infrastructure |

## What this table teaches

- **InfiniBand is strongest where the operator values turnkey.** SuperPOD is the shortest path from zero to a working cluster because the stack is single-vendor from NIC to switch to subnet manager to in-network reduction.
- **Ethernet is strongest where the operator values convergence with an existing Ethernet operational model.** Spectrum-X (vendor-integrated), Meta/Oracle (hyperscaler), and any UEC-based build all live here.
- **Custom transports (AWS SRD, Google Aquila) appear only at hyperscaler scale** — because only at that scale is the investment in a bespoke transport cheaper than paying ongoing IBTA/RoCE taxes.
- **One NIC per GPU rail is the modern default** everywhere but AWS (where EFA multiplexes differently). The rail-optimised pattern (`mod-106`) is the single most load-bearing topology choice in the industry right now.
- **SHARP-style in-network reduction is still a differentiator for InfiniBand.** Ethernet equivalents are emerging but not yet the default.

## Summary

- Five public reference architectures, three fabric choices (IB, RoCEv2, custom), one shared intra-node story.
- The hyperscaler consensus at 10K+ GPUs is Ethernet, not InfiniBand — but the "known-good" turnkey path (DGX SuperPOD, Spectrum-X) still dominates enterprise and neocloud builds.
- **Exercise 04** of this module asks you to perform this side-by-side on paper against a sixth real cluster. Do it before moving on.
