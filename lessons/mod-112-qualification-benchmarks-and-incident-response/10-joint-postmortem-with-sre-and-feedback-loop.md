# Joint Post-Mortem with SRE — and the Feedback Loop into Burn-In

Every incident this module handles produces, downstream, a document — the post-mortem. The point of the post-mortem is not to assign blame; it is to establish a durable, specific, shared understanding of what happened, so that:

- The affected training run can resume with the right context.
- The error-budget accounting is defensible.
- The product team can commit (or re-commit) to their users.
- Where the pod is subject to regulatory oversight — EU AI Act workloads, federally-reviewed customers, financial-compliance workloads — the fact pattern survives external scrutiny.
- And — the central discipline of this module — the fabric-side fault class becomes a *permanent gate* in the burn-in, so the next pod cannot ship the same bug.

This chapter is the authoring template. It covers what the fabric engineer contributes to a joint post-mortem with the `ai-infra-sre` peer, how that contribution has to be written to survive each review audience, and the specific gate-promotion step that is this module's recurring deliverable. Chapter 7 of `mod-109` is the SRE handoff for observability; this chapter is the incident-closure equivalent.

Primary references:

- Google SRE Book, Chapter 15, *Postmortem Culture: Learning from Failure* — [sre.google/sre-book/postmortem-culture](https://sre.google/sre-book/postmortem-culture/). The canonical blameless-post-mortem framework.
- Google SRE Workbook, Chapter 10, *Postmortem Culture: Learning from Failure* — [sre.google/workbook/postmortem-culture](https://sre.google/workbook/postmortem-culture/).
- Google SRE Workbook, Chapter 10 appendix / supplementary materials on postmortem facilitation — practical facilitation guidance (facilitator responsibilities, blameless framing, timeboxing).
- EU AI Act (Regulation (EU) 2024/1689), Article 15 (*Accuracy, robustness and cybersecurity*) and Article 72 (*Post-market monitoring by providers and post-market monitoring plan for high-risk AI systems*) — obligations that may apply to the operation of high-risk AI systems trained or hosted on the pod. [eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689).
- NIST AI Risk Management Framework (AI RMF 1.0) — [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework/). "Measure" and "Manage" functions touch post-mortem discipline.
- ITIL 4, *incident management* — operational IT process reference; terminology shared across SRE and ITSM tools.

## What a post-mortem is for — three different audiences

The same document is read by three audiences with different needs. Writing for one at a time produces a document the others cannot use; writing for all three means being explicit about structure.

### Engineering audience

The engineering reader wants:

- A specific, reproducible root cause.
- The evidence chain (counters, logs, traces) that justified the conclusion.
- The remediation applied and the verification that it worked.
- The gate (test, detector, protocol change) that will catch the same fault class next time.

Engineering reads for prevention. The fabric engineer's contribution is **predominantly for this audience**.

### Product / stakeholder audience

The product reader (research scientist, platform peer, business owner) wants:

- What happened in plain language.
- How much work was lost; how much work was recovered.
- When they can expect normal operations.
- What has changed in the pod — new quarantines, new policies, new user-visible limits.

Product reads for business impact. Keep the fabric contribution's product-facing summary short — one paragraph.

### Regulator audience (where applicable)

The regulator reader wants:

- A dated, traceable chain of events.
- Specific device-level attribution.
- Evidence that the detection-and-response time was within policy.
- The specific change made to prevent recurrence.
- The sign-off (named individuals, roles, timestamps).

For regulated workloads, the fabric contribution must *also* be legible to a reviewer who is not an engineer. The audit trail is explicit: when was the fault first observable, when was the incident declared, what evidence was captured, what was the remediation, what record-retention rules apply.

## The fabric contribution — a 1–2 page template

The fabric contribution is one section of the full post-mortem. It is not a separate document (that fragments ownership). It is a named section in the joint document, authored by the fabric engineer, co-reviewed by the SRE peer.

### Template

```markdown
# Fabric contribution

## Incident identifiers
- Incident: INC-2026-12-02-0147
- Fabric lead: <name, pager ID>
- SRE lead: <name, pager ID>
- Start of symptom: 2026-12-02T02:47:00Z
- Incident declared: 2026-12-02T03:01:00Z
- Fabric engagement opened: 2026-12-02T03:03:00Z
- Remediation applied: 2026-12-02T03:42:00Z
- Baseline restored: 2026-12-02T03:54:00Z

## Symptom as surfaced
NCCL p99 on `comm="train-llama70b-a1"` rose from a baseline of 55 ms to 110 ms
at 02:47 UTC and remained elevated for 32 minutes.

## Fabric-side root cause
Microburst-driven PFC pause storm on `leaf-rail0-r20 port Ethernet17` driven by
AllReduce incast at ReduceScatter step boundary. DCQCN `Kmax` of 500 was too
high for the incast rate; the port filled before ECN marking could slow senders.

## Evidence chain
1. NCCL per-rank latency distribution: 8 of 1024 ranks (`dgx-022` GPUs 0–7) at
   1.7× fleet median during the window. [Grafana snapshot]
2. `leaf-rail0-r20 port Ethernet17` PFC pause duration (prio 3): sustained
   bursts 1.2 s / minute. [Grafana snapshot]
3. Same port ECN mark ratio: 22% (threshold: < 5%). [Grafana snapshot]
4. Same port FEC uncorrectable blocks: 0 delta. ✓ (Not a flapping link.)
5. Same port retrain events: 0. ✓ (Not a flapping link.)
6. Isolation re-run excluding `dgx-022`: fleet baseline p99 (55 ms) restored.

## Decision
Fixed-vs-flapping: **fixed**. Port physically healthy; policy misconfiguration.

## Remediation applied
Lowered `Kmax` from 500 to 300 across rail-0 leaves via a rolling config apply
at 03:42 UTC. See deployment ticket DEP-2026-12-02-0019.

## Verification
- NCCL p99 returned to baseline 55 ms by 03:54 UTC.
- 24-hour watch window: no re-occurrence; no other collective has regressed.
- Snapshot: [Grafana URL].

## Burn-in gate change (see follow-up section below)
Promote a "microburst-stress" test to the Tier 3 burn-in protocol; details in
the "Follow-up tasks" section of this post-mortem.

## Cross-references
- Related: INC-2026-11-18-0304 (same leaf; different port; dismissed as noise
  at the time; in retrospect may be the same class).
- Procedure invoked: `mod-112` Chapter 8 (RoCE microburst triage).

## Sign-offs
- Fabric: <name> at 2026-12-02T04:14:00Z
- SRE: <name> at 2026-12-02T04:28:00Z
- Platform (notified): <name> at 2026-12-02T04:30:00Z
```

Two disciplines make the template durable:

- **Every claim is a cited observable.** "Sustained bursts 1.2 s / minute" is a number with a snapshot URL. Replace prose with evidence wherever practical.
- **The "burn-in gate change" is mandatory.** Every incident contribution ends with one — even if the gate is "no new gate needed; the existing gate caught it," which means the detection worked and no change is required. Not writing this section is the easiest way to lose the feedback loop.

## The joint review

A joint post-mortem is reviewed by the on-call rotation, the affected training team, and the fabric engineering lead. For regulated workloads, legal / compliance also attends. Three decisions come out of the review:

1. **Accept the root-cause narrative** or request more investigation.
2. **Accept the remediation** or require additional verification.
3. **Approve the follow-up tasks** — gate promotion, catalogue change, policy update, vendor engagement, operator training.

A follow-up task is tracked in the team's issue tracker, assigned to a specific owner, with a due date. Follow-ups without owners and due dates are follow-ups that will not happen; the post-mortem process is designed to prevent that outcome.

## The gate-promotion step — the central feedback loop

Every confirmed fabric-side incident must result in at least one of:

- **A new test in the burn-in protocol** — a sweep, a stress, a correctness check, a counter watch.
- **A new threshold** — tightening an existing threshold because the incident proved the old one was too loose.
- **A new counter in the SLI catalogue** (coordination with `mod-109`).
- **A new runbook entry** — a documented triage path for the next occurrence.
- **A documented rationale for "no change needed"** — the existing protocol is sufficient; this is a rare but valid outcome.

The forcing function is: the post-mortem does not close without this. The gate-promotion is as much part of the incident as the triage.

### What the gate change looks like concretely

For the example incident above, the gate promotion:

```yaml
# diff against burn-in-protocol.yaml
tier3_collective:
  nccl_tests:
    all_reduce_perf:
      ...
+    microburst_stress:
+      description: |
+        Forces incast on a target leaf port by running concurrent
+        ReduceScatter + AllGather at matched message sizes across
+        all hosts attached to a single leaf; measures per-port PFC
+        pause duration to validate DCQCN tuning.
+      duration_min: 15
+      threshold_ns_pause_per_min: 100000     # 100µs pause / min
+      source: "INC-2026-12-02-0147"
+      added_in_version: 2027.01.0
```

The threshold is cited to the incident. The protocol version is bumped. The next pod's burn-in will include this test; if the same misconfiguration is present on the next pod, the burn-in catches it before user traffic arrives.

### Gate promotion is an engineering artefact, not a document

Three concrete outputs per promotion:

- **The YAML diff** to the protocol — reviewed, merged, version-bumped.
- **The runner / test code**, if a new test is being added — committed, reviewed, with a smoke test against a synthesised scenario.
- **The results-schema entry** so the gate-emitter knows how to read the new test's output — Chapter 1's evidence contract.

A gate promotion with a YAML diff but no test code is a gate that will never fire. A gate promotion with code but no results-schema entry is a gate whose output cannot be gated on. All three must land.

## When the fabric is innocent

Many incidents the fabric engineer responds to are not actually fabric-caused. The hang was a data-loader stall; the microburst was a scheduler decision; the loss divergence was user code. The post-mortem contribution in those cases is still mandatory:

- **State the triage performed.** Steps run; evidence checked; time spent.
- **State the exoneration.** Specifically, which counters were clean, which repros were negative.
- **Hand off to the responsible owner.** With evidence snapshot.
- **Propose a detector if applicable** — if the triage took 90 minutes because a specific signal was missing, propose adding the signal so the next similar case takes 10 minutes.

"Not our fault" is not an acceptable terminal state. "Here is the specific evidence that exonerates the fabric and the specific signal that would have made this faster next time" is.

## Regulator-review considerations

For regulated pods, the post-mortem contribution must:

- **Have an unbroken timestamped chain** from symptom to resolution.
- **Cite the specific device(s) implicated** with their inventory identifier (HCA GUID, GPU PCI address, switch and port designator).
- **Enumerate the evidence retention location** — where the raw snapshots are stored and how long.
- **Name the individuals who signed off** and their roles.
- **Cite the policy or procedure invoked** — e.g., `mod-112` Chapter 8, `mod-109` correlation protocol — so that an auditor can trace the organisation's process.

The level of detail is higher than for a routine post-mortem, but the structure is the same. The template above satisfies most regulator asks without additional work; the extras are the device inventory IDs and the retention location.

### EU AI Act specifics

For high-risk AI systems, EU AI Act Article 15 (*Accuracy, robustness and cybersecurity*) and Article 72 (*Post-market monitoring*) frame the regime under which training incidents on the pod may have provider-side reporting or record-keeping implications if they affect the deployed model's conformity. The fabric contribution does not usually trigger those obligations directly (fabric fault → training delay → re-trained model from checkpoint → no systemic conformity issue), but the chain of evidence must exist to demonstrate the decision; the current Regulation text and the official implementation timetable should be consulted for the specific obligations in force at the time of the incident.

Pragmatic rule: for pods hosting regulated workloads, assume the post-mortem contribution will be read by a non-engineer reviewer and write accordingly — define acronyms, cite the policy, name the specific decision-makers.

## Boundaries — what *is not* in the fabric contribution

To keep contribution scope clear:

- **Not the SLO target.** The SRE peer owns targets; the fabric engineer reports against them.
- **Not the error-budget accounting.** SRE.
- **Not the user-facing communication.** Product owner or SRE.
- **Not the training-stack root-cause analysis.** ML platform peer.
- **Not the business impact assessment.** Product owner.

The fabric contribution's scope: what the fabric did, what the fabric caused (or didn't), what the fabric team changed, and what the fabric team committed to.

## The quarterly review

Per quarter, review across all incidents:

- Which fault classes were most frequent?
- Which gates fired as expected? (The gate caught the fault at burn-in; good.)
- Which gates did not fire that should have? (The fault made it past burn-in; the gate needs tightening.)
- Which incidents did not produce a gate change? (Why? Is the protocol complete, or is the discipline slipping?)
- What vendor-engagement patterns emerged? (Chapter 13 of `mod-113` is the vendor roadmap feed.)

Output: a short "fabric quarter" document — not a post-mortem, but a trend review. Shared with the SRE peer, the training teams, and the vendor engagements leads. It informs the next pod's acceptance thresholds and the vendor roadmap engagements.

## Common failure modes in post-mortems

- **Blame framing.** "This happened because so-and-so didn't..." — the SRE book's blameless framing is non-negotiable. Replace the person with the system: "The runbook did not specify..." or "The gate did not catch..."
- **Narrative without evidence.** A post-mortem that reads like a story but has no snapshot URLs. In six months, no one can verify it.
- **No gate change.** The single most common defect in this role. Every incident has to either generate a gate or document why none is needed.
- **Follow-ups without owners.** A task assigned to "the team" is a task that will not happen. Named owner, due date, tracked in the same system as feature work.
- **Post-mortem not read.** A document that is written and filed but never reviewed is wasted effort. Make the review explicit; make it brief; make it regular.
- **Scope creep.** A fabric contribution that spends 2,000 words on the training stack issue is a contribution that is not focused. Hand off; keep the fabric contribution tight.
- **Long vs short balance.** 1–2 pages is the target for the fabric contribution. Three pages means too much narrative; half a page means too little evidence.

## The feedback loop, summarised

```
                      ┌────────────────────────────────┐
                      │   Burn-in protocol runs        │
                      │   on new pod                   │
                      └──────────────┬─────────────────┘
                                     │ accept
                                     ↓
                      ┌────────────────────────────────┐
                      │   Pod enters production         │
                      └──────────────┬─────────────────┘
                                     │
                                     ↓
                      ┌────────────────────────────────┐
                      │   Incident occurs              │
                      │   Chapters 7, 8, 9 playbooks   │
                      └──────────────┬─────────────────┘
                                     │
                                     ↓
                      ┌────────────────────────────────┐
                      │   Joint post-mortem w/ SRE     │
                      │   Fabric contribution          │
                      └──────────────┬─────────────────┘
                                     │
                                     ↓
                      ┌────────────────────────────────┐
                      │   Gate promotion:              │
                      │   new test / new threshold /   │
                      │   new counter / new runbook    │
                      └──────────────┬─────────────────┘
                                     │
                                     ↓
                      ┌────────────────────────────────┐
                      │   Protocol version bump        │
                      │   Next pod runs enhanced       │
                      │   protocol                     │
                      └────────────────────────────────┘
```

A burn-in protocol with no gate-promotion history is a protocol that has not been in production long enough — or that has a broken feedback loop. Early in the role you inherit someone else's protocol; after a year you own the protocol's growth.

## Summary

- A post-mortem serves three audiences — engineering, product, regulator — each with different needs. The fabric contribution is predominantly engineering-facing, with specific product and regulator discipline where applicable.
- The fabric contribution is a 1–2 page section of the joint post-mortem, not a separate document. Every claim is an observable with a snapshot URL.
- The gate-promotion step is mandatory: every confirmed incident produces a new test, threshold, counter, runbook entry, or a documented "no change" rationale.
- Gate promotion has three artefacts: YAML diff to the protocol, runner / test code, results-schema entry. All three must land for a gate to actually fire.
- When the fabric is innocent, the contribution is still required: state the triage, cite the exoneration, hand off to the responsible owner, propose a detector if the triage took too long.
- Regulator-facing pods need traceable chains, device inventory IDs, named sign-offs, retention locations. The template structure supports this without additional work.
- Quarterly review across all incidents produces a trend document that feeds the next pod's thresholds and the vendor roadmap engagements.
- The feedback loop closes the module: burn-in → production → incident → post-mortem → gate promotion → stronger burn-in for the next pod.

That is the module. The burn-in protocol in the paired solutions repo starts simple and grows every quarter; the trajectory of the role is captured in the diff between year one's protocol and year three's. Chapter 13 of `mod-113` picks up the vendor-engagement half: taking the counter deficiencies and roadmap items that this module's incidents surface, and turning them into vendor commitments.
