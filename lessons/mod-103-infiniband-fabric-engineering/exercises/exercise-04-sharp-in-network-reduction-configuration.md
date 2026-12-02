# exercise-04: SHARP In-Network Reduction Configuration & Evaluation

**Estimated effort:** 2 hours

## Objective

Produce a **SHARP enablement and evaluation report** for a hypothetical (or real) AI pod. End state: (1) the explicit end-to-end enablement checklist tailored to the pod, (2) a measured or carefully-modelled comparison of collective performance with SHARP on vs. off, and (3) an aggregation-group sizing analysis for a reference training job.

SHARP is the knob that makes NDR / XDR fabrics outperform their raw link rate for small-message collectives. Being able to turn it on correctly and reason about its gain is table stakes for the role on a Quantum-2 cluster.

## Prerequisites

- Chapter `04-sharp-in-network-reduction.md`.
- Chapter `03-subnet-manager-opensm-ufm.md` (SHARP depends on UFM's aggregation manager).
- [NVIDIA SHARP documentation](https://docs.nvidia.com/networking/display/sharpv340).
- [NVIDIA NCCL documentation](https://docs.nvidia.com/deeplearning/nccl/).
- Optional: a cluster with Quantum-2 switches + ConnectX-7 HCAs + UFM running (SHARPv3 required). If none available, perform the modelling portion.
- [nccl-tests](https://github.com/NVIDIA/nccl-tests).

## Problem statement

Your pod has **128 GPU nodes × 8 H100 GPUs = 1024 GPUs**, ConnectX-7 NDR HCAs, Quantum-2 switches, UFM running on 3-node HA. Training workloads: large LLM training with TP=8, DP=128, FSDP sharding, AllReduce-heavy. Finance has approved the Quantum-2 purchase; you now have to actually operate it.

Your boss asks: "I want a one-sheet that proves SHARP is enabled and tells me what it buys us. Also tell me how many aggregation groups I need to reserve so a second training job can run concurrently."

## Requirements

Deliver `sharp-dossier.md` with the following sections:

### 1. End-to-end enablement checklist

A seven-point checklist from the lecture, with each item made concrete for *this* pod — the specific firmware version, the specific NCCL env var set, the specific partitions.conf addition.

For each item, include:

- The exact command or file that puts the feature in place.
- The verification command that proves it is in place.
- The expected output of the verification command.

Example row:
> **4. NCCL CollNet plugin available.**
> *Enable:* `export LD_LIBRARY_PATH=$HPCX_SHARP_DIR/lib:$LD_LIBRARY_PATH`.
> *Verify:* run `nccl-tests all_reduce_perf` with `NCCL_DEBUG=INFO 2>&1 | grep -i collnet`.
> *Expected:* a line containing `CollNet plugin: sharp`.

### 2. SHARP on vs. off evaluation

Run (or model, if simulating) `all_reduce_perf` from nccl-tests across the pod with:

- `NCCL_COLLNET_ENABLE=0` (SHARP off, ring/tree only).
- `NCCL_COLLNET_ENABLE=1`, `NCCL_ALGO=NVLS,NVLSTree,Tree,Ring`, `SHARP_COLL_ENABLE_SAT=1` (SHARP on).

For each configuration, measure at message sizes 8 KiB, 64 KiB, 1 MiB, 16 MiB, 256 MiB, 1 GiB, `float32`. Record `algbw` and `busbw`.

Produce a two-column table of SHARP-off vs. SHARP-on `busbw` at each size, plus a **gain factor** column (SHARP-on / SHARP-off). Expectation per lecture: >2× at small messages, down to ~1× at very large.

Add a 1-paragraph interpretation: which message sizes the gain is largest at, and whether that matches the lecture's rule of thumb.

### 3. Aggregation group sizing for two concurrent jobs

The pod runs two training jobs concurrently:

- Job A: 1024 GPUs, big LLM, SHARP enabled.
- Job B: 256 GPUs, smaller model, SHARP enabled.

Produce:

- **Tree allocation.** Per job, what size aggregation tree(s) does the SHARP AM need to allocate? Is one tree per job sufficient, or multiple trees per job to pipeline?
- **Switch-side capacity used.** Given per-switch AN memory limits per Quantum-2 datasheet (cite the number), what fraction of total pod SHARP capacity do the two jobs consume?
- **Headroom.** Can a third job start without evicting SHARP from either existing job? At what size would it start to collide?
- **Rail-aware consideration.** With rail-optimised wiring, you may have one tree *per rail* instead of one monolithic tree. Does that change the sizing conclusion?

### 4. Failure-mode drill

Design a 10-minute drill where you confirm SHARP's fallback behaviour: deliberately break one of the seven enablement items, re-run the collective, and record what NCCL reports. Do this at least twice (break two different items). The deliverable is a short writeup of each experiment: what you broke, what you observed, what the error signature was.

## Starter guidance

- Start with **what's already in place** on the pod. `ofed_info`, `ufm_rest /ufmRest/sharp/status`, `smpquery pkeys` to confirm the SHARP pKey is in every leaf's table.
- For nccl-tests, take care with launcher — `mpirun` with the right OFI/UCX and `NCCL_IB_HCA` env so the plugin actually loads.
- For the sizing analysis, cite the Quantum-2 AN memory limit from NVIDIA product briefs. Do not invent numbers.
- The gain-factor table is the heart of the exercise; invest time in getting clean measurements. Run each configuration three times and take the median.
- If modelling (no hardware), use NVIDIA's published SHARP benchmark numbers (SHARPv3 on Quantum-2, published in NVIDIA SHARP docs and in collective communication whitepapers) as anchors. State explicitly that numbers are modelled.
- For the failure-mode drill, pick items that are reversible — unsetting an env var, removing a pKey entry you can add back. Do *not* break firmware.

## Acceptance criteria

You pass if your dossier has **all** of:

- [ ] Seven-item enablement checklist, each item made concrete for the pod with the exact command + verification command + expected output.
- [ ] Gain-factor table with at least six message sizes; SHARP-on numbers and SHARP-off numbers; each a `busbw` figure with units.
- [ ] Interpretation paragraph names which message-size regime gains most and ties it back to the lecture's framework.
- [ ] Sizing analysis for two concurrent jobs, with switch-side AN-memory usage percentages.
- [ ] Headroom answer: "yes/no a third job of size X GPUs can co-run".
- [ ] Rail-aware consideration addressed.
- [ ] At least two failure-mode experiments documented, each with a specific NCCL log signature.
- [ ] All vendor-specific numbers (AN memory per switch, max concurrent trees) cited to NVIDIA documentation.

## Stretch goals

- **Inference workload comparison.** The same pod runs an inference workload with many small AllReduces (vLLM tensor-parallel). Show the SHARP gain factor on *that* workload's message-size distribution. Discuss whether SHARP is more or less valuable for inference than training.
- **Cross-tenant SHARP isolation.** If Job A and Job B belong to different tenants with distinct pKeys, verify that their SHARP trees are isolated — Job A's tree-allocation should not visibly affect Job B's AN usage. Write the UFM query that confirms this.
- **SHARP-less bandwidth ceiling.** Compute the no-SHARP collective-latency ceiling: what is the minimum step time for Job A on this pod if SHARP were silently falling back? This is your "if SHARP broke, how bad would we notice" number.
- **Teardown / re-allocation cost measurement.** With SAT disabled, each collective call re-allocates the tree. Measure the per-call overhead vs. SAT-enabled; the delta is the value of SAT.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-04/`:

- `sharp-dossier.md` — the writeup.
- `checklist/` — the seven enablement verification outputs, one per file.
- `measurements/` — nccl-tests stdouts for every (config, size) run.
- `sizing.md` — the aggregation-group analysis.
- `failure-drills/` — the failure-mode experiment writeups.
- `sources.md` — cited NVIDIA documentation.
