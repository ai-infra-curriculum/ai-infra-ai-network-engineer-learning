# End-to-End Burn-In — OSU, MLPerf, HPL / HPL-MxP, HPCG

The lower tiers have measured component-by-component and layer-by-layer. The end-to-end tier closes the envelope: it runs industry-standard workloads with public reference numbers against the same pod, and the outcome is a number you can cite in the sign-off packet, in a vendor engagement, and in a regulator-facing filing. The tools are not bespoke: OSU microbenchmarks (MPI-level collective and point-to-point), MLPerf Training (industry's reference model suite), MLPerf HPC (HPC-flavoured variants), HPL and HPL-MxP (dense linear algebra), HPCG (sparse). Each exercises the pod differently and each catches a failure class the others miss.

This chapter is about choosing the right subset for burn-in, running them within their published rules, and reading the result against the right baseline.

Primary references:

- OSU Micro-Benchmarks (OMB) — [mvapich.cse.ohio-state.edu/benchmarks](https://mvapich.cse.ohio-state.edu/benchmarks/). The MPI microbench suite; `osu_bibw`, `osu_allreduce`, `osu_latency`, and others.
- MLCommons, *MLPerf Training Rules* — [github.com/mlcommons/training_policies](https://github.com/mlcommons/training_policies). Closed / open / preview divisions; time-to-train metric; round rules.
- MLCommons, *MLPerf HPC Rules* — [github.com/mlcommons/hpc_policies](https://github.com/mlcommons/hpc_policies). HPC-oriented models (CosmoFlow, DeepCAM, OpenCatalyst); strong-scaling and weak-scaling.
- MLCommons, *MLPerf Training reference implementations* — [github.com/mlcommons/training](https://github.com/mlcommons/training).
- MLCommons, *MLPerf Training results* — [mlcommons.org/en/training-normal](https://mlcommons.org/en/training-normal/). Reference numbers to compare against.
- *High Performance Linpack (HPL)* — [netlib.org/benchmark/hpl](https://www.netlib.org/benchmark/hpl/). Classic Top500 benchmark.
- *HPL-MxP* (formerly HPL-AI) — [hpl-mxp.org](https://hpl-mxp.org/). Mixed-precision Linpack; much higher FLOPS than HPL on tensor-core hardware.
- *HPCG Benchmark* — [hpcg-benchmark.org](https://www.hpcg-benchmark.org/). Sparse-matrix benchmark complementing HPL.
- NVIDIA, *NGC containers for HPC benchmarks* — [ngc.nvidia.com](https://ngc.nvidia.com/). Pre-built HPL / HPCG containers.

## What the end-to-end tier adds

Everything up to this point measured the *fabric* or the *collective*. The end-to-end tier adds three things a lower tier cannot:

1. **Realistic traffic shape.** MLPerf training's traffic is not pure AllReduce; it is AllReduce + AllGather + ReduceScatter + storage I/O + checkpoint restore + sparse gather / scatter. The shape of the real workload surfaces bottlenecks that a single-collective sweep cannot.
2. **Published reference baseline.** For HPL, HPL-MxP, HPCG, MLPerf: there are published numbers for hardware similar to yours. The burn-in produces a number comparable to the external baseline. "Our pod achieved X; the reference pod achieved X×0.98" is a statement that survives external review.
3. **Integrating the storage path.** Training reads datasets; MLPerf runs include dataset I/O (sometimes via a pre-cached shard, sometimes streaming). HPL and HPCG do not exercise storage but their restart / checkpoint semantics do. The storage fabric is on the critical path and the end-to-end tier is the first place it is measured in-situ.

A pod that passes tiers 1–3 but fails end-to-end has *always* produced the failure in one of two places: the storage path (unmeasured below), or the long-duration-correctness envelope (unmeasured in short sweeps). Both are catchable here.

## OSU Microbenchmarks — the MPI floor

OSU's benchmark suite tests MPI primitives. It sits one layer above `perftest` and one below `nccl-tests`. The point: validate that the MPI stack (Open MPI / MPICH, PMIx bootstrap, UCX transport) is operational and that MPI collectives match the hardware-expected floor.

Representative binaries:

- `osu_bw` — one-way bandwidth (MPI Send / Recv).
- `osu_bibw` — bidirectional bandwidth.
- `osu_latency` — half-round-trip latency.
- `osu_allreduce` — MPI AllReduce latency.
- `osu_alltoall` — MPI AllToAll; important for sparse / MoE patterns.
- `osu_multi_lat` — concurrent pair latencies.

The canonical invocation for an operator:

```
mpirun -n 2 -N 1 --bind-to none \
  -x UCX_TLS=rc,cuda_copy,cuda_ipc \
  -x UCX_NET_DEVICES=mlx5_3:1 \
  ./osu_bibw
```

What you are looking for is not a *qualification* number — that is `perftest`'s job — but a *consistency* check: OSU reports a number within a predictable fraction (typically ~90–95%) of `perftest`. A large gap means the MPI stack has overhead that will hurt MLPerf and that is worth closing before the cluster-wide runs begin.

OSU is also the place to catch a UCX / Open MPI version mismatch. A well-configured stack produces consistent OSU numbers; a stack with an old UCX against a new NCCL produces OSU numbers that oscillate run-to-run.

### Where OSU slots into the burn-in

Not every pod runs OSU in burn-in; some operators skip it on the theory that NCCL does not use MPI collectives. On AI pods the counter-argument is: HPL, HPCG, and some MLPerf HPC models *do* use MPI, and if MPI is not calibrated on the pod, those runs will produce numbers you cannot explain. Run OSU as a short (30 min) sanity sweep before the Tier 4 heavy tests.

## MLPerf Training — the industry reference

MLPerf Training is the industry standard for training-time benchmarks. It defines a set of reference models (ResNet-50, BERT-large, RNN-T, SSD, Mask R-CNN, DLRM, 3D U-Net, stable diffusion, GPT-3-style LLMs, etc.; the exact list evolves per round) with a reference dataset, a target metric (e.g., top-1 accuracy, BLEU), and a rule set. A valid MLPerf Training run reports *time-to-train* — the wall-clock time from first iteration to the iteration where the quality metric crosses the target.

### Versions and rounds

MLPerf runs in *rounds* (the current round at authoring time will dominate the comparable results). Each round pins model versions, dataset versions, and allowed implementation freedoms. Running "MLPerf" without saying which round means nothing; the burn-in protocol must pin the round.

### Closed vs open vs preview divisions

- **Closed** — algorithmic changes forbidden; every participant runs the same model. Numbers are directly comparable.
- **Open** — algorithmic changes allowed; numbers are for showcase, not for apples-to-apples comparison.
- **Preview** — hardware not generally available at submission time; comes after a round's close.

For burn-in, **closed division** is what you want. The target: you want to know whether your pod can produce the time-to-train that the reference pod produced on the same hardware generation. Closed is the only comparison that is meaningful.

### Reference implementations

MLCommons publishes reference implementations in `github.com/mlcommons/training`. These are the baseline; vendors ship optimised stacks (NVIDIA's are in `github.com/NVIDIA/DeepLearningExamples` or in NGC containers; ROCm equivalents exist). For burn-in, the vendor's optimised stack is what you run: you want the number your users will actually hit.

### The burn-in run — not a submission

You are not submitting. You are measuring. The practical shape:

- **Pick one or two models relevant to your workloads.** For an LLM-focused pod: the GPT-3 or GPT-J model from the current round. For a vision-plus-LLM pod: add ResNet-50 or stable diffusion.
- **Run the first full epoch.** Not time-to-train (that could take days); the first-epoch step time is sufficient to identify fabric regressions. Measure per-step wall-clock, ideally with the NSight Systems / torch profiler.
- **Compare against the vendor's reference pod number for that round, at the same scale.** The difference is your pod's overhead.

A pod at or within 5% of the reference pod number passes. A 10–20% gap is diagnostic: either fabric (go back to Tier 3), storage (check dataset read bandwidth), or scheduler overhead (check job start time, env plumbing).

### MLPerf HPC — the scientific variant

MLPerf HPC covers scientific-ML workloads: CosmoFlow (cosmology), DeepCAM (climate), OpenCatalyst (chemistry). The shapes are different from mainstream MLPerf Training: smaller models, higher I/O ratio, more mixed-precision sensitivity. Run MLPerf HPC on pods intended for mixed science / AI use; skip for pure LLM pods where the workload shape is not representative.

MLPerf HPC's rule set includes both **strong-scaling** (fixed problem, more compute) and **weak-scaling** (grow problem with compute); the strong-scaling result stresses the fabric.

### What MLPerf catches that Tier 3 does not

- **Dataset I/O regressions.** A storage fabric with marginal bandwidth is invisible to `nccl-tests` and `perftest`; MLPerf step time will stall every N steps as the next shard is fetched.
- **Framework-level overheads.** CUDA context initialisation at scale, `torch.distributed.init_process_group` hangs, NVIDIA Data Loader (DALI) pipeline stalls — surfaces during MLPerf, nowhere else.
- **Long-duration correctness.** A first-epoch run is still an hour at pod scale; a soft fault that corrupts one gradient every N minutes will produce a diverging loss curve. The loss curve is the signal.

### What MLPerf does *not* catch

- **A fabric problem that only shows under a different collective shape.** MLPerf's traffic is characteristic but not exhaustive; Tier 3's SendRecv sweep still matters.
- **Non-GPU hostss.** Storage nodes, head nodes, scheduler hosts; MLPerf exercises GPUs and their rails but does not stress the management-plane VLAN.

## HPL and HPL-MxP — the compute ceiling

HPL (High Performance Linpack) solves a dense linear system via LU decomposition. It is the Top500 benchmark. HPL-MxP is a mixed-precision version (originally HPL-AI) that uses FP16 / BF16 / TF32 for the bulk of the work with a double-precision refinement; on tensor-core hardware HPL-MxP delivers roughly an order-of-magnitude higher reported FLOPS than HPL.

### Why both

- **HPL** measures sustained double-precision FP64 throughput. For AI pods HPL is less representative but more comparable to other installations.
- **HPL-MxP** measures mixed-precision throughput — the actual "AI-flavoured" compute metric. On an H100 cluster HPL-MxP is the number that reflects what your training will see.

Run both. HPL is the historical reference; HPL-MxP is the AI-relevant number.

### Rules and reference

- Problem size (`N`) is chosen to fill memory: `N ≈ sqrt(mem × NP × 0.8 / 8)` for FP64 HPL. The problem fills about 80% of total memory.
- Process grid (`P × Q`) should be "squarish": `P ≤ Q`, `P ≈ sqrt(ranks)`.
- Block size (`NB`) is tuned per architecture; NVIDIA publishes guidance in the NGC HPL container.

The vendor's NGC HPL container ships with reference parameters and tuning scripts. Use the vendor's container; do not try to tune HPL from scratch for burn-in unless you are going for a Top500 submission.

### What HPL tells you

- **Compute floor.** Is the GPU/CPU achieving its rated FP64 (HPL) or mixed-precision (HPL-MxP) rate?
- **Inter-node communication floor.** HPL's panel broadcast and factorisation exercise AllReduce-equivalent patterns; a fabric regression shows in HPL efficiency.
- **Memory bandwidth floor.** HPL is somewhat memory-bandwidth sensitive; a slow memory subsystem on one host shows as a lower HPL efficiency.

An HPL efficiency < 80% of vendor claim is diagnostic: either compute (check `nvidia-smi dmon` for thermal throttling), memory (check `nvidia-smi` memory ECC), or fabric (check Tier 3 busbw at the message sizes HPL uses).

### HPCG — the sparse complement

HPCG (High Performance Conjugate Gradient) solves sparse systems. It stresses *bandwidth-limited* code paths, especially memory bandwidth and the fabric at small-to-medium messages. Where HPL is compute-bound, HPCG is memory-bound; the two complement each other.

HPCG numbers are typically ~1–5% of HPL numbers on the same hardware (HPCG's achievable fraction of peak is much lower than HPL's). The absolute number matters less than the fabric-side efficiency: HPCG spends a lot of time in its sparse-matrix-vector-multiply exchange, which is a small-message AllToAll pattern. A fabric with poor small-message performance (bad knee in Tier 2) will produce a poor HPCG result.

### Rules and reference

The HPCG problem size is defined in `hpcg.dat` as `nx × ny × nz` per process; the benchmark picks values that take ~10 minutes total runtime (vendor-tuned containers pick defaults).

## The integrating result — one number per benchmark

The Tier 4 sign-off adds one row per benchmark to the results schema:

```yaml
tier: 4
started: 2026-12-02T10:00:00Z
ended:   2026-12-03T22:00:00Z
runs:
  - benchmark: osu
    tool_version: 7.4
    duration_min: 30
    nodes: 2
    signal:
      osu_bibw_8m_gbps: 94.1
      osu_allreduce_4m_us: 342
    verdict: pass
  - benchmark: hpl
    tool_version: nvidia-ngc-hpl-24.09
    nodes: 128
    gpus: 1024
    N: 1234567
    runtime_s: 4327
    tflops_fp64: 15842.1
    efficiency_pct: 82.4
    vendor_claim_tflops: 19230
    verdict: pass
  - benchmark: hpl_mxp
    tool_version: nvidia-ngc-hpl-mxp-24.09
    nodes: 128
    gpus: 1024
    tflops_mixed: 184000
    verdict: pass
  - benchmark: hpcg
    tool_version: 3.1
    nodes: 128
    gflops: 234.5
    verdict: pass
  - benchmark: mlperf_training_round_4_0
    model: gpt3-175b
    division: closed
    nodes: 512
    gpus: 4096
    first_epoch_s: 1823
    reference_first_epoch_s: 1812
    ratio: 1.006
    verdict: pass
```

Chapter 6 reads this file for the acceptance gate.

## Soak at the end-to-end layer — 24 hours, no error

The end-to-end soak is *the* most expensive run in the burn-in. It is also the one that catches the most insidious regressions.

- Pick a representative workload. MLPerf GPT training is a good default.
- Run for ≥ 24 hours, ideally 48.
- Monitor:
  - **Step time** — must be stable. A drift of > 2% hour-over-hour is diagnostic.
  - **Loss curve** — must be smooth. Any divergence (or NaN) is a correctness problem.
  - **NCCL error log** — zero errors. Any `NCCL WARN` or `NCCL ERROR` line gets investigated.
  - **GPU DCGM** — zero XIDs. Any XID event is Chapter 9's SDC workflow.
  - **Scheduler events** — zero re-queues. A job that re-queues at hour 18 did not survive the soak.

If the 24-hour soak completes cleanly, the pod has passed a probabilistic test: the fault rate is low enough that one day of running turns up no failures. This is the strongest end-to-end evidence the protocol produces.

## Common failure modes

- **Running MLPerf open division and comparing to closed-division numbers.** Not apples-to-apples. Pin the division.
- **Running MLPerf without the vendor's optimised stack.** Reference implementations are a floor, not what users will see. Use the vendor's NGC / ROCm / equivalent stack.
- **Running HPL without memory-filling N.** A too-small N finishes quickly but does not measure the thing HPL is meant to measure.
- **Reading HPCG absolute GFLOPS as if it were comparable to HPL.** HPCG and HPL are different kernels; their numbers are not directly comparable.
- **Skipping OSU.** The MPI stack is used by HPL, HPCG, and some MLPerf models. OSU confirms the stack is healthy before the long runs commit.
- **Not pinning the MLPerf round.** "We ran MLPerf" is unfalsifiable across rounds. Pin the round in the protocol file.
- **No per-step profiling.** The MLPerf first-epoch time is an aggregate; without per-step profiling, a periodic stall at every 500 steps (data loader stall) is invisible.
- **24-hour soak with "a few warnings, nothing fatal."** NCCL warnings during soak are not acceptable in burn-in. The pod ships clean or does not ship.

## Hand-back criteria specific to end-to-end

- HPL efficiency < 75% of vendor claim: hand-back after confirming not thermal or memory bandwidth.
- HPL-MxP lower than vendor-published number for identical hardware by > 10%: investigate; if attributable to fabric, hand-back the specific hosts.
- MLPerf first-epoch time > 115% of reference pod for the same model at the same scale: investigate; almost always a storage, env, or straggler issue.
- Any non-zero NCCL `ERROR` log line during 24-hour soak: fail; triage before accepting.
- Any DCGM XID event during 24-hour soak: fail; Chapter 9.
- Loss curve divergence or NaN during soak: fail; Chapter 9.

## Summary

- Tier 4 integrates everything below it into one externally-comparable number per benchmark.
- OSU calibrates the MPI stack; `perftest` is the RDMA-level floor, OSU is the MPI-level floor.
- MLPerf Training provides the industry-standard reference; run the vendor's optimised stack at the current round's closed division, compare first-epoch time to the published reference.
- HPL / HPL-MxP / HPCG give the compute, mixed-precision, and bandwidth-bound numbers respectively; each catches a failure class the others miss.
- 24-hour end-to-end soak is the module's probabilistic-stability check; no NCCL errors, no DCGM XIDs, no loss divergence.
- Hand-back thresholds at Tier 4 are integrative: an efficiency shortfall that cannot be traced to a specific lower-tier problem is still a reason not to accept the pod.

Chapter 6 picks up the gate: the pass / fail thresholds, the straggler-identification pass, the link-level qualification, and the sign-off packet format that integrates everything from Tiers 1 through 4.
