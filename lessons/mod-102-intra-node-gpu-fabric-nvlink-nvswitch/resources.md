# Resources — mod-102-intra-node-gpu-fabric-nvlink-nvswitch

Primary references for the chapters and exercises in this module. Vendor documentation and standards bodies first; secondary coverage only where the primary is unavailable or where a secondary read adds clarity.

## NVLink, NVSwitch, NVLink Switch System (Chapters 1 and 2)

- NVIDIA NVLink / NVSwitch product page — [nvidia.com/en-us/data-center/nvlink](https://www.nvidia.com/en-us/data-center/nvlink/). Per-GPU bandwidth numbers, NVSwitch port counts by generation.
- NVIDIA GB200 NVL72 — [nvidia.com/en-us/data-center/gb200-nvl72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/). 72-GPU rack, 130 TB/s all-to-all NVLink, parts list.
- NVIDIA Grace Hopper Superchip whitepaper — [resources.nvidia.com/en-us-grace-cpu/nvidia-grace-hopper](https://resources.nvidia.com/en-us-grace-cpu/nvidia-grace-hopper). NVLink-C2C at 900 GB/s cache-coherent CPU↔GPU.
- NVIDIA DGX H100 architecture — [docs.nvidia.com/dgx/dgxh100-user-guide](https://docs.nvidia.com/dgx/dgxh100-user-guide/). HGX-H100 baseboard details.
- NVIDIA DGX B200 / GB200 — [nvidia.com/en-us/data-center/dgx-b200](https://www.nvidia.com/en-us/data-center/dgx-b200/). HGX-B200 baseboard; the 2× NVSwitch-4 layout.
- NVIDIA Hopper architecture whitepaper — [resources.nvidia.com/en-us-tensor-core](https://resources.nvidia.com/en-us-tensor-core/). H100 / H200 generation details.
- NVIDIA Blackwell architecture — [nvidia.com/en-us/data-center/technologies/blackwell-architecture](https://www.nvidia.com/en-us/data-center/technologies/blackwell-architecture/). Blackwell / NVLink-5 details.

## PCIe and PCIe switches (Chapter 3)

- PCI-SIG specifications (membership-gated for the full text; summaries public) — [pcisig.com/specifications](https://pcisig.com/specifications). Primary source for PCIe Gen3–Gen6 line rates.
- PCIe 6.0 specification announcement — [pcisig.com/pci-express-6-0-specification](https://pcisig.com/pci-express-6-0-specification). PAM4, FLIT-mode, FEC.
- Broadcom PCIe switches product line — [broadcom.com/products/pcie-switches-retimers/pcie-switches](https://www.broadcom.com/products/pcie-switches-retimers/pcie-switches). PEX series, the dominant AI-server PCIe-switch silicon.
- Microchip Switchtec — [microchip.com/en-us/products/interface-and-connectivity/pcie-switches](https://www.microchip.com/en-us/products/interface-and-connectivity/pcie-switches). Second-source PCIe switches.
- Linux kernel documentation — PCI subsystem — [docs.kernel.org/PCI/pci.html](https://docs.kernel.org/PCI/pci.html). `lspci`, `setpci`, ACS handling.
- Linux kernel — ACS override discussion / commits — searchable on [lore.kernel.org](https://lore.kernel.org/). Context for the single-tenant AI-node ACS discipline.

## CXL (Chapter 3)

- CXL Consortium — [computeexpresslink.org](https://computeexpresslink.org/). CXL 2.0, 3.0, 3.1 specifications.
- CXL 3.1 specification summary — [computeexpresslink.org/resources](https://computeexpresslink.org/resources/). Fabric topology, GFAM.

## GPUDirect RDMA and GPUDirect P2P (Chapter 4)

- NVIDIA GPUDirect RDMA developer docs — [docs.nvidia.com/cuda/gpudirect-rdma](https://docs.nvidia.com/cuda/gpudirect-rdma/). The canonical reference; covers `nvidia_peermem`, IOMMU, ACS, verbs integration.
- NVIDIA DOCA SDK — [developer.nvidia.com/networking/doca](https://developer.nvidia.com/networking/doca). The modern OFED / DOCA-OFED bundle shipped with ConnectX / BlueField.
- Linux-RDMA perftest — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest). `ib_write_bw --use_cuda`, `ib_write_lat --use_cuda`.
- NVIDIA nvbandwidth — [github.com/NVIDIA/nvbandwidth](https://github.com/NVIDIA/nvbandwidth). Intra-node and PCIe path bandwidth measurement.
- NVIDIA DGX software stack / nvidia-peermem — [docs.nvidia.com/cuda/cuda-installation-guide-linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/). Driver + peer-memory module integration.
- Linux-RDMA rdma-core — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core). Userspace verbs library, `ibv_devinfo`.
- NVIDIA DGX OS / Base OS release notes — primary source for the "known-good OFED + driver + peermem matrix" on a given generation of hardware.

## AMD Infinity Fabric, MI300X, ROCm, RCCL (Chapter 5)

- AMD Instinct MI300X product page — [amd.com/en/products/accelerators/instinct/mi300/mi300x.html](https://www.amd.com/en/products/accelerators/instinct/mi300/mi300x.html). xGMI / Infinity Fabric Link bandwidth, HBM3, UBB layout.
- AMD Instinct MI300 series documentation hub — [amd.com/en/developer/instinct.html](https://www.amd.com/en/developer/instinct.html). Includes Infinity Fabric topology references.
- AMD Infinity Hub — [amd.com/en/developer/infinity-hub.html](https://www.amd.com/en/developer/infinity-hub.html). ROCm container images, deployment references.
- ROCm documentation — [rocm.docs.amd.com](https://rocm.docs.amd.com/). ROCm runtime, `rocm-smi`, `rocm-bandwidth-test`.
- ROCm RCCL — [github.com/ROCm/rccl](https://github.com/ROCm/rccl). AMD's NCCL counterpart; env vars, algorithm selection.
- RCCL tests — [github.com/ROCm/rccl-tests](https://github.com/ROCm/rccl-tests). The RCCL analogue of nccl-tests.
- AMD ROCm GPUDirect / ROCn-RDMA — part of the ROCm documentation; search "peerdirect" and "amdp2p" in the ROCm docs.

## Collective-communication cross-references (Chapter 6, module boundary)

- NVIDIA NCCL — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). NCCL source; algorithm selection, protocol selection.
- NVIDIA nccl-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). `all_reduce_perf` and friends for busbw / algbw measurement.
- NVIDIA NCCL developer guide — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Env variables, topology detection.
- NVIDIA SHARP documentation — [docs.nvidia.com/networking/display/sharpv340](https://docs.nvidia.com/networking/display/sharpv340). In-network reduction; NVLS / Tree algorithms depend on this hardware feature.

## Form-factor and OEM AI-server references (Chapter 3, Exercise 03)

- Dell PowerEdge XE9680 — [dell.com/en-us/shop/dell-poweredge-servers](https://www.dell.com/en-us/shop/dell-poweredge-servers). HGX-H100 / HGX-B200 OEM reference; PCIe block diagrams in the product documentation.
- Supermicro HGX and OAM servers — [supermicro.com/en/products/system/gpu](https://www.supermicro.com/en/products/system/gpu). HGX-H100, HGX-B200, MI300X UBB reference designs.
- Lenovo ThinkSystem SR685a V3 — Lenovo's HGX AI-server reference. Published block diagrams.
- Open Compute Project — OAM specification — [opencompute.org/projects/server/oai-sub-project-oam](https://www.opencompute.org/projects/server/oai-sub-project-oam). Open Accelerator Module reference; the industry-standard form factor used by MI300X.
- Open Compute Project — UBB (Universal Baseboard) spec — [opencompute.org/projects/server/oai-sub-project-ubb](https://www.opencompute.org/projects/server/oai-sub-project-ubb). The UBB reference for 8-OAM baseboards.

## Peer modules in this track (for the handoff boundary in Chapter 6)

- `mod-105-collective-communication-engineering` — algorithm selection, NCCL / RCCL tuning depth.
- `mod-106-topology-and-rail-engineering` — rail-optimised wiring at the inter-rack layer.
- `mod-109-fabric-observability-and-telemetry` — the fabric-SLI catalogue that feeds triage.
- `mod-112-qualification-benchmarks-and-incident-response` — burn-in, acceptance, incident playbooks.

## Peer-role resources

- `ai-infra-performance-learning` — if you want to read what your peer owns. Kernel profiling, NSight-Compute depth, overlap engineering.

## Reading-order recommendation

If you only have two hours:

1. Skim Chapters 1 and 4.
2. Read the [NVIDIA GPUDirect RDMA developer docs](https://docs.nvidia.com/cuda/gpudirect-rdma/) end to end.
3. Scan the [nvbandwidth README](https://github.com/NVIDIA/nvbandwidth) and the [perftest README](https://github.com/linux-rdma/perftest).
4. Attempt `exercises/exercise-01-nvlink-and-nvswitch-topology-drill.md`.

If you have the full 14 hours the module budgets, read all six chapters and complete all five exercises. The sequencing matters — Exercise 04 depends on Chapters 3 and 4 and should not be attempted before them.
