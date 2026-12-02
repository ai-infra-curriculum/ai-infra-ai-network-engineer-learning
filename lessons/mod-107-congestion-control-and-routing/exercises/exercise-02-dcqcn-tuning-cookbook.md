# exercise-02: DCQCN Tuning Cookbook

**Estimated effort:** 3 hours

## Objective

Produce a **DCQCN tuning cookbook document** for a specific target pod — a document that lists every parameter touched, the value chosen, the rationale, and the validation evidence. End state: a config-plus-rationale artefact that could be handed to a peer and defended under a code-review-grade read.

This is the artefact Chapter 2 named "the documented tuning rationale." Writing one for a real pod is the exercise.

## Prerequisites

- Chapter `02-dcqcn-tuning-cookbook.md` (the recipe).
- Chapter `04-qos-and-traffic-class-mapping.md` (the TC policy you tune inside).
- Chapter `06-ecn-aqm-pfc-standards.md` (the standards grounding).
- `mod-104` Chapters 2 and 3 for the first-principles mechanics and per-NOS syntax.
- Access to NVIDIA DOCA / MLNX_OFED / Spectrum-4 or equivalent switch and NIC documentation. Offline or simulated (NVIDIA Air is a reasonable substrate).
- A worksheet or markdown editor.

## Problem statement

You are the AI network engineer for a 1024-GPU H100 pod under NDA with a vendor baseline. The platform is:

| Component | Model / Version |
|---|---|
| GPUs | 128 DGX H100 servers × 8 H100 GPUs = 1024 |
| NIC | ConnectX-7 NDR 400 Gb/s (one per GPU) |
| Leaves | NVIDIA Spectrum-4 SN5600 (64× 800 Gb/s or 128× 400 Gb/s mode) |
| Spines | NVIDIA Spectrum-4 or Quantum-2 (pick one and state it) |
| NOS | SONiC (pick one — Cumulus or SONiC) |
| OFED | MLNX_OFED 24.x / DOCA 2.x |
| MTU | 9000 B |
| Cabling | DAC in-rack (5 m), OM4 fibre inter-rack (up to 100 m) |
| Workload | NCCL AllReduce-dominated LLM training |

Target: AllReduce busbw ≥ 85% of 400 Gb/s per GPU on a 1024-way all_reduce at 1 GB message size; PFC tx rate < 0.1% of port-seconds; zero PFC watchdog storm events in 72-hour burn-in.

Build and document the DCQCN config to hit that target.

## Requirements

Deliver `dcqcn-cookbook.md` structured as the following seven sections. Each section must include **every parameter listed, the value chosen, the rationale (one sentence), and a validation step (how will you confirm this is correct?).**

### Section 1 — Platform baseline

- Switch SKU, NOS version.
- NIC firmware revision.
- Link speed and MTU per tier.
- Cable types and lengths per link class.
- Workload profile (collective, message sizes, rank count, QPs per rank).

Rationale target: "if any of these change, the rest of this document is invalidated."

### Section 2 — Buffer admission policy

- Vendor buffer profile chosen (e.g. Spectrum-4 `roce-ai`).
- Per-pool allocation: dedicated lossless, headroom, shared dynamic, egress reserved.
- Headroom per port speed and cable class (DAC vs. OM4).
- The command sequence that applies this profile on your chosen NOS.

Validation: `nv show qos` / `show buffer configuration` output you expect to see, with the specific numbers.

### Section 3 — PFC configuration

- Which priorities are PFC-enabled (should be 3 only, from the TC policy in Chapter 4).
- XOFF / XON thresholds (expressed as a percentage of dedicated pool, not absolute).
- PFC watchdog settings: detection time, restoration time, polling interval.
- The command sequence per NOS.

Validation: `show priority-group pfcwd` / `show interfaces counters pfc` output — the specific per-priority counters that must be zero or nonzero after test traffic.

### Section 4 — ECN WRED curve

- Per TC: `Kmin`, `Kmax`, `Pmax`.
- Above-`Kmax` behaviour (should be mark-100%-never-drop for TC3).
- Rationale for each number: chosen as Microsoft reference × (400 Gb/s / 100 Gb/s), or chosen differently (defend).
- The command sequence per NOS.

Validation: synthetic incast test. Describe: how you'll generate congestion, which counter (`wred_marked`) to read, what value you expect under load.

### Section 5 — NIC-side DCQCN parameters

- Per parameter (`rpg_time_reset`, `rpg_byte_reset`, `rpg_ai_rate`, `rpg_hai_rate`, `rpg_gd`, `rpg_min_dec_fac`, `rpg_min_rate`, `min_time_between_cnps`, `cnp_dscp`, `cnp_802p_prio`): the value.
- For each, mark as "default (preserved)" or "deviation from default — justify."
- If any deviation, name the A/B evidence that justifies it.

Validation: `mlnx_qos -i <iface>` and `cat /sys/class/net/<iface>/ecn/roce_rp/*` output you expect to see.

### Section 6 — CNP class

- Which priority (PCP) and DSCP.
- ETS treatment (strict priority at every hop).
- Rate limit per QP.
- The switch-side config that places CNPs on the correct queue at every hop.

Validation: per-tenant / per-QP CNP byte-rate observation — where you'll see it, what you expect.

### Section 7 — Monitoring and validation

- Full counter list with 1-second-granularity dashboards.
- Alert thresholds:
  - `pfc_tx` sustained > 1 s on any port → alert.
  - `pfc_watchdog_storm_detected` ≥ 1 → page.
  - `wred_marked` = 0 during AllReduce at target scale → investigate.
  - `rx_prio3_discards` ≥ 1 → page (lossless was violated).
  - Any deviation from vendor buffer profile → investigation ticket.
- Burn-in protocol: 72-hour continuous AllReduce, specific NCCL-tests command, pre/post counter snapshots, pass/fail criteria.

## Starter guidance

- **Follow the chapter's tuning order** (buffer → PFC → WRED → NIC → watchdog). Don't shortcut — a section earlier that is wrong invalidates the sections after.
- **Preserve defaults in Section 5 unless you have A/B evidence.** The exercise is explicitly to defend firmware defaults, not to optimise them creatively.
- **Write Section 1 last once Section 2–6 are stable.** The baseline is the "if these change" guard — easier to write after you know what you depend on.
- **For the per-NOS syntax** — pick one NOS (SONiC or Cumulus) and stick with it. Writing both halves is not required; the point is a coherent single-platform recipe.
- **Section 4's rationale should mention Chapter 1's DCQCN research lineage.** The 150 KB / 1.5 MB / 5% starting point is the Microsoft Azure reference; cite it.
- **Do not invent values.** Where you don't know, insert `<!-- needs-research: ... -->` and move on. Partial credit for a documented hole is better than a fabricated number.
- **The validation steps are what distinguish a cookbook from a recipe.** Every parameter needs an observable consequence that confirms it was set correctly.

## Acceptance criteria

You pass if `dcqcn-cookbook.md` has **all** of:

- [ ] All seven sections present.
- [ ] Every parameter from Chapter 2 is listed with a chosen value, a one-sentence rationale, and a validation step.
- [ ] A chosen NOS is named and config snippets use its syntax.
- [ ] Section 5 preserves every firmware default, or justifies any deviation with named A/B evidence.
- [ ] Section 7 lists at least five counters with alert thresholds and a 72-hour burn-in protocol.
- [ ] The document is coherent — Section 2's buffer profile is consistent with Section 3's PFC thresholds, Section 4's WRED numbers scale from the reference at the claimed link speed, Section 6's CNP class is consistent with Section 3's PFC priority (CNPs are *not* on a PFC-enabled priority).
- [ ] At least one `<!-- needs-research: ... -->` marker if there is a value you could not verify — do not fabricate.
- [ ] Total length 2,500–5,000 words.

## Stretch goals

- **Second pod — Quantum-2 InfiniBand.** Rewrite Section 3 and 4 for an IB fabric. What's different? Which parameters have IB equivalents and which don't? (Hint: PFC becomes credit-flow; ECN becomes IB-CC / FECN-BECN.)
- **800 Gb/s Blackwell generation.** Re-scale Sections 2 and 4 for ConnectX-8 at 800 Gb/s on Spectrum-4 or Quantum-X800. What assumptions break?
- **Spectrum-X in-fabric CC enabled.** How does Section 4 change when in-fabric CC is on? What validation steps change?
- **Multi-NOS mixed fleet.** Design the migration: Section 4 on half the switches is SONiC, the other half Cumulus. How do you keep the DSCP → TC → WRED mapping consistent?

## Submission format

Commit to your paired solutions repo as `mod-107/exercise-02/`:

- `dcqcn-cookbook.md` — the main deliverable.
- `validation-scripts/` — (optional) the shell scripts or Python helpers that implement the validation steps, if you have a staging environment to run them in.
- `counter-dashboard-stub.md` — (optional) sketch the dashboard panels.
