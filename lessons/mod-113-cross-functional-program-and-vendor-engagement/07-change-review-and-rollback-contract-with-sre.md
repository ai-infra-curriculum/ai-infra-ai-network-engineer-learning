# The Change-Review-and-Rollback Contract with the SRE Peer

Chapter 6 taught you how to render and apply fabric config. This chapter is how you ship those changes without losing the SRE peer's trust. The automation stack on its own gives you execution; the contract gives you *operational safety as a joint discipline with the team that owns the service SLO.*

The SRE peer owns the change calendar for the service your fabric supports. They decide when changes can land, what evidence must accompany them, and what the rollback expectation is. Your automation produces the changes; the contract is how your changes integrate with their calendar, their evidence expectations, and their rollback expectations. When the contract is explicit, every change is routine. When it is implicit, every change is a negotiation.

Primary references:

- Google SRE book, Part III Chapter 32 (*Change Management*), Chapter 18 (*Software Engineering in SRE*). [sre.google/sre-book](https://sre.google/sre-book/).
- Google SRE workbook, chapters on error budgets and change-management policies. [sre.google/workbook](https://sre.google/workbook/).
- AWS *Operational Readiness Review* (ORR) — public templates and discussions. [docs.aws.amazon.com/wellarchitected/latest/operational-readiness-reviews](https://docs.aws.amazon.com/wellarchitected/latest/operational-readiness-reviews/).
- GitHub *ChatOps + incident response* practices (internal blog posts, generic patterns in the DevOps literature).

## What the contract is

A written agreement, co-signed by the AI-NE lead (you) and the AI-SRE lead, covering:

1. **What a "change" is.** Not every operation is a change; `nv show` or reading telemetry is not. Not every change is reviewable; emergency rollback of a failed canary is not.
2. **The change-review template.** What the reviewer sees for each proposed change.
3. **The staging policy.** Canary → rail → pod → cluster, with evidence between stages.
4. **The rollback expectations.** Automatic vs manual, who pages, who signs the acceptance.
5. **The error-budget interaction.** How a failed change debits the error budget and what that gates.

The contract is a single-page document in your program repo, versioned, reviewed on the Chapter 1 quarterly cadence.

## What counts as a change

Define it crisply — lacking definitions is where contracts leak.

**Not changes** (no review, no ticket, no change log):

- Read-only telemetry queries (`nv show`, `show ip bgp summary`, gNMI subscriptions).
- Burn-in and acceptance runs (`mod-112`) — they do not modify production state.
- Playbook dry-runs (`--check --diff`) — they do not modify the device.

**Changes** (subject to review and contract):

- Any `nv apply`, `config save`, `commit`, `write memory`, or equivalent.
- Any `config_db.json` injection, any gNMI SET.
- Any addition / removal of a device from the fabric.
- Any software upgrade (NOS, DPU firmware, HCA driver) that touches a live device.
- Any CLI-executed command that modifies state (including on an approved emergency-bypass lane).

**Emergency changes** (reviewed after the fact, but immediate):

- Taking a device out of service during an active incident.
- Reverting a failed canary (automated).
- Breaking a BGP neighbour to drain a broken link.

Classifying correctly on entry is the first discipline. A change that is later classified as "we thought it was read-only, but it dropped a BGP session" is a post-mortem row, every time.

## The change-review template

Every change has a ticket in the SRE-owned change system (JSM, Jira, Linear — whatever your organisation uses). The template:

```markdown
# Change: <short description>

## Change identity
- Change ID: <auto-assigned>
- Author: <you@example.com>
- Reviewer: <another-ai-ne@example.com>
- SRE change-advisor: <sre-lead@example.com>
- Risk: low | medium | high | emergency
- Blast radius: 1 switch | 1 rail | 1 pod | multiple pods

## Change description
<one paragraph: what, why, on which pod>

## Links
- PR: <link to fabric-config repo PR>
- NetBox-IaC PR: <link if applicable>
- Rendered diff: <link to CI artefact>
- Simulation pass: <link to Containerlab / Batfish run>
- Related incident / ticket: <link if change comes from an incident post-mortem>

## Pre-change evidence
- `mod-109` SLI baseline (training step-time p99, AllReduce busbw p99, pod availability) for last 7 days: <value, link>
- Fabric counters baseline: <symbol-error rates, PFC pause rates, ECN mark rates, BGP reconvergence time>
- Burn-in last run: <link to mod-112 Tier 3 results on this pod>

## Rollout plan
- Canary target: <leaf-07-pod-east-07>
- Canary SLI gate: <"300 s of post-apply counter cleanliness; BGP sessions up within 30 s">
- Staged target (if canary passes): <rail 1 of pod-east-07, then rail 2>
- Full target: <pod-east-07 all leafs>
- Rollback trigger (automatic): <"counter regression >X; BGP reconvergence >Y s; SLI SLO breach">
- Rollback trigger (manual): <"operator judgment">
- Rollback action: <NVUE revision revert | ansible-playbook rollback.yaml>

## Post-change evidence (filled after rollout)
- SLI drift over 24 h post-change: <value>
- Counter drift over 24 h post-change: <summary>
- `mod-112` Tier 2 micro-suite: <pass | fail>
- Acceptance signature: <AI-NE lead>, <SRE on-call>
```

Three properties:

1. **Baselines are concrete.** "AllReduce busbw p99 was 185 GB/s over the past week" — not "fabric was healthy." The baseline is the ruler the post-change evidence is measured against.
2. **Rollback is in the plan.** Not "we'll figure it out if it fails." The automatic trigger is a specific condition; the action is a specific command / playbook.
3. **Post-change evidence is filled in by a named owner.** A change ticket closed without post-change evidence is a ticket that will come back as an incident.

## Risk classification

Three risk tiers:

- **Low.** Single device, bounded config change (e.g., add a BGP neighbour description). Dry-run + canary; same-day approval.
- **Medium.** Multi-device, or single-device with a protocol-plane touch (e.g., change PFC profile on a compute leaf). Dry-run + canary + rail-staged + pod-staged; 24-hour approval cycle.
- **High.** Fabric-wide change (NOS upgrade, major routing-protocol change). Dry-run + canary + rail-staged + pod-staged + dedicated maintenance window with on-call SRE coverage; 7-day approval cycle with named reviewer from the architect's team (level 40).

The risk tier is self-declared by the author and *can be upgraded* by any reviewer. A change that the SRE reviewer flags as "this looks higher-risk than you tagged" is upgraded; no downgrades.

## Staging policy

The staging policy is the chain from "one switch" to "entire fabric." Each stage has an evidence gate; no stage runs until the previous stage's evidence has passed.

```
┌───────┐   ┌─────────┐   ┌────────┐   ┌─────┐   ┌──────────┐
│ Dry   │──▶│ Canary  │──▶│ Rail   │──▶│ Pod │──▶│ Fleet    │
│ run   │   │ 1 dev   │   │ 1-N    │   │ 1-N │   │ (rare)   │
└───────┘   └─────────┘   └────────┘   └─────┘   └──────────┘
   │           │              │          │           │
   │           ▼              ▼          ▼           ▼
   │       counter +      counter +   counter +   counter +
   │       BGP + SLI      SLI gate    SLI gate    SLI gate
   │       gate (300s)    (30 min)    (2 h)       (24 h)
   ▼
dry-run
 pass
```

- **Dry run.** CI gate; no device touched. Produces diff for reviewer.
- **Canary (one device).** Apply to one device chosen for low risk-to-production. Wait 300 s. Verify counters clean, BGP sessions up, no SLI regression. Produce evidence.
- **Rail (1 → N rails in sequence).** Apply to one rail at a time. Wait 30 min of soak. Verify counters, BGP, SLI across the rail.
- **Pod (per-rail staging done).** The pod is fully converted. Wait 2 h. Verify SLI stability.
- **Fleet.** Rare; only for genuinely fleet-wide changes (e.g., CVE-driven NOS upgrade). Treat as "N independent pod rollouts" rather than a flag-day.

A change does not progress to the next stage until the current stage's evidence is clean. A change with a counter regression at the rail stage pauses; the operator diagnoses before continuing.

## Rollback expectations

Rollback is a first-class design concern, not an afterthought. Two kinds:

### Automatic rollback

Triggered by the canary / staged gates. The trigger is a specific counter / SLI condition encoded in the rollout tool; the rollback action is a specific playbook / revision revert.

```yaml
rollback:
  triggers:
    - counter: nccl_allreduce_busbw_p99_gbps
      condition: regression_pct_vs_baseline > 10
      scope: canary
    - counter: port_symbol_error_rate
      condition: delta_over_300s > 100
      scope: canary
    - counter: bgp_session_down
      condition: any_session_down_for > 30s
      scope: canary
  action:
    playbook: rollback-nvue-revision.yaml
    args:
      revision: pending-pre-apply
  post_rollback:
    page: sre-on-call
    file_ticket: incident
    attach: change-ticket, canary-evidence, rollback-evidence
```

Automatic rollback is preferred to manual because the time-to-safe is deterministic.

### Manual rollback

When the operator judges something off (a signal that isn't in the automatic trigger list) and chooses to revert. The operator triggers the same rollback playbook; the post-rollback actions are identical.

Manual rollbacks are not failures; they are the safety net around the automatic trigger list. Every manual rollback produces a feedback-loop item: add this signal to the automatic trigger list for future changes.

### Rollback evidence

Rollback evidence is the same shape as post-change evidence: SLI drift, counter drift, Tier 2 micro-suite. The rollback runs the evidence loop so you can confirm the system has returned to the pre-change baseline — not just back to "approximately okay."

## Error budget and rate limiting

The SRE peer owns the error-budget policy. The change-review contract respects it:

- **Change-failure rate (CFR)** is tracked. A CFR trend above the SLI-defined budget triggers a change freeze; new non-emergency changes pause until CFR recovers.
- **Blast-radius budget.** A high-risk change debits the budget more heavily than a low-risk change; a failed change debits the budget by the full blast-radius × duration.
- **Change velocity.** The contract names the max simultaneous active changes per pod (often 1 for high-risk, N for low-risk). Prevents overlapping changes that complicate root-cause attribution.

The budget mechanism is the quantitative underpinning of the trust that the contract rests on. Two teams run joint operations better when they have a shared budget they both watch.

## The emergency-bypass lane

Emergencies are real. A fabric incident at 3 am that needs a config change to recover cannot wait for a 24-hour approval cycle. The contract includes an emergency-bypass lane:

- **Who can invoke.** AI-NE on-call. Optionally SRE on-call (for drains / port-downs).
- **What it bypasses.** Reviewer approval; CI rendering + simulation; staged rollout.
- **What it does not bypass.** Change ticket (filed immediately, retrospectively reviewed); rollback plan (named at invocation); post-change evidence (required within 24 hours).
- **Retrospective review.** Every emergency-bypass change is reviewed at the next quarterly retrospective. Patterns of "emergency" that were really "we skipped review" are called out and reclassified.

The emergency lane is a safety valve, not a workflow. A team that uses it more than a few times per quarter has a process problem that the retrospective should surface.

## The post-change acceptance signature

The change ticket is closed by two signatures: AI-NE (you or a peer) and SRE on-call. Neither can close the ticket alone. The two signatures are evidence that the operator who made the change and the operator who runs the service agree the system is back to baseline.

If the two cannot agree — "AI-NE says counters are clean, SRE says step-time p99 is drifting" — the change is not closed. The ticket stays open, the drift is investigated, and either (a) a root cause is found (new or pre-existing) and resolved, or (b) the system reverts and the change is refused.

## Change cadence and freeze windows

The SRE change calendar typically imposes:

- **Freeze windows.** Before major scheduled training runs, before high-visibility product launches, during month-end / quarter-end. Only emergency changes land in a freeze.
- **Preferred windows.** Low-load hours of specific days. Changes scheduled here face lower user-facing risk.
- **Advisory meetings.** Weekly or bi-weekly change-advisory board (CAB) where upcoming changes are walked through. The AI-NE lead attends; proposes any medium / high changes for the next week.

The AI-NE team's quarterly cadence (Chapter 1) feeds into the SRE change cadence. Capacity-plan driven changes (add N leafs for the new pod) are scheduled with 4+ weeks of advance notice. Roadmap-driven changes (NOS upgrade to pick up a feature committed in QBR) are scheduled within the window named at the QBR.

## An end-to-end worked example

A field incident reveals that per-queue PFC pause durations on compute-leaf uplinks are long-tailed and correlate to the microbursts triaged in `mod-104`. The remediation is to increase the per-queue buffer for the compute class and tune ECN mark thresholds. The feedback loop per `mod-112` Chapter 10 promotes this into a new burn-in gate; it is also a config change that must land on all compute leafs.

The change:

1. **Authoring.** AI-NE opens a PR in the fabric-config repo with updated Jinja template values. Opens a change ticket in the SRE change system. Risk: medium (multi-device, QoS-plane touch).
2. **Pre-change.** Post the current SLI baseline (step-time p99, AllReduce busbw p99). Post the current PFC pause-duration distribution per queue.
3. **CI.** Dry-run passes. Rendered diff shows the ECN / buffer values for every compute leaf. Simulation (Containerlab) confirms the new QoS profile applies cleanly.
4. **Reviewer approval.** Another AI-NE reviews the PR. SRE change-advisor reviews the ticket and schedules a canary window.
5. **Canary.** Apply to `leaf-07-pod-east-07`. Wait 300 s. Verify PFC pause-duration distribution has moved per the design; verify no counter regressions; verify BGP sessions clean. Produce canary-evidence artefact.
6. **Rail staging.** Apply to rail 1, then rail 2, with 30-minute soak each. Produce rail-stage evidence.
7. **Pod completion.** All compute leafs in pod-east-07 are at the new QoS profile. Wait 2 h. Produce pod-stage evidence.
8. **Post-change acceptance.** AI-NE and SRE on-call compare the 24 h post-change SLI drift against the baseline. Pass.
9. **Ticket close.** Both signatures. Attach the rendered diff, the three stage-evidence artefacts, the 24 h SLI comparison, and the `mod-112` gate promotion PR that adds a burn-in check for this QoS profile.

Elapsed wall-clock: ~2 days. Engineer-hours active: ~6. Blast-radius exposure at any single moment: one rail.

## Common failure modes

- **"The baseline wasn't captured."** Then post-change drift is unmeasurable, and the ticket cannot close. Baseline capture is non-optional; the template enforces it.
- **"We skipped the canary because the change was 'obviously' safe."** The change-failure rate literature is unambiguous: "obviously safe" is the leading predictor of outage. Canary is non-optional for medium- and high-risk; low-risk changes have the shortest canary (300 s) but still have one.
- **"Rollback failed because the pre-apply revision was gone."** Keep the pre-apply state in a known place. NVUE's revision model is explicit; SONiC's `config save` discipline is explicit. If neither applies, your rendered previous config is in Git — but then your rollback is "re-render and re-apply," which is a slower path. Design for the faster path.
- **"The SRE peer wasn't in the loop and surprised us."** The contract exists to prevent surprise. If a change landed outside the contract, the retrospective addresses the process gap, not the operator judgment.
- **"We rolled back but didn't check the system recovered."** Rollback evidence is the same shape as post-change evidence. Verify.
- **"CFR tripped the freeze; we're blocked on safety-critical fixes."** The freeze mechanism includes an exemption class for safety-critical fixes. Document the exemption discipline in the contract.

## What this chapter does not cover

- **Specific SRE on-call tooling.** The SRE peer owns their pager, their chat-op channels, their runbook system. The contract names the interface; the implementation is theirs.
- **The incident post-mortem shape.** That's `mod-112` Chapter 10. The relationship: change-review-and-rollback catches a change-induced incident early; the joint post-mortem writes up what the gates missed.
- **Cross-team change conflicts.** When two teams want to change the same device in the same window, that's a scheduling problem the SRE change calendar resolves. The contract names the calendar but does not run it.

## Summary

- The change-review-and-rollback contract is a single-page, versioned, co-signed document with the SRE peer. It makes the Chapter 6 automation stack *operationally safe.*
- Define "change" crisply. Risk-classify every change. Use a complete review template with pre- and post-change evidence.
- Stage every change: canary → rail → pod → fleet, with an SLI / counter gate between stages.
- Design for rollback: automatic triggers encoded in the rollout tool; manual rollback is the safety net. Rollback runs the same evidence loop as the change.
- Respect the SRE error budget. Change-failure rate feeds into freeze policy; blast-radius budget gates parallel changes.
- Emergency bypass is a lane, not a workflow. Every bypass is retrospectively reviewed.
- Post-change acceptance requires two signatures (AI-NE + SRE). One signature does not close a change ticket.

Chapter 8 is the next horizon: taking the field signal this contract surfaces into the standards-engagement loop at IC scope.
