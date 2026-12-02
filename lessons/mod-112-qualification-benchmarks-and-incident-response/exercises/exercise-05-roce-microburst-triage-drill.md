# exercise-05: RoCE Microburst Triage Drill

**Estimated effort:** 2 hours

## Objective

Execute the Chapter 8 RoCE microburst triage against a captured (or synthesised) scenario where NCCL tail latency has risen. Correlate the NCCL p99 outliers to specific port ECN mark rates and PFC pause durations, render the fixed-vs-flapping-link decision with physical-layer evidence, and author the specific remediation (DCQCN tuning, buffer sizing, ECMP / AR, collective algorithm, scheduler policy — or physical replacement). Produce the fabric contribution to the joint post-mortem per Chapter 10.

The drill tests both the triage logic and the discipline of not pulling a cable until the counters say to.

## Prerequisites

- Chapter `08-roce-microburst-triage.md` — the six-step triage protocol and the fixed-vs-flapping decision tree.
- Chapter `09-silent-data-corruption-and-link-level-errors.md` — the physical-layer counter catalogue used in step 5.
- Chapter `10-joint-postmortem-with-sre-and-feedback-loop.md` — the contribution format for the output.
- Chapter 6 of `mod-109` — correlation protocol integrated with step 2/3.
- `mod-107-congestion-control-and-routing` — DCQCN parameter design that the remediation draws from.
- Access to **one** of:
  - A real captured incident trace from your production RoCE fabric.
  - A synthesised Prometheus snapshot with 1 hour of SLI data and a planted pathology — microburst at a specific port.
  - The solutions-repo synthetic trace in `mod-112/exercise-05/traces/` once available.

## Problem statement

You are the on-call AI network engineer. At `02:30 UTC`, your SRE peer pages you:

> *"`train-mix8x7b-v3` has had step time up 1.9× baseline for 28 minutes. 1,536 ranks on Spectrum-X RoCE. Not hung — still making progress — but every step is slow and p99 is an outlier. Can you drive the fabric investigation?"*

Available:

- All SLIs from `mod-109`'s catalogue, labelled per the schema (`switch`, `port`, `prio`, `rail`, `rank`, `host`, `nic`, `comm`).
- NCCL per-rank timing over the last hour.
- Rank-to-host-to-NIC map from the scheduler.
- Rail map from `mod-106`.
- NetQ / gNMI access to the switch fleet.
- The correlation dashboard from `mod-109` Chapter 6.
- `mlxlink` access on the HCAs.

Walk the Chapter 8 steps, document each, decide fixed-vs-flapping, and produce the remediation plus the post-mortem contribution.

## Requirements

Deliver `exercise-05/microburst-walk.md` with the structure below.

### Section 1 — Context block

- Pager time; symptom summary; affected scale.
- Fabric type (RoCE Spectrum-X; the vendor and the DCB policy in effect).
- One-sentence symptom restatement.

### Section 2 — Confirm the symptom is tail-driven

- PromQL for p50, p95, p99, p99.9 of `coll_allreduce_latency_seconds` on the affected comm.
- The pattern (monotonically worse at the tail, or uniformly worse).
- Conclusion: microburst candidate, or something else (step aside if not tail-driven).

### Section 3 — Identify slow ranks (step 1 of Chapter 8)

- Query the per-rank latency distribution.
- List of flagged ranks with their mean / p99.
- Map rank → host → NIC → rail → leaf port.

### Section 4 — Correlate to fabric-side PFC pause (step 2)

- PromQL for `fabric_pfc_pause_duration_ns` on affected ports over the symptom window.
- Identify the specific switch + port with the pause pattern.
- Characterise the pattern: periodic (collective-step-aligned) vs sustained vs spread.

### Section 5 — Correlate to ECN mark rate (step 3)

- PromQL for ECN mark ratio on the same port.
- Report the mark ratio; interpret against threshold.

### Section 6 — The fixed-vs-flapping decision (step 4)

- Walk the Chapter 8 decision tree.
- Decision: fixed or flapping.
- Justification: a specific signal that drove each branch.

### Section 7 — Physical-layer cross-check (step 5, if flapping suspected)

If the decision tree pointed at flapping, pull physical counters for both sides of the link:

- HCA side: `mlxlink -c`, FEC histogram, symbol error delta, retrain events.
- Switch side: FEC uncorrectable blocks, retrain events, in-errors.

Record the evidence — either confirming flapping (physical counter non-zero, evidence of degradation) or ruling it out (clean physical counters; the port is fine, the policy is wrong).

### Section 8 — Specific remediation (step 6)

If **fixed** verdict, name the specific policy to change:

- DCQCN parameter (which one, which old value, which new value, source for the change).
- Buffer sizing (which switch config, which old value, which new value).
- ECMP / adaptive routing (what change).
- Collective algorithm (which `NCCL_ALGO` override, for which comm).
- Scheduler policy (which placement change).

If **flapping** verdict, name the specific physical remediation:

- Reseat cable / replace optic / replace transceiver / RMA HCA / RMA switch port.

### Section 9 — Verification

- The specific test for verifying the remediation worked:
  - Fixed → NCCL p99 returns to baseline; PFC pause and ECN mark rates return to baseline; measured by snapshot post-remediation.
  - Flapping → after physical remediation, 24-hour counter watch; no new symbol errors, no FEC uncorrectable blocks, no retrain events.

### Section 10 — Fabric contribution to the post-mortem

Follow the Chapter 10 template verbatim. Sections required:

- Incident identifiers and timestamps.
- Symptom as surfaced.
- Fabric-side root cause.
- Evidence chain (numbered, cited).
- Decision (fixed vs flapping) with justification.
- Remediation applied.
- Verification.
- Proposed burn-in gate change (promote a microburst-stress test, or a per-port FEC-watch, or a specific DCQCN threshold).
- Cross-references to any related incidents.
- Sign-offs (fabric, SRE; platform notified).

### Section 11 — Retrospective

- What the Chapter 8 tree got right; which branch was unambiguous.
- What signal would have made the triage faster; propose a dashboard change.
- What the time budget looked like (did the triage fit the SRE peer's expected window?).
- One gate proposal for Exercise 7.

## Starter guidance

- **Confirm tail-driven first.** A microburst has a specific percentile signature (monotonically worse at the tail). If p50 and p99 are both up by the same factor, you are not looking at microbursts; stop.
- **Do not skip step 2's correlation.** The PFC pause duration on the leaf port is the single most load-bearing signal; a clean ECN-mark pattern on a port with no pause storm means the problem is elsewhere.
- **Fixed vs flapping is the hinge; do not get it wrong.** The default bias should be *fixed*, not flapping — microbursts without physical-layer counter evidence are almost always policy-driven. Physical remediation for a policy problem leaves the policy intact for the next incident.
- **DCQCN tuning is a narrow fix.** `Kmax` down 10%, retest, iterate. Blind big changes to all parameters simultaneously are not the production discipline; name one knob you are moving and the predicted effect.
- **A single-port pattern vs a leaf-wide pattern tells you different things.** One port with periodic pause bursts is an incast or a per-port DCQCN tuning issue; many ports with the same pattern is a policy-wide problem. Document the scope.
- **Evidence snapshots as you go.** Grafana's "Snapshot" button on every panel you cite. Post-mortem evidence has to be reproducible months later.
- **For synthesised scenarios, be explicit about the planted pathology.** If you built the trace yourself, commit the generator (`traces/generate.py`) and document the planted scenario so the drill is reviewable.
- **If verdict is "not fabric" — stop here cleanly.** If p99 is up uniformly across percentiles, or if PFC pause and ECN counters are all clean, the microburst hypothesis is wrong. Hand off to the next workflow (storage burst from a checkpoint, scheduler-induced contention, a software regression). Do not force a microburst narrative onto non-microburst data.

## Acceptance criteria

You pass if `exercise-05/microburst-walk.md` has:

- [ ] Section 1: context + tool access.
- [ ] Section 2: tail-driven confirmation with query + output.
- [ ] Section 3: slow-rank identification with rank → host → NIC → port mapping.
- [ ] Section 4: PFC pause correlation with specific port + pattern characterisation.
- [ ] Section 5: ECN mark rate on same port with interpretation.
- [ ] Section 6: explicit fixed-vs-flapping decision with justification for each branch of the tree.
- [ ] Section 7: physical-layer cross-check evidence (either confirming or ruling out flapping).
- [ ] Section 8: specific remediation named (DCQCN parameter, buffer, ECMP, collective algorithm, scheduler, or physical).
- [ ] Section 9: verification plan + evidence that remediation worked (or will work).
- [ ] Section 10: fabric contribution to the post-mortem in Chapter 10 template; gate proposal included.
- [ ] Section 11: retrospective with specific improvement proposals.
- [ ] Every PromQL / `gnmic` / `mlxlink` command verbatim.
- [ ] Every counter value backed by snapshot or committed file.
- [ ] Factual claims not verifiable against primary sources marked `<!-- needs-research: ... -->`.
- [ ] Total length 1,500–3,500 words.

## Stretch goals

- **Two scenarios of different class.** Walk a *fixed* scenario (DCQCN misconfiguration) and a *flapping* scenario (degraded optic) on the same pod. Document both.
- **Automate the correlation query.** Package steps 2 + 3 as a saved PromQL / NetQ / gNMI query bundle that the on-call rotation can run with one command.
- **DCQCN parameter proposal spreadsheet.** For the fixed-scenario remediation, build a table of candidate parameter changes with predicted effects — helps future on-calls pick an informed starting point.
- **Live-run with a `nccl-tests` incast generator.** On a small lab pod, run a `nccl-tests` ReduceScatter over a single leaf while generating cross-traffic from a second comm on the same leaf. Capture the real microburst signature.
- **Gate skeleton.** Pre-write the microburst-stress test entry for the burn-in protocol (consumed by Exercise 7's gate promotion).

## Submission format

Commit to your paired solutions repo as `mod-112/exercise-05/`:

- `microburst-walk.md` — the deliverable.
- `snapshots/` — any Grafana / NetQ / gNMI output cited.
- `queries.md` — consolidated PromQL / gNMI / NetQ commands.
- `postmortem-fabric-contribution.md` — the Chapter 10 template fill (also inlined in walk).
- `handoff.md` — remediation summary for the training team.
- Optional: `traces/` with generator + data for the synthesised scenario.
- Optional stretch files under `stretch/`.
