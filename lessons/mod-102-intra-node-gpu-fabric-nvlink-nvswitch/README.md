# mod-102 — Intra-Node GPU Fabric: NVLink, NVSwitch, PCIe, GPUDirect

**Estimated effort:** 14 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite module:** [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/).

## What this module does

`mod-101` built the five-fabric mental model and placed this role on the ladder. This module takes **one of those five fabrics — the intra-node GPU fabric — and goes to engineering depth**.

By the end you will:

- Read an NVLink / NVSwitch topology off a running node (`nvidia-smi topo -m`, `nvidia-smi nvlink`) and reason about the per-GPU and per-pair bandwidth budget a collective sees.
- Translate a per-GPU NVLink number into a per-collective wall-clock floor, and compare a measured `nccl-tests` busbw against it.
- Read a GB200 NVL72 rack as one 72-GPU NVLink domain, and write the sentence that explains the Blackwell generation's "the rack is the node" shift.
- Size the PCIe tree on an AI server — Gen5 vs. Gen6 lane counts, PCIe switches (Broadcom, Microchip), the GPU-to-NIC path for GPUDirect RDMA — and the CXL 3.x direction for the next generation.
- Engineer GPUDirect RDMA correctly end-to-end: `nvidia_peermem`, IOMMU, ACS, application-side pinning, and verification with `nvbandwidth` and `perftest ib_write_bw --use_cuda`.
- Read AMD Infinity Fabric and the MI300X UBB as the second-vendor compare-point, and know the RCCL-specific collective implications.
- Hold the handoff boundary with `ai-infra-performance` cleanly: "fabric is clean, measured busbw is *X* against ceiling *Y*, the remaining gap is yours".

This is the first hands-on module in the track. Exercise 04 asks you to run a full GPUDirect RDMA verification on a node pair; everything downstream (`mod-105` collectives, `mod-109` observability, `mod-112` qualification) assumes you can do it.

## Lecture chapters

1. [`01-nvlink-and-nvswitch-topology.md`](01-nvlink-and-nvswitch-topology.md) — NVLink generations, NVSwitch on the baseboard, reading `nvidia-smi topo -m`, the P2P bandwidth and latency budget.
2. [`02-nvl72-and-nvlink-switch-system.md`](02-nvl72-and-nvlink-switch-system.md) — NVLink Switch System at rack scale, GB200 NVL72, GH200 NVLink-C2C, scale-up vs. scale-out taxonomy.
3. [`03-pcie-lanes-switches-cxl.md`](03-pcie-lanes-switches-cxl.md) — PCIe Gen5 / Gen6 lane budget, PCIe switches (Broadcom PEX, Microchip Switchtec), ACS, and the CXL 3.x perspective.
4. [`04-gpudirect-rdma-and-p2p.md`](04-gpudirect-rdma-and-p2p.md) — the five-point GPUDirect RDMA contract, verification with `nvbandwidth` and `perftest`, interpretation against the ceiling.
5. [`05-amd-infinity-fabric-and-mi300x.md`](05-amd-infinity-fabric-and-mi300x.md) — AMD Infinity Fabric and MI300X topology as the second-vendor compare-point; RCCL-specific implications.
6. [`06-deferral-contract-with-ai-infra-performance.md`](06-deferral-contract-with-ai-infra-performance.md) — the boundary with `ai-infra-performance` (peer, level 35); the clean handoff script.

## Exercises

- [`exercise-01-nvlink-and-nvswitch-topology-drill.md`](exercises/exercise-01-nvlink-and-nvswitch-topology-drill.md) — one-page HGX baseboard topology read with a worked AllReduce budget.
- [`exercise-02-nvl72-rack-scale-fabric-read.md`](exercises/exercise-02-nvl72-rack-scale-fabric-read.md) — one-page NVL72 rack-scale fabric read with three design-review answers.
- [`exercise-03-pcie-gen5-gen6-lane-budget.md`](exercises/exercise-03-pcie-gen5-gen6-lane-budget.md) — lane-budget worksheet for an AI-server BOM, with the GPU-to-NIC audit.
- [`exercise-04-gpudirect-rdma-verification-with-nvbandwidth-and-perftest.md`](exercises/exercise-04-gpudirect-rdma-verification-with-nvbandwidth-and-perftest.md) — full GPUDirect RDMA verification on a node pair; acceptance report.
- [`exercise-05-amd-infinity-fabric-compare-point.md`](exercises/exercise-05-amd-infinity-fabric-compare-point.md) — side-by-side NVIDIA / AMD intra-node fabric memo for a dual-sourcing decision.

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references for the chapters and exercises.

## How to work through it

Suggested path (14 hours):

1. **Hours 1–3.** Read Chapters 1 and 2. Do `exercise-01`.
2. **Hours 4–6.** Do `exercise-02` (NVL72 read). Then start Chapter 3.
3. **Hours 7–9.** Finish Chapter 3. Do `exercise-03` (PCIe lane budget).
4. **Hours 10–13.** Read Chapter 4. Do `exercise-04` (GPUDirect verification) — this is the longest exercise and needs a live node pair. If you do not have hardware, plan a cloud instance window now.
5. **Hour 14.** Read Chapters 5 and 6. Do `exercise-05` if time permits; otherwise queue it for the weekend.

If you finish early, start reading [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) or [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — the inter-node fabric slice is next.

## What comes next

- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — the inter-node IB fabric deep-dive. GPUDirect RDMA from Chapter 4 is the plumbing that feeds it.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — the Ethernet-side deep-dive.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL / RCCL / MSCCL at depth. Chapter 1's P2P budget and Chapter 6's handoff contract are the bridge into this module.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — rail-optimised topology; Chapter 3's PCIe Pattern B is the physical foundation.
