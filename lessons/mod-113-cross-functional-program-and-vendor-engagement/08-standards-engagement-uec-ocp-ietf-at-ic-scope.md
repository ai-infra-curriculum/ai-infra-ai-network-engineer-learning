# Standards Engagement at IC Scope: UEC, OCP, IETF

Standards work happens in three horizons. The **principal-architect** horizon (level 60): sitting in steering seats, editing specifications, shaping multi-year strategy. The **architect** horizon (level 40): contributing proposals that reflect your organisation's design choices, participating in vendor deep-dives, authoring reference-architecture additions. And the **IC** horizon (level 35, this role): bringing field experience into working groups, filing issues, contributing counter-specification language, reviewing drafts, and translating standards-side progress back into your program's decisions.

This chapter is the IC horizon. Three bodies matter most to AI-fabric operators in 2026: the **Ultra Ethernet Consortium (UEC)** for the AI-specific transport, congestion-control, and scale extensions on Ethernet; the **Open Compute Project (OCP)** Networking project for operator-grade hardware and NOS norms; and the **IETF** — primarily IPPM (IP Performance Metrics), BMWG (Benchmarking Methodology), and the TSVWG and RTGWG where RDMA / congestion-control-adjacent work lives. Each has an open contribution path; each rewards operators who bring concrete data over operators who bring opinions.

The IC-scope engagement is about **feedback-loop discipline**, not about securing seats. Your Chapter 2 vendor register, your Chapter 7 incident evidence, and your Chapter 5 translation deviations are the inputs. Standards contributions are the outputs. The inputs are already yours; this chapter teaches how to route them productively.

Primary references:

- Ultra Ethernet Consortium. [ultraethernet.org](https://ultraethernet.org/). Working groups, member list, published specifications, contribution process.
- Open Compute Project — Networking. [opencompute.org/projects/networking](https://www.opencompute.org/projects/networking). SAI, SONiC, and hardware specifications.
- IETF charter and process. [ietf.org](https://www.ietf.org/). Working groups of relevance: IPPM, BMWG, TSVWG, RTGWG, NMOP.
- SONiC project governance. [github.com/sonic-net/SONiC/wiki/Governance](https://github.com/sonic-net/SONiC/wiki/Governance).
- OpenConfig. [openconfig.net](https://www.openconfig.net/).

## Where the standards bodies play

```
┌───────────────────────────────────────────────────────────┐
│ Transport, RDMA, congestion-control for AI on Ethernet    │
│   → Ultra Ethernet Consortium                              │
│                                                           │
│ Hardware / NOS operator norms                              │
│   → OCP Networking (SAI, SONiC, hardware specs)           │
│                                                           │
│ Internet-scale performance measurement methodology         │
│   → IETF IPPM                                             │
│                                                           │
│ Benchmarking methodology, test frameworks                  │
│   → IETF BMWG                                             │
│                                                           │
│ Transport-layer extensions, congestion-control research    │
│   → IETF TSVWG                                            │
│                                                           │
│ Routing-layer extensions (BGP, EVPN, SR, RIFT)             │
│   → IETF RTGWG, LSR, IDR, BESS                            │
│                                                           │
│ Device data models + telemetry                             │
│   → OpenConfig                                            │
└───────────────────────────────────────────────────────────┘
```

Reading this map as an IC-scope operator: UEC and OCP are where your most direct operator feedback lands; IETF is where longer-horizon transport / measurement work lives; OpenConfig is where the counter-deficiency escalations from Chapter 2 can become durable standard models.

## Ultra Ethernet Consortium (UEC)

The UEC is an industry consortium founded in 2023 to define the full Ultra Ethernet specification — a new set of standards layered on top of Ethernet to make it a first-class AI / HPC fabric. The initial specification (UEC 1.0) landed in mid-2025 and defines the Ultra Ethernet Transport (UET), a new congestion-control approach, header formats for in-network telemetry, and semantics for RDMA-style operations. UEC 1.x successors expand feature coverage.

UEC's working groups address distinct spec slices: transport, congestion control, in-network telemetry, physical layer, management, security, and compliance. Member organisations include the major networking vendors (NVIDIA, Arista, Cisco, Juniper, HPE, Broadcom, Marvell) and hyperscaler operators; associate / adopter tiers accommodate smaller operators.

### How to participate at IC scope

- **Join a working group.** Operator participation in WG mailing lists, email threads, and periodic meetings is open to member organisations. Your organisation's UEC membership (check with your Director) grants seats; you request seats through your organisation's UEC lead.
- **Attend meetings.** UEC meetings are the venue for proposals and spec reviews. Reading proposed drafts and sending written comments is the most durable form of participation; verbal participation in meetings is additive.
- **File issues against drafts.** Spec drafts have formal comment periods. An operator-filed issue that cites a field incident and a specific counter trace is high-signal.
- **Co-author contributions.** For spec text additions / modifications, finding a co-author at an architect (level 40) or principal (level 60) scope is common. The IC's contribution is often the concrete experience the proposal is grounded in.

### What to bring

The highest-value operator contributions share a shape:

- **Field incident references.** "We saw this failure mode in pod east-07; here's the counter trace."
- **Benchmark data.** "Our `mod-112` Tier 3 burn-in exposes this behaviour at 128 nodes; here's the sweep."
- **Counter-deficiency specifications.** "The telemetry we need (per-queue PFC pause duration at p99 and p99.9) is not in the UEC telemetry data model; proposed addition."
- **Interop feedback.** "In our multi-vendor test with vendor X and vendor Y, the UEC header handling diverges on this case; here's the trace."

Opinion papers without data are low-signal. Spend the time before a WG contribution assembling the data; the write-up is small compared to the data collection.

### UEC and your program

UEC progress feeds back into:

- **The build-vs-buy matrix (Chapter 4).** UEC alignment is a roadmap axis; vendor commitments to specific UEC releases are register items (Chapter 2).
- **Reference architecture translation (Chapter 5).** UEC-ready designs are a "defer" candidate for operators who are not early-adopters, a "keep" candidate for operators who are.
- **Automation (Chapter 6).** UEC data-model work is what eventually standardises telemetry and config across multi-vendor fabrics; a mature UEC spec reduces per-vendor template toil.

## Open Compute Project (OCP) Networking

OCP is the operator-driven hardware and (in networking) NOS-specification body. OCP-Networking governs:

- **SAI (Switch Abstraction Interface).** The vendor-neutral silicon-abstraction layer SONiC builds on. Specified in a C header with a reference implementation; contributions via GitHub PR.
- **SONiC project norms.** Community governance, release cadence, test frameworks.
- **Hardware specifications.** Switch, NIC, rack specifications; useful for operators building white-box fabrics.
- **Working groups.** Switch Specification, SAI, SONiC, Hardware Management, Optics, and others.

### How to participate

- **File SAI PRs.** A counter you need that is in the silicon but not in SAI is a PR. The PR describes the counter semantics, the SAI object / attribute additions, and ideally a reference implementation. Review on the SAI GitHub is public.
- **SONiC PRs.** Bug fixes, feature additions, telemetry extensions. The SONiC community is active; small focused PRs have the shortest review cycle.
- **Attend OCP Summit.** Bi-annual. Operator talks on SONiC deployment experience, SAI contributions, hardware-qualification case studies. A good venue for making contributions visible; attendance is open.
- **Working-group participation.** Mailing lists, periodic calls. OCP-Networking's cadence is documented on the project page.

### What to bring

- **Reproducible issue reports.** A counter that doesn't update, a feature that doesn't apply, a race condition under load. OCP's community grades issues by reproducibility and evidence quality.
- **Reference implementations.** A patch that proves a feature works is a much faster path to merge than a feature request.
- **Hardware-qualification case studies.** OCP values operator experience with specific white-box platforms; a published qualification report on a SONiC + Tomahawk platform is directly useful to the project.

### OCP and your program

OCP's SAI / SONiC output is foundational to any SONiC-centric automation stack (Chapter 6). An operator deeply involved in SAI feels pain earlier and gets fixes earlier; an operator not involved finds out via downstream slippage. If your Chapter 4 matrix lands on SONiC as a strategic direction, OCP engagement is the natural follow-on at IC scope.

## IETF — IPPM, BMWG, TSVWG, RTGWG

IETF works on multi-year horizons. Three groups most relevant to AI-fabric IC work:

### IPPM (IP Performance Metrics)

Defines methodology for measuring IP-layer performance: loss, latency, jitter, tomography, in-situ OAM. For AI fabrics, IPPM's work on in-situ telemetry (IOAM) and on probe methodology intersects directly with the telemetry program (`mod-109`) and with UEC's own in-network telemetry work. Contributions are RFC-track drafts and related documents.

### BMWG (Benchmarking Methodology)

Defines methodology for benchmarking network equipment. BMWG's AI-specific work (where present) is a natural extension of the burn-in / benchmarking discipline from `mod-112`. Contributions are measurement-methodology drafts: how to specify a test, how to report results, what controls to run.

### TSVWG (Transport Area Working Group)

Transport-layer general work; congestion-control research intersects here (e.g., L4S, BBR evolution, DCTCP variants). An AI-fabric operator with concrete congestion-control field data has signal here, especially where the data is independent of a single vendor's implementation.

### RTGWG, LSR, IDR, BESS

Routing-area working groups. BGP extensions (IDR), link-state routing (LSR, including RIFT), BGP-EVPN (BESS), routing architecture (RTGWG). AI fabrics touch these via underlay routing design.

### How to participate at IC scope

- **Read RFCs and drafts.** Working-group drafts are public; subscribing to WG mailing lists gives you the development history.
- **Send mailing-list comments.** An operator comment that cites a specific field experience is signal. A one-sentence "we don't do this" is noise.
- **Submit I-Ds (Internet-Drafts).** Authoring a draft is a long process; most IC-scope operators co-author rather than lead-author. Find a seasoned co-author (often a vendor engineer) if authorship is the goal.
- **Attend IETF meetings.** Three times a year. Observer / contributor participation is open; the technical track and the hallway track are both valuable.

### What to bring

- **Measurement data with methodology.** "Here's our measurement; here's the methodology; here's the result." IPPM / BMWG grade on methodological soundness.
- **Interop reports.** Where multi-vendor behaviour diverges from the RFC-defined expectation, the trace is high-signal.
- **Deployment-experience reports.** For existing RFCs, "we deployed this at scale; here's what worked, here's what didn't." The experience report is a well-known contribution genre.

### IETF and your program

IETF timelines are long; direct feedback into your next quarter's planning is rare. The value is in longer-horizon items: infrastructure-level measurement patterns, transport-layer evolution signals, routing-architecture additions that affect operator roadmaps on a 3+ year horizon.

## OpenConfig

OpenConfig defines vendor-neutral device data models, published as YANG modules on GitHub. gNMI is the transport. OpenConfig working groups cover specific model areas: interfaces, BGP, routing policy, telemetry, QoS, optical transport, and more.

At IC scope, OpenConfig engagement is **data-model-driven**:

- Your counter-deficiency escalations (Chapter 2) that end "the counter isn't in the vendor's OpenConfig leaf" are candidates for OpenConfig PRs.
- Your multi-vendor automation (Chapter 6) depends on OpenConfig coverage; model gaps are PR candidates.
- Your observability work (`mod-109`) depends on OpenConfig telemetry models; subscriptions the operator community needs are PR candidates.

OpenConfig moves faster than IETF; a PR on a model addition can land in weeks if the proposal is well-scoped.

## The feedback loop

The standards work has the same shape as the vendor-escalation loop (Chapter 2), run on a longer horizon:

```
Field incident / counter deficiency
        │
        ▼
Internal post-mortem (mod-112 Chapter 10)
        │
        ▼
Vendor escalation (Chapter 2)
        │     │
        ▼     ▼
Vendor-only  Pattern across vendors
 fix          │
              ▼
          Standards body WG
              │
              ▼
          Spec addition / RFC / PR
              │
              ▼
          Vendor NOS / silicon
          implements spec
              │
              ▼
          Operator consumes
          in next generation
```

An operator who runs the vendor-only fix loop gets fixes quickly but lives in single-vendor-dependency land. An operator who runs the standards loop in parallel gets durable multi-vendor fixes that reduce the vendor-risk score in their Chapter 4 matrix.

The IC-scope engagement is *in parallel* with vendor escalation, not instead of it. The Chapter 2 register and the standards-WG mailing lists are both loop outputs.

## Where IC-scope stops

The following are not IC-scope activities:

- **Serving on steering committees** of UEC, OCP, or similar bodies. Principal (level 60) and above.
- **Editing specifications as lead author** on behalf of the organisation. Architect (level 40) or principal, depending on scope and strategic importance.
- **Speaking as organisational voice at keynotes.** Director / VP level, briefed by IC + architect.
- **Signing multi-vendor interop agreements.** Architect + Director.

Attempting to do any of these at IC scope is both out-of-scope and a political misstep — the right path is to do the IC work well, build the network and the track record, and be invited into the next horizon when your organisation is ready.

## Time budget

A realistic IC-scope engagement: **5–10% of working hours** on standards work, with a strong recommendation to concentrate the time on one working group rather than spreading thin. Reading drafts and mailing lists is low-time commitment; sending a reviewed contribution is higher. OCP Summit and IETF plenary weeks are concentrated higher-time windows.

Standards participation that steals from your program's primary cadence (Chapter 1) is counter-productive; standards participation that is funded as program time and tracked in your capacity plan is a routine investment.

## Common anti-patterns

- **"Standards work is for the principal architect."** At steering seats and spec authorship, yes. At the IC-scope contribution path, no — the principal architect's contribution is strategic; the IC's contribution is the field data the strategy rests on. Both are needed.
- **"We don't have time for standards work."** Then your program's roadmap-risk register (Chapter 5) grows faster than your feedback loop can shrink it. 5% of IC time is a reasonable investment with compound returns on a multi-year horizon.
- **"Sending opinions without data."** Mailing-list participation that is not grounded in observation is noise; it burns your organisation's credibility with the WG. Bring data or do not send.
- **"Participating in every WG."** Spreads thin. Pick the one or two working groups most aligned with your program's priorities (usually UEC + OCP for an AI-fabric operator in 2026, with occasional IETF engagement on IPPM / BMWG).
- **"Treating standards engagement as a resume line."** It isn't. The value is the feedback loop; the recognition is a side-effect. Operators who optimise for the recognition get noticed as the operators who optimise for the recognition.

## Summary

- Three standards bodies matter most for AI-fabric operators in 2026: Ultra Ethernet Consortium (transport, congestion control, in-network telemetry for AI on Ethernet), OCP Networking (SAI, SONiC, hardware norms), IETF (IPPM / BMWG / TSVWG / RTGWG and routing-area WGs).
- IC-scope participation is **feedback-loop-driven**: your Chapter 2 vendor escalations, Chapter 5 translation deviations, and Chapter 7 incident evidence are inputs; WG contributions are outputs.
- Bring data, not opinions. Measurement data with methodology, reproducible issue reports, reference implementations, interop traces.
- OpenConfig is a fast-moving adjacent venue for data-model contributions.
- Principal-scope (steering seats, lead authorship, keynote voice) is explicitly out-of-scope at level 35. Chapter 1's RACI reflects this.
- Budget 5–10% of IC time for standards work, concentrated on one or two WGs; track it in the capacity plan as program time.

## What comes next

- [`ai-infra-ai-infra-architect-learning`](../../../ai-infra-ai-infra-architect-learning/) (level 40) extends standards engagement to proposal authorship and cross-stack contributions.
- [`ai-infra-ai-infra-principal-architect-learning`](../../../ai-infra-ai-infra-principal-architect-learning/) (level 60) covers steering-seat participation, specification editorship, and multi-organisation strategic engagement.

With Chapter 8 the module's conceptual arc closes. The program (Chapter 1) is the frame. The vendor loop (Chapter 2), the vendor map (Chapter 3), the build-vs-buy matrix (Chapter 4), and the reference-architecture translation (Chapter 5) produce the design decisions. The automation stack (Chapter 6) and the SRE contract (Chapter 7) run the resulting fabric. Standards engagement (Chapter 8) is the outward-facing lever that shapes the industry those decisions depend on. All eight chapters live inside the Chapter 1 cadence.
