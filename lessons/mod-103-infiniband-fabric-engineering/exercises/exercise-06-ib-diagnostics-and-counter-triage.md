# exercise-06: InfiniBand Diagnostics and Counter Triage

**Estimated effort:** 3 hours

## Objective

Walk a **simulated incident** end-to-end — from the initial page, through counter-driven triage, to the four-sentence handoff to SRE. Produce a **triage runbook entry** that your team can use next time the same incident shape recurs.

The exercise rewards *correct process* as much as a correct answer. The deliverable is less the diagnosis and more the written-down flow that would produce it reliably.

## Prerequisites

- Chapter `06-ib-diagnostics-and-counters.md`.
- Chapter `07-boundary-with-ai-infra-sre.md`.
- Access to an IB fabric — a lab is ideal; `ibsim` is a reasonable alternative; purely paper-based is acceptable if you commit to realistic numbers.
- `ibdiagnet`, `perfquery`, `mlxlink`, `iblinkinfo`, `smpquery`, `saquery`, `sminfo`.

## Problem statement

You are the on-call AI Network Engineer. SRE pages you at **15:42** with:

> **SEV3 — fabric suspected.** Four customer training jobs across different nodes in pod-Zeta are reporting intermittent `IBV_WC_RETRY_EXC_ERR` on their RC QPs. Jobs are limping — not failing hard — but step-time is 25-30 % higher than yesterday's baseline. Three other pods are unaffected. We need a yes/no on "is the fabric causing this" and if yes, a remediation path. Comms promised customer an update at 16:30.

You have:

- UFM telemetry for pod-Zeta.
- The full IB diagnostics toolbox on every host.
- A junior engineer available for straightforward tasks.

## Requirements

Produce the following artefacts.

### 1. The triage log

A minute-by-minute (or step-by-step) log of what you did, with:

- Timestamp.
- Command run / action taken (with exact command line, hostnames anonymised).
- Captured output (truncated to the salient lines, with a pointer to the full output in a separate file).
- One-sentence interpretation of what it meant.

Target: a 20-25 step log over about 40-50 minutes of triage, modelled on the triage flow in Chapter 6.

### 2. The root-cause hypothesis

A 1-2 paragraph writeup naming your best hypothesis for the cause, with:

- The evidence chain from physical layer up to the user-visible symptom.
- At least two alternative hypotheses you ruled out and how.
- The specific counter + command output that seals the diagnosis.

Pick one of the realistic scenarios below (or author one of equivalent complexity):

- **Scenario A: Marginal NDR cable.** FEC errors climbing on a specific ISL; SM re-routed 24 hours ago; new path crosses a congested spine; `PortRcvErrors` on one switch port.
- **Scenario B: pKey table desync.** After a partition change at 14:00, two switches in pod-Zeta failed to apply the new pKey table due to an SM sweep that timed out; `PortRcvDiscards` ticking.
- **Scenario C: Firmware mismatch after a partial roll.** A fraction of HCAs got a firmware update that changed their SL-to-VL mapping behaviour; collective traffic lands on an unexpected VL with less credit.
- **Scenario D: SHARP tree misallocation.** UFM's SHARP AM allocated a tree that overlaps a marginal switch after a routing change; small-message collectives spike in latency.
- **Scenario E (open).** Your choice — a credible fabric incident you have seen or can construct from the lecture material.

### 3. The remediation plan

A short plan for the chosen scenario. Must include:

- Immediate action (what you do in the next 5 minutes).
- Containment action (what you do in the next 30 minutes).
- Long-term action (what you do in the next week).
- Blast radius of each.
- Rollback plan for each.

### 4. The handoff to SRE

The four-sentence handoff from Chapter 7: root cause, what you did, residual risk, what SRE owns.

### 5. The runbook entry

Convert your ad-hoc triage flow into a runbook entry that could be published in your team's runbook repository:

- **Alert:** the signature that would trigger this entry (e.g., alert name + threshold + predicates).
- **Severity:** SEVx grading with branching criteria.
- **First responder:** who SRE pages first.
- **Diagnostic steps:** numbered list of commands with expected outputs.
- **Remediation steps:** numbered list with blast-radius callouts.
- **Escalation criteria:** when to page the network on-call vs. keep the SRE on it.
- **Post-incident:** what to capture for the post-mortem.

### 6. The post-mortem skeleton

A one-page skeleton of the blameless post-mortem that SRE would own — the fabric-side technical sections you would contribute:

- Fabric-side timeline (counter-grounded).
- Root cause (physical-layer-up).
- Why diagnosis took as long as it did, if more than 30 minutes.
- Action items (what observability, what alerting, what runbook changes).

## Starter guidance

- Model the triage on Chapter 6's canonical flow — fabric scan first, then `ibdiagnet`, then path trace, then verbs, then physical layer.
- The best exercises are the ones where you **plan the scenario** before you solve it — pick a scenario, construct the evidence (realistic counter values at realistic timestamps), then triage *against* your own construction. This forces you to distinguish "what evidence points where".
- For simulated outputs, keep numbers plausible: `PortRcvErrors` of 2300 over 20 min is realistic for a marginal cable; 2.3B is not.
- The runbook entry is the most valuable artefact long-term. Invest in making it precise.
- The post-mortem skeleton is practice for a role you will do every quarter. The point is *clarity* — a reader who was not in the incident should still be able to follow.
- Resist the urge to write a 5-page essay. The exercise rewards concision — 20 steps, 4 sentences, 1 page.

## Acceptance criteria

You pass if your deliverables include **all** of:

- [ ] A triage log with at least 15 steps, each with timestamp + command + output excerpt + interpretation.
- [ ] A root-cause hypothesis with at least two alternatives ruled out and the specific counter output that seals the diagnosis.
- [ ] A remediation plan with immediate / containment / long-term and an explicit blast radius + rollback for each.
- [ ] A four-sentence handoff that follows the Chapter 7 template.
- [ ] A runbook entry in the format described, publishable to a team runbook repo as-is.
- [ ] A post-mortem skeleton with fabric-side timeline, root cause, and action items.
- [ ] Every counter, command, or tool output is either from the real fabric or convincingly plausible (no fabricated numbers out of proportion).

## Stretch goals

- **Multi-scenario triage.** Pick two scenarios and present them side-by-side. The differential diagnosis — "if these were the symptoms, what would change my hypothesis" — is a senior-engineer skill.
- **Chaos test.** In a lab or staging environment, inject the failure (pull a cable; temporarily wedge an SM; `mlxconfig` a non-production HCA) and run the triage for real. Document the gap between what you *modelled* and what actually happened.
- **Alert gap audit.** From your triage, write down every signal you *needed* and compare against what your observability stack actually emits. Produce a gap list for `mod-109`.
- **Automation.** For the `ibdiagnet` + perfquery flow, author a small script that runs a scheduled scan and emits a counter-rate CSV. Note what's hard about automating this — PerfMgr's existence is partly because ad-hoc scripts are fragile.
- **Cross-team retrospective.** Pretend the post-mortem has a line-item blaming the fabric team for "slow triage". Rebut with specific evidence from your runbook.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-06/`:

- `triage-log.md` — step-by-step log.
- `hypothesis.md` — the root-cause writeup.
- `remediation.md` — the plan.
- `handoff.md` — the four-sentence handoff.
- `runbook.md` — the runbook entry.
- `postmortem-skeleton.md` — the PM skeleton.
- `raw-outputs/` — full `ibdiagnet`, `perfquery`, `mlxlink`, etc. outputs referenced in the log.
- `scenario.md` — a one-paragraph statement of which scenario you chose and (if simulated) the baseline evidence you authored.
- `sources.md` — cited documentation.
