# mod-113-cross-functional-program-and-vendor-engagement: Cross-Functional AI-Fabric Program and Vendor Engagement

**Estimated effort:** 10 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric model Chapter 4's build-vs-buy matrix scores against.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — InfiniBand mechanics Chapter 3's NVIDIA Networking deep dive depends on.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — RoCEv2 / PFC / ECN mechanics Chapter 3's Arista / Cisco / Juniper deep dives build on.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — rail / leaf / spine labels Chapter 5's reference architectures carry.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the telemetry contract Chapter 7's change-review workflow extends.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — the platform peer interface Chapter 1's program charter encodes.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — burn-in and incident outputs Chapter 2's vendor engagement loop consumes.

## What this module does

Earlier modules taught you how to run packets, tune congestion control, qualify a pod, and diagnose an incident. This module teaches you how to run the *program* around all of that: the planning cadence that keeps the fleet on roadmap, the vendor interfaces that keep you out of single-vendor lock-in traps, the build-vs-buy decision that defines what the fleet looks like five years out, and the automation + standards-engagement muscle that keeps the operator lifted above the level of per-switch toil.

AI-fabric programs fail in three ways that are not technical. They fail because the program had no cadence and the next generation arrived without a plan. They fail because a single-vendor commitment froze the organisation before UEC / Spectrum-X / the next leap landed. And they fail because the operator-side automation and SRE boundary were left implicit, so every change was a hero-mode outage waiting to happen. This module is the operator discipline that defends against all three.

By the end you will:

- **Own an AI-fabric program at team scope** — the program charter, the quarterly planning cadence, the qualification-gate calendar, the capacity plan, and the hand-off contracts to `ai-infra-architect` (level 40) for cross-stack architecture and to `ai-infra-sre` (peer, level 35) for reliability.
- **Build the vendor-engagement muscle** — NVIDIA Networking (InfiniBand + Spectrum-X + BlueField), Arista (7800 AI Spine + CloudVision + EOS Smart AI Suite), Cisco (Silicon One + Nexus), Juniper (QFX / PTX + Apstra), HPE / Cray (Slingshot), AMD (Pensando), optical transceiver vendors (Coherent, Lumentum, Cisco Acacia). Know their roadmap, their differentiators, their failure modes, and the escalation paths that work.
- **Author a build-vs-buy matrix** for InfiniBand vs. lossless Ethernet (Spectrum-X / Arista AI / Cisco / Juniper) vs. the Ultra Ethernet Consortium (UEC) spec vs. proprietary fabrics (Slingshot, AWS SRD, Google TPU ICI) at a given scale, workload mix, and operator profile. Defend the choice with cost, performance, operator-fit, roadmap, and vendor-risk evidence.
- **Translate vendor reference architectures into a concrete design** — DGX SuperPOD, Spectrum-X Cloud, Meta RSC, Microsoft NDv5, AWS UltraCluster, Oracle Supercluster. Know which parts to keep, which to replace, and why.
- **Automate fabric operations** — the Ansible network collections, NVIDIA NVUE, SONiC + SAI, FRR configuration templating, NetBox as source-of-truth DCIM / IPAM, GitOps for fabric configuration — and expose a change-review-and-rollback contract to the AI SRE team that survives a failed push.
- **Contribute to standards engagement** at IC scope — Ultra Ethernet Consortium working groups, OCP Networking project, IETF IPPM / BMWG. Principal-scope engagement (steering roles, specification editorships) is linked out to [`ai-infra-principal-architect`](../../../ai-infra-ai-infra-principal-architect-learning/) at level 60.

This module does not design new architectures from scratch; that's [`ai-infra-architect`](../../../ai-infra-ai-infra-architect-learning/) (level 40). It does not run the service-level on-call rotation; that's your SRE peer. And it does not sign the multi-year capital commitment; that's a Director-plus artefact. What it owns is the operator-side program muscle that makes all three of those things work.

## Lecture chapters

1. [`01-ai-fabric-program-charter-cadence-and-handoffs.md`](01-ai-fabric-program-charter-cadence-and-handoffs.md) — The program charter at team scope: the five artefacts (charter, capacity plan, qualification-gate calendar, roadmap, RACI), the quarterly cadence, and the explicit handoffs to the architect (level 40) and the SRE peer (level 35).
2. [`02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md`](02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md) — The vendor engagement loop: the QBR template, the roadmap-review protocol, the counter-deficiency / RMA escalation path, and the artefact chain that keeps you from being surprised by a silent EOL.
3. [`03-vendor-landscape-merchant-silicon-platforms-and-optics.md`](03-vendor-landscape-merchant-silicon-platforms-and-optics.md) — NVIDIA Networking (InfiniBand + Spectrum-X + BlueField), Arista (7800 AI Spine + CloudVision + EOS Smart AI Suite), Cisco (Silicon One + Nexus), Juniper (QFX / PTX + Apstra), HPE / Cray (Slingshot), AMD (Pensando), and the optical vendors (Coherent, Lumentum, Cisco Acacia). Differentiators, public roadmap signals, and failure modes.
4. [`04-build-vs-buy-matrix-ib-ethernet-uec-proprietary.md`](04-build-vs-buy-matrix-ib-ethernet-uec-proprietary.md) — The decision framework: scoring IB vs. lossless Ethernet vs. UEC vs. proprietary fabrics along cost, performance, operator-fit, roadmap, and vendor-risk axes; defending the choice at a given scale and workload mix.
5. [`05-reference-architecture-translation-superpod-spectrumx-meta-rsc-ndv5-ultracluster-supercluster.md`](05-reference-architecture-translation-superpod-spectrumx-meta-rsc-ndv5-ultracluster-supercluster.md) — Reading a vendor reference architecture as a starting point, not a destination: DGX SuperPOD, Spectrum-X Cloud, Meta RSC, Microsoft NDv5, AWS UltraCluster, Oracle Supercluster. Which parts to keep, which to replace, which to flag as roadmap risk.
6. [`06-fabric-automation-stack-ansible-nvue-sonic-frr-netbox-gitops.md`](06-fabric-automation-stack-ansible-nvue-sonic-frr-netbox-gitops.md) — The operator automation stack: Ansible network collections, NVIDIA NVUE, SONiC + SAI, FRR templating, NetBox as source-of-truth DCIM / IPAM, and the GitOps pipeline that tie them together.
7. [`07-change-review-and-rollback-contract-with-sre.md`](07-change-review-and-rollback-contract-with-sre.md) — The change-management seam with the SRE peer: the change-review template, the staged rollout + canary pattern for fabric config, the automated rollback gates, and the post-change acceptance evidence that closes a change ticket.
8. [`08-standards-engagement-uec-ocp-ietf-at-ic-scope.md`](08-standards-engagement-uec-ocp-ietf-at-ic-scope.md) — Contributing at IC scope to the Ultra Ethernet Consortium working groups, OCP Networking project, and IETF IPPM / BMWG. The feedback loop from field incidents to specification drafts. The principal-scope boundary.

## Exercises

1. [`exercise-01-ai-fabric-program-charter-for-one-team.md`](exercises/exercise-01-ai-fabric-program-charter-for-one-team.md) — Author the program charter, capacity plan, qualification-gate calendar, and RACI for a specified team-scope AI fabric. **2 hours.**
2. [`exercise-02-vendor-roadmap-and-failure-mode-drill.md`](exercises/exercise-02-vendor-roadmap-and-failure-mode-drill.md) — For two assigned vendors, produce a roadmap review packet with differentiators, 12-month roadmap signals, known failure modes, and an escalation runbook. **2 hours.**
3. [`exercise-03-ib-vs-ethernet-vs-uec-build-vs-buy-matrix.md`](exercises/exercise-03-ib-vs-ethernet-vs-uec-build-vs-buy-matrix.md) — Score IB vs. Spectrum-X vs. Arista-AI vs. UEC-ready vs. one proprietary option for a specified cluster; defend the recommendation with cost, performance, operator-fit, roadmap, and vendor-risk evidence. **2 hours.**
4. [`exercise-04-reference-architecture-translation-drill.md`](exercises/exercise-04-reference-architecture-translation-drill.md) — Take a vendor reference architecture (DGX SuperPOD or Spectrum-X Cloud) and produce the translated design for a specified real-world constraint set: keep / replace / defer table, and roadmap risk register. **2 hours.**
5. [`exercise-05-ansible-nvue-sonic-fabric-automation.md`](exercises/exercise-05-ansible-nvue-sonic-fabric-automation.md) — Build a GitOps-driven fabric config pipeline for a minimal leaf-spine using Ansible + NVUE (or Ansible + SONiC), with a NetBox IPAM source-of-truth and a change-review + rollback contract. **2 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — primary references: NVIDIA (DGX SuperPOD, Spectrum-X, NVUE, DOCA, BlueField), Arista (EOS, CloudVision, AI Spine), Cisco (Silicon One, Nexus, NX-OS), Juniper (Apstra, EVPN-VXLAN, Junos), HPE (Slingshot), AMD (Pensando), SONiC / SAI, FRR, Ansible network collections, NetBox, OpenConfig / gNMI, Ultra Ethernet Consortium specifications, OCP Networking project, IETF IPPM / BMWG RFCs.

## How to work through it

Suggested path (10 hours):

1. **Hour 1.** Read Chapter 1. The program-charter framing is the frame everything else fits into.
2. **Hour 2.** Read Chapter 2 (vendor engagement discipline). Draft the QBR template for your team.
3. **Hours 2–4.** Read Chapter 3 (vendor landscape). Do Exercise 2 (two-vendor roadmap + failure-mode drill) — the vendor literacy you build here powers Exercises 3 and 4.
4. **Hours 4–6.** Read Chapter 4 (build-vs-buy). Do Exercise 3 (the matrix).
5. **Hours 6–7.** Read Chapter 5 (reference architecture translation). Do Exercise 4 (translation drill).
6. **Hours 7–9.** Read Chapters 6 and 7 (automation stack + SRE change-review contract). Do Exercise 5 (Ansible / NVUE / SONiC GitOps pipeline).
7. **Hours 9–10.** Read Chapter 8 (standards engagement). Do Exercise 1 (program charter) as the integrating artefact — it folds in everything the earlier exercises produced.

If you finish early, go back and pair with your SRE peer on Chapter 7's change-review artefact until the contract is actually run once end-to-end in your team's environment.

## What comes next

- [`ai-infra-ai-infra-architect-learning`](../../../ai-infra-ai-infra-architect-learning/) (level 40) — cross-stack architecture across compute, fabric, storage, and platform. This module hands off there.
- [`ai-infra-ai-infra-principal-architect-learning`](../../../ai-infra-ai-infra-principal-architect-learning/) (level 60) — principal-scope standards engagement (steering roles, specification editorships). This module's IC-scope standards engagement feeds into that.

## The peer boundary at a glance

```
┌────────────────────────────────────────────────────────────┐
│  ai-infra-architect (level 40)                             │
│  ─ Owns cross-stack architecture (compute + fabric +       │
│    storage + platform) at cluster-generation horizon       │
│  ─ Signs capex-class design decisions                       │
│  ─ Receives this module's build-vs-buy matrix as input      │
│                                                            │
│      ┌──────────────────────────────────────────────┐      │
│      │  ai-network-engineer (this module)           │      │
│      │  ─ Owns the fabric program at team scope      │      │
│      │  ─ Runs vendor engagement + QBR cadence       │      │
│      │  ─ Authors build-vs-buy + reference-arch      │      │
│      │    translation artefacts                     │      │
│      │  ─ Owns fabric automation + GitOps            │      │
│      │  ─ Exposes change-review-and-rollback         │      │
│      │    contract to the SRE peer                   │      │
│      └──────────────────────────────────────────────┘      │
│                                                            │
│  ai-infra-sre (peer, level 35)                             │
│  ─ Owns SLO targets + error-budget policy                   │
│  ─ Owns the change-advisory calendar                        │
│  ─ Consumes this module's change-review contract            │
└────────────────────────────────────────────────────────────┘
```

Chapters 1 and 7 are the two operational seams.
