# The Boundary With `ai-infra-performance` — Triage-Depth Fabric vs. Kernel-Depth Perf

The four preceding chapters give you enough to read an intra-node fabric, reason about its bandwidth and latency budget, verify GPUDirect RDMA end-to-end, and translate between NVIDIA and AMD topologies. That is the level this role operates at. It is **not** the level at which someone authors a new CUDA kernel, profiles SASS, or tunes an fp8 quantisation step.

This chapter writes the boundary down. `ai-infra-performance` (peer, level 35) is the IC you hand off to when the fabric reads clean and the slowdown is upstream of it. Being able to make that handoff *crisply* — with a specific signal, a specific ceiling, and a specific question — is what makes you useful at this level instead of merely diligent.

## Motivation: every NCCL-hang post-mortem lives at this seam

Pick any training-stall incident on a production cluster in the last twelve months and the post-mortem will walk through this sequence:

1. **Detection** — NCCL timeout, training-loop progress stalls.
2. **Fabric triage** — is the fabric healthy? PFC pauses, link flaps, NVLink down links, CRC errors. If yes, keep going; if no, this stays with you (`mod-109`).
3. **Intra-node triage** — is the intra-node fabric healthy? `nvidia-smi topo -m`, `nvbandwidth`, `perftest --use_cuda`. This chapter. If yes, keep going; if no, this stays with you (`mod-102`).
4. **Collective-library triage** — is NCCL/RCCL doing a sensible thing? `NCCL_DEBUG=INFO`, ring layout, algorithm selection. Partly yours (`mod-105`), partly `ai-infra-performance`'s depending on the question.
5. **Kernel-level triage** — is the GPU waiting on compute, on communication, or on something weirder? NSight-Compute profile, SASS, stall-reason bucketisation. **`ai-infra-performance`.**
6. **Application triage** — is the training loop issuing collectives in the wrong order, deadlocking on a collective, or silently skipping a group? **`training-pipeline-engineer`** (peer, level 30).

Step 5 is the seam. The depth and tooling to answer "the kernel is bound by communication but which specific collective, which CUDA stream, which SASS stall bucket?" is not yours. The depth and tooling to answer "and is the fabric healthy below that?" is yours. The incident gets resolved fast when both ICs show up with the right answer for their half.

## What they own, what you own, what you share

### `ai-infra-performance` owns

- **Kernel authoring and compiler stacks.** CUDA C++, Triton, cuDNN, cuBLAS, cutlass; HIP on the AMD side.
- **Low-level profiling.** NSight-Compute → SASS, stall-reason analysis, warp-divergence analysis, occupancy tuning, register-pressure tuning.
- **Compression and numeric formats.** FP8, MXFP6, INT4 quantisation decisions and their kernel implementations.
- **Compute-communication overlap engineering.** Stream scheduling, `ncclGroup`/`ncclNonBlocking` discipline *at the kernel-launch level*, the pipeline-parallel send/recv ordering inside a CUDA graph.
- **GPU-local memory layout.** Shared memory, HBM bank conflicts, L2 residency, tensor-core alignment constraints.

Their deliverable archetypes: a fused kernel that cuts a transformer layer's time by 15 %, a torch.compile pass that fixes an occupancy regression, an FP8 quantisation path that keeps the same accuracy at 2× the throughput, a profiling report that identifies the exact 400 µs stall bucket.

### You own (recap)

- **Intra-node fabric, triage depth.** `nvidia-smi topo -m`, NVLink link health, NVSwitch mesh health, PCIe tree, GPUDirect RDMA end-to-end verification.
- **Inter-node fabric.** Everything in `mod-103` through `mod-109`.
- **Collective tuning *in response to fabric signals*.** `NCCL_ALGO`, `NCCL_PROTO`, chunk size, rail assignment — the knobs that select how the fabric is used.
- **The *measurement and ceiling*.** You can say "the measured GPU-to-NIC bandwidth is 42 GB/s against a theoretical 50 GB/s PCIe ceiling and an NIC line-rate of 50 GB/s; the fabric is fine; the gap is above the fabric."
- **The *fabric-SLI catalogue* (`mod-109`).** All the signals that tell SRE whether the fabric caused the stall.

Deliverable archetypes for you: a topology diagram with a cable BOM, a NCCL tuning cookbook, a DCQCN tune, a GPUDirect verification report, a burn-in acceptance gate.

### Joint ownership

- **Compute-communication overlap percentage** is a shared SLI. The *measurement* is on their profiler. The *ceiling* (how much communication can be hidden behind compute, given the fabric's bandwidth and latency) is yours to set. When the overlap is bad, both of you investigate.
- **NCCL/RCCL algorithm selection for a specific workload.** You own which algorithms are *available* on this fabric (NVLS requires the NVSwitch-3+; SHARP requires the switch-side feature enabled; `TREE` requires a specific PCIe topology). They own which algorithm the *kernel* chose and whether it's the right one given the problem shape.
- **Multi-node inference collective tuning.** Shared with `ai-infra-inference-engineer`; same model of boundaries applies.

## The handoff script — how a clean triage sounds

Here is the specific set of sentences you want to be able to say to the performance peer, in a standup or a Slack thread:

> **"I ran `nvbandwidth` across all 8 GPUs on node X; all pair bandwidths are within 5 % of the H100 NVLink ceiling. I ran `perftest ib_write_bw --use_cuda` between node X and node Y on rails 0-7; all eight rails measure 48-49 GB/s against a 50 GB/s NDR ceiling. I ran `nccl-tests` `all_reduce_perf` on the pair at message sizes 1 MiB through 1 GiB; busbw peaks at 42 GB/s per GPU on a ring algorithm, which is 84 % of the NIC ceiling.
>
> The fabric is clean. The 16 % gap between the raw perftest number and the nccl-tests busbw is a collective or kernel question, not a fabric question. Over to you."

That is the handoff. Four pieces of evidence, three measured numbers, each compared against a known ceiling. No ambiguity about what you have ruled out.

The *bad* handoff — the one every post-mortem laments — is:

> "Something's slow. Can you look at it?"

### Inverse — when they hand back to you

The reverse direction happens just as often. The performance peer runs a kernel profile and says:

> "The compute kernel is finishing in 2.1 ms. The subsequent AllReduce is taking 4.8 ms for a 256 MiB tensor at TP=8 on H100. NSight shows the GPU is idle for that 4.8 ms — not warp-stalled, not occupancy-bound; waiting on NCCL. Over to you."

Your side of that handoff: 256 MiB at TP=8 on H100 should be roughly `2 × 7/8 × 256 MiB / (450 GB/s)` ≈ 1 ms of NVLink-time floor. Measured 4.8 ms is 4–5× over the floor. Open questions: NCCL ring vs. tree vs. NVLS selection, chunk size, protocol (`LL` vs. `LL128` vs. `SIMPLE`), whether NVLS is enabled, whether a specific GPU's NVLink is degraded. The triage lives in Chapters 1 and 5 of `mod-105` and Chapter 1 of this module.

## How to not drift across the boundary

Three failure modes to watch for in yourself:

1. **Blaming the fabric when the fabric is fine.** If `perftest --use_cuda` reports 49 GB/s and `nccl-tests` reports 25 GB/s busbw at the same message size, that 25 GB/s is a *collective* problem, not a fabric problem. Do not keep re-measuring the fabric; hand it over.
2. **Blaming the kernel when the fabric is broken.** If `perftest --use_cuda` reports 20 GB/s, GPUDirect is broken and all the kernel tuning in the world will not help. Do not ask the performance peer to profile; fix the path first.
3. **Acquiring kernel-authoring depth you do not need.** It is tempting to read CUDA books because the handoffs are in that language. The role does not ask for this. Stay at the triage level; learn to read a profiler *report*, not to generate one.

The symmetric failure modes on the performance side exist too, and SRE will hear about them when a boundary call is made wrong in either direction.

## A worked boundary example — NCCL AllReduce missing its budget

Scenario: A 128-GPU training job on 16 H100 nodes shows AllReduce busbw of 28 GB/s per GPU on a 1 GiB bf16 tensor. The expected ceiling is around 40–45 GB/s (NDR NIC line rate minus overhead). Where is the budget going?

**Step 1 — fabric read (you).**

- `nvidia-smi topo -m` on every node — any node not showing `NV18` all-pairs? If yes, hardware ticket; done.
- `nvbandwidth` intra-node — any node not within 5 % of the H100 NVLink ceiling? If yes, hardware ticket; done.
- `perftest ib_write_bw --use_cuda` between adjacent pairs — any rail delivering less than 45 GB/s? If yes, GPUDirect / PCIe / NIC path issue; Chapter 4; done.

**Step 2 — fabric read continued (you).**

- `ibdiagnet` / `mlxlink` / UFM — any PFC pauses, CRC errors, link flaps during the measurement window? If yes, inter-node fabric issue; `mod-109`.
- Rail layout — is every GPU landing on its correct rail? Check the Slurm/K8s topology file; a misassigned rail cross-connects and halves the busbw.

**Step 3 — handoff (you to performance peer).**

If 1 and 2 are clean, the signal is: fabric is healthy, NIC is at line rate, busbw is below expectation. Hand over with:

- The specific `perftest` numbers.
- The `nccl-tests` command line and output.
- The `NCCL_DEBUG=INFO` log — algorithm, protocol, chunk size NCCL picked.
- The tensor shape and the collective's logical pattern.

**Step 4 — joint (both).**

The performance peer profiles the kernel and either finds a compute-communication overlap problem (fix: kernel or scheduler change) or confirms the collective itself is the bottleneck (fix: `NCCL_ALGO` / `NCCL_PROTO` / chunk size — back to you to apply the knob).

That is the shape. You should be able to run this triage for a cluster you have never seen before by the end of this track.

## How this connects to the rest of the curriculum

- **`mod-105` (collectives)** goes into NCCL / RCCL algorithm selection in depth. The boundary this chapter draws is *where* you stop and hand over.
- **`mod-109` (observability)** owns the fabric-SLI catalogue that feeds every triage like the one above.
- **`mod-112` (qualification)** owns the burn-in and acceptance gates that catch this class of regression *before* production.
- **The `ai-infra-performance` track.** If you want to understand what the peer actually does, scan the opening module of the `ai-infra-performance-learning` repo. You do not need to complete it. You do need to be able to read their outputs.

## Summary

- Intra-node fabric reads clean to triage depth stop at `mod-102`'s tooling (`nvidia-smi topo -m`, `nvbandwidth`, `perftest --use_cuda`, `lspci -vv`). Depth beyond that — kernel profile, SASS, stall-reason bucketisation — lives in `ai-infra-performance`.
- The handoff is a four-step script: measure the physical ceiling, measure the GPUDirect path, measure the collective, compare against the ceiling, hand over with specific numbers.
- Do not drift into kernel authoring to prove you are useful; do not ignore the boundary and blame the fabric for a kernel problem.
- Every NCCL-hang post-mortem lives at this seam. Writing the clean boundary down means the next one takes hours, not days.
