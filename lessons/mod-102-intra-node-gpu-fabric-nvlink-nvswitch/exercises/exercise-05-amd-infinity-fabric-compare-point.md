# exercise-05: AMD Infinity Fabric Compare-Point

**Estimated effort:** 2 hours

## Objective

Produce a **side-by-side NVIDIA / AMD intra-node fabric read**: one HGX-H100 (or HGX-B200) baseboard next to one MI300X 8-GPU UBB. Cover the topology, the per-GPU and per-pair bandwidth budgets, the GPUDirect / ROCm-RDMA paths, and the RCCL-specific collective implications. Produce a short memo that answers a dual-sourcing decision honestly — including which workloads favour which vendor and which do not have a clean compare-point today.

By the end you should be able to be dropped into a vendor selection meeting and speak to the fabric layer without confusion between NVLink, NVSwitch, xGMI, Infinity Fabric, and ACS.

## Prerequisites

- Chapter `01-nvlink-and-nvswitch-topology.md` and `05-amd-infinity-fabric-and-mi300x.md`.
- Access to AMD's primary docs: [AMD Instinct MI300X product page](https://www.amd.com/en/products/accelerators/instinct/mi300/mi300x.html), the [ROCm documentation](https://rocm.docs.amd.com/), and the [RCCL project](https://github.com/ROCm/rccl).
- NVIDIA primary docs (already in use from previous exercises).

## Problem statement

A procurement meeting is on the calendar. Your director has a budget for roughly 2048 GPUs and is considering splitting it between an HGX-H100 build and an MI300X build. She asks the AI Network Engineer (you) to produce a one-page "intra-node fabric compare-point" memo — not a procurement recommendation, but an honest side-by-side so the procurement team can factor the fabric view into the decision.

She is explicit: she wants the fabric story, not the training-perf story. The training-perf comparison is separately assigned to the `ai-infra-performance` peer.

## Requirements

Your deliverable is **a two-column memo** (or two side-by-side tables, with a short prose section). Scope:

### 1. The side-by-side topology table

| Attribute | HGX-H100 | MI300X UBB |
|---|---|---|
| GPUs per baseboard | 8 | 8 |
| Intra-baseboard interconnect | NVSwitch-3 mesh (4 ASICs) | Full mesh over xGMI (no switch) |
| Per-GPU interconnect, bidirectional | 900 GB/s | ~896 GB/s |
| Per-GPU ring-neighbour bandwidth, each direction | | |
| HBM per GPU | 80 GB HBM3 | 192 GB HBM3 |
| PCIe host interface per GPU | Gen5 x16 | Gen5 x16 |
| In-switch SHARP / NVLS equivalent | Yes (NVLS on NVLink Switch System) | No equivalent today |
| Rack-scale scale-up domain (shipping 2026) | NVL72 — 72 GPUs | No shipping counterpart today |

Fill the "per-GPU ring-neighbour bandwidth" row carefully — this is the number that makes the topology comparison honest. On NVSwitch the per-pair bandwidth is the full per-GPU unidirectional NVLink number (switch routes it); on the MI300X mesh the per-pair bandwidth is one-link bandwidth (128 GB/s bidirectional, so 64 GB/s one direction).

### 2. The GPUDirect / ROCm-RDMA path table

| Item | NVIDIA | AMD |
|---|---|---|
| Kernel-side peer-memory module | `nvidia_peermem` | `amdp2p` (or `amdgpu` built-in) |
| Measurement tool (physical) | `nvbandwidth` | `rocm-bandwidth-test` |
| Measurement tool (RDMA) | `perftest --use_cuda` | `perftest --use_rocm` |
| ACS / IOMMU disciplines | Same | Same |
| PCIe-switch wiring (Pattern B) | Same | Same |

### 3. The RCCL vs. NCCL table

| Knob / behaviour | NCCL | RCCL |
|---|---|---|
| Env-var prefix | `NCCL_` | `RCCL_` (NCCL_ mostly supported) |
| Algorithm selection | Ring / Tree / NVLSTree / NVLS | Ring / Tree (no NVLS) |
| Topology detection | NVIDIA topology files | ROCm topology files (`rocm-smi --showtoponuma`) |
| Default algorithm bias | Favours NVLS on HGX-H100+ | Favours Tree / parallel rings on full-mesh UBB |

### 4. The prose memo

A short (300–500 word) section that answers three questions directly:

1. **At the same "8 GPUs per node" scope, which fabric is better for which workload?** Call out specifically: dense-training with large AllReduce (NVLS matters), MoE training with heavy all-to-all (mesh vs. switch), large-context inference that fits entirely in HBM on MI300X but not on H100.
2. **Where is there no clean compare-point today?** Rack-scale scale-up (NVL72 vs. nothing shipping on the AMD side) is the honest answer; say so.
3. **What should the procurement team not expect you to decide?** Fabric comparison is one input; the kernel stack, software maturity, operator familiarity, and total-cost-of-ownership are not yours. Draw the line explicitly.

## Starter guidance

- Keep the memo honest. Do not advocate for either vendor; produce a document that could be shown to either sales team without embarrassment.
- The per-pair ring-neighbour bandwidth row is the one most often mis-stated by procurement writers. Spend an extra minute on it.
- Avoid speculation on AMD's roadmap. If a comparable rack-scale product is announced but not shipping, say so in one sentence and move on.
- Avoid the temptation to pick winners on inference latency or training throughput. Those are kernel-and-engine answers, not fabric answers.

## Acceptance criteria

You pass if:

- [ ] The topology table is complete, with the per-pair ring-neighbour bandwidth row correct (not the per-GPU aggregate).
- [ ] The GPUDirect / ROCm-RDMA path table names the correct AMD counterparts.
- [ ] The RCCL vs. NCCL table lists at least four concrete differences.
- [ ] The prose memo answers all three questions directly, with at least one named workload type per answer.
- [ ] The "no compare-point today" callout for rack-scale scale-up is explicit.
- [ ] The memo could be handed to a non-fabric reader and read coherently without any additional context from you.

## Stretch goals

- **Rail-optimised wiring sketch.** Draw the 8-GPU, 8-NIC wiring for both HGX-H100 and MI300X UBB using Pattern B from Chapter 3. Are they structurally identical, or do the PCIe-switch / root-complex boundaries differ? Call out one place where a dual-source operator would want to standardise the chassis BOM to simplify operations.
- **Workload micro-benchmarks.** Describe the exact `nccl-tests` / `rccl-tests` command pair you would run to produce an apples-to-apples busbw comparison at tensor sizes 1 MiB, 16 MiB, 256 MiB, and 1 GiB on a 16-GPU pair. Do not run them (that is a `mod-112` exercise); just specify them.
- **Talk track for the vendor-engagement peer.** `mod-113` owns the cross-functional vendor-engagement story. Add a short list of three questions you would like AMD's fabric team to answer on their next roadmap briefing (rack-scale scale-up, SHARP-equivalent, RCCL NVLS-equivalent). Keep it factual and non-leading.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-102/exercise-05/`:

- `README.md` — the memo with the three tables and the prose section.
- `sources.md` — URLs for every number and quote.
- Optional `wiring.{png,svg,mmd}` — the rail-optimised wiring sketch from the stretch goal.
