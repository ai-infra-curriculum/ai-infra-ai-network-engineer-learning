# Boundary with `training-pipeline-engineer`

A collective regression — "our step time went up 15 % yesterday" — is the most common cross-role incident in distributed AI. The AI-network-engineer (you) owns the *fabric-side* of that regression: is the hardware healthy, are the env vars correct, did NCCL pick the algorithm it should have, is the transport running at line-rate? The `training-pipeline-engineer` peer (level 30 in the AI-infra organisation) owns the *training-stack side*: is the DDP bucket size right, is `torch.compile` fusing the AllReduce correctly, is FSDP's resharding pattern sane, is the gradient layout cache-friendly?

Both sides look identical from the outside — "AllReduce is slow" — and both sides need a specialist. This chapter writes the hand-off boundary explicitly so you know exactly which questions are yours, which are the peer's, and what evidence to bring to the handoff meeting.

## Role definitions

**You (AI-network-engineer, level 35 AI-infra):**

Owns the fabric and the collective library's correctness and performance from the fabric's point of view. You decide: NIC model, NIC-to-GPU pairing, NCCL version, env var baseline, topology file, QoS / DSCP / SL config, SHARP enablement, nccl-tests qualification. You call peers when your evidence says the problem isn't fabric.

**Training-pipeline-engineer (peer, level 30 AI-infra):**

Owns the ML training stack — PyTorch / JAX / FSDP / DDP — and the orchestration around the collective calls. They decide: parallelism strategy (DP/TP/PP/FSDP), bucket sizes, which collective is called when, overlap patterns, framework version, launcher choice (torchrun vs. mpirun), checkpointing strategy.

The level difference (35 vs. 30) reflects that your role spans more cross-cutting concerns (fabric for *every* workload, not only training) and more vendor coordination (`mod-113`). It does *not* mean you're more senior on their domain; on PyTorch internals they outrank you. The handoff is two specialists collaborating, not escalation.

## Where the line is drawn

The following table is the division of labour, by concrete question.

| Question | Owner | Hand-off trigger |
|---|---|---|
| "Is the HCA healthy on rank 42?" | You | Never (you own) |
| "Did NCCL pick NVLS or Ring at 16 MiB?" | You | Never (you own) |
| "Is `NCCL_IB_HCA` set correctly?" | You | Never (you own) |
| "Is the IB fabric congested during the hang window?" | You | Never (you own) |
| "Did SHARP fall back silently?" | You | Never (you own) |
| "Is the topo file correct for the cloud VM shape?" | You | Never (you own) |
| "Is the AllReduce running at theoretical busbw in isolation?" | You (via nccl-tests) | Never (you own) |
| "Is DDP bucketing creating too-small AllReduce calls?" | Peer | When the collective API-call size is wrong |
| "Is the AllReduce overlapping with the backward pass?" | Peer | When overlap is the gap |
| "Is FSDP's `reshard_after_forward` making extra AllGathers?" | Peer | When the collective count is wrong |
| "Is the loss going NaN?" | Peer | Never yours |
| "Did `torch.compile` fuse the collective into the wrong kernel?" | Peer | When PyTorch's graph transform is relevant |
| "Is the global batch size tuned for step throughput?" | Peer | Never yours |
| "Did the model architecture change the collective pattern?" | Peer | Never yours |
| "Are two sub-communicators deadlocking by op ordering?" | Peer | When it's a collective-ordering bug (Chapter 4 bucket D) |

Compress to one sentence: **you own "is the collective fast *in isolation*?" the peer owns "is the collective called correctly *in the workload*?"**

## Three concrete incident shapes

### Incident shape 1 — "AllReduce is slow after driver update"

**Symptom:** step time up 15 % on data-parallel job after kernel + nvidia driver upgrade yesterday.

**Your work:**

1. Reproduce with `nccl-tests all_reduce_perf` in isolation. Compare busbw at the sizes the workload uses (grab from PyTorch profiler) against the pre-upgrade baseline sweep.
2. If `nccl-tests` busbw is below baseline: **own the regression.** Check NCCL version loaded (`ldd`), GDR enablement (`NCCL_DEBUG=INFO | grep GDR`), driver + firmware combination. Probable cause: `nvidia_peermem` not re-loaded correctly after driver update. Fix.
3. If `nccl-tests` busbw matches baseline: **hand off.** Collective is fine in isolation; the slowdown is in how the workload calls it. Give the peer: the busbw-matches-baseline evidence, the NCCL version, the GDR log line.

**What the peer will investigate next:** Did `torch.compile` cache invalidate? Did the driver update change kernel launch latency which disrupted overlap? Are gradient buckets now different for some reason?

### Incident shape 2 — "AllReduce hangs after model update"

**Symptom:** new model variant deployed; training hangs 10 steps in.

**Your work:**

1. Chapter 4's decision tree. Classify into bucket A/B/C/D.
2. If bucket A (fabric): own it.
3. If bucket D (framework deadlock): hand off with (a) which ranks are stuck in which NCCL kernel per Nsight, (b) clean certificate from Chapter 4 proving fabric is healthy.

**What the peer will investigate:** Did the model change introduce a new sub-communicator whose collective ordering doesn't match across ranks? Did they add a conditional AllReduce that only some ranks execute?

### Incident shape 3 — "Single rank slow, dragging down the job"

**Symptom:** 99th-percentile step time 3× median. One rank consistently slow.

**Your work:**

1. Identify the slow rank (PyTorch's elastic timing or Nsight across ranks).
2. On that rank's host: `nvidia-smi` for GPU health (ECC errors, throttling, clock speeds); `dmesg | grep -iE 'xid|nvrm'` for GPU faults; `ibstat` / `perfquery` for NIC/link issues; `mlxlink` for optical margin.
3. If evidence of fabric / HCA / GPU hardware fault: own it. Drain the node, replace hardware, verify.
4. If no hardware evidence: hand off. Possible cause: this rank's data batch is a hard outlier (one stuck tokeniser, one straggler dataloader worker).

**What the peer will investigate:** Dataloader health on that rank; tokeniser skew; pin-memory worker count; whether their sharding is accidentally giving one rank a hot shard.

## The "clean certificate" — what you hand over

A credible hand-off is evidence, not assertions. Chapter 4 named this; here's the explicit list:

1. **nccl-tests sweep** showing isolated collective BW at the workload's hot message sizes equals baseline.
2. **`NCCL_DEBUG=INFO` log** showing the algorithm selected (confirming no silent fallback).
3. **`ibstat` / `perfquery -x` snapshots** from the hang/slow window, showing all ports up, zero error counters growing, PortRcvData progressing.
4. **`nvidia-smi dmon`** showing GPU utilisation and clock speeds normal on every rank.
5. **UFM / switch CLI snapshot** for the window: no port events, no SHARP AM errors, no congestion alarms on relevant links.

Five artefacts. Package as `incident-NNNN-fabric-certificate.md` with timestamps and host IDs. The peer then owns the next investigation with full knowledge the fabric is affirmatively healthy.

Without the certificate, the hand-off loop iterates: "did you check the IB counters?" — "yes, here's the output" — "and GDR?" — "yes, log line attached" — each round losing hours. The certificate ends the ping-pong before it starts.

## What the peer owes you

Reciprocal: when they call you, they owe:

1. **The specific collective call that's slow** — op, size, rank count, communicator.
2. **A PyTorch profiler (or equivalent) timeline** showing the call duration and whether it overlaps with compute.
3. **Which model configuration change (if any) correlates** — git commits, config diffs.
4. **What they've already ruled out** — "I've verified bucket sizing is unchanged; same hyperparameters as the baseline that worked yesterday."

If they call without these artefacts, you give them back the equivalent of the clean certificate: "I'll need A, B, C to diagnose; here's the template." Role symmetry.

## The joint-ownership grey zone

Two areas belong to neither side exclusively and need joint work:

### Joint zone 1 — collective overlap with compute

NCCL kernels run on a separate CUDA stream to overlap with compute streams. The overlap *window* is defined by:

- The compute kernel's duration (peer's domain).
- The collective kernel's duration (your domain).
- The stream-synchronisation points (both).
- The NCCL buffer size / number of chunks (`NCCL_BUFFSIZE`) — tuning on your side.

If overlap is poor, both sides have knobs. The joint investigation: (1) measure the compute kernel duration (peer runs benchmark), (2) measure the collective duration (you run nccl-tests), (3) measure the achieved overlap in the real workload (peer runs profiler). If achieved overlap is much less than theoretical max, the issue is in how the two kernels are being scheduled — potentially stream, potentially buffer-sizing, potentially NCCL's chunking.

Co-own this investigation. Don't ping-pong the ticket; sit down together.

### Joint zone 2 — collective pattern vs. fabric topology

For a workload with a specific communication pattern (say, pipeline-parallel with 16 stages × 8 tensor-parallel = 128 ranks per group × 8 groups = 1024-rank job), the question "is this pattern well-matched to the fabric?" has inputs from both sides:

- The pattern — DP / TP / PP / expert-parallel decomposition, who talks to whom — is the peer's decision.
- The fabric — how ranks map to NICs, how NICs map to switches, what rails exist — is yours.
- The question "should this pattern's pipeline-parallel group span this rail boundary?" is joint. Peer picks the pattern; you tell them which rail layout serves it best.

This is where capacity-planning conversations live. `mod-106` (topology-and-rail-engineering) is your side of the design; the model's parallelism strategy is their side. You negotiate a sensible mapping together.

## When to escalate up versus across

Two ways a collective incident grows beyond you + the peer:

**Up to platform leadership** — when the same regression appears on multiple workloads and points to a systemic issue (NCCL version pinning policy, firmware upgrade cadence, qualification SLO). Your role includes being the person who writes "we need a policy for X" when the same incident recurs three times.

**Across to fabric vendor** — when the root cause is a firmware or hardware defect confirmed by your diagnosis. See `mod-113`'s vendor-engagement module. You are the primary contact for NVIDIA networking / fabric-vendor support cases.

## The relationship, not just the boundary

A hand-off boundary is a professional protocol. The underlying relationship is more. Four habits that make the collaboration frictionless:

- **Weekly collective-health review.** Monday standup: both sides review the past week's nccl-tests micro-sweep, the top-three step-time regressions, and any tickets in flight. Catches drift before it becomes an incident.
- **Shared runbook.** A single document (wiki page or markdown repo) with the triage decision tree from Chapter 4, the clean certificate template from this chapter, and the past incidents. Both sides read and contribute.
- **Pre-upgrade qualification checkpoints.** Before any NCCL upgrade, the peer runs their canonical training job on the new version against the baseline for 1 hour; you run the full nccl-tests sweep. Both results agree before rollout.
- **On-call rotation awareness.** Know your peer's on-call schedule. Page the right person — not "the whole team" at 3am.

## Summary

- The boundary: **you own "is the collective fast in isolation?"; the peer owns "is the collective called correctly in the workload?"**
- Both sides trigger specific questions (table above). Memorise: HCA health, NCCL env vars, nccl-tests sweeps → yours. DDP bucketing, FSDP resharding, torch.compile → theirs.
- **Clean certificate.** The hand-off evidence packet: nccl-tests sweep matching baseline, NCCL log confirming algorithm pick, ibstat/perfquery clean, nvidia-smi normal, UFM/switch clean. Five artefacts. Ends the ping-pong before it starts.
- **Reciprocal:** the peer owes you a specific slow-call, a profiler timeline, a correlation with a configuration change, what they've ruled out.
- **Joint zones:** collective-compute overlap tuning, and workload-parallelism-pattern vs. fabric-topology matching. Co-own these; don't ping-pong.
- **Escalation paths:** up to platform leadership for systemic issues; across to fabric vendor for firmware/hardware defects (see `mod-113`).
- **The relationship:** weekly joint reviews, a shared runbook, pre-upgrade qualification checkpoints, on-call awareness. The boundary is a protocol; the relationship is what makes the protocol work.
