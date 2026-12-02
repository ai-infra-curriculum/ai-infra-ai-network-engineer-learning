# AI Network Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 35 (hands-on fabric specialist — AI Infrastructure family)
**Planned total:** 179 module hours + 120 project hours = **299 hours**
**Status:** scaffolded by `aicg org bootstrap-role` on 2026-12-02. First autonomous research cycle after bootstrap is expected to backfill posting evidence against the requirement themes in [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) and refine module content in `lessons/`.

## Overview

The AI Network Engineer owns the GPU-cluster interconnect: NVLink / NVSwitch / NVLink Switch System intra-node fabric, InfiniBand (EDR / HDR / NDR / XDR via Quantum switches and ConnectX HCAs) and RoCEv2 lossless-Ethernet inter-node fabric, the Ultra Ethernet Consortium (UEC) direction, collective-communication engineering (NCCL / RCCL / oneCCL / MSCCL / SHARP / UCX / libfabric), RDMA fabric tuning (ECN, PFC, DCQCN, HPCC, Timely, Swift, EQDS, IRN, adaptive routing, packet spraying), rail-optimised / fat-tree / DragonFly+ / Slingshot topology engineering, GPUDirect RDMA / GPUDirect Storage integration, parallel-filesystem fabric contracts, fabric observability and telemetry, fabric security and multi-tenant isolation, scheduler and MPI-launcher integration (Slurm, Kubernetes), fabric qualification and burn-in, AI-specific network incident response, and the cross-functional AI-fabric program at team scope.

This role is the fourth sibling at level 35 in the AI Infrastructure family — peer to [`ai-infra-inference-engineer`](../ai-infra-inference-engineer-learning/), [`ai-infra-performance`](../ai-infra-performance-learning/), [`ai-infra-sre`](../ai-infra-sre-learning/), and (cross-family) [`ai-infra-security`](../ai-infra-security-learning/) / [`security-learning`](../security-learning/). The four tracks divide ownership by primary deliverable: this one owns the fabric slice.

## Ownership rule

> Assign primary coverage to the lowest-level role that genuinely requires the skill. Higher-level tracks link to that owner unless additional depth, architectural context, or leadership scope is required.

Full verbatim rule in [`.aicg/curriculum-plan.json → ownership_rule`](.aicg/curriculum-plan.json) and [`JOB_REQUIREMENTS.md` → Methodology](JOB_REQUIREMENTS.md#methodology). Short form:

- *Down* to [`ai-infra-engineer`](../ai-infra-engineer-learning/) (level 20) for classical DC networking and Kubernetes / Terraform / Linux base.
- *Down* to [`ai-infra-junior-engineer`](../ai-infra-junior-engineer-learning/) (level 10) for engineering-craft prerequisites.
- *Sideways* at level 35 — joint boundaries with [`ai-infra-inference-engineer`](../ai-infra-inference-engineer-learning/), [`ai-infra-performance`](../ai-infra-performance-learning/), [`ai-infra-sre`](../ai-infra-sre-learning/), [`ai-infra-security`](../ai-infra-security-learning/).
- *Sideways* at level 30 — primary consumer [`training-pipeline-engineer`](../training-pipeline-engineer-learning/); platform / mlops / eval boundaries linked out.
- *Up* at level 40+ — architecture, team lead, senior architect, principal engineer / architect.
- *Out of scope* — classical campus / wireless / SD-WAN networking; AI Engineering family; legal / compliance.

## Module plan

| Module | Title | Hours | Status |
|---|---|---|---|
| [`mod-101`](lessons/mod-101-ai-cluster-network-position-and-fundamentals) | AI Cluster Network Fundamentals and the Role's Position on the Ladder | 10 | planned |
| [`mod-102`](lessons/mod-102-intra-node-gpu-fabric-nvlink-nvswitch) | Intra-Node GPU Fabric: NVLink, NVSwitch, PCIe, GPUDirect | 14 | planned |
| [`mod-103`](lessons/mod-103-infiniband-fabric-engineering) | InfiniBand Fabric Engineering (NDR / XDR, Quantum, UFM, SHARP) | 18 | planned |
| [`mod-104`](lessons/mod-104-rocev2-and-lossless-ethernet-fabric) | RoCEv2 and Lossless-Ethernet AI Fabric (Spectrum-X, Arista-AI, UEC) | 18 | planned |
| [`mod-105`](lessons/mod-105-collective-communication-engineering) | Collective Communication Engineering (NCCL / RCCL / MSCCL / SHARP) | 18 | planned |
| [`mod-106`](lessons/mod-106-topology-and-rail-engineering) | Topology Engineering: Fat-Tree, Rail-Optimised, DragonFly+, Slingshot | 14 | planned |
| [`mod-107`](lessons/mod-107-congestion-control-and-routing) | Congestion Control, Routing, and QoS for AI Fabrics | 16 | planned |
| [`mod-108`](lessons/mod-108-storage-fabric-for-ai) | Storage Fabric for AI (GPUDirect Storage, Parallel Filesystems, NFS-over-RDMA) | 12 | planned |
| [`mod-109`](lessons/mod-109-fabric-observability-and-telemetry) | Fabric Observability, Telemetry, and SLI Engineering | 12 | planned |
| [`mod-110`](lessons/mod-110-fabric-security-and-multi-tenant-isolation) | Fabric Security and Multi-Tenant Isolation | 11 | planned |
| [`mod-111`](lessons/mod-111-scheduler-and-platform-integration) | Scheduler and Platform Integration (Slurm, Kubernetes, MPI Launchers) | 12 | planned |
| [`mod-112`](lessons/mod-112-qualification-benchmarks-and-incident-response) | Fabric Qualification, Benchmarking, and AI-Specific Incident Response | 14 | planned |
| [`mod-113`](lessons/mod-113-cross-functional-program-and-vendor-engagement) | Cross-Functional AI-Fabric Program and Vendor Engagement | 10 | planned |
| **Total** | | **179** | |

## Project plan

| Project | Title | Hours | Status |
|---|---|---|---|
| [`project-101`](projects/project-101-design-a-rail-optimised-ai-fabric-for-one-4k-gpu-cluster) | Design and Validate a Rail-Optimised AI Fabric for One 4096-GPU Cluster | 40 | planned |
| [`project-102`](projects/project-102-stand-up-and-qualify-a-simulated-ai-pod-and-publish-the-burn-in-report) | Stand Up, Tune, and Qualify a Simulated AI Pod — Publish the Burn-In Report | 50 | planned |
| [`project-103`](projects/project-103-ai-fabric-vendor-and-roadmap-packet-for-one-cluster-generation) | AI-Fabric Vendor and Roadmap Packet for One Cluster Generation | 30 | planned |
| **Total** | | **120** | |

## Per-module summaries

### `mod-101-ai-cluster-network-position-and-fundamentals` (10h)
The orientation module. Diagrams the AI-cluster fabric stack end-to-end (intra-node → inter-node → management / storage / service fabrics), positions the role on the AI Infrastructure level ladder, drills the InfiniBand vs lossless-Ethernet vs UEC/UET decision, and reads the hyperscaler / neocloud / enterprise / HPC-centre market direction. Anchors on [NVIDIA DGX SuperPOD reference](https://docs.nvidia.com/dgx-superpod/), [Spectrum-X Cloud reference](https://docs.nvidia.com/networking/display/spectrumxaicloud), and the public hyperscaler case studies ([Meta RoCE](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/), [Microsoft Azure RDMA](https://www.microsoft.com/en-us/research/publication/empowering-azure-storage-with-rdma/)).

### `mod-102-intra-node-gpu-fabric-nvlink-nvswitch` (14h)
Intra-node GPU fabric — NVLink / NVSwitch topology, NVLink Switch System and GB200 NVL72 rack-scale fabric, GH200 superchip NVLink-C2C, PCIe Gen5/Gen6 lanes and switches, CXL perspective, GPUDirect RDMA and GPUDirect P2P verification with [nvbandwidth](https://github.com/NVIDIA/nvbandwidth) and [perftest](https://github.com/linux-rdma/perftest). AMD Infinity Fabric / MI300X compare-point. Boundary to [`ai-infra-performance`](../ai-infra-performance-learning/).

### `mod-103-infiniband-fabric-engineering` (18h)
Primary InfiniBand deep-dive. [IBTA spec](https://www.infinibandta.org/ibta-specification/) read-through, OFED / [rdma-core](https://github.com/linux-rdma/rdma-core) userspace stack, ConnectX HCA operation, OpenSM vs UFM subnet-manager operation, [SHARP](https://docs.nvidia.com/networking/display/sharpv340) in-network reduction configuration, partition keys (pKeys) and service-level isolation, fluency on [infiniband-diags](https://github.com/linux-rdma/infiniband-diags) (ibstat, iblinkinfo, ibdiagnet, perfquery, mlxlink, flint).

### `mod-104-rocev2-and-lossless-ethernet-fabric` (18h)
RoCEv2 end-to-end, PFC + ECN + DCB configuration, NOS stack comparison ([SONiC](https://sonicfoundation.dev/) / [Cumulus](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/) / [Arista EOS](https://www.arista.com/en/solutions/ai-networking) / [Cisco Silicon One](https://www.cisco.com/c/en/us/solutions/data-center/ai-networking.html) / [Juniper QFX/PTX](https://www.juniper.net/us/en/solutions/ai-networking.html)), [Spectrum-X](https://www.nvidia.com/en-us/networking/spectrum-x/) reference build, EVPN-VXLAN multi-tenant pods via [FRR](https://docs.frrouting.org/en/latest/), and the [Ultra Ethernet Consortium](https://ultraethernet.org/) v1.0 direction. Case-study extracts from Meta's 24K-GPU RoCEv2 fabric and Microsoft's RDMA-Ethernet-at-scale deployment.

### `mod-105-collective-communication-engineering` (18h)
The second-most-important technical module. [NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html) algorithm family (ring, tree, double-binary-tree, NVLSharp, PAT), production tuning cookbook (NCCL_ALGO / NCCL_PROTO / NCCL_IB_* / NCCL_SOCKET_IFNAME / NCCL_TOPO_FILE), end-to-end NCCL-hang diagnosis workflow, [RCCL](https://rocm.docs.amd.com/projects/rccl/) / [oneCCL](https://oneapi-src.github.io/oneCCL/) / [MSCCL](https://github.com/microsoft/msccl) / [MSCCL++](https://github.com/microsoft/mscclpp) compare-points, [UCX](https://openucx.org/documentation/) and [libfabric](https://ofiwg.github.io/libfabric/) transport selection, MPI integration ([Open MPI](https://www.open-mpi.org/doc/), [MPICH](https://www.mpich.org/documentation/guides/), [MVAPICH](https://mvapich.cse.ohio-state.edu/)) with pmix / pmi2 bootstrap. Boundary to [`training-pipeline-engineer`](../training-pipeline-engineer-learning/).

### `mod-106-topology-and-rail-engineering` (14h)
Fat-tree / Clos parameter derivation from first principles, rail-optimised topology authoring, DragonFly+ / [HPE Cray Slingshot](https://www.hpe.com/psnow/doc/a50002677enw) / [Google Jupiter](https://research.google/pubs/jupiter-rising-a-decade-of-clos-topologies-and-centralized-control-in-googles-datacenter-network/) / [Google Aquila (NSDI 2022)](https://research.google/pubs/aquila-a-unified-low-latency-fabric-for-datacenter-networks/) compare-points, digital-twin pre-deployment validation with [NVIDIA Air](https://docs.nvidia.com/networking-ethernet-software/air/) and [Containerlab](https://containerlab.dev/), optics / cabling BOM (400G / 800G / 1.6T, OSFP / QSFP-DD, DAC / AOC distances, LPO). Boundary to [`ai-infra-architect`](../ai-infra-architect-learning/) for team-of-teams and multi-region scope.

### `mod-107-congestion-control-and-routing` (16h)
Research-paper-adjacent CC family: [DCQCN (SIGCOMM 2015)](https://dl.acm.org/doi/10.1145/2785956.2787484), [HPCC (SIGCOMM 2019)](https://dl.acm.org/doi/10.1145/3341302.3342085), [TIMELY (SIGCOMM 2015)](https://dl.acm.org/doi/10.1145/2785956.2787510), [Swift (SIGCOMM 2020)](https://dl.acm.org/doi/10.1145/3387514.3406591), [EQDS (NSDI 2022)](https://www.usenix.org/conference/nsdi22/presentation/olteanu), [IRN (SIGCOMM 2018)](https://dl.acm.org/doi/10.1145/3230543.3230557). DCQCN tuning cookbook on Spectrum / ConnectX. Adaptive routing and packet spraying (IB AR, Spectrum-X AR, UEC packet spraying). Alternative transports — [AWS SRD (ICPP 2020)](https://ieeexplore.ieee.org/document/9150418), [Google Aquila](https://research.google/pubs/aquila-a-unified-low-latency-fabric-for-datacenter-networks/), [UEC Specification v1.0](https://ultraethernet.org/specifications/).

### `mod-108-storage-fabric-for-ai` (12h)
[GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/) end-to-end (nvidia-fs, cuFile API, gdscheck / gdsio), parallel-FS integration on the AI fabric ([Lustre](https://www.lustre.org/documentation/) LNET, [WEKA](https://docs.weka.io/) over RDMA, [VAST](https://www.vastdata.com/) NFS-over-RDMA, [DAOS](https://docs.daos.io/) libdaos, [CephFS](https://docs.ceph.com/en/latest/cephfs/)), [RFC 8166 NFS/RDMA](https://www.rfc-editor.org/rfc/rfc8166), checkpoint / dataset bandwidth budgets, dedicated vs shared storage overlay. Boundary to [`training-pipeline-engineer`](../training-pipeline-engineer-learning/).

### `mod-109-fabric-observability-and-telemetry` (12h)
AI-fabric SLI catalogue (link flaps, symbol / CRC errors, PFC pauses, ECN marks, CNPs, PortRcvDiscards, adaptive-routing events, NCCL tail latency, hang signatures). Build pipeline: [UFM](https://docs.nvidia.com/networking/display/ufmenterpriseumdocv1180), [NetQ](https://docs.nvidia.com/networking-ethernet-software/netq-dvd/), [DOCA Telemetry](https://docs.nvidia.com/doca/sdk/), [gNMI / OpenConfig](https://www.openconfig.net/docs/gnmi/gnmi-specification/) streaming, [DCGM](https://docs.nvidia.com/datacenter/dcgm/latest/) + [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter), Prometheus pipeline. Flow telemetry — sFlow, IPFIX, [P4](https://p4.org/) INT. Boundary to [`ai-infra-sre`](../ai-infra-sre-learning/) on SLO methodology.

### `mod-110-fabric-security-and-multi-tenant-isolation` (11h)
[MACsec (IEEE 802.1AE)](https://standards.ieee.org/standard/802_1AE-2018.html) on inter-DC links, pKey / VRF / EVPN-VXLAN multi-tenancy, [BlueField DPU](https://www.nvidia.com/en-us/networking/products/data-processing-unit/) trust-boundary enforcement, [NIST SP 800-207 Zero Trust](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) applied to AI fabric, alignment with [CISA 'Deploying AI Systems Securely'](https://www.cisa.gov/resources-tools/resources/deploying-ai-systems-securely), [MITRE ATLAS](https://atlas.mitre.org/) technique → fabric-control crosswalk. Boundary to [`ai-infra-security`](../ai-infra-security-learning/).

### `mod-111-scheduler-and-platform-integration` (12h)
Topology-aware [Slurm](https://slurm.schedmd.com/topology.html) (topology.conf, --switches, pyxis / enroot, pmix bootstrap) and topology-aware Kubernetes ([NVIDIA Network Operator](https://docs.nvidia.com/networking/display/kubernetes2404/network+operator), [SR-IOV CNI](https://github.com/k8snetworkplumbingwg/sriov-cni), [Multus](https://github.com/k8snetworkplumbingwg/multus-cni), [Kueue](https://kueue.sigs.k8s.io/), [Volcano](https://volcano.sh/), [Kubeflow MPI Operator](https://github.com/kubeflow/mpi-operator)). pKey / VF exposure, MPI launcher plumbing. Boundary to [`ai-infra-ml-platform`](../ai-infra-ml-platform-learning/).

### `mod-112-qualification-benchmarks-and-incident-response` (14h)
Burn-in protocol for a new cluster: nvbandwidth / p2pBandwidthLatency intra-node, [perftest](https://github.com/linux-rdma/perftest) inter-node, [nccl-tests](https://github.com/NVIDIA/nccl-tests) collective sweeps, [OSU microbench](https://mvapich.cse.ohio-state.edu/benchmarks/), [MLPerf Training](https://mlcommons.org/benchmarks/training/) / [MLPerf HPC](https://mlcommons.org/benchmarks/training-hpc/), [HPL / HPL-MxP](https://icl.utk.edu/hpl/), [HPCG](https://hpcg-benchmark.org/). Acceptance gates and vendor hand-back criteria. End-to-end diagnosis drills — NCCL hangs, RoCE microbursts, silent data corruption. Joint post-mortems with [`ai-infra-sre`](../ai-infra-sre-learning/).

### `mod-113-cross-functional-program-and-vendor-engagement` (10h)
Program ownership at team scope. Vendor engagement — [NVIDIA Networking](https://www.nvidia.com/en-us/networking/), [Arista AI](https://www.arista.com/en/solutions/ai-networking), [Cisco Silicon One](https://www.cisco.com/c/en/us/solutions/data-center/ai-networking.html), [Juniper AI](https://www.juniper.net/us/en/solutions/ai-networking.html), [HPE Cray Slingshot](https://www.hpe.com/psnow/doc/a50002677enw), AMD Pensando, optics vendors. Build-vs-buy matrix (IB vs lossless-Ethernet vs UEC vs proprietary). Reference-architecture translation. Fabric automation — [NVUE](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/System-Configuration/NVIDIA-User-Experience-NVUE/) / [Ansible network](https://docs.ansible.com/ansible/latest/network/) / [NetBox](https://netboxlabs.com/docs/netbox/) / GitOps. Standards engagement — [UEC](https://ultraethernet.org/), [OCP Networking](https://www.opencompute.org/projects/networking), IETF — at IC scope; principal scope linked out to [`ai-infra-principal-architect`](../ai-infra-principal-architect-learning/).

## Projects

### `project-101-design-a-rail-optimised-ai-fabric-for-one-4k-gpu-cluster` (40h)
Full design packet for a 1024-4096 GPU cluster: topology (rail-optimised fat-tree or DragonFly+), fabric choice (IB NDR Quantum or Spectrum-X RoCEv2), NCCL topology / env-var tuning, Slurm or Kubernetes scheduling wiring, storage overlay, observability SLIs, security slice, and digital-twin validation. Integrates `mod-101`, `mod-104`, `mod-105`, `mod-106`, `mod-107`, `mod-108`, `mod-109`, `mod-110`, `mod-111`.

### `project-102-stand-up-and-qualify-a-simulated-ai-pod-and-publish-the-burn-in-report` (50h)
Stand up a 2-8-node AI pod on a digital-twin / emulated environment, run the full burn-in protocol (perftest sweeps, nccl-tests sweeps, OSU microbench, HPL at available scale), and inject three deliberate faults (flapping link, DCQCN mistune, straggler node). Produce the diagnosis traces, fixes, and regression gates. Integrates `mod-103`, `mod-104`, `mod-105`, `mod-107`, `mod-109`, `mod-111`, `mod-112`.

### `project-103-ai-fabric-vendor-and-roadmap-packet-for-one-cluster-generation` (30h)
Vendor / roadmap packet for one 12-24-month cluster-generation decision: build-vs-buy matrix, reference-architecture delta analysis, standards posture (UEC / OCP / IETF), security posture, program artifacts (exec summary, one-slide board pre-read, vendor-ask list, 6-month roadmap). Integrates `mod-101` and modules 104, 106, 107, 109, 110, 113.

## Prerequisites

See [`PREREQUISITES.md`](PREREQUISITES.md). Short form: this track assumes [`ai-infra-engineer`](../ai-infra-engineer-learning/) (level 20) for classical DC networking and K8s / Terraform / cloud base, and [`ai-infra-junior-engineer`](../ai-infra-junior-engineer-learning/) (level 10) for engineering-craft fundamentals. Python / Linux / Kubernetes are used throughout and are not re-taught.

## Versions

See [`VERSIONS.md`](VERSIONS.md).
