# exercise-01: AI Fabric Program Charter for One Team

**Estimated effort:** 2 hours

## Objective

Author the full set of program-charter artefacts for a specified team-scope AI-fabric program: the one-page charter, the capacity plan, the qualification-gate calendar, the vendor roadmap + QBR calendar skeleton, and the RACI matrix. The deliverable is the documented program itself — not a running program against real infrastructure. This is the module's integrating artefact; every other exercise feeds inputs into or derives outputs from it.

## Prerequisites

- Chapter [`01-ai-fabric-program-charter-cadence-and-handoffs.md`](../01-ai-fabric-program-charter-cadence-and-handoffs.md) — the five-artefact structure and the quarterly cadence.
- Chapter [`02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md`](../02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md) — the QBR / roadmap-review / escalation shape that Artefact 4 references.
- Chapter [`07-change-review-and-rollback-contract-with-sre.md`](../07-change-review-and-rollback-contract-with-sre.md) — the SRE-peer seam the charter encodes.
- `mod-112` Chapter [`06-acceptance-gate-thresholds-and-handback.md`](../../mod-112-qualification-benchmarks-and-incident-response/06-acceptance-gate-thresholds-and-handback.md) — the sign-off format the qualification-gate calendar references.

## Problem statement

### The reference program

You are the team-scope AI network engineer (level 35) for **`ai-fabric-east-region`**: two production AI pods today, a third landing next quarter, a fourth under architect review for year-plus out. Choose one of the two variants for pod detail (match whichever you used in `mod-112` Exercise 1 for continuity, or pick fresh):

- **Variant A — InfiniBand-centric.** `east-pod-07` (in production, 4,096 GPUs), `east-pod-08` (inbound next quarter, 8,192 GPUs), `east-pod-09` (architect-pending, 16,384 GPUs with technology choice open between IB and UEC-ready Ethernet).
- **Variant B — Ethernet-centric.** `east-pod-07` (in production, 2,048 GPUs, Spectrum-X), `east-pod-08` (inbound next quarter, 4,096 GPUs, Spectrum-X), `east-pod-09` (architect-pending, 8,192 GPUs with technology choice open between vendor-AI Ethernet and UEC-ready Ethernet).

Fictitious organisation details you may invent (name them, don't leave them implicit):

- Two sibling fabric programs in other regions (`ai-fabric-west-region`, `ai-fabric-eu-region`).
- An SRE peer team (`ai-infra-sre-east`), an architect (`ai-infra-architect-level-40`), a Platform peer (`ai-infra-platform-east`).
- Two active vendor relationships minimum (NVIDIA + one of Arista / Cisco / Juniper, or NVIDIA + a SONiC distribution); more acceptable.

### Deliverables

Commit to `mod-113/exercise-01/` in your paired solutions repo:

- `program/charter.yaml` — the one-page program charter.
- `program/capacity-plan.yaml` — the 8-quarter capacity plan (committed + forecast layers).
- `program/qualification-gate-calendar.md` — the burn-in / acceptance / hand-back calendar.
- `program/vendor-roadmap-qbr-calendar.yaml` — the QBR calendar + open-item register skeleton (populated minimally; this is a skeleton, not a full register).
- `program/raci.md` — the RACI matrix for the recurring program activities.
- `program/README.md` — how to maintain the program, the quarterly cadence, the artefact version-bump protocol.
- `program/CHANGELOG.md` — initial entry for version 2026-Q4.0 (or your chosen version).

## Requirements

### 1. Charter (`charter.yaml`)

The one-page charter per Chapter 1. Must include:

- Named owner (level 35), named escalation contact (level 40).
- Scope: compute, storage, and management fabrics across the named pods.
- Non-scope: at least two explicitly named excluded fabrics (lab, corporate WAN, etc.).
- SLO alignment: at least three SLIs this program contributes to, with the named owner (SRE peer vs this program).
- Escalation paths: one entry per stakeholder class (incident, vendor, change, capex, standards).
- Review cadence: quarterly charter review, named attendees, agenda template.

Follow Chapter 1's example skeleton. One page as rendered.

### 2. Capacity plan (`capacity-plan.yaml`)

Two layers: committed, forecast. Per-pod rows with:

- Pod ID, status (`in_production`, `inbound`, `forecast`, `decommissioning`).
- GPU count, leaf / spine / super-spine port counts at 400G and 800G as appropriate.
- Transceiver mix (SR / DR / FR variants).
- Cable count / length buckets.
- Spare ratio (typically 5–10%).
- For forecast rows, the technology-candidate column (the Chapter 4 build-vs-buy input).

Horizon: 8 quarters minimum.

### 3. Qualification-gate calendar (`qualification-gate-calendar.md`)

For every pod in the committed layer plus the next-quarter inbound:

- Burn-in window (start / end dates; which `mod-112` protocol version runs).
- Acceptance date target.
- Hand-back cut-off date (after which hand-back is a major escalation, not a routine ticket).
- Named owners on both sides: AI-NE, SRE peer, Platform peer.
- Dependencies: which artefacts must exist before burn-in begins (topology manifest from `mod-111`, QoS profile from `mod-104`, etc.).

### 4. Vendor roadmap + QBR calendar skeleton (`vendor-roadmap-qbr-calendar.yaml`)

For each named vendor relationship:

- QBR cadence (quarterly), next QBR date, attendees.
- Open-item register skeleton (empty or minimally populated — a full register is Exercise 2's output).
- Roadmap-dependencies list: which pods depend on which vendor roadmap items.
- Escalation runbook reference (link to a per-vendor runbook; may be a stub).

### 5. RACI matrix (`raci.md`)

Per Chapter 1. At least ten activities covered, including:

- Author / version-bump burn-in protocol.
- Sign off a pod for production.
- Approve a fabric config change (low / medium / high risk, separate rows).
- Author the build-vs-buy matrix.
- Run quarterly QBR.
- Promote a confirmed regression into burn-in.
- Author the change-review template update.
- Attend / contribute to UEC WG meetings.
- Approve a vendor-driven RMA.
- Approve a decommission.

Include the explicitly-not-this-role rows: principal-scope standards steering, capex sign-off, service-level on-call.

### 6. Program `README.md`

Documents:

- How to maintain the five artefacts (where each lives, which version-bumps independently, the Chapter 1 quarterly cadence as a calendar).
- The two handoff contracts (architect, SRE peer) and the artefacts that cross each seam.
- How a new engineer joining the team should read the program (reading order; artefacts to review first).

### 7. `CHANGELOG.md`

Initial version entry. Dates in ISO format, author named.

## Starter guidance

- **Draft the charter first.** The other four artefacts hang off it. A charter that cannot fit on one page is a charter with scope creep; iterate down.
- **Reuse `mod-112` Exercise 1's platform choice.** If you did Variant A there, do Variant A here; the cross-exercise coherence is part of the integrating value.
- **Keep the capacity-plan arithmetic defensible but not real.** Fictitious port counts are fine; internally consistent port counts (leaf-port × leaves ≈ compute-NIC count) are expected.
- **The RACI is where "I thought you were doing it" gets eliminated.** Err on the side of over-specifying activities. If two activities share the same R / A / C / I, the second row is still useful for clarity.
- **Explicit non-scope prevents scope creep more effectively than any policy.** Spend the time naming what the program does *not* own.
- **Signatures matter.** Where the charter says "co-signed," name the two roles. Where the RACI says "Accountable," name the single role. Multiple accountables for one activity is a RACI bug.
- **This is a scaffolding exercise, not a work-of-fiction exercise.** Invent only what's needed for internal consistency; do not invent vendor commitments.

## Acceptance criteria

You pass if `mod-113/exercise-01/program/` contains:

- [ ] `charter.yaml`: owner, escalation contact, scope, non-scope, SLO alignment, escalation paths, cadence — all named with roles.
- [ ] `capacity-plan.yaml`: 8-quarter horizon, committed + forecast layers, at least four pod rows.
- [ ] `qualification-gate-calendar.md`: every committed / inbound pod has burn-in window + acceptance date + hand-back cut-off + named owners.
- [ ] `vendor-roadmap-qbr-calendar.yaml`: at least two vendor entries with QBR cadence, roadmap-dependencies, and open-item register skeleton.
- [ ] `raci.md`: at least ten activities, including the four "not this role" rows that defend against scope creep.
- [ ] `README.md`: covers artefact maintenance, cadence, handoff contracts, and new-engineer onboarding.
- [ ] `CHANGELOG.md`: initial version entry.
- [ ] Any factual claim that cannot be verified against a primary source is marked `<!-- needs-research: ... -->`. Fictitious artefact data (port counts, pod names, person names) does not need marking; vendor roadmap commitments do.

## Stretch goals

- **Second-region sibling link.** Author a short `siblings.md` describing the cross-region coordination pattern with `ai-fabric-west-region` — the shared burn-in protocol, the shared vendor-register, the escalation-up-to-architect seam.
- **Capacity-plan sensitivity.** A scenario column in the capacity plan showing "what if the forecast slips by two quarters" — port / transceiver / cable deltas.
- **Change-review calendar.** Overlay the Chapter 7 change-review calendar on the qualification-gate calendar; show which weeks have overlapping change windows and burn-in windows.
- **Visualisation.** A single-page SVG / Mermaid diagram of the program artefacts and how they feed each other (Chapter 1's five-artefact diagram as a concrete instance).

## Submission format

Commit to your paired solutions repo as `mod-113/exercise-01/`:

- `program/charter.yaml`
- `program/capacity-plan.yaml`
- `program/qualification-gate-calendar.md`
- `program/vendor-roadmap-qbr-calendar.yaml`
- `program/raci.md`
- `program/README.md`
- `program/CHANGELOG.md`
- Optional: `program/siblings.md`, `program/sensitivity.md`, `program/change-review-overlay.md`, `program/diagram.svg` for the stretches.
