# exercise-06: nccl-tests Sweep and Divergence Spotter

**Estimated effort:** 3 hours

## Objective

Produce a **baseline sweep** across all six nccl-tests collectives, at four rank counts, over the full message-size range. Compute efficiency vs. theoretical ceiling at each (collective × size × N) and identify the first divergence from expected. Commit the baseline as a versioned artefact that a future regression test can diff against.

End state: your cluster has a known-good measurement baseline committed to source control, with a defensible story at every message size for why the number is what it is.

## Prerequisites

- Chapter `07-nccl-tests-sweep-and-divergence.md`.
- [nccl-tests](https://github.com/NVIDIA/nccl-tests) built and runnable on a cluster.
- Chapter `03-nccl-tuning-env-vars.md` and your refactored baseline from `exercise-02`.
- Access to the hardware spec sheets (NIC rate, NVLink generation, SHARP availability).

## Problem statement

Your cluster is in pre-qualification. The ask: "Give me a baseline sweep that I can store, hand to the ML team as 'this is the throughput you should expect,' and compare future deployments against. And tell me if there's anything surprising in it."

Deliver a full baseline + divergence report.

## Requirements

### 1. The sweep itself

Run `nccl-tests` across the full grid:

- **Collectives:** `all_reduce_perf`, `all_gather_perf`, `reduce_scatter_perf`, `broadcast_perf`, `sendrecv_perf`, `alltoall_perf`.
- **Rank counts:** 8 (one node), 64 (one rail group, if applicable), 256, up-to-full-cluster (ideally 1024).
- **Message sizes:** 8 B to 1 GiB, factor-of-2 (`-b 8 -e 1G -f 2`).
- **Iterations:** 20 per size (`-n 20 -w 5`) — enough for median-based noise reduction.
- **Dtype:** bf16 (float32 as a side comparison at a subset of sizes).
- Run with your production NCCL env baseline (from exercise-02).

Produce one output file per `(collective, N)` run.

### 2. The theoretical ceiling table

For your cluster, document the theoretical busbw ceiling for each combination of (NVLink generation, NIC rate, SHARP engagement). Cite spec sheets. Include at minimum:

- Intra-node NVLink-based ceiling (NVLink 4 or 5 generation).
- Inter-node NIC-based ceiling (per-port and aggregate).
- SHARP-engaged ceiling for AllReduce / Broadcast / Reduce (collectives SHARP supports).

### 3. The efficiency grid

For each cell `(collective, size, N)`, compute **efficiency = measured busbw / theoretical ceiling**. Target: >80 % in the bandwidth-bound regime, >50 % in the latency-bound regime.

Present as a matrix per collective. Highlight cells below target.

### 4. The divergence report

Walk through the grid and identify at least **three divergence patterns** (from Chapter 7's five patterns: shelf at a size, premature plateau, small-message spike, N-dependent divergence, asymmetric latency).

For each divergence identified:

- Which cell(s) show the divergence.
- Which of Chapter 7's patterns best describes it.
- Your hypothesis for root cause.
- A follow-up measurement or env-var tweak that would confirm / fix.

If your cluster is well-tuned and genuinely has no divergence, document that explicitly and cite an upstream published sweep showing the same message-size shapes (to confirm your baseline matches NVIDIA's own reference).

### 5. The versioned artefact

Commit the baseline in a form that a future script can diff against:

- `baseline-<date>.csv` — one row per `(collective, N, size)`: `collective,N,size,algbw,busbw,efficiency`.
- `baseline-metadata.yaml` — `nccl_version`, `cluster_id`, `date`, `operator`, `env_config_sha`, `hardware_description`.
- `regression-script.sh` — runs a canonical subset of the sweep and compares against `baseline-<date>.csv`, exits non-zero on >5 % busbw regression at any size.

### 6. The "handoff" page

A `handoff-to-ml-team.md` with:

- The big-tensor AllReduce busbw at 1 GiB, N=1024.
- The small-tensor AllReduce latency at 8 KiB, N=1024.
- The AllGather and ReduceScatter numbers at the sizes FSDP typically uses.
- The AllToAll numbers at the sizes MoE typically uses.
- Stated as "these are the collective-bandwidth numbers your workload can expect; if your workload is >15 % below any of these, call me."

## Starter guidance

- Set `NCCL_DEBUG=INFO` and keep the log alongside the busbw output. The algorithm NCCL picked at each size is part of the baseline.
- Run each (collective, N) combination three times; keep the median (nccl-tests already reports median over iterations within a run).
- The theoretical NVLink ceiling for H100 HGX NVLink 4 is 450 GB/s per direction per GPU; for NVL72 GB200 NVLink 5 is 900 GB/s per direction. Cite the NVIDIA DGX / NVL72 datasheet.
- For NDR ConnectX-7, the per-port application-level BW is ~48 GB/s after FEC + framing per direction.
- With 8 NICs per host, aggregate inter-node is ~384 GB/s per direction. Ring AllReduce busbw at bandwidth-bound regime should approach this.
- With SHARP engaged (CollNet or NVLSTree spanning IB), expect busbw to *exceed* the Ring ceiling. Chapter 7 explains why.
- If a specific (collective, N, size) cell is clearly broken (e.g., below 10 % efficiency), diagnose per Chapter 4 before continuing the sweep. Don't commit a broken baseline.

## Acceptance criteria

You pass if **all** of:

- [ ] Full sweep across 6 collectives × 4 rank counts × ~27 message sizes (bf16).
- [ ] Theoretical ceiling table with cited spec sheets.
- [ ] Efficiency grid per collective with cells below target highlighted.
- [ ] At least 3 divergences identified with pattern classification, hypothesis, and follow-up measurement.
- [ ] `baseline-<date>.csv` with the required columns.
- [ ] `baseline-metadata.yaml` with the required metadata fields.
- [ ] `regression-script.sh` that actually runs and exits non-zero on a synthetic >5% regression (test it).
- [ ] `handoff-to-ml-team.md` with the headline numbers formatted for a non-NCCL-expert audience.

## Stretch goals

- **Longitudinal.** Run the sweep weekly for four weeks. Plot busbw-at-16-MiB-AllReduce over time. Did it drift? Any correlation with switch firmware, NCCL version, driver updates? This becomes a cluster-health signal.
- **Overlap measurement.** Modify the nccl-tests script to launch a compute kernel on a different stream *during* the collective. Measure the achieved overlap vs. the isolated collective time and the isolated compute time. The compute-only + collective-only ≤ measured-overlapped ≤ compute+collective. Where in that range does your cluster land? Hand this measurement to the training-pipeline-engineer peer.
- **Protocol sensitivity.** Repeat the AllReduce sweep with `NCCL_PROTO=Simple`, `=LL`, `=LL128` forced. Table the busbw at 1 KiB, 64 KiB, 16 MiB. Which protocol wins at which size on your hardware? Does it match NCCL's automatic pick?
- **The two-tier test.** Run the sweep twice: once with the production baseline env, once with your "known bad" config (e.g., `NCCL_IB_DISABLE=1`). Show the busbw cliff. This is the number you quote when someone asks "why do we care about env tuning?"
- **Tail-latency sweep.** Instead of the median busbw nccl-tests reports, instrument it to produce p50/p95/p99 of individual iteration times. A tail-heavy distribution on a specific size is a real finding. Submit a patch upstream if it's useful.
- **Multi-communicator sweep.** Modify the harness to run two concurrent AllReduces in two sub-communicators (e.g., simulating TP + DP). Does the achieved per-communicator busbw match? Or does one starve the other? This is the "multi-communicator contention" caveat from Chapter 7 made concrete.

## Submission format

Commit to `mod-105/exercise-06/`:

- `sweep-output/` — one file per `(collective, N)` run with full `NCCL_DEBUG=INFO` log.
- `baseline-<date>.csv` — the structured baseline.
- `baseline-metadata.yaml`.
- `theoretical-ceilings.md` — table with citations.
- `efficiency-grid/` — one per collective.
- `divergence-report.md` — the three+ divergences and follow-ups.
- `regression-script.sh` — the regression check.
- `handoff-to-ml-team.md`.
- `README.md` with how to reproduce the sweep (stretch).
