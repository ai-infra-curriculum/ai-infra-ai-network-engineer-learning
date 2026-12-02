# exercise-03: IB vs. Ethernet vs. UEC Build-vs-Buy Matrix

**Estimated effort:** 2 hours

## Objective

Score at least four candidate fabrics for a specified cluster along the five axes of Chapter 4 — cost, performance, operator-fit, roadmap, vendor-risk — and defend the resulting recommendation in writing. The defence, not the numbers, is the deliverable your architect accepts.

## Prerequisites

- Chapter [`04-build-vs-buy-matrix-ib-ethernet-uec-proprietary.md`](../04-build-vs-buy-matrix-ib-ethernet-uec-proprietary.md) — the matrix structure and the five-axis scoring approach.
- Chapter [`03-vendor-landscape-merchant-silicon-platforms-and-optics.md`](../03-vendor-landscape-merchant-silicon-platforms-and-optics.md) — the landscape the candidates come from.
- Exercise 02 output — at least two vendor profiles that give you the per-vendor roadmap + failure-mode detail.

## Problem statement

### The cluster to decide for

Choose **one** scenario. Each is fictitious but realistic; pick the one that stretches your current experience most.

**Scenario A — The research AI cluster.** 4,096 GPUs, mixed workload (large-language-model pre-training 60%, vision + multi-modal 30%, HPC-adjacent 10%), operator team of 3 fabric engineers with strong Ethernet experience and medium IB experience, 36-month roadmap horizon, multi-vendor procurement preference, moderate budget flexibility, SLO targets emphasising p99 collective efficiency.

**Scenario B — The LLM training cluster.** 16,384 GPUs, dominant workload is large-scale transformer pre-training (>90%), operator team of 5 fabric engineers with strong SONiC + medium IB experience, 36-month roadmap horizon, strong multi-vendor preference (dual-sourcing is a requirement), tight budget, SLO targets emphasising throughput at steady state.

**Scenario C — The inference-and-fine-tuning cluster.** 2,048 GPUs, workload mix 40% inference serving + 60% fine-tuning / RLHF, team of 2 fabric engineers with strong Ethernet background and no IB background, 24-month roadmap horizon, strict multi-tenancy requirements (many smaller tenants), moderate budget, SLO targets emphasising tenant isolation and tail latency.

### Candidates to score

**At least four** of the following:

- **Candidate IB** — NVIDIA Quantum-class InfiniBand.
- **Candidate SpX** — NVIDIA Spectrum-X (Ethernet + BlueField-3 + Spectrum RoCE enhancements).
- **Candidate ArAI** — Arista 7800R4 AI Spine with EOS Smart AI Suite.
- **Candidate CiAI** — Cisco Nexus / Silicon One AI design.
- **Candidate JuAI** — Juniper QFX / PTX managed via Apstra.
- **Candidate SONiC-WB** — SONiC on Tomahawk white-box, operator-owned NOS automation.
- **Candidate UEC** — UEC-ready Ethernet via one of the above vendors' UEC-aligned product line.
- **Candidate Prop** — a proprietary fabric: HPE Cray Slingshot, or (for the cloud-crossover case only) AWS SRD on EFA.

If you include Candidate Prop, treat it rigorously — include the cloud-migration implications in the operator-fit and vendor-risk axes.

### Deliverables

Commit to `mod-113/exercise-03/` in your paired solutions repo:

- `matrix/scenario.md` — the operator-profile summary and the chosen scenario.
- `matrix/matrix.yaml` — the structured matrix with scores, weights, and justifications per cell.
- `matrix/rendered-matrix.md` — a human-readable rendering of the matrix for reviewer consumption.
- `matrix/weights.md` — the weighting rationale.
- `matrix/defence.md` — the written defence (2–4 pages).
- `matrix/sensitivity.md` — the sensitivity analysis.
- `matrix/README.md` — how to re-run the matrix on weight / candidate / landscape change.

## Requirements

### 1. Operator profile (`scenario.md`)

- State the scenario and the operator profile in 1–2 pages.
- Include the specific SLI priorities (step-time, busbw, tail latency, isolation, availability — rank or weight them).
- Note any constraints that are non-negotiable (dual-sourcing, team-size-driven operator-fit caps, specific scheduler integration requirements).

### 2. Matrix (`matrix.yaml` + `rendered-matrix.md`)

Structured scoring per candidate per axis:

```yaml
operator_profile: scenario-B-llm-training
weights:
  cost:          0.20
  performance:   0.30
  operator_fit:  0.20
  roadmap:       0.15
  vendor_risk:   0.15

candidates:
  - id: ib-nvidia-quantum
    name: "InfiniBand (NVIDIA Quantum-class)"
    scores:
      cost:
        value: 3
        justification: "..."
        sources: [...]
      performance:
        value: 5
        justification: "..."
        sources: [...]
      operator_fit:
        value: 3
        justification: "..."
        sources: [...]
      roadmap:
        value: 4
        justification: "..."
        sources: [...]
      vendor_risk:
        value: 2   # higher = better; here lower = more risk
        justification: "..."
        sources: [...]
    weighted_total: <computed>
    known_strengths: [...]
    known_weaknesses: [...]
    mitigations_if_chosen: [...]

  - id: spectrum-x-nvidia
    ...
```

The rendered-matrix is the same data as a human-readable Markdown table + a per-candidate paragraph of strengths / weaknesses / mitigations.

### 3. Weighting (`weights.md`)

- Name the weights and defend each with 1–3 sentences. Where a Finance / Procurement / SRE stakeholder would weigh differently, note the alternative and what it would change.
- Do not use arbitrary weights. Each weight ties to a stated priority in `scenario.md`.

### 4. Defence (`defence.md`)

2–4 pages. Per Chapter 4:

- **Operator profile summary.** One paragraph.
- **Shortlisted candidates.** 2–4 shortlist after a first-pass screening of the full candidate set. Justify the shortlist.
- **Weighted total + sensitivity.** Show the ranking under the baseline weights and under 1–2 weight-shift scenarios.
- **Recommendation.** One candidate (or a small number with a tiebreaker). Written as "we recommend X, because Y and Z dominate for our profile; known weaknesses are A and B, with mitigations C and D."
- **Risks accepted.** The risks that remain after the recommendation and the chosen mitigations.

Written in a voice an architect accepts or revises; a Director reads the recommendation + risks sections.

### 5. Sensitivity (`sensitivity.md`)

- Show how the ranking changes under at least two weight shifts (e.g., "Finance pushes cost weight to 0.4; the result becomes X" and "SRE pushes operator-fit weight to 0.4; the result becomes Y").
- Show how the ranking changes under at least one candidate-score shift (e.g., "if UEC confidence improves by 1 point as the 1.1 spec lands in vendor NOS, the ranking becomes Z").

### 6. `README.md`

- How to re-run the matrix: who owns the re-run cadence, what triggers a re-run (major vendor announcement, UEC release, team composition change), how long a re-run should take.
- Where this document feeds into (Exercise 4, program capacity plan).

## Starter guidance

- **Spend an hour on the profile and the weights before scoring.** The scores are easier when the profile + weights are tight. If you score first and then adjust weights to match, the matrix is not defensible.
- **Ground every justification in sources.** Vendor datasheets, your Exercise 2 vendor profiles, published benchmarks, operator case studies. "I think" is not a justification.
- **Discount vendor-published performance numbers.** Vendor numbers are best-case; operator-realised is typically 80–95% of best-case. State your discount factor and base it on something cite-able.
- **Operator-fit is often the deciding axis.** Especially when cost and performance are similar across candidates. Spend time on this one.
- **Do not assume IB loses in 2026. Do not assume IB wins in 2026.** Either default is wrong. The matrix is what tells you which fits your profile.
- **The proprietary candidate is a real candidate only if your scenario allows cloud / vertically-integrated procurement.** If it does not, mark it explicitly out-of-scope and do not include it in the shortlist.
- **A candidate that scores high but has unquantified roadmap risk is a candidate with a mitigation requirement, not a disqualification.** Name the mitigation; it's on the defence.

## Acceptance criteria

You pass if `mod-113/exercise-03/matrix/` contains:

- [ ] `scenario.md`: operator profile + SLI priorities + non-negotiable constraints.
- [ ] `matrix.yaml` + `rendered-matrix.md`: at least four candidates, five axes, every cell has a justification + sources.
- [ ] `weights.md`: every weight defended with a stated priority tie.
- [ ] `defence.md`: 2–4 pages, with operator profile, shortlist, weighted total + sensitivity, recommendation, mitigations, accepted risks.
- [ ] `sensitivity.md`: at least two weight shifts + one candidate-score shift.
- [ ] `README.md`: re-run cadence + feeder relationships.
- [ ] No fabricated benchmarks, metrics, or vendor commitments.

## Stretch goals

- **TCO model.** A spreadsheet or YAML TCO model that computes per-port 5-year TCO from BOM inputs; feed it into the cost score.
- **Second scenario.** Re-run the matrix for one of the alternative scenarios (A, B, or C) you did not initially choose; produce the delta.
- **UEC-adoption cadence overlay.** For Candidate UEC, chart a quarter-by-quarter adoption timeline tied to vendor UEC commitments; show how the score would evolve over 8 quarters.
- **Integration with Exercise 2.** Explicitly cite each vendor's failure-mode entries from Exercise 2 in the vendor-risk axis justifications.

## Submission format

Commit to your paired solutions repo as `mod-113/exercise-03/`:

- `matrix/scenario.md`
- `matrix/matrix.yaml`
- `matrix/rendered-matrix.md`
- `matrix/weights.md`
- `matrix/defence.md`
- `matrix/sensitivity.md`
- `matrix/README.md`
- Optional: `matrix/tco-model.yaml`, `matrix/scenario-alt.md`, `matrix/uec-adoption-cadence.md` for the stretches.
