# exercise-03: Adaptive Routing and Packet Spraying Drill

**Estimated effort:** 3 hours

## Objective

Produce an **adaptive-routing and packet-spraying design memo** for a specific pod shape, with (a) the ECMP-vs-AR load-balancing math worked explicitly, (b) a verification protocol you would run in production to confirm AR is active and effective, and (c) a reasoned position on whether the next-generation of the pod should remain on AR or move to UEC-style packet spraying.

This exercise is a *design memo*, not a configuration recipe. The output must be the kind of document you would attach to an architecture-review ticket.

## Prerequisites

- Chapter `03-adaptive-routing-and-packet-spraying.md` (the primary chapter).
- Chapter `01-cc-family-research.md` (for IRN and EQDS context).
- Chapter `05-alternative-transports-srd-aquila-uet.md` (for UEC).
- `mod-106` Chapters 1–3 for the fat-tree parameter math.
- `mod-105` Chapters 1 and 7 for NCCL's view of routing (PXN, topology discovery).
- NVIDIA UFM Adaptive Routing documentation and Spectrum-X whitepapers — see this module's `resources.md`.

## Problem statement

The same 1024-GPU H100 pod from exercise-02:

- 128 DGX H100 servers, 8 GPUs / server, 1024 GPUs.
- 8 rails (one per GPU on each server).
- Per-rail fat-tree: 4 leaves + 2 spines (from the Chapter 1 derivation in `mod-106`).
- Spectrum-4 switches throughout.
- ConnectX-7 NICs.

Target workloads:
- **Workload A — Training**: 1024-way NCCL AllReduce at 1 GB message size, ring and tree algorithms. Elephant flows.
- **Workload B — Mixed inference**: Many small flows (thousands of concurrent inference requests), many-to-few traffic shape.
- **Workload C — Storage replication**: Large-file GPFS-RDMA traffic between compute and storage leaves, 10s of concurrent flows at line rate.

You must deliver a design memo that covers all three workloads.

## Requirements

Deliver `routing-memo.md` with these five sections.

### Section 1 — The ECMP under-utilisation argument, worked for this pod

For each workload (A, B, C):

1. State the **concurrent flow count per rail** — derive from the workload profile and the rail design.
2. State the **spine-link count per rail** — from the pod design.
3. Compute the **expected flows per spine link** and the standard deviation (binomial distribution).
4. Estimate the **effective bisection bandwidth per workload** under vanilla ECMP — the bandwidth of the worst-loaded spine link times the spine count.
5. Compare to the **theoretical bisection** (1:1 at this pod size).

Show the math. For Workload A (1024-way AllReduce), the per-rail flow count is small and the ECMP spread variance is high; make that concrete.

### Section 2 — AR-with-reorder decision per workload

For each workload (A, B, C), make and defend a recommendation:

- Enable AR + NIC reorder, or
- Leave ECMP, or
- Partition (AR on some leaves, ECMP on others).

Rationale must cite the per-workload NIC reorder cost (Section 3 of Chapter 3) — specifically:

- Reorder buffer memory pressure (QP count × per-QP buffer size).
- Tail-latency effect (small for AllReduce; measure for inference).
- Firmware generation (CX-7 everywhere assumed).

### Section 3 — Verification protocol

A step-by-step playbook, as commands, that validates AR is on and effective. At minimum:

1. **On the SM / UFM / NVOS**: how to confirm AR is enabled, which routing algorithm (ar_ftree, ar_updn, etc.) is in use, and which switches report AR-active.
2. **On the switch**: which counters to check per leaf and per spine to see AR decisions are being made (`ar_decisions_taken` or equivalent).
3. **On the NIC**: how to confirm RC reorder is enabled and not causing NAKs.
4. **Workload-driven test**: run `nccl-tests` all_reduce_perf at scale, check busbw, check per-spine link utilisation. State the expected distribution shape (flat if AR is working; lumpy if not).
5. **Negative test**: deliberately misconfigure one leaf to force ECMP; observe the busbw regression and the hot spine link.

Each step must include the specific command and the specific counter / log line / metric you are looking for.

### Section 4 — Position on moving to UEC packet spraying

Write 500–1000 words answering:

- **If this pod is rebuilt in 2027, should the routing layer be UEC spraying or IB/Spectrum-X AR?** Defend with specific references to: hardware availability, NIC reorder capability, library support (NCCL version matrix), operational maturity.
- **What would have to be true in 2026 for you to recommend UEC *now*?** Name three specific preconditions.
- **What is the risk of staying on AR beyond 2027?** Name two specific risks.

This section is the "research-lineage-meets-procurement" synthesis. It is the paragraph the architect will quote in a review.

### Section 5 — The design-review checklist

Copy and tailor Chapter 3's eight-item design-review checklist to this specific pod. For each item, give the *answer* for this pod, not just the question. Expect it to be a page, with concrete references ("NCCL 2.26; see `mod-105` Chapter 7 for the version matrix" etc.).

## Starter guidance

- **Do the math in Section 1 by hand first, then double-check.** The binomial variance is small for high flow counts and large for low flow counts; make sure Workload A's picture is visibly worse than Workload B's.
- **Section 2's recommendations will usually all be "enable AR + reorder."** That's fine; the exercise is to defend it, not to avoid the obvious.
- **Section 3 will have NOS-specific commands.** Pick one NOS and commit; don't try to cover all of them. Cite the specific CLI references.
- **Section 4's position should take a side.** A memo that says "it depends" is not useful. Pick a recommendation and defend it.
- **Section 5 is the easiest to bluff.** Don't; concrete answers to every item.

## Acceptance criteria

You pass if `routing-memo.md` has **all** of:

- [ ] Workload A, B, C explicitly covered in Section 1 with math (flow count, spine count, expected per-link flows, worst-case bisection).
- [ ] Workload A, B, C explicitly covered in Section 2 with a recommendation and rationale.
- [ ] Section 3 lists commands for SM/UFM, switch, NIC, workload test, and negative test — at least 10 specific commands total.
- [ ] Section 4 names three UEC-adoption preconditions and two AR-persistence risks.
- [ ] Section 5 has concrete per-item answers (not restatements of the question).
- [ ] At least one reference to NCCL's version matrix, one to a Spectrum-X or UFM whitepaper, and one to the IRN or EQDS paper.
- [ ] Total length 2,500–4,500 words.

## Stretch goals

- **Second pod: Quantum-2 pure IB.** Redo Sections 1–3 for a 1024-GPU H100 pod on Quantum-2 IB instead of Spectrum-4. What changes in the AR configuration? Which counters differ?
- **Mixed-NIC fleet.** If half the hosts are CX-7 and half are CX-5 (no reorder support), redo Section 2's partitioning recommendation. How do you lay out the leaves?
- **AllReduce busbw simulation.** Build a short script (Python + numpy) that simulates the ECMP binomial-flow distribution for the pod and plots the predicted per-link utilisation CDF. Compare to a hypothetical AR case (near-uniform). Attach to the memo.
- **UEC migration plan.** Expand Section 4 into a 3-year plan: year 0 — baseline on Spectrum-X AR; year 1 — pilot UEC on a single leaf group with new ConnectX; year 2 — split the fleet; year 3 — majority UEC. Name the metrics at each checkpoint.

## Submission format

Commit to your paired solutions repo as `mod-107/exercise-03/`:

- `routing-memo.md` — the main deliverable.
- `math/` — (optional) your binomial-distribution calculations as a spreadsheet or Python notebook.
- `verification-playbook.sh` — (optional) the Section 3 commands as a runnable script.
