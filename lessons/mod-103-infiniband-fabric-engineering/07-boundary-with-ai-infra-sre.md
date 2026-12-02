# The Boundary With `ai-infra-sre` — Fabric Diagnosis vs. Incident Command

Chapters 1-6 taught you to diagnose an InfiniBand fabric at engineering fluency: read PortCounters, run `ibdiagnet`, interpret `mlxlink`, understand the SM's state, reason about pKey enforcement. That craft is yours. What is *not* solely yours is the **incident response operation** that sits on top of it — the pager, the war-room, the user-facing comms, the SLO book, the blameless postmortem with its cross-team actions.

That operation is owned jointly with **`ai-infra-sre`** (peer, level 35). The chord between you and SRE is where the diagnosis craft from this module meets runbook ownership, severity grading, and blast-radius-aware decision-making. If you do not get this boundary right, fabric incidents either stall ("the network team is still debugging") or thrash ("SRE killed the SM before we were done tracing the route"). This chapter writes the boundary down.

## Motivation: incidents are co-authored or they fail

Pick any production AI-cluster incident post-mortem — a NCCL-hang that burned a full training day, a SHARP mis-allocation after a firmware roll, a PAM4 cable that went marginal and tanked one job's tail-latency for a week — and the tape will show a cross-team dialog:

- SRE owns the **pager, severity call, comms, timeline, decision authority** on remediation versus continued investigation.
- `ai-network-engineer` owns the **diagnostic craft** — fabric observability, counter reading, cable-level forensics, the ability to say "this link has 3 FEC errors per second at 11:47".
- They meet at the **runbook** — specific, written-down steps that encode "when X happens in the fabric, do Y". A runbook with an SRE-owned decision tree whose leaves cite `ai-network-engineer`-owned diagnostic commands is the artefact of a working chord.

Three rules:

1. **Don't take on the incident commander role.** You are a specialist in the war-room, not the war-room's chief. SRE's incident-command discipline (IC/comms/ops-lead) is the structure that keeps the response coherent while you focus on reading counters.
2. **Produce the handoff artefact deliberately.** Every fabric incident ends with a sentence — "the fabric is now healthy; isolated cable X; routes re-converged at time T; no residual risk" — that SRE translates into status-page copy and customer comms.
3. **Invest in the runbook.** Diagnosis knowledge that lives only in your head makes every fabric incident require you specifically. Writing it down (even if SRE owns the final published form) is your contribution to *not* being a bottleneck.

## What SRE owns

`ai-infra-sre` at level 35 owns the operational posture of the cluster:

- **SLOs and error budget.** The published promise on cluster availability, training-step reliability, inference p99, and the budget that governs when the brakes go on roadmap work.
- **Incident response.** The on-call rotation, pager routing, severity grading, IC discipline, war-room coordination, external comms.
- **Chaos engineering / game days.** Deliberate fault-injection practice, post-mortem discipline, long-term reliability patterns.
- **Capacity and reliability trending.** Which failure modes are recurring, which SLI is trending bad, which upstream change caused a reliability regression.
- **Change management on reliability-critical surfaces.** Firmware roll windows, SM updates, routing engine changes — SRE approves the change, not you.

Deliverable archetypes for SRE: SLO dashboards, incident post-mortems, pager playbooks, change-management policy, game-day reports, reliability OKRs.

## What you own (recap)

- **Fabric engineering depth** across all the content of `mod-102` through `mod-113` — intra-node, inter-node, collectives, topology, congestion, storage, security, scheduling, qualification, vendor engagement.
- **Diagnostic fluency** at the command-line level — this module's Chapter 6, plus the Ethernet / Spectrum-X equivalent in `mod-104`.
- **Reference designs** and their qualification protocols (`mod-106`, `mod-112`).
- **The fabric-SLI catalogue** (`mod-109`) — which counters feed the SLO book SRE owns.

Deliverable archetypes for you: topology diagrams, NCCL tuning cookbooks, pKey/partition configs, DCQCN tunes, SHARP policy, cable-level forensics reports.

## Joint ownership — the crisp boundaries

Six operational surfaces where ownership is explicitly shared.

### 1. Runbooks

- **SRE owns the structure** — severity grading, decision trees, user-facing comms templates, post-mortem process.
- **You own the leaves** — the specific diagnostic commands, counter thresholds, expected outputs, and remediation steps for each fabric failure mode.

A good runbook entry looks like:

> **Alert: `fabric.ib.port_rcv_errors.rate.1m > 10`**
> *Severity:* SEV3 if ≤ 1 port; SEV2 if ≥ 5 ports on the same switch; SEV1 if ≥ 3 switches affected.
> *First responder:* pageable SRE.
> *Diagnostic step 1 (you execute):* `perfquery -x <lid> <port>` on affected ports; compare against snapshot taken 60 s ago. Expected: elevated `PortRcvErrors` with flat `SymbolErrors` means logical-layer issue; both climbing together means cable.
> *Escalation:* page `ai-network-engineer` on-call if any step's output is anomalous.
> *Remediation:* instruct UFM to isolate the affected port via `ufm_rest`; failover will take ≤ 15 s; downgrade severity after confirming traffic re-converged.

Who writes it? You draft, SRE reviews for severity/comms correctness, both sign.

### 2. SLIs and SLOs

- **You own the signal.** Which counters exist in the IBTA spec, what `ibdiagnet` emits, how to read `mlxlink` — these are from `mod-109` and this module. You name the SLIs that *could* be tracked.
- **SRE owns the SLO.** From the catalogue of SLIs, which ones are *promised* to customers / internal consumers, at what threshold, with what error budget.

A healthy conversation: you say "we can measure fabric availability as 'fraction of hour-slots in which all ports on all compute-serving switches had zero `LinkDownedCounter` increments'". SRE says "that's too strict for the SLO; we only promise it on the production fabric, not the research one, and the threshold is ≤ 1 port-event per 1000 port-hours". Both sides commit to measuring and reporting the same number.

### 3. Incident command during fabric incidents

- **SRE owns command.** IC role, status comms, war-room facilitation.
- **You own fabric-diagnosis execution.** Sitting in the war-room, driving the counter-reading, cable-tracing, and remediation commands.

Typical war-room shape:

- IC (SRE) — "What's the situation? Blast radius? Is it getting worse?"
- Ops lead (SRE) — coordinating remediation execution.
- Comms (SRE) — status page, customer notifications.
- Fabric SME (you) — the only one allowed to touch the SM, the firmware, the mlxlink on a cable.
- Workload SMEs (training engineers / inference engineers) — reporting what their jobs see.

The IC decides *when* to re-route, *when* to escalate severity, *when* to bring a workload down for mitigation. You decide *how* to execute the fabric-side steps. These decisions compose.

### 4. Change management

- **You own the change design** — the diff to the SM config, the firmware rollout order, the test plan, the rollback.
- **SRE owns the change-approval posture** — is the change inside the maintenance window, is there bidirectional rollback, what's the SLO exposure.

A cable-replacement rollout is a fabric change; it goes through SRE's change-management funnel. SRE reviews the test plan (did you qualify on the staging fabric?) and the rollback plan (if the new cable is worse, how fast can we swap back?). You own the actual steps.

### 5. Chaos engineering / game days

- **SRE owns the exercise** — pick the scenario, schedule, debrief.
- **You co-design the scenario** — "pull cable from spine-14, measure time to re-converge, confirm no customer-visible impact if SHARP tree re-allocation falls on the right path".

Fabric chaos is the most productive chaos engineering you can do in an AI cluster. Partner with SRE to run a quarterly session.

### 6. Post-mortems

- **SRE facilitates the blameless post-mortem.**
- **You own the technical write-up** of the fabric-side events — timeline from counters, root-cause chain from physical layer up, cross-cluster blast-radius analysis.

Any post-mortem whose technical description does not survive the fabric team's read is a post-mortem not worth publishing. Your signoff means the diagnosis is correct.

## The clean handoff — four sentences

When you have finished a fabric-side triage and the incident is now a cleanup / comms problem, hand off with four specific sentences:

1. **What the root cause was.** "Marginal NDR cable on link LC12 between rack-3 ToR and rack-3 spine; FEC-corrected errors trending up over past 72 h."
2. **What you have done about it.** "Isolated port via UFM at 11:47; adaptive routing re-converged at 11:47:12; impacted jobs saw a 180 ms latency spike at the re-convergence boundary."
3. **What the residual risk is.** "No residual fabric risk. Cable is tagged for physical replacement at next maintenance window. Rack-3 ToR is now operating with 1 fewer uplink; still above the 2x headroom gate."
4. **What SRE owns from here.** "Over to you for post-mortem tracking and customer comms."

That is the complete handoff. No ambiguity about what you've ruled out, done, or left to someone else.

The bad handoff is:

> "Looks like a bad cable. Can someone handle the rest?"

## When the handoff goes the other way

The reverse happens constantly: SRE reads an incident from the user side, concludes it looks fabric-ish, and hands off to you with a specific ask:

> "Four customer training jobs across different pods are all showing NCCL AllReduce timeouts in the past hour. None of them share a specific GPU node. Error budget is at risk. Can you confirm fabric is or isn't the cause?"

Your side of that handoff: a clear return-ticket within a bounded time. "I can confirm within 20 minutes whether the fabric is involved. First thing I need is the list of (job_id, start_time, affected_node_set) — SRE's SOR for that is JIRA/PagerDuty. I'll run `ibdiagnet` plus a path trace between the four job-pairs and come back with yes/no plus a counter snapshot. If yes, I continue triage; if no, I return a one-paragraph read saying what I did rule out, and the investigation moves to NCCL / workload."

Making that return-ticket crisp is the difference between "network team is a blocker" and "network team unblocks fast".

## Three failure modes to watch for in yourself

1. **Becoming the IC.** Fabric incidents can feel like *your* incidents because you have the deepest context. They are not — IC is a discipline SRE trains for. If you drift into IC, comms slip, decisions get localised, and the response thrashes.
2. **Diagnostic paralysis.** You can always read one more counter, one more cable, one more topology scan. SRE's severity call is "it's getting worse; we need to re-route in 2 minutes" — your job is to meet that ask with a specific command, not to keep investigating.
3. **Owning the comms.** Customer-facing status writeups are a specialised skill. Give SRE the four-sentence handoff and let them translate it to status-page language. Resist the urge to directly answer the customer; it fragments the comms channel.

## The symmetric failure modes on SRE's side

For completeness, here's what you watch for from SRE:

1. **Severity under-call** — SRE grading a fabric incident as SEV3 because "only one job is affected" when actually the pattern of failures predicts cascade. You flag.
2. **Premature remediation** — SRE asks for a routing failover before you've identified the right link. You say "give me 90 more seconds; I'm within one `mlxlink` of a cable-level diagnosis".
3. **Runbook drift** — the runbook calls for `perfquery -R` (reset counters) but that's destructive to other observers. You push back.

These are not crisis moments; they are the normal weekly conversation of a working chord.

## A concrete example — "the pod is slow"

Scenario: SRE pages you at 15:42. "Four jobs on pod-Zeta are reporting step-time regressions of 25 % over last 60 minutes. Workload teams don't know why. Pod-Zeta is one of 16 pods; no other pod is affected."

Your 20-minute flow:

- **15:42–15:45.** SM scan (`sminfo`, `ibhosts`, `ibswitches`) — healthy. `ibdiagnet` on pod-Zeta's switch set.
- **15:45–15:50.** `/var/tmp/ibdiagnet2.db_csv` grepped for error counters. One ToR switch, port 22, has elevated `PortRcvErrors`. That port peers to spine-3.
- **15:50–15:55.** `mlxlink` on both ends of ToR-port-22 ↔ spine-3. FEC-corrected errors climbing on the ToR side; eye heights shrinking on lane 2.
- **15:55–16:00.** Confirm the affected port is in the routing path of the four reporting jobs — `ibtracert` from two of their nodes shows the path crosses this link.
- **16:00–16:02.** Isolate port via UFM; routes re-converge in 12 seconds.
- **16:02.** Return to SRE: four-sentence handoff. "Root cause: marginal cable on ToR-22 ↔ spine-3 in pod-Zeta. Isolated; re-converged. No residual risk. Cable tagged for replacement next maintenance. Over to you for post-mortem and the 25 % step-time regression confirmation."

Twenty minutes. That is the shape of a healthy chord.

## What "joint" really means

Reread the preceding paragraphs with one lens: every joint-ownership surface has a *single-owner leaf* and a *shared root*. Runbook structure is SRE's; the leaf command is yours. SLO threshold is SRE's; the SLI source is yours. IC is SRE's; the fabric-command execution is yours. This is not consensus-by-committee; it is a clear decomposition where each side has unambiguous scope *at their leaf of the decision tree*.

The failure mode of the opposite kind — where joint means "either of us can touch anything" — produces incidents where your SM gets restarted mid-trace, or SRE's runbook has a diagnostic command that reads a stale counter. Clear sub-ownership inside joint surfaces is what makes the pairing productive.

## Summary

- **`ai-infra-sre` owns incident command, SLOs, pager, comms, change management posture, chaos engineering.** `ai-network-engineer` owns **fabric engineering and diagnostic fluency**.
- **Joint ownership** lives on **six surfaces**: runbooks (SRE structure, you leaves), SLIs/SLOs (you signal, SRE threshold), IC during incidents (SRE command, you execution), change management (you design, SRE approve), chaos engineering (SRE exercise, you scenario), post-mortems (SRE facilitation, you technical).
- **The clean handoff is four sentences**: root cause, what you did, residual risk, what SRE owns next.
- **The reverse handoff from SRE** gets a crisp return-ticket with a bounded time and a specific yes/no.
- **Three failure modes to self-police**: becoming the IC, diagnostic paralysis, owning the customer comms.
- **"Joint" is not committee** — every joint surface has a single-owner leaf. Keep the leaves clean and the roots will take care of themselves.

That is the contract. Hold it, and the fabric work in the preceding six chapters becomes *useful* at incident time instead of merely correct.
