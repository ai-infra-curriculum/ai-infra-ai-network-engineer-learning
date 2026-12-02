# NVLink and NVSwitch — Reading the Intra-Node Fabric

The intra-node fabric is where a training job spends its densest bandwidth. Tensor-parallel partials, FSDP all-gathers of shards that live inside one node, and MoE expert-dispatch inside a single pod all ride NVLink before they ever touch InfiniBand or RoCE. If you cannot read an NVLink topology off a `nvidia-smi` dump, you cannot explain why an 8-GPU AllReduce finished in 60 µs on one node and 320 µs on another identical one.

This chapter builds the mental model: what NVLink actually is, what NVSwitch adds, how an 8-GPU HGX/DGX node is wired, and how to talk about the per-GPU bandwidth and latency budget a collective sees.

## Motivation: NVLink is a different fabric from the inter-node one, in kind

NVLink is not "a faster PCIe". It is a **GPU-to-GPU point-to-point link**, designed into the GPU die, with its own PHY (currently PAM-4 serdes), its own semantics (load/store, atomics, cache-coherent regions where supported), and its own topology primitives (NVSwitch crossbars and, at rack scale, the NVLink Switch System).

A single GPU-to-GPU NVLink4 "link" in Hopper is 25 GB/s **each direction**; a Hopper GPU has 18 of them, for an aggregate **900 GB/s bidirectional** (per [NVIDIA NVLink](https://www.nvidia.com/en-us/data-center/nvlink/)). A ConnectX-7 NIC running at NDR (400 Gb/s) delivers **50 GB/s per direction per NIC**. Even an 8-NIC H100 node — one NIC per GPU rail — gives the node 400 GB/s per direction of inter-node bandwidth. NVLink on **one** GPU is 2.25× that, and every GPU has its own 900 GB/s. The math is why the training-loop author tries to keep tensor-parallel and expert exchanges on NVLink: it is the only fabric in the box that can keep up with the compute.

Three implications you will keep returning to:

1. **The intra-node fabric sets the *ceiling* for intra-node parallelism.** If a tensor-parallel size of 8 does not finish its exchange in the time the kernel takes to run, step time is NVLink-bound. You can only fix this by picking a smaller TP group or a different algorithm — not by buying more Ethernet.
2. **NVLink and the inter-node fabric compose, not sum.** NCCL's hierarchical algorithms run an intra-node reduction on NVLink, then an inter-node reduction on IB/RoCE, then re-broadcasts. The slowest level wins; sizing the fast level too tight makes the slow level's win evaporate.
3. **NVLink is the *first* thing you read, every triage.** Before `ibdiagnet`, before UFM, before any switch-side pcap. If `nvidia-smi nvlink -s` or `nvidia-smi topo -m` shows a link in bad shape, nothing else matters.

## NVLink generations, at the bandwidth level you must memorise

NVLink has shipped on four major GPU generations as of 2026. Numbers below are per-GPU aggregates (not per-link), bidirectional, and reflect the data-center SKUs — not the PCIe-form-factor variants, which carry fewer links. Primary source for all four: [NVIDIA NVLink product page](https://www.nvidia.com/en-us/data-center/nvlink/).

| GPU generation | NVLink version | Links per GPU | Per-link, each direction | Per-GPU aggregate, bidirectional |
|---|---|---|---|---|
| V100 (Volta) | NVLink 2 | 6 | 25 GB/s | 300 GB/s |
| A100 (Ampere) | NVLink 3 | 12 | 25 GB/s | 600 GB/s |
| H100 / H200 (Hopper) | NVLink 4 | 18 | 25 GB/s | 900 GB/s |
| B100 / B200 / GB200 (Blackwell) | NVLink 5 | 18 | 50 GB/s | 1,800 GB/s (1.8 TB/s) |

Two consequences of this table:

- **NVLink bandwidth doubles roughly each generation.** PCIe does not double each generation (Gen4→Gen5 was a double; Gen5→Gen6 is another double, but the lane count per socket does not grow in lockstep). The NVLink / PCIe ratio grows wider every cycle — Chapter 3 picks that thread up.
- **"NVLink bandwidth" is not one number.** A collective's practical throughput is per-pair (how many links connect *these two* GPUs), per-direction (reduce/scatter is often asymmetric in bytes), and bounded by the NVSwitch fabric between the two GPUs. `nvidia-smi nvlink -c` prints the per-link capabilities; `nvidia-smi topo -m` prints the connectivity matrix.

## NVSwitch — the on-board crossbar

NVLink by itself gives you **point-to-point** connectivity. With 8 GPUs and 18 NVLinks per GPU, a direct full-mesh would need each GPU to dedicate 7 of its 18 links to peers — losing more than a third of its link budget to wiring, and still giving each pair only a slice of one GPU's NVLinks.

**NVSwitch** is the fix. It is a dedicated NVLink crossbar ASIC that sits on the HGX/DGX baseboard. Each GPU connects *all* 18 of its NVLinks into the NVSwitch mesh; the switch provides full all-to-all between any two GPUs at the GPU's full NVLink bandwidth. This is the physical substrate under `nvidia-smi topo -m` showing `NV18` between every pair on an HGX-H100.

NVSwitch has shipped on four generations:

| NVSwitch generation | GPU generation | Per-switch NVLink ports | DGX/HGX topology |
|---|---|---|---|
| NVSwitch 1 | V100 (DGX-2) | 18 NVLink2 ports | 12 switches / 16 GPUs — first all-to-all NVLink box |
| NVSwitch 2 | A100 (HGX-A100) | 36 NVLink3 ports | 6 switches / 8 GPUs |
| NVSwitch 3 | H100 (HGX-H100) | 64 NVLink4 ports | 4 switches / 8 GPUs |
| NVSwitch 4 | Blackwell (HGX-B200, GB200) | 144 NVLink5 ports | 2 switches / 8 GPUs on HGX-B200; rack-scale on NVL72 (Chapter 2) |

(Port counts per NVIDIA product briefs; see [NVIDIA NVLink / NVSwitch](https://www.nvidia.com/en-us/data-center/nvlink/) and the DGX architecture references in `resources.md`.)

In an **HGX-H100** baseboard — the building block of every H100 DGX, every H100 OEM AI server, and every H100 cloud instance — there are **4 NVSwitch-3 ASICs** and 8 GPUs. Each GPU splits its 18 NVLinks across the 4 switches (so each GPU-to-switch bundle carries a share of the 900 GB/s), and the switches are fully meshed to each other. The result: every GPU sees every other GPU at the full 900 GB/s bidirectional, with no oversubscription inside the 8-GPU domain.

An **HGX-B200** baseboard uses **2 NVSwitch-4 ASICs** and 8 GPUs; each GPU's 18 NVLink-5 lanes split across the two switches, delivering 1.8 TB/s bidirectional any-to-any inside the 8-GPU domain.

### What this looks like on the box

On any HGX-class node, `nvidia-smi topo -m` prints the connectivity matrix. On HGX-H100 you should see `NV18` between every pair of GPUs (18 NVLink4 links between every pair, through the NVSwitch mesh). On HGX-B200 you should see `NV18` using NVLink-5. Anything *less* than `NV18` between two GPUs on an HGX baseboard means a link is down or the GPU driver is reporting degraded NVLink — treat it as a P1 hardware issue.

```text
# Representative output on HGX-H100 — eight GPUs, full NVSwitch mesh.
$ nvidia-smi topo -m
     GPU0 GPU1 GPU2 GPU3 GPU4 GPU5 GPU6 GPU7  CPU Affinity  NUMA Affinity
GPU0  X   NV18 NV18 NV18 NV18 NV18 NV18 NV18  0-47           0
GPU1  NV18 X   NV18 NV18 NV18 NV18 NV18 NV18  0-47           0
...
GPU7  NV18 NV18 NV18 NV18 NV18 NV18 NV18 X    48-95          1
```

On a **PCIe-form-factor H100** (no HGX baseboard), the matrix instead shows `PIX` or `PHB` between GPUs — PCIe peer-to-peer through the same switch or host bridge. There is no NVSwitch; two of these cards can pair over an **NVLink bridge** (an off-board short link), but the 8-way all-to-all does not exist. Collectives on a PCIe-H100 box are PCIe-bound, not NVLink-bound. If someone says "we got H100s" and your collective perf looks wrong, confirm which form factor they bought.

## The P2P bandwidth and latency budget — how to reason about it

When an engineer asks "what bandwidth does my AllReduce get?", the honest answer is a budget calculation, not a single number. Four things set the ceiling:

1. **The per-GPU NVLink aggregate** — 900 GB/s on H100, 1.8 TB/s on Blackwell. This is the ceiling if the collective can drive the full link width.
2. **The collective's algorithm** — a ring AllReduce on 8 GPUs sends *roughly* `2 × (N-1)/N × S` bytes per GPU for a tensor of S bytes (`N` being the ring size). On 8 GPUs that is `~1.75 S`. NVLS (NVLink SHARP, the in-NVSwitch reduction introduced on Hopper) can collapse the data-plane bytes further — Chapter 5 of `mod-105` is the full picture, but for sizing purposes a 2× difference between ring and NVLS at the same tensor size is realistic.
3. **Message size and launch overhead.** A sub-microsecond NCCL call still carries kernel-launch overhead and chunking boundaries. Below ~1 MB the per-GPU throughput falls off a cliff; above ~16 MB it plateaus near the ceiling.
4. **The NVSwitch congestion state.** An all-to-all pattern (MoE dispatch, pipeline-parallel send/recv across differently-mapped peers) uses *all* switch ports at once; a pair-wise exchange uses two. These will saturate different parts of the switch and expose different peak throughputs.

Latency has a separate budget:

- **NVLink link hop:** sub-µs — single-digit hundreds of nanoseconds per hop at the HW level. For AllReduce purposes, treat an 8-GPU intra-node ring as having "near-zero" per-hop latency compared to the inter-node fabric's low-single-digit microseconds.
- **Software overhead:** NCCL kernel launch, `ncclGroupStart/End` boundaries, stream synchronisation. On small tensors this dominates physical link latency by an order of magnitude. If `nccl-tests` `all_reduce_perf` shows small-tensor latency in the tens of microseconds, that is normal and is almost entirely software.

### A worked budget — one TP=8 AllReduce on HGX-H100

A 1 GiB `bfloat16` tensor (`S = 1,073,741,824 bytes`) going through a ring AllReduce on 8 H100 GPUs:

- **Algorithmic bytes per GPU:** `2 × 7/8 × 1 GiB ≈ 1.75 GiB` of NVLink traffic per GPU.
- **Per-GPU ceiling:** 900 GB/s bidirectional — but only one direction is being used for a given phase of the ring, so the *unidirectional* NVLink number is the relevant cap: 450 GB/s per direction.
- **Theoretical floor on wall-clock:** `1.75 GiB / 450 GB/s ≈ 3.9 ms` for the pure link time.
- **Reality:** `nccl-tests` reports an `algbw` closer to 300–380 GB/s for a tensor this size on H100 — within a factor of two of the ceiling. The gap is kernel occupancy, chunking, and NVSwitch-mesh contention.

This is the shape of every intra-node reasoning exercise. You do **not** try to defend the physical ceiling; you make sure the number you measured is within a factor of two of the ceiling, and you understand exactly which factors ate the rest. Chapter 05 of `mod-105` is where the collective-side depth lives; this module teaches you to read the fabric side of the equation.

## How to read a topology, operationally

Three commands are enough for 90 % of intra-node reading:

1. **`nvidia-smi topo -m`** — the connectivity matrix. `NV18` means 18 NVLink links between the pair (a healthy HGX-H100 / HGX-B200). `PIX` / `PHB` / `NODE` / `SYS` are PCIe fallbacks — if you see these on an HGX-class node between two GPUs, a link is down.
2. **`nvidia-smi nvlink -s`** — link status, per link, per GPU. Reports whether each individual NVLink is active and at what speed. In triage this is where you find the single degraded link that caused last night's AllReduce regression.
3. **`nvidia-smi nvlink -gt d` / `-gt p`** — traffic / packet counters. For a steady-state training job you can read these before and after a benchmark window to confirm that the intra-node traffic went where you expected.

Cross-reference with [`nvbandwidth`](https://github.com/NVIDIA/nvbandwidth) (Chapter 4, Exercise 04) to actually measure what the link is delivering, not just what the kernel says it can. The counter being present does not prove the link is healthy; the measurement does.

## What belongs here vs. what belongs in `mod-105` / `ai-infra-performance`

- **Here (`mod-102`).** Which GPUs talk to which, through what hardware, at what bandwidth ceiling. Reading the topology; measuring the physical link; sizing the collective's budget from it. Triage-depth on an underperforming NVLink.
- **In `mod-105`.** Which algorithm NCCL / RCCL / MSCCL picks, how NVLS / SHARP changes the byte count, how `NCCL_ALGO` / `NCCL_PROTO` / chunk-size tuning changes the exposed throughput, how to pick between ring / tree / NVLS at a given tensor size.
- **In `ai-infra-performance` (peer, level 35).** Kernel-level compute-communication overlap; `cudaStream` and `ncclGroup` scheduling; NSight-Compute profiling of the kernel that emitted the collective. If the profile shows "the kernel is bound by NVLink", *that answer* is `ai-infra-performance`'s to interpret at depth — your job is to confirm the fabric is healthy and sized correctly.

Hold this boundary. Every NCCL-hang post-mortem lives at the seam.

## Summary

- NVLink is a point-to-point GPU-to-GPU link; NVSwitch is the on-board crossbar that promotes it to an all-to-all fabric inside 8-GPU HGX/DGX baseboards.
- Memorise the per-GPU aggregates: **A100 600 GB/s, H100 900 GB/s, Blackwell 1.8 TB/s** bidirectional.
- `nvidia-smi topo -m` is the first command you run. `NV18` between every pair on an HGX node is healthy; anything less is a hardware issue.
- The P2P budget is set by four things — per-GPU link aggregate, collective algorithm, message size, switch congestion. A measured `algbw` within a factor of two of the ceiling is normal; further than that is a bug.
- Chapter 2 extends this picture to the rack — NVLink Switch System on GB200 NVL72 and the GH200 NVLink-C2C — where "intra-node" becomes "intra-rack".
