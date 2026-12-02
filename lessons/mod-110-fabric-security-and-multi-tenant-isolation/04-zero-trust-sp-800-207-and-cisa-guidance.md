# Zero Trust (NIST SP 800-207) and CISA AI Guidance — Mapped to the AI Fabric

Chapters 1–3 built three fabric-side controls: MACsec on the untrusted wire, pKeys / VRFs / per-tenant QoS on the shared fabric, and the DPU as the trust boundary at the host edge. This chapter is the conformance layer — the mapping from those controls to two specific external specifications an AI platform is almost certainly being audited against:

1. **NIST SP 800-207, *Zero Trust Architecture*** — the canonical ZTA reference model.
2. **CISA, NSA, FBI, and partner agencies' joint guidance, *Deploying AI Systems Securely*** — published April 2024, authored jointly by CISA, NSA, FBI, the UK's NCSC, Australia's ASD-ACSC, New Zealand's NCSC-NZ, and Canada's CCCS.

Neither document is a checklist a fabric engineer can "pass." Both are conceptual frameworks expecting translation into concrete controls. The translation — "which fabric-side control answers which part of the guidance" — is the chapter's objective.

Primary references:

- NIST SP 800-207, *Zero Trust Architecture*, August 2020 — [doi.org/10.6028/NIST.SP.800-207](https://doi.org/10.6028/NIST.SP.800-207).
- CISA / NSA / FBI / allied-agencies joint CSI, *Deploying AI Systems Securely*, April 2024 — [media.defense.gov/2024/Apr/15/2003439257/-1/-1/0/CSI-DEPLOYING-AI-SYSTEMS-SECURELY.PDF](https://media.defense.gov/2024/Apr/15/2003439257/-1/-1/0/CSI-DEPLOYING-AI-SYSTEMS-SECURELY.PDF).
- NIST SP 800-207A, *A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Location Environments*, September 2023 — [doi.org/10.6028/NIST.SP.800-207A](https://doi.org/10.6028/NIST.SP.800-207A).
- NIST SP 800-53 Rev. 5 — control catalogue often referenced alongside SP 800-207 — [doi.org/10.6028/NIST.SP.800-53r5](https://doi.org/10.6028/NIST.SP.800-53r5).

## NIST SP 800-207 — the parts that matter for a fabric engineer

SP 800-207 is a relatively short document. Three pieces set up the mapping work in this chapter:

### 1. The seven tenets (SP 800-207 §2.1)

Paraphrased; the authoritative wording is in the standard:

1. All data sources and compute services are considered resources.
2. All communication is secured regardless of network location.
3. Access to individual enterprise resources is granted on a per-session basis.
4. Access to resources is determined by dynamic policy — including observable state of client identity, application, requesting asset, and other behavioural attributes.
5. The enterprise monitors and measures the integrity and security posture of all owned and associated assets.
6. All resource authentication and authorisation are dynamic and strictly enforced before access is allowed.
7. The enterprise collects as much information as possible about the current state of assets, network infrastructure, and communications and uses it to improve its security posture.

These are *principles*, not controls. The chapter below maps our fabric controls to which principle each supports.

### 2. The logical ZTA components (SP 800-207 §3.1)

SP 800-207 defines a logical architecture with four core components:

- **Policy Decision Point (PDP)** — makes the access decision, comprising a **Policy Engine** (PE) and a **Policy Administrator** (PA).
- **Policy Enforcement Point (PEP)** — enforces the decision in the data plane.
- **Supporting data sources** — CDM (Continuous Diagnostics and Mitigation), SIEM, threat intel, PKI, ID management, data access policy.

For an AI fabric this is useful because it tells you *where* a fabric-side control sits in the architecture:

| Fabric control | Role in ZTA |
|---|---|
| MACsec on inter-DC link | PEP (data plane) for wire confidentiality / integrity |
| Switch pKey / VRF / EVPN-VXLAN enforcement | PEP for reachability isolation |
| DPU firewall / ACL / RDMA policy | PEP for per-tenant east-west and host-fabric policy |
| 802.1X / MKA control-plane | PA + PE for link-layer admission |
| Attestation service (Chapter 3) | Supporting data source for asset posture |
| `mod-109` telemetry pipeline | Supporting data source for CDM / behavioural attributes |

### 3. The deployment variants (SP 800-207 §3.2)

SP 800-207 describes three main architecture variants:

- **Device-agent / gateway-based** — a trust agent on each endpoint, a gateway per resource. On an AI fabric, the gateway is the **DPU** and the agent is the attested DPU software.
- **Enclave-based** — a gateway per enclave of resources, used when per-resource gateway is impractical. On an AI fabric, this maps to **per-tenant VRF / VXLAN enclave** with the switch-side VTEP as gateway.
- **Resource-portal-based** — cloud-native front-door model. Mostly not an AI fabric construct; relevant if the AI platform is fronted by an inference portal.

On a real AI platform you end up composing the first two: device-agent/gateway at the DPU level, enclave at the VRF / pKey level. This is the implicit architecture of the previous three chapters; this chapter makes it explicit.

## The fabric-to-ZTA mapping

Working table. Each row is one fabric control (from Chapters 1–3) and its contribution to SP 800-207 tenets. Read this as the "conformance evidence" you would present to a security-architecture review.

| Fabric control | SP 800-207 tenet(s) supported | Evidence artefact |
|---|---|---|
| MACsec with 802.1X EAP-TLS MKA (Ch. 1) | **2** (secure all comms regardless of network location), **5** (asset posture — attested port identity), **6** (authentication enforced before access) | MKA state `secured`; port `802.1X Authenticated`; CA + CRL; MACsec counters in `mod-109` catalogue |
| Per-tenant pKey / VRF reachability policy (Ch. 2) | **1** (resources are enumerated), **3** (per-session access), **4** (dynamic policy inputs: tenant ID), **6** (enforcement before access) | `partitions.conf` or EVPN-VRF configuration; `PKeyViolation` counter; EVPN RT policy |
| Per-tenant QoS (ETS, headroom, policer) (Ch. 2) | **5** (behavioural posture — tenants constrained to budget), **7** (observability of resource consumption) | ETS reservations; per-TC counters; ingress-policer counters |
| DPU firewall + RDMA ACL (Ch. 3) | **1**, **2**, **3**, **4**, **5**, **6** — the DPU is the PEP for almost every tenet | DOCA Flow / P4 pipeline config; DPU conntrack table; per-QP policy |
| DPU-held keys for IPsec / TLS / MACsec (Ch. 3) | **2**, **5** (device-posture-gated keys) | DPU-side keystore; attestation-gated key release |
| Attested DPU firmware (Ch. 3) | **5** (integrity posture of asset), **6** (admission gated on posture) | Attestation-service logs; signed firmware manifest |
| `mod-109` telemetry pipeline | **5**, **7** (observable state feeding the PE) | SLI catalogue; UFM / NetQ / DOCA DTS streams; dashboard links |

The pattern worth seeing: **tenet 5 ("monitor the integrity and security posture of all assets") and tenet 7 ("collect as much information as possible") are the ones a fabric cannot satisfy without the observability module.** Zero Trust without telemetry is a slogan.

## The DPU-as-PEP claim — why it matters

The single strongest architectural statement this module makes is that the DPU is the per-host PEP in an SP 800-207 sense. That claim is defensible if and only if:

- The DPU is in DPU-mode, not host-trusted mode (Chapter 3).
- The DPU firmware is signed, measured-boot, and attestation-gated.
- The DPU management plane is isolated from the host OOB interface.
- The DPU holds the tenant's cryptographic keys, not the host.
- The DPU can be decommissioned (quarantined) by the fabric security controller without host cooperation.

If any one of those is false, you have a smart NIC — not a PEP — and the ZTA claim does not hold. Chapter 3 is where you did the engineering to make them true; this chapter is where you *claim* them in an audit context.

## CISA / NSA / FBI / partner-agencies joint guidance — the April 2024 CSI

### The source

In April 2024 the US agencies (CISA, NSA, FBI) together with UK NCSC, Australia's ASD-ACSC, New Zealand's NCSC-NZ, and Canada's CCCS published a Cybersecurity Information Sheet (CSI) titled *Deploying AI Systems Securely*. It is a short, prescriptive document aimed at organisations running AI systems — the direct audience is the "owner of a deployed AI system" rather than the fabric team, but a sizeable share of its recommendations land on the fabric team.

The document organises recommendations into themes. The themes most directly consumed by a fabric engineer:

- **Secure the deployment environment** — the network, including segmentation, encryption, access control, and continuous monitoring of the environment running the AI system.
- **Harden and protect the AI system from exploitation and theft of IP** — including controls on model artefacts, inference endpoints, and the data paths that connect them.
- **Monitor, operate, and maintain AI systems** — logging, telemetry, incident response, change management.
- **Protect AI deployments from compromise** — identity and access management, authentication, authorisation.

Each theme has a set of numbered recommendations in the CSI itself. For the fabric engineer the mapping below identifies the fabric-side control that answers each theme.

### The fabric-to-CSI mapping

Working table. Reference the April 2024 CSI's section headings (the precise numbers may be refreshed in later revisions; keep the mapping against the heading rather than the number to stay portable).

| CSI theme | Fabric-side controls that contribute | This module's chapter |
|---|---|---|
| **Secure the deployment environment — segmentation of the network** | Per-tenant pKey / VRF / EVPN-VXLAN; per-tenant QoS | Ch. 2 |
| **Secure the deployment environment — encryption in transit** | MACsec on inter-DC link; IPsec / TLS via DPU | Ch. 1, Ch. 3 |
| **Secure the deployment environment — identity and strong authentication of device / service** | 802.1X / MKA for link admission; attested DPU firmware | Ch. 1, Ch. 3 |
| **Secure the deployment environment — hardware supply chain and measured boot** | DPU signed firmware, attested boot | Ch. 3 |
| **Harden and protect the AI system — protect model artefacts / training data in transit** | Per-tenant encryption (MACsec, IPsec terminating at DPU); storage-plane isolation | Ch. 1, Ch. 2, Ch. 3; `mod-108` for storage fabric |
| **Harden and protect the AI system — restrict lateral movement from compromised hosts** | DPU east-west firewall; tenant-scoped RDMA ACLs | Ch. 3 |
| **Monitor, operate, maintain — continuous monitoring / SIEM integration** | Fabric telemetry pipeline (UFM / NetQ / DTS / gNMI / NCCL), MACsec counters, PKeyViolation, DPU-side flow logs | `mod-109` + this module's SLIs |
| **Protect AI deployments — authenticate network endpoints** | 802.1X EAP-TLS; DPU attestation; per-tenant mTLS where used | Ch. 1, Ch. 3 |
| **Protect AI deployments — least-privilege network access** | pKey membership; EVPN RT policy; DPU-ACL default-deny | Ch. 2, Ch. 3 |

The pattern: the fabric-side answers to the CSI are almost entirely in the controls Chapters 1–3 already built. The CSI does not introduce fabric-new controls; it specifies the *stance* under which the controls must be deployed — default-deny, posture-attested, continuously monitored, cryptographically authenticated.

## The audit question: what do you actually show?

A security-architecture review of an AI fabric against SP 800-207 + the CSI is, in practice, a request for a specific set of artefacts. Preparing them ahead of time is Exercise 4.

The artefact set:

1. **A fabric trust-zone diagram** — showing the untrusted inter-DC span, the trusted fabric per site, the tenant enclaves, and the DPU trust boundary at each host. Labels every link with its encryption posture (MACsec / plain) and every zone with its reachability policy (pKey / VRF).
2. **A control-to-tenet mapping table** — the SP 800-207 §2.1 tenets as rows, your fabric controls as columns, evidence artefacts in the cells. Chapter format is the one earlier in this chapter.
3. **A control-to-CSI-theme mapping table** — the CSI themes as rows, your fabric controls as columns, evidence artefacts in the cells.
4. **A posture-and-continuous-monitoring list** — which SLIs (from `mod-109` plus this module's security-specific additions) are promoted to monitored posture signals. MACsec `invalid-ICV`, `PKeyViolation`, DPU `conntrack-table-utilisation`, attestation-service `host-not-attested-count`.
5. **A failure-mode playbook** — the three to four most likely security-relevant failure modes (MACsec middle-box drop, pKey enforcement disabled on a switch port, DPU in separated-host mode on a multi-tenant host, DPU rule-table overflow) with detection-and-response procedure for each.

A review that produces all five is in good shape. A review that produces only (1) and (2) typically fails under a determined auditor's follow-up questions.

## What SP 800-207 does *not* say about AI fabrics

A few disciplines you should not expect SP 800-207 to give you because the standard pre-dates the AI-training-fabric use case:

- **Collective-communication correctness under security controls.** SP 800-207 does not address the question "will MACsec on this link break NCCL p99?" That is a fabric-engineering question; the answer lives in Chapters 1 and 3.
- **Lossless-fabric-specific threats.** PFC storms, CNP forgery, credit-based attacks on IB — SP 800-207 does not enumerate them because they are substrate-specific. Chapter 5 (ATLAS mapping) picks these up to the extent they correspond to catalogued adversary techniques.
- **Model-artefact integrity controls.** The confidentiality of weights in transit is a fabric concern (MACsec, IPsec); the integrity of weights at rest and the attestation of the model itself is `ai-infra-security`'s peer concern, not this module's. Chapter 5 cites that boundary.

## The hand-off to `ai-infra-security`

Where Chapter 7 of `mod-109` handed off to `ai-infra-sre`, this module hands off to the `ai-infra-security` peer. The seam: this module owns the *fabric-side* controls (link-layer encryption, tenant isolation, DPU trust-boundary enforcement). The `ai-infra-security` peer owns:

- The identity-management substrate (PKI, device-cert lifecycle, attestation-service operations) that this module's controls depend on.
- The threat-modelling practice for the AI system end-to-end.
- The SIEM / SOAR consumption of the fabric's security telemetry.
- The incident-response capability that uses this module's failure-mode playbook.
- The organisational Zero Trust programme that SP 800-207 is being mapped to.

The handoff is a document: the five artefacts in the "what do you actually show" list, versioned, change-coupled to fabric changes.

## Summary

- **SP 800-207** defines Zero Trust as seven tenets plus a PDP / PEP data-plane architecture plus three deployment variants. On an AI fabric, the PEPs are the switches (for pKey / VRF enforcement), the switches again (for MACsec on the wire), and the DPU (for per-tenant policy at the host edge). The supporting data source is the `mod-109` telemetry pipeline.
- The strongest architectural claim this module makes is that the DPU is the per-host PEP in an SP 800-207 sense. The claim rests on five concrete prerequisites — DPU-mode, signed firmware, attested boot, isolated management plane, DPU-held keys.
- The **CISA / NSA / FBI / partner-agencies April 2024 CSI** on deploying AI systems securely is themed around secure deployment, hardening, monitoring, and protecting from compromise. Every fabric-side recommendation it makes maps to a control in Chapters 1–3; the CSI does not introduce new fabric controls, it specifies the stance under which the controls must be run.
- A security-architecture review expects five artefacts: a trust-zone diagram, an SP 800-207 tenet mapping, a CSI theme mapping, a posture-and-monitoring list, and a failure-mode playbook. Exercise 4 is the drill for producing them.
- SP 800-207 does not address the AI-fabric specifics: collective-aware control-cost analysis, lossless-fabric threats, model-artefact integrity. Chapter 5 (MITRE ATLAS) picks up the adversary-technique side; the `ai-infra-security` peer owns the model and data-pipeline side.
- The hand-off from this module to `ai-infra-security` is a document: the five artefacts, versioned and change-coupled to fabric changes.
