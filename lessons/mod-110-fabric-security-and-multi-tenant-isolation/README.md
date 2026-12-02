# mod-110-fabric-security-and-multi-tenant-isolation: Fabric Security and Multi-Tenant Isolation

**Estimated effort:** 11 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model this module secures.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — IB subnet management, SMPs, VLs — the substrate Chapter 2's pKey discussion rests on.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — RoCE / DCB, PFC, ECN — the substrate Chapter 2's per-tenant QoS discussion rests on.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — the four-class TC policy Chapter 2's per-tenant QoS extends.
- [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — the storage-overlay tenancy model Chapter 2 refers to.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the SLI catalogue + pipeline Chapters 4 and 5 add security-specific SLIs to.

## What this module does

Two tenants on one fabric. A WAN hop between sites you do not own. A compromised host trying to pivot. These are the three problems this module engineers an answer for — at the fabric layer, with four orthogonal controls that *compose*:

1. **MACsec on the wire** (IEEE 802.1AE) — link-layer encryption for the untrusted inter-DC fibre, keyed via MKA / 802.1X.
2. **Tenant partitioning** — pKeys on InfiniBand, VRF + EVPN-VXLAN on Ethernet (RFC 7432, RFC 8365), per-tenant QoS classes.
3. **DPU trust boundary** — BlueField (NVIDIA) or Pensando / Giglio (AMD) acting as the per-host policy enforcement point, with signed firmware and attested boot.
4. **Conformance mapping** — SP 800-207 Zero Trust tenets + the April 2024 CISA / NSA / FBI / partner-agencies joint CSI on *Deploying AI Systems Securely* + MITRE ATLAS techniques, each mapped to the fabric controls above.

By the end you will:

- **Engineer a MACsec rollout** on an inter-DC link end to end — cipher suite selection (XPN at ≥100 Gb/s), MKA mode (PSK vs 802.1X EAP-TLS), MTU budget, rekey discipline, failure-mode playbook.
- **Partition a multi-tenant fabric** using pKeys (IB) or VRF+EVPN-VXLAN (Ethernet) and compose it with per-tenant QoS (ETS reservations, per-TC headroom, policers) so no tenant can read, reach, or starve another.
- **Operate a DPU as the per-host PEP** — DPU mode on BlueField, DOCA Flow pipeline for tenant isolation, DPU-held keys, DPU-side telemetry via DTS, attested firmware, isolated DPU management plane.
- **Prepare the audit artefacts** — trust-zone diagram, SP 800-207 tenet-to-control table, CSI-theme-to-control table, posture-monitoring list, failure-mode playbook — that a security-architecture review expects.
- **Author the fabric ATLAS crosswalk** — ATLAS technique ID → fabric control → posture signal — scoped to Credential Access, Discovery, Lateral Movement, Collection; joined with the `ai-infra-security` peer's broader crosswalk.

This module does not design the organisational Zero Trust programme, does not run the attestation service, does not own the enterprise ATLAS adoption, and does not cover the application-layer AI-security surface (model artefacts, training data, inference API). Those belong to the `ai-infra-security` peer (level 35). The handoff is a document — explicitly, the five artefacts in Chapter 4.

## Lecture chapters

1. [`01-macsec-on-inter-dc-and-cross-region-fabric.md`](01-macsec-on-inter-dc-and-cross-region-fabric.md) — MACsec (IEEE 802.1AE) on the untrusted fibre; cipher-suite selection; MKA / 802.1X key management; throughput / latency / cost impact on switch silicon; the four production failure modes.
2. [`02-multi-tenant-isolation-pkeys-vrfs-qos.md`](02-multi-tenant-isolation-pkeys-vrfs-qos.md) — pKeys on InfiniBand (IBTA Vol 1 Chapter 10); VRFs + EVPN-VXLAN on Ethernet (RFC 7432 + RFC 8365); per-tenant QoS (TC, ETS, headroom, policer). Confidentiality + reachability + resource-isolation goals stated precisely.
3. [`03-smartnic-dpu-trust-boundary.md`](03-smartnic-dpu-trust-boundary.md) — BlueField in DPU mode vs separated-host mode; DOCA Flow + DOCA Telemetry Service; Pensando / Giglio compare-point; attestation anchor; the five prerequisites to call a DPU a PEP.
4. [`04-zero-trust-sp-800-207-and-cisa-guidance.md`](04-zero-trust-sp-800-207-and-cisa-guidance.md) — NIST SP 800-207 tenets, PDP / PEP, deployment variants; CISA / NSA / FBI / partner-agencies April 2024 joint CSI themes; the five audit artefacts; the hand-off to `ai-infra-security`.
5. [`05-mitre-atlas-fabric-control-mapping.md`](05-mitre-atlas-fabric-control-mapping.md) — ATLAS Credential Access / Discovery / Lateral Movement / Collection mapped to fabric controls + posture signals; the fabric crosswalk artefact; join with the peer's superset crosswalk.

## Exercises

1. [`exercise-01-macsec-rollout-on-inter-dc-link.md`](exercises/exercise-01-macsec-rollout-on-inter-dc-link.md) — Plan + document a MACsec rollout on one inter-DC link, including cipher-suite choice, MKA mode, MTU audit, change-window script, and failure-mode runbook. **2 hours.**
2. [`exercise-02-pkey-and-vrf-tenant-isolation-drill.md`](exercises/exercise-02-pkey-and-vrf-tenant-isolation-drill.md) — Prove tenant isolation on a lab (or simulated) fabric: pKey or VRF reachability test, then a QoS resource-contention test, then compose the two. **2 hours.**
3. [`exercise-03-bluefield-dpu-trust-boundary-build.md`](exercises/exercise-03-bluefield-dpu-trust-boundary-build.md) — Stand up a BlueField DPU in DPU mode as the trust boundary for a single tenant host; install a tenant-scoped flow pipeline; verify host-trusted → DPU-trusted shift. **3 hours.**
4. [`exercise-04-zero-trust-sp-800-207-fabric-mapping.md`](exercises/exercise-04-zero-trust-sp-800-207-fabric-mapping.md) — Produce the five audit artefacts for a specified pod against SP 800-207 + the April 2024 CSI. **2 hours.**
5. [`exercise-05-atlas-technique-to-fabric-control-crosswalk.md`](exercises/exercise-05-atlas-technique-to-fabric-control-crosswalk.md) — Author the fabric ATLAS crosswalk for the same pod; join with the `ai-infra-security` peer's crosswalk at the ATLAS-ID level. **1 hour.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — primary references: IEEE 802.1AE / 802.1X, IBTA Vol 1 Ch 10, RFC 7432 / 7348 / 8365, NVIDIA DOCA + UFM, AMD Pensando, NIST SP 800-207, the April 2024 CISA / NSA / FBI joint CSI, MITRE ATLAS.

## How to work through it

Suggested path (11 hours):

1. **Hour 1.** Read Chapter 1 (MACsec). Start Exercise 1 (MACsec rollout plan).
2. **Hours 1–3.** Finish Exercise 1. The change-window script and MTU audit are the durable artefacts.
3. **Hours 3–5.** Read Chapter 2 (pKey / VRF / QoS). Do Exercise 2 (isolation drill).
4. **Hours 5–8.** Read Chapter 3 (DPU trust boundary). Do Exercise 3 (DPU build). This is the heaviest hands-on in the module.
5. **Hours 8–10.** Read Chapter 4 (SP 800-207 + CSI). Do Exercise 4 (audit artefacts). This produces the single most audit-visible deliverable.
6. **Hours 10–11.** Read Chapter 5 (ATLAS crosswalk). Do Exercise 5 (fabric crosswalk).

If you finish early, start reading [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — scheduler-side tenant mapping is the follow-on that uses the tenant-identity fabric produced here.

## What comes next

- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — scheduler-side tenant / rail / TC mapping that this module's partitions depend on.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — burn-in protocols that validate the isolation controls; incident-response playbooks that invoke Chapter 1's failure-mode playbook, Chapter 3's DPU runbook, and Chapter 5's crosswalk.
- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — vendor engagement on MACsec roadmaps, DPU attestation protocols, and ATLAS-adoption alignment.

## The peer boundary at a glance

```
┌──────────────────────────────────────────────────────────┐
│  ai-infra-security (peer, level 35)                      │
│  ─ Model-artefact integrity, training-data governance    │
│  ─ Inference-endpoint security                           │
│  ─ Enterprise Zero Trust programme                       │
│  ─ Attestation service operations                        │
│  ─ Enterprise-wide ATLAS adoption + SIEM integration     │
│                                                          │
│      ┌────────────────────────────────────────────┐      │
│      │  ai-network-engineer (this module)         │      │
│      │  ─ MACsec on untrusted spans               │      │
│      │  ─ pKey / VRF / EVPN-VXLAN / per-tenant QoS│      │
│      │  ─ DPU trust-boundary enforcement          │      │
│      │  ─ Fabric audit artefacts (SP 800-207,     │      │
│      │    CISA CSI)                               │      │
│      │  ─ Fabric-slice ATLAS crosswalk            │      │
│      └────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────┘
```

The joined crosswalk in Chapter 5 and the five audit artefacts in Chapter 4 are the operational seam.
