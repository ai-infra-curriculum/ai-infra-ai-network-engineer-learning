# exercise-05: Cross-Layer Correlation Drill

**Estimated effort:** 2 hours

## Objective

Execute the **eight-step correlation protocol** from Chapter 6 end-to-end on a provided (or synthesised) incident trace, producing the post-mortem contribution the fabric team hands the SRE peer. End state: a documented walk from "training is slow" to "specific device + action taken," plus a short retrospective on what the catalogue + pipeline did and did not give you.

This is the exercise that integrates everything in the module. If Chapter 2 is the catalogue, Chapter 6 is the protocol, and Chapter 7 is the handoff, this exercise is the lived experience of the three together under incident pressure.

## Prerequisites

- Chapter `02-the-ai-fabric-sli-catalogue.md` — the SLIs you will reference.
- Chapter `06-cross-layer-correlation-nccl-to-port.md` — the eight-step protocol.
- Chapter `07-boundary-with-ai-infra-sre.md` — the post-mortem contribution format.
- Access to one of:
  - A real incident trace from your production fabric (preferred — use a sanitised version).
  - A **synthesised dataset** you build yourself: a Prometheus snapshot (TSDB tarball or Victoria Metrics export) with 1 hour of fabric SLI data in which you have planted a specific pathology.
  - The **provided synthetic trace** in the solutions repo at `mod-109/exercise-05/traces/` (if available at your time of attempt; otherwise generate your own).

## Problem statement

You are the on-call AI network engineer. At `02:47 UTC`, your SRE peer pages you:

> *"Job `train-mix8x7b-v3` (comm name `train-mix8x7b-v3-world`) has had step time up 1.8× baseline for 32 minutes. 1024 ranks. Spectrum-X RoCE. Can you drive the fabric investigation?"*

You have access to the following in a shared Grafana / Prometheus (real or synthesised):

- All catalogue SLIs from Chapter 2, Prometheus-backed, with the common labels.
- NCCL per-collective timing (if the pipeline includes the NCCL profiler) or NCCL debug log tails (if not).
- Scheduler's rank-to-host placement for the job.
- Rail map from `mod-106`.
- The correlation dashboard built from Chapter 6's design.

Walk the eight steps, document each one, and identify the root cause.

## Requirements

Deliver `exercise-05/incident-walk.md` with the structure:

### Section 1 — Context block

- Incident ID, start time, duration, affected job + comm, scope (number of ranks, rails, hosts).
- Your name, role, and the pager chain.
- One-sentence symptom restatement.

### Section 2 — The walk (one subsection per step)

For *each* of the eight steps in Chapter 6:

- **Step title and goal** (one line).
- **Query or query family run** — the exact PromQL / log search / dashboard panel used. Include the query text.
- **Evidence observed** — the numbers, the series values, the screenshot captions (or ASCII-art summary if no image).
- **Conclusion at this step** — what the step told you, what was ruled out, what remains.

All eight steps. If a step is trivially satisfied (e.g., Step 7 physical-layer check shows nothing), say so explicitly; do not skip.

### Section 3 — Root-cause statement

One paragraph. "Rank X, which runs on host Y NIC Z, is attached to port P of switch S. Port P is in state Q (PFC-hot + CRC + FEC uncorrectable), which caused Y-visible pathology W. Action taken: ..."

### Section 4 — Action and verification

- What action did you take (or recommend)?
- How did you verify the SLIs returned to baseline?
- Which SLI series did you snapshot for the post-mortem?

### Section 5 — Retrospective (300–500 words)

Answer:

- **What the catalogue got right.** Which SLI was the first-visible signal, which SLI was the one that unambiguously pointed to the device?
- **What the catalogue missed.** Did you reach for an SLI that was not in the catalogue? If so, add it to the catalogue backlog with a proposal for the entry.
- **What the dashboard made easy / hard.** Panel clicks worked? Shared time cursor? Label-schema joins? If any step forced a from-scratch SQL query, note which and why.
- **Pipeline-liveness.** Did any pipeline fall behind during the incident? Did any series go `No data`? If so, it is an instance of the Chapter 7 "unmaintainable SLI" failure mode — capture it.
- **One concrete improvement.** What one change to the catalogue / pipeline / dashboard would most shorten the next similar incident?

### Section 6 — SRE handoff

A short block (10–15 lines) that goes into the SRE peer's post-mortem. The template from Chapter 7:

```
From the fabric team contribution to the post-mortem:
- SLIs that crossed threshold (in order): <list>
- Correlation protocol used: Chapter 6 steps 1–8, elapsed <mm:ss>
- Root cause device: <leaf-NN port NN>
- Root cause class: <physical / transport / scheduling / configuration>
- Proposed catalogue change: <none | described below>
- Proposed pipeline change: <none | described below>
- Links: dashboard snapshot URL, Prometheus query permalinks
```

## Starter guidance

- **Chapter 6's reference walk is the template.** Your walk can look structurally identical — same eight steps, different data.
- **Query exactly what the chapter calls for.** The step-by-step PromQL in Chapter 6 is meant to be adapted. Change the labels (`comm`, `job`, `pod`) to your scenario; keep the query shape.
- **Do not jump ahead.** The protocol's value is that it rules out layers in order. If you jump from Step 2 (rank) to Step 7 (optics) because you have a hunch, document the hunch — but then still walk the intervening steps to close them out. The retrospective should call out any shortcuts.
- **Snapshot evidence as you go.** Grafana "Snapshot" button on every panel you cite. Put the URLs in the walk. For a post-mortem to be credible, the evidence has to be reproducible.
- **For a synthesised scenario, plant the pathology first.** If you are generating the trace: pick one of the Chapter 6 scenarios (slow rank from port-side congestion driven by a degraded optic) and fabricate the SLI series accordingly. Script the trace generation in `traces/generate.py` and commit it.
- **The retrospective is the point.** Walking the protocol is table stakes; what matters is identifying a catalogue or pipeline gap — this is how both improve. If you have nothing to improve, you were lucky; still write something honest.

## Acceptance criteria

You pass if `exercise-05/incident-walk.md` has **all** of:

- [ ] Section 1 with incident identity + context.
- [ ] Section 2 covering all 8 correlation steps, each with the query / evidence / conclusion triplet.
- [ ] Section 3: a root-cause statement specific to a device, port, or configuration.
- [ ] Section 4: action taken + verification evidence.
- [ ] Section 5: retrospective with the five specific answers (catalogue hits, catalogue gaps, dashboard ergonomics, pipeline liveness, one concrete improvement).
- [ ] Section 6: SRE-handoff block in the Chapter 7 template format.
- [ ] Every PromQL query or log search is included verbatim (not paraphrased).
- [ ] Every claim of "SLI N is at value V" is backed by a snapshot or a series printout.
- [ ] Total length 1,500–3,000 words. Snapshots and tables do not count against the word limit.

## Stretch goals

- **Second incident of a different class.** The reference walk in Chapter 6 is a port-degradation + PFC-hot scenario. Walk a *different* class: a NCCL hang, a pod-wide step-time rise from a WRED regression, a storage-TC bleeding into compute-TC (TC isolation failure from `mod-107` Chapter 4). Document both.
- **Dashboard-level automation.** Convert your manual walk into a Grafana dashboard variable / drill-down chain so the next on-call rotation does not have to type the queries. Commit the dashboard JSON.
- **Pipeline-liveness runbook.** Based on Section 5's pipeline-liveness observations, write a one-page runbook for "the correlation dashboard panel shows `No data` during an incident — what do you do?" This is the Chapter 7 failure-mode-2 defence.
- **Catalogue PR.** If the retrospective identified a catalogue gap, produce a draft catalogue change (new SLI entry, threshold revision, or new false-positive filter) in the format from `exercise-01`. Submit as a `catalogue-pr.md`.

## Submission format

Commit to your paired solutions repo as `mod-109/exercise-05/`:

- `incident-walk.md` — the deliverable.
- `snapshots/` — any Grafana PNG or JSON panel exports you cite.
- `queries.md` — a consolidated list of every PromQL / log search used (one place, not scattered through the walk).
- Optional: `traces/generate.py` and `traces/data.json` if you built a synthesised trace.
- Optional: `dashboard-automation.json` if you did the dashboard stretch.
- Optional: `pipeline-liveness-runbook.md` if you did the runbook stretch.
- Optional: `catalogue-pr.md` if you did the catalogue-PR stretch.
