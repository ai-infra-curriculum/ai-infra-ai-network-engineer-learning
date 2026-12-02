# exercise-04: RCCL / oneCCL / MSCCL / UCX / libfabric Compare

**Estimated effort:** 2 hours

## Objective

Produce a **comparison brief** that locates each alternative stack on a feature / use-case / deployment matrix, and makes a defensible recommendation for when to use each. Include a design-review-style write-up of one scenario where a programmable collective (MSCCL / MSCCL++) would be the right answer and one where it would be the wrong answer.

End state: when a stakeholder (architect, ML researcher, or hardware vendor) asks "should we use MSCCL for this?" or "we're moving to AMD — what changes?", you give a 10-minute, evidence-backed answer.

## Prerequisites

- Chapter `05-rccl-oneccl-msccl-ucx-libfabric.md`.
- Primary sources from `resources.md`: RCCL repo, oneCCL docs, MSCCL + MSCCL++ repos, UCX docs, libfabric docs.
- Optional: ability to build and run either RCCL, MSCCL, or a UCX-enabled Open MPI.

## Problem statement

You are the AI-network-engineer on-point for an infra-strategy review. Three stakeholders have asked three different questions:

1. **Procurement.** "We're considering adding a 2048-GPU AMD Instinct MI300X pod alongside our H100 pod. What changes in our collective stack and what do we need to re-qualify?"
2. **ML Research.** "Our new MoE model has an AllToAll that's 2× slower than we expected in NCCL. Should we invest in MSCCL / MSCCL++ or just wait for NCCL 2.27 to land improvements?"
3. **Platform architecture.** "We're thinking about moving to Slingshot / AWS EFA for the next-gen cluster. What's the collective-library story on those fabrics and how does it compare to NCCL-on-IB today?"

Deliver `compare-brief.md` answering each question explicitly with evidence.

## Requirements

### 1. Comparison matrix

A table comparing NCCL, RCCL, oneCCL, MSCCL, MSCCL++, UCC. Rows:

- **Target GPUs / hardware** — NVIDIA, AMD, Intel, agnostic.
- **Default transport** — NCCL's own `net_ib`, UCX, libfabric, custom.
- **Supported collectives** — AllReduce, AllGather, ReduceScatter, Broadcast, AllToAll, etc.
- **In-network reduction support** — IB SHARP, NVLink SHARP, Spectrum-X SHARP, none.
- **Programmability** — built-in algorithms only, XML-specified, GPU-kernel-authored.
- **Governance** — NVIDIA proprietary + source-available, open source, UXL foundation, Microsoft Research.
- **Typical launcher** — torchrun, mpirun, srun, custom.
- **Debug env var** — `NCCL_DEBUG`, `UCX_LOG_LEVEL`, etc.

Each cell: a one-line answer plus a citation (URL to vendor docs or repo).

### 2. Three stakeholder answers

Each answer is a 300-500-word memo with:

- **TL;DR** in the first sentence.
- **Evidence** — what in the matrix (or outside it) supports the answer.
- **Risks / caveats** — what could change the recommendation.
- **A follow-up measurement** — what you would measure to firm up the recommendation.

#### Answer 1 (AMD procurement)

Should include: (a) RCCL vs. NCCL API compatibility story, (b) RoCEv2 vs. IB fabric considerations if applicable, (c) the in-network-reduction gap (RCCL has no NVLS/SHARP equivalent) and what that costs in wall-clock on AllReduce workloads, (d) re-qualification scope — which tests re-run, which env vars re-tune, which dashboards update.

#### Answer 2 (MSCCL for MoE)

Should include: (a) when NCCL's built-in AllToAll is NOT enough, (b) MSCCL (classic XML) vs. MSCCL++ (GPU-kernel model) — which is the right tool for this problem, (c) the operational cost — who authors / maintains the custom algorithm, how is it tested and version-controlled, (d) the alternative — wait for upstream NCCL AllToAll improvements, (e) your recommendation with the specific measurement that would confirm the recommendation.

#### Answer 3 (Slingshot / EFA transition)

Should include: (a) NCCL + libfabric via `aws-ofi-nccl` or HPE's plugin — what works, what doesn't, (b) transport-abstraction penalties vs. native `net_ib` — expected busbw delta citing published benchmarks, (c) features lost — SHARP / CollNet does not exist on EFA; HPC-X SHARP-via-UCC may not translate to Slingshot, (d) env-var landscape changes — `FI_EFA_*` and `FI_CXI_*` instead of `NCCL_IB_*`, (e) operational cost of two fabric types in the same organisation.

### 3. Design review: when MSCCL is right, when it is wrong

Two short case studies (one page each):

- **"Right"** — a specific scenario where MSCCL / MSCCL++ is the right tool. Describe: the collective, the topology, the measurement that would justify, the specific algorithmic advantage.
- **"Wrong"** — a scenario where someone proposes MSCCL but shouldn't use it. Describe: the perceived problem, the real root cause, the correct fix (which is upstream of collective-library choice).

Both case studies name specific measurements, not hand-wave about "performance."

## Starter guidance

- Chapter 5's "Deciding which stack you're on" table is the backbone of the matrix; expand on it.
- MSCCL vs. MSCCL++ confusion is common. The classic MSCCL is XML-driven and plugs into NCCL; MSCCL++ is a newer GPU-kernel-level programming model. Both exist; they are not direct replacements.
- RCCL's docs page is at [ROCm docs](https://rocm.docs.amd.com/projects/rccl/) — current URL as of writing — citation-worthy.
- For the EFA / Slingshot path, `aws-ofi-nccl` has public benchmarks; use them for the "transport-abstraction penalty" number.
- When writing stakeholder answers, write *as if to that stakeholder* — procurement wants a cost + risk framing; ML research wants a technical + time-to-value framing; platform architecture wants a lifecycle + operational-cost framing.

## Acceptance criteria

You pass if **all** of:

- [ ] Comparison matrix includes at least six libraries and eight rows, with cited sources per cell.
- [ ] Three stakeholder answers, each 300-500 words, each with TL;DR / evidence / risks / follow-up measurement.
- [ ] Two case studies (MSCCL right, MSCCL wrong), each naming a specific measurement that would confirm the call.
- [ ] Every claim about performance / feature-support is cited to a primary source (vendor repo, docs, benchmark publication).
- [ ] The MSCCL-wrong case study specifically identifies a non-collective-library root cause.

## Stretch goals

- **Reproducible benchmark.** On accessible hardware, run `all_reduce_perf` on NCCL (your H100 cluster) and (if available) RCCL on an MI300X test rig. Table the busbw at 1 MiB and 256 MiB. Compare to vendor-published claims — do your measurements match?
- **Programmable-collective proof of concept.** Walk through the MSCCL "AllReduce on 8 ranks" XML example from the MSCCL repo. Get it running on a small cluster. Report the measured busbw against the equivalent NCCL built-in. This is a scoping-sized exercise — don't attempt a full workload port.
- **UCC + HCOLL deep-dive.** On an HPC-X-enabled cluster, run an Open MPI `MPI_Allreduce` that uses UCC's SHARP-aware collective component. Confirm via UCC logs that SHARP engaged. Compare busbw to NCCL's CollNet-SHARP path on the same cluster.
- **Multi-library coexistence stress test.** Launch a job that uses both NCCL (for PyTorch collectives) and MPI collectives (for e.g. a checkpoint broadcast) simultaneously. Observe how UFM allocates SHARP trees. Does scarcity produce fair-sharing or starvation?
- **Vendor-roadmap diff.** Read the last 6 months of release notes for NCCL, RCCL, oneCCL, MSCCL++, UCX. Summarise what each is prioritising in a 1-page diff — are AllToAll improvements landing everywhere? Is in-network reduction extending beyond NVIDIA? Is libfabric's EFA provider closing the gap to verbs on AWS?

## Submission format

Commit to `mod-105/exercise-04/`:

- `compare-brief.md` — the main deliverable.
- `matrix.md` — the comparison matrix (standalone, so it can be linked from runbooks).
- `case-studies/msccl-right.md` and `case-studies/msccl-wrong.md`.
- `sources.md` — cited vendor documentation.
- `measurements/` — any benchmark output (stretch).
