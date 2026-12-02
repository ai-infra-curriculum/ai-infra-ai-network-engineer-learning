# mod-104 — RoCEv2 and Lossless-Ethernet AI Fabric (Spectrum-X, Arista-AI, UEC)

**Estimated effort:** 18 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**
- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model and the role's position.
- [`mod-102-intra-node-gpu-fabric-nvlink-nvswitch`](../mod-102-intra-node-gpu-fabric-nvlink-nvswitch/) — the intra-node fabric this module's RoCE path leaves from.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — the IB engineering context whose transport layer RoCEv2 inherits. Chapter 1 of this module assumes Volume 1 Chapter 9 of IBTA is familiar.

## What this module does

`mod-103` is depth on the IB fabric; this module is the Ethernet-side compare-point. RoCEv2 is **IB transport re-homed on UDP/IP/Ethernet** — same queue pair, same verbs, same RC state machine; new bottom layers. By the end you will:

- Engineer **RoCEv2 end-to-end** — the IBTA Annex A17 header, UDP(4791) encapsulation, DSCP/ECN marking, the Congestion Notification Packet (CNP), the ICRC, and the DSCP-to-PFC-class mapping.
- Build the **lossless property** on commodity Ethernet with IEEE 802.1Qbb PFC, 802.1Qaz ETS, ECN + WRED, and DCQCN at the NIC — including the PFC watchdog and the storm-mitigation discipline.
- Operate **the five NOSes** that run AI RoCE fabrics — Linux SONiC, NVIDIA Cumulus, Arista EOS, Cisco NX-OS, Juniper Junos — picking a buffer profile, setting WRED thresholds, enabling PFC watchdog, and standing up BGP-unnumbered or EVPN.
- Position **Spectrum-X** as the reference NVIDIA AI-Ethernet platform: adaptive routing with NIC-side reorder, in-fabric hardware CC, NetQ — and reason about the deltas vs. a generic lossless build.
- Read **Meta** (SIGCOMM 2024) and **Microsoft** (SIGCOMM 2015/2016/2019) AI-RoCE deployment papers as public hyperscaler references, extracting the choices that generalise (DSCP mapping, PFC watchdog action, DCQCN defaults, rail-optimised topology) from the ones that are organisation-specific.
- Engineer **multi-tenant AI pods** with EVPN-VXLAN (RFC 7432, RFC 8365, RFC 9135) and FRR on SONiC/Cumulus, including the RoCE-specific tunnel-DSCP and ECN-propagation invariants (RFC 6040).
- Position the **Ultra Ethernet Transport (UET)** direction — UEC v1.0 (June 2025) with packet spraying, flexible ordering, receiver-driven credit, in-band CC, and in-network collectives — against today's DCQCN-tuned RoCEv2, and name who has committed.
- Hold the **boundary with `ai-infra-inference-engineer`** (peer, level 35): when lossless Ethernet is sufficient for multi-node inference, when InfiniBand is still preferred, and the four-sentence triage handoff.

The module assumes `mod-103` (InfiniBand) is in your head; many passages are "same as IB, except…". If you have not done `mod-103`, do it first.

## Lecture chapters

1. [`01-rocev2-end-to-end.md`](01-rocev2-end-to-end.md) — RoCEv2 end-to-end: headers, UDP/IP encapsulation, DSCP/ECN, CNP, ICRC, DSCP-to-PFC mapping, the packet walk from HCA to HCA.
2. [`02-dcb-pfc-ecn.md`](02-dcb-pfc-ecn.md) — Engineering the lossless property: IEEE 802.1Qbb PFC, 802.1Qaz ETS + DCBX, ECN + WRED, DCQCN at the NIC, PFC watchdog, storm mitigation.
3. [`03-nos-stack.md`](03-nos-stack.md) — SONiC / Cumulus / EOS / NX-OS / Junos: the twelve-knob matrix, per-NOS configuration, BGP-unnumbered vs. numbered /31, buffer profiles, the five-command health check.
4. [`04-spectrum-x.md`](04-spectrum-x.md) — Spectrum-X as reference: Spectrum-4 adaptive routing with NIC reorder, in-fabric hardware CC, NetQ telemetry, and the design deltas vs. a generic RoCE build.
5. [`05-meta-microsoft-case-studies.md`](05-meta-microsoft-case-studies.md) — Reading Meta (SIGCOMM 2024) and Microsoft (SIGCOMM 2015/2016/2019 — DCQCN, HPCC) as primary sources. What generalises and what doesn't.
6. [`06-evpn-vxlan-multi-tenant.md`](06-evpn-vxlan-multi-tenant.md) — EVPN-VXLAN for multi-tenant AI pods: VTEP packet walk, EVPN Type 2/3/5 routes, DSCP/ECN preservation across tunnels, symmetric IRB, common pitfalls.
7. [`07-ultra-ethernet-transport.md`](07-ultra-ethernet-transport.md) — UEC v1.0: packet spraying, flexible ordering, receiver-driven credit, in-band telemetry CC, in-network collectives. Who has committed and what ratification v1.1+ adds.
8. [`08-boundary-with-inference-engineer.md`](08-boundary-with-inference-engineer.md) — The chord with `ai-infra-inference-engineer`: when RoCE is sufficient for multi-node inference, when InfiniBand is still right, the five-question decision rubric, the four-sentence handoff.

## Exercises

- [`exercise-01-rocev2-end-to-end-packet-walk.md`](exercises/exercise-01-rocev2-end-to-end-packet-walk.md) — Trace and annotate a complete RoCEv2 WRITE and the CNP that follows it.
- [`exercise-02-pfc-and-ecn-configuration-drill.md`](exercises/exercise-02-pfc-and-ecn-configuration-drill.md) — Full PFC / ETS / ECN / watchdog build on a simulated leaf, with pre/post load counters.
- [`exercise-03-sonic-vs-cumulus-vs-eos-nos-comparative-read.md`](exercises/exercise-03-sonic-vs-cumulus-vs-eos-nos-comparative-read.md) — Side-by-side NOS comparison table and a build plan for one target NOS.
- [`exercise-04-spectrum-x-reference-build.md`](exercises/exercise-04-spectrum-x-reference-build.md) — Spectrum-X reference design memo with the generic-RoCE comparison.
- [`exercise-05-meta-and-microsoft-case-study-extract.md`](exercises/exercise-05-meta-and-microsoft-case-study-extract.md) — Engineering extraction document for the Meta and Microsoft papers.
- [`exercise-06-evpn-vxlan-multi-tenant-ai-pod.md`](exercises/exercise-06-evpn-vxlan-multi-tenant-ai-pod.md) — Three-tenant AI pod EVPN-VXLAN design with verification plan.
- [`exercise-07-uec-v1-0-specification-readthrough.md`](exercises/exercise-07-uec-v1-0-specification-readthrough.md) — Targeted UEC v1.0 read-through with annotations tying each pillar to a RoCE pathology it addresses.

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references for the chapters and exercises.

## How to work through it

Suggested path (18 hours):

1. **Hours 1–3.** Read Chapter 1. Do `exercise-01` (end-to-end packet walk).
2. **Hours 3–6.** Read Chapter 2. Do `exercise-02` (PFC + ECN drill). This exercise benefits from a simulated SONiC/Cumulus environment — set it up now.
3. **Hours 6–8.** Read Chapter 3. Do `exercise-03` (NOS comparative read).
4. **Hours 8–10.** Read Chapter 4. Do `exercise-04` (Spectrum-X reference build memo).
5. **Hours 10–13.** Read Chapter 5 and the two papers (allow 2 hours for the reading). Do `exercise-05` (case-study extraction).
6. **Hours 13–16.** Read Chapter 6. Do `exercise-06` (multi-tenant EVPN-VXLAN design).
7. **Hours 16–17.** Read Chapter 7 and skim the UEC v1.0 overview. Do `exercise-07`.
8. **Hour 18.** Read Chapter 8. Draft the four-sentence handoff with your `ai-infra-inference-engineer` peer.

If you finish early, start reading [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — the NCCL/RCCL/MSCCL layer that consumes this module's fabric.

## What comes next

- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL / RCCL / MSCCL on top of this module's fabric; the algorithmic consumer.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — the rail-optimised topology that Chapter 5's Meta reference uses.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — adaptive routing (Chapter 4) and CC (Chapters 2, 4, 7) in depth.
- [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — storage on the same or a sibling fabric.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the SLI catalogue; NetQ (Chapter 4) is one implementation.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — the full multi-tenant isolation story on top of Chapter 6's EVPN-VXLAN primitive.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — Kubernetes / Slurm on top of the fabric and its NOS automation.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — pod-wide qualification on top of per-link tuning.
