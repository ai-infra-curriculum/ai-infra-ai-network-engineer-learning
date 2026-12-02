# The AI-Fabric Program Charter, Cadence, and Handoffs

Your team runs two production AI pods today, a third lands next quarter, and your Director is in the budget cycle for a fourth. The architect is pushing a Spectrum-X spine for the next generation; the SRE peer is asking for a lower change-failure rate; a vendor wants a QBR slot; procurement needs a 12-month transceiver forecast; a Platform engineer is waiting on a NetBox-to-Slurm topology sync. All of these land in the same week, and all of them are yours.

Running an AI-fabric program at team scope means the above week is a routine week, not a crisis. It means those requests are **expected inputs** to artefacts your program already owns — a charter that names the owner, a capacity plan that answers the forecast question in one query, a qualification-gate calendar that already contains the new pod, a RACI that routes the Platform ask to the right engineer without you adjudicating it. This chapter is the frame for all of that.

Primary references used throughout:

- Google SRE book, Part II (*Principles*) and Part III (*Practices*) — the error-budget and operational-review patterns adapted here. [sre.google/books](https://sre.google/books/).
- NVIDIA *DGX SuperPOD Reference Architecture* (for program-level artefacts used in multi-pod planning). [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- Open Compute Project — *OCP Networking* project working-group governance as a model for cross-functional cadence. [opencompute.org/projects/networking](https://www.opencompute.org/projects/networking).
- InfoQ / ACM *Queue* program-management writing — generic, cited inline where used.

## What a program is, at team scope

A **program** here is a durable body of work with an owner, a cadence, and a defined set of artefacts — not a project (fixed start and end) and not an initiative (one-off). The fabric program's job is to keep the AI network fleet on roadmap, on budget, within SLO, and out of vendor-surprise territory, while individual pods, incidents, and vendor interactions flow through it.

At team scope (level 35), the program's **ownership horizon** is 12–18 months and its **planning cadence** is quarterly. Shorter horizons are the SRE peer's on-call and change calendars; longer horizons (the three-year fleet architecture, the capex commit) belong to the architect (level 40) and above. The team-scope engineer owns the operator layer between them.

Three properties the program must hold:

1. **Charter is explicit.** Every stakeholder — architect, SRE peer, Platform, Security, Procurement, Finance — knows what the program owns, what it does not own, and who to escalate to when the boundary is ambiguous.
2. **Cadence is non-negotiable.** Quarterly planning happens even when the quarter is quiet; the QBR runs even when the vendor is frictionless. Cadence that only runs in emergencies does not produce the artefacts you need when the real emergency arrives.
3. **Artefacts are version-controlled.** The charter, the capacity plan, the gate calendar, and the RACI live in a repository, not in a Director's inbox or a Confluence page that was last edited two years ago.

## The five program artefacts

The charter is the top-level document. Four others fall out of it. All five live in the same repository, under version control, and all five are refreshed on the quarterly cadence.

```
┌───────────────────────────────────────────────────────────┐
│  (1) Program charter  — owner, scope, non-scope, RACI,    │
│                         SLO alignment, escalation path     │
│       │                                                   │
│       ├── (2) Capacity plan — fleet forecast, port /       │
│       │       transceiver / cable BOM by quarter           │
│       │                                                   │
│       ├── (3) Qualification-gate calendar — per-pod burn-  │
│       │       in windows, acceptance dates, hand-back      │
│       │       cut-offs                                     │
│       │                                                   │
│       ├── (4) Vendor roadmap + QBR calendar — per-vendor   │
│       │       QBR dates, roadmap-review outputs, open      │
│       │       escalations                                  │
│       │                                                   │
│       └── (5) RACI matrix — per-activity Responsible /     │
│                 Accountable / Consulted / Informed         │
└───────────────────────────────────────────────────────────┘
```

### Artefact 1 — The program charter

A one-page document. Longer charters are not read. Required sections:

- **Owner** — one named engineer at level 35 (you). An escalation contact at level 40 (the architect).
- **Scope** — the fabrics this program owns. Compute (IB or Ethernet), storage fabric, management fabric, out-of-band. Reference the five-fabric model from `mod-101`.
- **Non-scope** — the fabrics this program *does not* own (e.g., corporate IT WAN, lab fabric). Explicit non-scope prevents scope creep more effectively than any policy.
- **SLO alignment** — the top-level SLIs this program contributes to (training step-time p99, collective p99, job success rate, pod availability). The SRE peer owns the targets; this program owns the fabric contribution.
- **Escalation path** — for each stakeholder class, who to call when: a fabric incident, a vendor escalation, a change-advisory disagreement, a capex sign-off, a standards contribution.
- **Review cadence** — the quarterly charter review, who signs.

A minimal example skeleton:

```yaml
program: ai-fabric-east-region
owner: alex.ic-ne@example.com        # level 35
escalation_contact: jordan.architect@example.com  # level 40
scope:
  compute_fabric: [east-pod-07, east-pod-08]
  storage_fabric: [east-pod-07, east-pod-08]
  oob_mgmt_fabric: [east-pod-07, east-pod-08]
non_scope:
  - east-lab-fabric-01    # owned by Research Infrastructure
  - east-corp-wan          # owned by Corporate IT
slo_alignment:
  - sli: training_step_time_p99
    owner: ai-infra-sre-east
    fabric_contribution: p99 contribution <= 0.4 * step time
  - sli: nccl_allreduce_busbw_p99
    owner: this_program
escalation:
  fabric_incident: pagerduty://ai-infra-sre-east
  vendor_escalation: see vendor-roadmap.yaml
  capex_signoff: ai-infra-architect
  standards_contribution: ai-infra-principal-architect
cadence:
  quarterly_charter_review:
    attendees: [owner, escalation_contact, sre_peer, platform_peer]
    agenda: [scope, slo, escalations, roadmap, capacity]
```

### Artefact 2 — The capacity plan

A forward-looking view of what the fleet needs in the next 4–8 quarters: pod count, port count per role (compute leaf, storage leaf, spine, super-spine), transceiver mix (SR / DR / FR / 400G / 800G), cable counts per length class, and spare ratios. The capacity plan answers procurement's forecast question in one query.

The plan has two layers. The **committed** layer is what the organisation has already signed capex for; the **forecast** layer is what the architect is pushing and procurement is tracking but which is not yet funded. The distinction matters because vendors will push you to treat forecast as committed, and procurement will push you to treat committed as forecast. The capacity plan keeps the two straight.

```yaml
capacity_plan: ai-fabric-east-region
updated: 2026-11-15
horizon_quarters: 8
committed:
  - pod: east-pod-07
    status: in_production
    gpu_count: 4096
    leaf_ports_400g: 1024
    spine_ports_400g: 2048
    super_spine_ports_400g: 512
    transceiver_mix:
      "400G-DR4": 1024
      "400G-FR4": 512
      "400G-SR4": 1024
    spare_ratio: 0.05
  - pod: east-pod-08
    status: inbound_q2_2027
    gpu_count: 8192
    # ... etc
forecast:
  - pod: east-pod-09
    target_quarter: 2027-Q4
    status: architect_pending
    gpu_count: 16384
    technology_candidate: spectrum-x or ucie-uec  # build-vs-buy open
```

### Artefact 3 — The qualification-gate calendar

Every pod in the committed capacity plan has a burn-in window, an acceptance date, and a hand-back cut-off. The qualification-gate calendar lives in the fabric-program repository and references `mod-112`'s burn-in protocol version. A pod that shows up without a reserved burn-in window is the single most common failure mode in team-scope fabric programs — not because anyone forgot, but because the ownership was ambiguous. The calendar makes it unambiguous.

### Artefact 4 — The vendor roadmap + QBR calendar

Chapter 2 is dedicated to vendor-engagement discipline. The program-level artefact is just the calendar and the open-item register: for each vendor you engage with, the next QBR date, the current roadmap commitments received (with dates, pinned to a document version), and any open escalations. The program charter references this document; Chapter 2 operates it.

### Artefact 5 — The RACI matrix

For each recurring activity — "author the burn-in protocol", "sign off a pod", "approve a vendor roadmap change", "merge a fabric config change", "run the quarterly QBR", "escalate a counter deficiency to the vendor" — the RACI matrix names the Responsible, Accountable, Consulted, and Informed roles. The matrix exists to prevent the single operational failure mode of team-scope fabric programs: *two engineers both think someone else is doing the thing, and the thing does not get done.*

Example excerpt:

| Activity | R | A | C | I |
|---|---|---|---|---|
| Author / version-bump burn-in protocol | AI-NE (this role) | AI-NE lead | SRE peer, Platform | Architect |
| Sign off a pod for production | AI-NE, SRE, Platform (joint) | SRE peer | Architect | Director |
| Approve a fabric config change | AI-NE on-call | AI-NE lead | SRE peer | — |
| Author build-vs-buy matrix | AI-NE (this role) | Architect | SRE peer, Platform, Procurement | Director, Finance |
| Run quarterly QBR with vendor X | AI-NE (this role) | AI-NE lead | Architect, Procurement | SRE peer |
| Promote a confirmed regression into burn-in | AI-NE (this role) | AI-NE lead | SRE peer | — |
| Steering-role contribution to UEC WG | — | — | — | — (owned by principal arch, level 60) |

The last row is important: it explicitly states that principal-scope standards steering is *not* this role. Chapter 8 teaches IC-scope participation; the RACI prevents a well-intentioned level-35 engineer from accidentally volunteering the team into principal-scope commitments.

## The quarterly cadence

The cadence is a calendar event, not a document. Four meetings per quarter:

1. **Charter review (quarter start).** 30 minutes. Owner, architect, SRE peer, Platform peer. Agenda: any scope change, any SLO change, any escalation open, any artefact out-of-date. Approve or defer.
2. **Capacity + roadmap review (mid-quarter).** 60 minutes. Owner, architect, procurement, Finance. Agenda: next 4 quarters of pod demand, port / transceiver / cable forecast, committed vs forecast delta, vendor roadmap commitments.
3. **QBR cycle (ongoing through quarter).** 60–90 minutes per vendor. Chapter 2.
4. **Retrospective + next-quarter plan (quarter end).** 60 minutes. Owner, SRE peer, Platform peer. Agenda: incidents and their program-level lessons, change-failure rate trend, open qualification gates, next-quarter top three risks.

A quarter that skipped any of the four is a quarter that has a gap in its artefacts. Tracking the "cadence health" — did every meeting happen, did every artefact get refreshed — is itself a metric your Director will ask about.

## The two handoff contracts

### Handoff to the architect (level 40)

The architect owns cross-stack architecture: compute + fabric + storage + platform at cluster-generation horizon. The team-scope engineer owns the operator-side artefacts that *feed into* an architecture decision but does not sign the capex-class commitment.

Specifically:

- The build-vs-buy matrix (Chapter 4 / Exercise 3) is **authored by this role** and **accepted or revised by the architect.**
- The reference-architecture translation (Chapter 5 / Exercise 4) is **authored by this role** and **accepted or revised by the architect.**
- A new pod design that adopts a new fabric generation is **co-signed** — the architect signs the architecture, this role signs the operability.

The seam is operability. If the architect pushes a design the operator cannot run — no NVUE support, no gNMI, no automation hook, no SONiC on the target silicon, no SRE change-review path — the operator-side signature is the escalation. The architect's job is to listen to that signal, not to override it.

### Handoff to the SRE peer (level 35)

The SRE peer owns reliability — SLO targets, error budget, on-call rotation, change-advisory. This program owns the fabric automation and the change-review-and-rollback contract that the SRE peer consumes. Chapter 7 is the full seam; the program-level contract names the artefacts.

Specifically:

- Every fabric config change touches the SRE change calendar. The template is Chapter 7's.
- Every fabric incident gets a joint post-mortem (see `mod-112` Chapter 10). The fabric contribution is this role's; the overall post-mortem is the SRE peer's.
- Every confirmed regression is promoted into a new burn-in gate (`mod-112` Chapter 10). The gate authoring is this role's.

The two engineers at level 35 — AI-NE and AI-SRE — are peers. They sign the same pod acceptance packet. Neither escalates to the other; both escalate to the architect (level 40) when the seam is disputed.

## The team-scope anti-patterns

Four failure modes dominate the literature and your experience will match:

- **"The program is the next pod."** It is not. If the program's artefacts only exist because the next pod is landing, the artefacts will not be refreshed when the pod has landed, and the quarter after will land blind. Separate the program from any single pod.
- **"We'll add the cadence when we're bigger."** By the time "bigger" arrives, the artefacts do not exist and the cadence is a project to be run under pressure instead of a routine. Start the cadence at two pods; scale it later.
- **"The SRE peer owns reliability; we own throughput."** Two engineering teams with different success metrics on the same cluster is the operational anti-pattern this whole module defends against. Reliability and throughput are joint objectives on the same artefact (`mod-112` Chapter 10).
- **"The vendor roadmap is the plan."** Vendor roadmaps slip and vendors re-prioritise. The plan is the capacity artefact, informed by the vendor roadmap, hedged against the roadmap slipping. Chapter 2 operationalises that hedge.

## Summary

- A team-scope AI-fabric program is a durable body of work with a 12–18 month ownership horizon and a quarterly planning cadence.
- Five version-controlled artefacts: charter, capacity plan, qualification-gate calendar, vendor roadmap + QBR calendar, RACI.
- Quarterly cadence of four meetings: charter review, capacity + roadmap review, QBR cycle, retrospective + next-quarter plan. Cadence that only runs in emergencies does not produce the artefacts the emergency needs.
- Two explicit handoff contracts: to the architect (level 40) for cross-stack architecture decisions, to the SRE peer (level 35) for reliability.
- Four common failure modes: "program = next pod", late cadence introduction, divergent success metrics with SRE, treating vendor roadmap as plan.

Chapter 2 is the vendor-engagement discipline: the QBR template, the roadmap-review protocol, the escalation path.
