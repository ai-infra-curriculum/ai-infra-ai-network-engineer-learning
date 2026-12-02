# Resources — mod-105-collective-communication-engineering

Primary references for the chapters and exercises in this module. Standards and vendor documentation first; source code where documentation is thin; secondary coverage where primary sources benefit from an explainer.

## NCCL — the core collective library

- NVIDIA NCCL documentation hub — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Product documentation; API reference; env-var reference.
- NVIDIA NCCL source — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). The authoritative behaviour. Especially `src/graph/tuning.cc` (cost model), `src/collectives/` (per-collective kernels), `src/transport/net_ib.cc` (IB transport).
- NVIDIA nccl-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). Benchmark harness.
- NCCL environment variables reference — [docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html).
- NCCL API reference — [docs.nvidia.com/deeplearning/nccl/user-guide/docs/api/colls.html](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/api/colls.html).
- NCCL troubleshooting — [docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting.html](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting.html).
- NCCL CHANGELOG — [github.com/NVIDIA/nccl/blob/master/CHANGELOG.md](https://github.com/NVIDIA/nccl/blob/master/CHANGELOG.md). Feature-landing history.
- NVIDIA developer blog — "Massively scale your DL training with NCCL 2.4" (double-binary-tree explanation) — [developer.nvidia.com/blog/massively-scale-your-deep-learning-training-with-nccl-2-4](https://developer.nvidia.com/blog/massively-scale-your-deep-learning-training-with-nccl-2-4/).
- NVIDIA developer blog — "Doubling AllToAll performance with NCCL 2.12" — [developer.nvidia.com/blog/doubling-all2all-performance-with-nvidia-collective-communication-library-2-12](https://developer.nvidia.com/blog/doubling-all2all-performance-with-nvidia-collective-communication-library-2-12/).

## Algorithms — primary research

- Sanders, Speck, Larsson, *"Two-tree algorithms for full bandwidth broadcast, reduction and scan"*, Parallel Computing 2009 — [doi.org/10.1016/j.parco.2009.09.001](https://doi.org/10.1016/j.parco.2009.09.001). Origin of the double-binary-tree algorithm NCCL ships.
- NVIDIA NCCL 2.23 release (PAT algorithm) — [github.com/NVIDIA/nccl/releases](https://github.com/NVIDIA/nccl/releases). Announcement of Parallel Aggregation Trees for AllGather / ReduceScatter.

## RCCL — AMD-GPU collective library (Chapter 5)

- AMD RCCL repository — [github.com/ROCm/rccl](https://github.com/ROCm/rccl). The NCCL fork for ROCm.
- RCCL documentation — [rocm.docs.amd.com/projects/rccl](https://rocm.docs.amd.com/projects/rccl/). Product docs; API.
- RCCL-tests — [github.com/ROCm/rccl-tests](https://github.com/ROCm/rccl-tests). The NCCL-tests analogue for AMD.
- AMD Instinct MI300X product page — [amd.com/en/products/accelerators/instinct/mi300](https://www.amd.com/en/products/accelerators/instinct/mi300.html).

## oneCCL — Intel collective library (Chapter 5)

- Intel oneCCL repository — [github.com/uxlfoundation/oneCCL](https://github.com/uxlfoundation/oneCCL).
- oneCCL docs (UXL Foundation) — [oneapi-src.github.io/oneCCL](https://oneapi-src.github.io/oneCCL/).
- UXL Foundation — [uxlfoundation.org](https://uxlfoundation.org/). The governance body for oneAPI post-Intel.
- Intel oneAPI overview — [intel.com/content/www/us/en/developer/tools/oneapi/overview.html](https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html).

## MSCCL / MSCCL++ — programmable collectives (Chapter 5)

- Microsoft MSCCL — [github.com/microsoft/msccl](https://github.com/microsoft/msccl). The XML-driven algorithm system.
- Microsoft MSCCL-tools — [github.com/microsoft/msccl-tools](https://github.com/microsoft/msccl-tools). The Python compiler that generates MSCCL XML from high-level specs.
- Microsoft MSCCL++ — [github.com/microsoft/mscclpp](https://github.com/microsoft/mscclpp). The GPU-kernel-level successor.
- NSDI 2023 — Jiang et al., *"MSCCLang: Microsoft Collective Communication Language"* — primary research publication.

## UCX / UCC — transport + collective framework (Chapters 5, 6)

- OpenUCX project — [openucx.org](https://openucx.org/). The transport framework.
- UCX source — [github.com/openucx/ucx](https://github.com/openucx/ucx).
- UCC (Unified Collective Communication) — [github.com/openucx/ucc](https://github.com/openucx/ucc). The collective layer atop UCX.
- NVIDIA HPC-X documentation — [docs.nvidia.com/networking/category/hpcx](https://docs.nvidia.com/networking/category/hpcx). HCOLL / UCC / SHARP integration for Open MPI.

## libfabric — OpenFabrics transport framework (Chapter 5)

- libfabric documentation — [ofiwg.github.io/libfabric](https://ofiwg.github.io/libfabric/). API spec and provider list.
- libfabric source — [github.com/ofiwg/libfabric](https://github.com/ofiwg/libfabric).
- OpenFabrics Alliance — [openfabrics.org](https://www.openfabrics.org/). Working group governance.
- aws-ofi-nccl — [github.com/aws/aws-ofi-nccl](https://github.com/aws/aws-ofi-nccl). NCCL plugin using libfabric; the EFA path.
- AWS EFA documentation — [docs.aws.amazon.com/parallelcluster/latest/ug/efa-v3.html](https://docs.aws.amazon.com/parallelcluster/latest/ug/efa-v3.html).
- HPE Slingshot overview — product pages at [hpe.com](https://www.hpe.com/) (the vendor's Slingshot resources) for the Slingshot-11 libfabric provider.

## MPI implementations and launchers (Chapter 6)

- MPI 4.1 Standard — [mpi-forum.org/docs](https://www.mpi-forum.org/docs/). Authoritative MPI reference.
- Open MPI — [open-mpi.org](https://www.open-mpi.org/). The dominant Open-MPI implementation.
- Open MPI FAQ — [open-mpi.org/faq](https://www.open-mpi.org/faq/). Tuning and debugging reference.
- MPICH — [mpich.org](https://www.mpich.org/). The MPICH reference implementation.
- MVAPICH2 project — [mvapich.cse.ohio-state.edu](https://mvapich.cse.ohio-state.edu/). GPU-direct-focused MPI.
- PMIx standard — [pmix.org](https://pmix.org/). Process Management Interface.
- Slurm MPI plugins — [slurm.schedmd.com/mpi_guide.html](https://slurm.schedmd.com/mpi_guide.html). `srun --mpi=pmix` and alternatives.

## PyTorch distributed and launchers (Chapter 6)

- PyTorch distributed — [pytorch.org/docs/stable/distributed.html](https://pytorch.org/docs/stable/distributed.html). The `torch.distributed` reference.
- PyTorch Elastic / torchrun — [pytorch.org/docs/stable/elastic/run.html](https://pytorch.org/docs/stable/elastic/run.html). The native PyTorch launcher.
- PyTorch distributed troubleshooting — [pytorch.org/docs/stable/distributed.html#troubleshooting](https://pytorch.org/docs/stable/distributed.html#troubleshooting). Watchdog, debug env vars.

## Diagnostic tools (Chapter 4)

- NVIDIA Nsight Systems — [developer.nvidia.com/nsight-systems](https://developer.nvidia.com/nsight-systems). Per-kernel CUDA timeline.
- Linux-RDMA perftest — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest). `ib_write_bw`, `ib_write_lat`, GPUDirect variants.
- Linux-RDMA infiniband-diags — [github.com/linux-rdma/infiniband-diags](https://github.com/linux-rdma/infiniband-diags). `perfquery`, `ibstat`, `ibdiagnet`.
- Linux-RDMA rdma-core — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core). `ibv_devinfo`, error-code definitions in `libibverbs/verbs.h`.
- NVIDIA MFT — [docs.nvidia.com/networking/display/mftv472](https://docs.nvidia.com/networking/display/mftv472). `mlxlink`, `flint`, firmware tools.

## SHARP (Chapter 2, 5)

- NVIDIA SHARP documentation — [docs.nvidia.com/networking/display/sharpv340](https://docs.nvidia.com/networking/display/sharpv340).
- NVIDIA SHARP overview — [nvidia.com/en-us/networking/infiniband/sharp](https://www.nvidia.com/en-us/networking/infiniband/sharp/).
- NVIDIA UFM documentation — [docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63](https://docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63). SHARP aggregation manager lives in UFM.

## Hardware spec sheets (Chapter 7 — theoretical ceilings)

- NVIDIA ConnectX-7 — [nvidia.com/en-us/networking/ethernet/connectx-7](https://www.nvidia.com/en-us/networking/ethernet/connectx-7/).
- NVIDIA ConnectX-8 — [nvidia.com/en-us/networking/connectx-8](https://www.nvidia.com/en-us/networking/connectx-8/).
- NVIDIA Quantum-2 — [nvidia.com/en-us/networking/infiniband-switching](https://www.nvidia.com/en-us/networking/infiniband-switching/).
- NVIDIA Quantum-X800 — [nvidia.com/en-us/networking/quantum-x800](https://www.nvidia.com/en-us/networking/quantum-x800/).
- NVIDIA DGX H100 datasheet — [nvidia.com/en-us/data-center/dgx-h100](https://www.nvidia.com/en-us/data-center/dgx-h100/).
- NVIDIA GB200 NVL72 datasheet — [nvidia.com/en-us/data-center/gb200-nvl72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/).
- NVIDIA NVLink + NVSwitch — [nvidia.com/en-us/data-center/nvlink](https://www.nvidia.com/en-us/data-center/nvlink/).

## Fabric-side background (cross-module references)

- IBTA specifications download — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Volume 1 for verbs semantics underneath NCCL's `net_ib`.
- IEEE 802.3 Ethernet — [ieee802.org/3](https://www.ieee802.org/3/). Underlies RoCEv2 in `mod-104`.

## Peer modules in this track

- `mod-101-ai-cluster-network-position-and-fundamentals` — the big-picture context this module inherits.
- `mod-102-intra-node-gpu-fabric-nvlink-nvswitch` — the NVLink / NVSwitch layer underneath NVLS.
- `mod-103-infiniband-fabric-engineering` — the IB verbs stack NCCL's `net_ib` sits on; SHARP is covered there.
- `mod-104-rocev2-and-lossless-ethernet-fabric` — the RoCE alternative.
- `mod-106-topology-and-rail-engineering` — the fabric layout NCCL's topology discovery reads.
- `mod-107-congestion-control-and-routing` — adaptive routing underneath NCCL's RC QPs.
- `mod-109-fabric-observability-and-telemetry` — the counters / dashboards the triage chapters depend on.
- `mod-111-scheduler-and-platform-integration` — Slurm / Kubernetes integration; the launcher side of Chapter 6.
- `mod-112-qualification-benchmarks-and-incident-response` — baseline sweep + incident framework from Exercise 06 extended cluster-wide.
- `mod-113-cross-functional-program-and-vendor-engagement` — NVIDIA / vendor escalation from Chapter 4 / 8.

## Peer-role resources

- `ai-infra-training-pipeline-engineer-learning` — the peer whose boundary Chapter 8 names. Read their DDP / FSDP / torch.compile modules so you can speak the framework-side vocabulary when handing off.

## Reading-order recommendation

If you only have three hours:

1. Read Chapter 1 (primitives + object model) end-to-end.
2. Skim Chapter 2 (algorithm family) — focus on the selection table.
3. Skim Chapter 7 (nccl-tests sweep) — focus on algbw vs. busbw.
4. Attempt `exercises/exercise-01-nccl-algorithm-selection-reasoning.md`.

If you have the full 18 hours this module budgets:

1. Chapters 1 → 2 → 3, then Exercise 01, 02.
2. Chapter 4, Exercise 03.
3. Chapter 7, Exercise 06.
4. Chapters 5 → 6 interspersed with Exercises 04, 05.
5. Chapter 8 last — it recontextualises the entire module as a professional relationship with the peer role.
