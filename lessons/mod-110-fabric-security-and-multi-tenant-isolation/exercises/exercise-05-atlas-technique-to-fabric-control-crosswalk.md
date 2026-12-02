# exercise-05: MITRE ATLAS → Fabric Control Crosswalk

**Estimated effort:** 1 hour

## Objective

Author the **fabric-slice ATLAS crosswalk** for one AI pod: a table that, for each ATLAS technique in scope, names the fabric-side control that defeats or impedes it and the posture signal that detects it even if the control fails.

The crosswalk is the single artefact this module hands to the `ai-infra-security` peer for joining into the enterprise-wide crosswalk. It is also the artefact an incident responder reaches for when ATLAS-formatted threat-intel arrives.

## Prerequisites

- Chapter `05-mitre-atlas-fabric-control-mapping.md` — the four tactics in scope, the mapping method, the posture-signal pattern.
- Chapter `04-zero-trust-sp-800-207-and-cisa-guidance.md` — the audit-artefact context the crosswalk sits inside.
- MITRE ATLAS matrix — [atlas.mitre.org/matrices/ATLAS](https://atlas.mitre.org/matrices/ATLAS).
- Pod baseline from Exercise 4 (or your own pod).

## Problem statement

Same pod as Exercise 4 (three tenants on one fabric, DPU-trusted hosts, MACsec on inter-DC link, UFM/NetQ/DTS telemetry pipeline). The security team wants a fabric-side ATLAS crosswalk so that when they consume an ATLAS-formatted advisory, they can tell within minutes whether the fabric's controls apply, which posture signals to watch, and where the gaps are.

## Requirements

Deliver `exercise-05/atlas-crosswalk.md` (the crosswalk document) plus `exercise-05/atlas-crosswalk.csv` (the machine-readable version).

### Crosswalk scope

In-scope ATLAS tactics (per Chapter 5):

- Credential Access
- Discovery
- Lateral Movement
- Collection

Secondary scope (one or two entries each, enough to show the mapping):

- Defense Evasion (silent-fail postures)
- Impact (fabric DoS)
- Persistence (DPU firmware)

Out of scope: every other tactic. Explicitly state this at the top. The `ai-infra-security` peer owns the rest.

### Per-entry fields

Each ATLAS technique in scope becomes one row:

| Field | Content |
|---|---|
| `atlas_id` | The current ATLAS technique ID (AML.TXXXX). Pin to a matrix-version date. |
| `atlas_name` | Short name from the ATLAS matrix. |
| `tactic` | The ATLAS tactic. |
| `fabric_mechanism` | Specific behaviour on the fabric. |
| `primary_controls` | The Chapter-1/2/3 controls that defeat or impede the technique. Each control annotated with its chapter + a one-line summary. |
| `posture_signals` | Metrics / counters that detect the technique attempting to exercise itself even if a control fails. Cross-reference to `mod-109` catalogue entries. |
| `severity` | Low / Medium / High / Critical — your judgement with a one-sentence rationale. |
| `boundary_to_peer` | If the `ai-infra-security` peer also contributes to defeating this technique, name the peer-side control. |
| `evidence_artefact` | Where in the pod one looks for the control's working state (config file, dashboard, Prometheus query). |

### Content requirements

- **At least 8 Credential-Access + Discovery + Lateral-Movement + Collection entries total.** Use Chapter 5's table as a starting skeleton — the four tactics each have 3–5 named techniques there.
- **At least one entry each** for Defense Evasion, Impact, Persistence.
- **At least one entry explicitly marked "fabric has no primary control; detection only"** — the crosswalk is honest about gaps.
- **At least one entry joined to an `ai-infra-security` peer control** — a lateral-movement or collection technique that requires both fabric and model-artefact controls to fully address.

### Matrix-version pinning

- First line of the markdown names the ATLAS matrix version (date-stamped) you are crosswalking against. ATLAS IDs renumber; pinning the date keeps the crosswalk reviewable in six months.
- For any technique where the current ID is uncertain across matrix revisions, mark with `<!-- needs-research: ATLAS ID current as of <date> -->` rather than guessing.

## Starter guidance

- **Chapter 5's four tables are the seed data.** Copy them. Promote each row into the fuller schema. Add ATLAS IDs by looking them up in the matrix at [atlas.mitre.org](https://atlas.mitre.org/).
- **Severity is a judgement call, justified in one sentence.** A technique that could enable weights exfiltration should be `Critical`; a discovery technique that only enumerates topology should be `Medium`.
- **Posture signals must already exist or must be a `mod-109` candidate.** A posture signal that would require new telemetry infrastructure should be marked as such — proposing it is useful; implying it exists is a lie.
- **The boundary-to-peer field is not optional.** The ATLAS techniques most often have a fabric *contribution* alongside a peer-owned primary control. Say so explicitly.
- **Honesty about gaps strengthens the artefact.** An auditor's trust is built by the gap entries, not by the "we have a control for everything" entries. Mark the ones where the fabric is detect-only, and where the primary defense is elsewhere.
- **CSV format is the integration surface.** The CSV is what the enterprise SIEM / crosswalk tooling will consume. Use consistent column names, stable value vocabulary (High / Medium / Low), and quote strings containing commas.

## Acceptance criteria

You pass if `exercise-05/` has **all** of:

- [ ] `atlas-crosswalk.md` and `atlas-crosswalk.csv` both present.
- [ ] Matrix version is pinned (date) in the first line.
- [ ] At least 8 entries across Credential-Access / Discovery / Lateral-Movement / Collection.
- [ ] At least one entry each for Defense Evasion, Impact, Persistence.
- [ ] Every entry has all nine fields populated (id, name, tactic, mechanism, primary controls, posture signals, severity, boundary, evidence).
- [ ] Every primary-controls cell cites a specific chapter in this module.
- [ ] Every posture-signals cell cites a `mod-109`-style metric that exists or is explicitly flagged as a new catalogue proposal.
- [ ] At least one entry marked "detection only; fabric has no primary control" — the crosswalk is honest.
- [ ] At least one entry joined with the `ai-infra-security` peer with named peer-side control.
- [ ] Every uncertain ATLAS ID is marked `<!-- needs-research: ... -->` rather than guessed.

## Stretch goals

- **Join demo.** Produce a one-page example of the joined crosswalk — one technique with both fabric and peer rows merged — as the artefact format the two teams would share.
- **Automation sketch.** Pseudo-code for a script that joins the fabric CSV with the peer's CSV on `atlas_id` and produces the enterprise view. Not working code; the design.
- **Three-years-from-now entry.** Pick one ATLAS technique the fabric *currently* has no primary control for, and propose the fabric capability that would change it. Flag it as roadmap.
- **Response-runbook reference.** For the two highest-severity entries, cross-reference the Exercise 4 failure-modes playbook (or `mod-112`'s incident playbooks once authored) so the crosswalk is actionable mid-incident.

## Submission format

Commit to your paired solutions repo as `mod-110/exercise-05/`:

- `atlas-crosswalk.md` — the prose crosswalk + scope statement.
- `atlas-crosswalk.csv` — the machine-readable version.
- Optional: `join-demo.md`, `join-automation-sketch.md`, `roadmap-entries.md`, `response-runbook-links.md` for stretch goals.
