# mod-107-congestion-control-and-routing: Congestion Control, Routing, and QoS for AI Fabrics

**Estimated effort:** 16 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**
- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model and the role's position.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — IB routing, OpenSM, VL arbitration.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — DCB / PFC / ECN / DCQCN at first-principles depth. This module assumes `mod-104` Chapter 2 is in your head.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — the rail-optimised fat-tree on which this module's routing and CC live.

## What this module does

`mod-104` Chapter 2 introduced DCB / PFC / ECN / DCQCN at the "turn it on" level. This module is the production-engineering depth on top of that. By the end you will:

- Read the lossless-Ethernet / RDMA **congestion-control family** as research — **DCQCN** (Zhu 2015), **HPCC** (Li 2019), **TIMELY** (Mittal 2015), **Swift** (Kumar 2020), **EQDS** (Olteanu 2022), **IRN** (Mittal 2018), **DCTCP** (RFC 8257, Alizadeh 2010) — and reason about which trade-off each chose.
- Tune **DCQCN at production quality** on Spectrum + ConnectX — Kmin / Kmax / Pmax, CNP generation rate, Rc / Rai / Rhai, PFC pause thresholds, PFC watchdog, buffer admission — and document the rationale.
- Engineer **adaptive routing and packet spraying** — IB AR, Spectrum-X AR, UEC spraying — and reason about the NIC-side reorder cost and when it is worth it.
- Engineer **QoS and traffic-class mapping** — PCP → SL (IB) or PCP → TC / Queue (Ethernet) — isolating control, storage, management, and compute traffic cleanly on a shared fabric.
- Reason about **alternative transports** — AWS SRD / EFA, Google Aquila / Falcon, UEC UET v1.0 — in enough depth to inform a build-vs-buy decision.
- Read **ECN (RFC 3168), AQM (RFC 7567), PFC (IEEE 802.1Qbb)** correctly and know where each lives in the stack.

Everything here assumes you understand the mechanics from `mod-104` Chapter 2. If you don't, do that first.

## Lecture chapters

1. [`01-cc-family-research.md`](01-cc-family-research.md) — The congestion-control family as research. The trade-off map across DCTCP, DCQCN, Timely, Swift, HPCC, IRN, EQDS. Which signal, which site, which response locus, which switch and NIC requirement.
2. [`02-dcqcn-tuning-cookbook.md`](02-dcqcn-tuning-cookbook.md) — DCQCN tuning cookbook. Five-step tuning order (buffer → PFC → WRED → NIC → watchdog), the three tuning regimes (PFC-hot / goldilocks / under-marked), the documented-rationale discipline.
3. [`03-adaptive-routing-and-packet-spraying.md`](03-adaptive-routing-and-packet-spraying.md) — Why ECMP under-utilises AI fabrics; InfiniBand AR; Spectrum-X AR; UEC packet spraying; the NIC-side reorder cost; design-review checklist.
4. [`04-qos-and-traffic-class-mapping.md`](04-qos-and-traffic-class-mapping.md) — The four-class policy (compute / storage / control / management), PCP + DSCP + SL mappings, ETS / VL arbitration, PFC-per-class, validation and storm-isolation drill.
5. [`05-alternative-transports-srd-aquila-uet.md`](05-alternative-transports-srd-aquila-uet.md) — AWS SRD / EFA; Google Aquila and Falcon; UEC UET v1.0. The seven UEC pillars; the five-question build-vs-buy framework.
6. [`06-ecn-aqm-pfc-standards.md`](06-ecn-aqm-pfc-standards.md) — RFC 3168 (ECN), RFC 7567 (AQM), IEEE 802.1Qbb (PFC). Field layouts, operational rules, misreadings to avoid, the three-standard interlock walked through one congestion event.

## Exercises

1. [`exercise-01-cc-family-research-readthrough.md`](exercises/exercise-01-cc-family-research-readthrough.md) — Comparative read of the seven canonical CC papers, ten-row rubric per paper, trade-off map, cross-cutting observations. **3 hours.**
2. [`exercise-02-dcqcn-tuning-cookbook.md`](exercises/exercise-02-dcqcn-tuning-cookbook.md) — Author a production-grade DCQCN tuning cookbook for a 1024-GPU H100 pod on Spectrum-4 + ConnectX-7. **3 hours.**
3. [`exercise-03-adaptive-routing-and-packet-spraying-drill.md`](exercises/exercise-03-adaptive-routing-and-packet-spraying-drill.md) — AR design memo for three workload shapes; ECMP-binomial math; verification protocol; UEC migration position. **3 hours.**
4. [`exercise-04-qos-traffic-class-mapping-for-ai-pod.md`](exercises/exercise-04-qos-traffic-class-mapping-for-ai-pod.md) — Four-class TC mapping worksheet with host, NIC, switch config and the three-storm validation protocol. **2 hours.**
5. [`exercise-05-srd-aquila-uet-comparative-read.md`](exercises/exercise-05-srd-aquila-uet-comparative-read.md) — Build-vs-buy decision brief across SRD, Aquila/Falcon, UET for a 2027 pod. 1-page exec summary + 4-page appendix. **3 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references: the seven CC papers, the three standards (RFCs 3168, 7567, 8311; IEEE 802.1Q), vendor documentation (NVIDIA, AWS, UEC), and operational papers from Microsoft / Meta / Google.

## How to work through it

Suggested path (16 hours):

1. **Hours 1–3.** Read Chapter 1. Do `exercise-01` (CC-family read-through). This fixes the research map in your head; everything else hangs off it.
2. **Hours 3–4.** Read Chapter 6 (standards grounding). Short chapter; big payoff — the RFCs and IEEE spec are the authority that every vendor doc derives from.
3. **Hours 4–7.** Read Chapter 2 (DCQCN tuning). Do `exercise-02` (tuning cookbook). This produces the artefact you'd bring to a production review.
4. **Hours 7–10.** Read Chapter 3 (AR + spraying). Do `exercise-03` (AR drill).
5. **Hours 10–12.** Read Chapter 4 (QoS mapping). Do `exercise-04` (TC mapping worksheet).
6. **Hours 12–15.** Read Chapter 5 (alternative transports). Do `exercise-05` (SRD / Aquila / UET decision brief).
7. **Hour 16.** Buffer for the reading that doesn't fit. The UEC v1.0 spec alone can absorb this hour.

If you finish early, start reading [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — the TC1 storage class in this module's policy is the gateway.

## What comes next

- [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — storage fabric specifics (the TC1 class).
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — per-TC counter dashboards, DCQCN SLIs, the `pfc_watchdog_storm_detected` alert chain.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — tenant isolation layered on this module's TC policy.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — scheduler placement with rail-plus-TC awareness.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — the burn-in protocol and incident playbook for DCQCN / PFC pathologies.
- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — vendor-engagement patterns for UEC commits and alternative-transport pilots.
