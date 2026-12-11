# MITRE ATLAS — Mapping Adversary Techniques to Fabric Controls

Chapter 4 mapped our controls to a reference *architecture* (SP 800-207) and a reference *policy* (the CISA CSI). This chapter maps them to a reference *adversary* — **MITRE ATLAS**, the adversarial-techniques-for-ML knowledge base. The question we answer here is: given a specific ATLAS technique, which fabric-side control defeats it, impedes it, or detects it?

The chapter is explicitly *fabric-slice*. Deeper AI-security depth — adversarial examples, prompt injection, model exfiltration via the inference API, supply-chain attacks on the training data — is the `ai-infra-security` peer's domain at level 35. We are only looking at the ATLAS techniques whose kill-chain step involves the *network fabric*. That slice is smaller than all of ATLAS but larger than most fabric engineers realise.

Primary references:

- MITRE ATLAS — *Adversarial Threat Landscape for Artificial-Intelligence Systems* — [atlas.mitre.org](https://atlas.mitre.org/).
- MITRE ATLAS matrix — [atlas.mitre.org/matrices/ATLAS](https://atlas.mitre.org/matrices/ATLAS).
- MITRE ATT&CK for Enterprise — the sibling framework ATLAS extends — [attack.mitre.org](https://attack.mitre.org/).
- Cloud Security Alliance AI-safety publications and the CSA AI Controls Matrix — [cloudsecurityalliance.org/research/topics/ai-safety](https://cloudsecurityalliance.org/research/topics/ai-safety/). Pick the specific framework (AICM, MAESTRO, CBRA, etc.) that matches the risk domain in scope.

## The slice: which ATLAS tactics touch the fabric

ATLAS organises adversarial techniques into tactics (why the adversary is doing it) and techniques (how). The tactics most relevant to the fabric engineer:

| Tactic | Fabric-relevant? | Why |
|---|---|---|
| Reconnaissance | Sometimes | Network scanning / topology inference happens over the fabric. |
| Resource Development | Rarely | Mostly off-fabric (acquiring infrastructure, building a shadow model). |
| Initial Access | Sometimes | Access via the exposed inference endpoint; less often via the fabric itself. |
| ML Model Access | Rarely for fabric | Fabric does not inspect model artefacts; see `ai-infra-security` peer. |
| Execution | No | Host-side concern. |
| Persistence | Sometimes | DPU firmware persistence is a fabric concern. |
| Privilege Escalation | No | Host-side concern. |
| Defense Evasion | Sometimes | Fabric-side telemetry gaps / silent-fail postures are the fabric's share. |
| **Credential Access** | **Yes** | Credentials in motion on the fabric; MACsec / IPsec / mTLS are the defenses. |
| **Discovery** | **Yes** | Topology discovery, host enumeration, service discovery happen on the fabric. |
| **Lateral Movement** | **Yes** | The core fabric-security use case: adversary moving between tenants or hosts. |
| **Collection** | **Yes** | Exfiltrating training data / weights / gradients over the fabric. |
| Exfiltration | Sometimes | Sibling to Collection, often via the same egress path. |
| Impact | Sometimes | Denial-of-service on fabric (PFC storm, CNP flood). |

The learning-objective callout from the module front-matter names **Credential Access, Discovery, Lateral Movement, Collection** — the four tactics where the fabric control is not just supportive but primary. The chapter focuses there.

## Reading the mapping table

The column structure:

- **ATLAS ID** — the MITRE technique ID (e.g., AML.TXXXX). Version-current IDs are on [atlas.mitre.org/techniques](https://atlas.mitre.org/techniques); because the matrix evolves, pin to a date in production mappings.
- **Technique (short)** — the technique name.
- **Mechanism, fabric-relevant** — the specific adversary behaviour on the fabric.
- **Fabric control(s)** — which of Chapters 1–3 answers it.
- **Posture signal** — the telemetry that detects the attack even if a control is bypassed.

Where an ATLAS ID is uncertain across matrix revisions, the entry is marked `<!-- needs-research: ... -->` rather than guessed. The structure below is more valuable than any specific ID — technique-content mappings are stable even as IDs renumber.

## Credential Access — fabric mappings

Credentials on an AI fabric include: control-plane credentials (SM master-key, UFM admin tokens, NetQ API keys, gNMI credentials), tenant-identity credentials (device certs for 802.1X, tenant keys on DPU), data-plane keys (MACsec CAK, IPsec SAs), and model-artefact credentials (S3-compatible object-store keys traversing the fabric).

| Technique (short) | Fabric-relevant mechanism | Fabric control that defeats / detects | ATLAS ID |
|---|---|---|---|
| Steal credentials in transit (passive sniff) | Attacker on the untrusted inter-DC fibre reads cleartext credentials | **MACsec on inter-DC** (Ch. 1) + **IPsec / TLS terminating on DPU** (Ch. 3) | ATT&CK T1040 Network Sniffing (ATLAS inherits; no AI-specific sub-ID) |
| Steal unprotected management credentials | Attacker on tenant host reads stored credentials for DPU / fabric | **DPU-held keys, not host-held** (Ch. 3); attestation-gated key release (Ch. 3) | AML.T0055 (Unsecured Credentials) |
| Compromise DPU firmware to steal keys | Supply-chain or firmware attack extracts long-term keys | **Signed + attested firmware** (Ch. 3); fleet-wide attestation service | AML.T0010 (AI Supply Chain Compromise — Hardware variant) |
| MKA pre-shared CAK leak | Shared CAK across edge switches extracts to a malicious edge | **Per-peer CAK via 802.1X EAP-TLS** (Ch. 1), not static PSK at scale | — |

The dominant posture signal: *credentials in motion seen in plaintext*. If your fabric telemetry (sFlow samples, flow records) can detect a plaintext credential on a link that should be encrypted, you have the needed signal; it is usually a secondary IDS function rather than a primary fabric SLI. On the control-plane side, authentication-failure counts on 802.1X / RADIUS / MKA are the fabric-side credential-access detector.

## Discovery — fabric mappings

Discovery on an AI fabric is: topology enumeration (which leaves exist, which hosts behind which leaf), fabric-service discovery (where is the SM, where is UFM), and host enumeration within a tenant enclave.

| Technique (short) | Fabric-relevant mechanism | Fabric control that defeats / detects | ATLAS ID |
|---|---|---|---|
| Fabric-topology enumeration (IB) | SMPs issued from a compromised host enumerate the subnet | **SM-level SMP filtering** (`smpquery` restriction); non-default pKeys so default-partition SMP is blocked | No IB-specific ATLAS technique; ATT&CK T1046 (Network Service Discovery) inherited |
| Service discovery (SNMP, LLDP leak) | Switch SNMP / LLDP reveals adjacent-device identity to a tenant host | Disable SNMPv1/v2 on tenant-facing switch ports; restrict LLDP TLVs; segregate management VLAN (Ch. 2) | — |
| Host-enumeration within a tenant | Compromised host scans tenant VRF / pKey for other hosts | Tenant-scoped reachability (pKey / VRF, Ch. 2); DPU default-deny egress to non-whitelisted peers (Ch. 3) | — |
| Cross-tenant host discovery | Attacker tries to reach other tenants from inside one tenant | pKey / VRF path isolation (Ch. 2); DPU firewall (Ch. 3) | — |

The posture signal: **unusual scan patterns on tenant-facing ports**. IPFIX / sFlow flow records that show one host contacting many destinations in a short window — the classic scan signature — are the detection. The DPU can also produce per-tenant "new flow rate" as an SLI; a sudden spike is a strong discovery indicator.

## Lateral Movement — fabric mappings

Lateral Movement on an AI fabric means an adversary moving from one host to another, or from one tenant to another, through the fabric. This is the headline threat multi-tenant isolation is designed against.

| Technique (short) | Fabric-relevant mechanism | Fabric control that defeats / detects | ATLAS ID |
|---|---|---|---|
| Tenant-to-tenant lateral move on Ethernet | Compromised tenant A host attempts to reach tenant B host on shared fabric | **VRF + EVPN-VXLAN path isolation** (Ch. 2); **DPU default-deny firewall** (Ch. 3) | ATLAS Lateral Movement tactic AML.TA0015 (ATLAS inherits most sub-techniques from ATT&CK; pin the specific AML.T IDs to the current matrix) |
| Tenant-to-tenant lateral move on IB | Compromised tenant A host attempts an RC QP against tenant B | **pKey enforcement** at switch and HCA (Ch. 2); DPU-gated QP creation (Ch. 3) | — |
| RDMA-verbs-based exfiltration | Attacker uses raw RDMA READ against previously-registered remote MRs | DPU gates MR registration + remote-access rights (Ch. 3); per-tenant QP policer (Ch. 3) | — |
| Host-compromise to DPU-compromise pivot | Attacker tries to escalate from host to DPU management plane | **DPU management-plane isolation** from host OOB (Ch. 3); attested DPU firmware (Ch. 3) | — |
| Edge-switch compromise to inter-tenant pivot | Attacker who gains on-switch access tries to bridge VRFs | Per-tenant RT policy; switch-config attestation (continuous-config-check); MACsec on uplinks to limit east-west switch-to-switch attack surface | — |

The posture signal: **cross-tenant reachability events**. `PKeyViolation` counter on IB; VRF-ingress drop counters on Ethernet; DPU-firewall deny counters per source-tenant / dest-tenant pair. A healthy multi-tenant fabric has steady-state near-zero of all three. A spike is lateral-movement-intent.

## Collection — fabric mappings

Collection on an AI fabric means an adversary *gathering* model artefacts, training data, intermediate activations, or gradients. The fabric participates in Collection when the artefact travels on it.

| Technique (short) | Fabric-relevant mechanism | Fabric control that defeats / detects | ATLAS ID |
|---|---|---|---|
| Gradient / activation collection via wire-tap | Passive capture on an un-encrypted link | MACsec on segments that carry gradient streams (Ch. 1); IPsec on cross-region if traversing untrusted substrate (Ch. 3) | AML.T0035 (AI Artifact Collection); ATT&CK T1040 (Network Sniffing) is the inherited in-transit technique |
| Weights exfiltration from compromised host | Host-resident attacker reads weights from GPU, sends out tenant egress | DPU default-deny egress + egress policer (Ch. 3); per-tenant QoS limit (Ch. 2) does not stop it but caps it and makes exfiltration slow | — |
| Training-data collection from storage fabric | Attacker reads tenant dataset off the parallel filesystem | Storage-fabric tenant isolation (pKey / VRF on the storage overlay) — this is `mod-108`'s concern, extended by this module's pKey / VRF policy | — |
| Checkpoint collection in transit | Checkpoint shipped cross-site, intercepted | MACsec on inter-DC (Ch. 1); IPsec on cross-region (Ch. 3) | — |

The posture signal: **egress bandwidth from a tenant that exceeds its workload-shape baseline**. This is a `mod-109` SLI candidate — "per-tenant outbound bandwidth minus known-good envelope" — and the one that routinely catches slow exfiltration. The DPU flow log is the artefact audit uses.

## Three additional fabric-relevant tactics worth a short note

### Defense Evasion — silent-fail postures

If MACsec is configured and the link fails open, the adversary benefits. If a switch port's pKey enforcement is disabled, the adversary benefits. If the DPU falls back to host-trusted mode, the adversary benefits. The ATLAS Defense Evasion tactic maps on the fabric side to **continuous-configuration attestation** — a fabric security controller that queries "is MACsec `secured`, is pKey enforcement on, is the DPU in DPU-mode" and alarms on *deviation*. The attestation service from Chapter 3 is the mechanism; the posture SLI is the signal.

### Impact — denial-of-service

Fabric-side DoS is explicitly in scope for this module: PFC storms, CNP floods, fabric-management-plane overload, SHARP-tree exhaustion. Every one of these is addressed in part by Chapter 2's per-tenant QoS (ETS reservation protects tenant B from tenant A's storm) and Chapter 3's DPU policer (DPU rate-caps the pathological control-plane churn). The relevant posture signals are the lossless-fabric SLIs from `mod-109` Chapter 2 Family 2 — PFC pause duration, CNP generation rate, PFC-watchdog storm — and the per-tenant decomposition of each.

### Persistence — DPU firmware persistence

An adversary who modifies DPU firmware has installed a persistent capability below the host. The fabric-side defense is attestation (Chapter 3): the fabric security controller refuses to route tenant traffic through an un-attested DPU, and alerts when a DPU's measurements drift from expected. ATLAS lists firmware persistence in the generic sense; the AI-fabric specific is that the DPU is a new persistence surface that classical host-focused controls do not cover.

## The crosswalk artefact

Operational outcome of this chapter: a **crosswalk table** — ATLAS technique ID on the left, fabric-side mitigation in the middle, posture signal on the right — that a security engineer can hand to an incident responder. Exercise 5 builds a pod-specific version.

The common mistake: producing a crosswalk that lists *every* ATLAS technique with "N/A — host layer." A good crosswalk is explicitly scoped. State the inclusion rule at the top: "This crosswalk covers ATLAS techniques where the fabric-side control is primary or contributing. Techniques addressed solely by host, application, or model-artefact controls are covered in the `ai-infra-security` peer's crosswalk."

A rough shape, drawn from the four tactics above:

```
- AML.TXXXX  Credential Access — Steal Creds In-Transit
  Primary: MACsec on inter-DC (Ch.1), IPsec terminating on DPU (Ch.3)
  Detect:  macsec.invalid_icv rate; 802.1X auth-fail rate
  Severity: High (model-weights-grade credentials on the wire)

- AML.TYYYY  Discovery — Host Enumeration within a Tenant
  Primary: VRF/pKey reachability policy (Ch.2); DPU default-deny (Ch.3)
  Detect:  dpu.flow.new_rate per tenant; sFlow fan-out histogram
  Severity: Medium (scan precedes lateral movement)

- AML.TZZZZ  Lateral Movement — Tenant-to-Tenant RDMA
  Primary: pKey enforcement (Ch.2); DPU QP policy (Ch.3)
  Detect:  ib.pkey_violation; dpu.firewall.denied per src/dst tenant
  Severity: Critical (data-plane breach)
...
```

Exercise 5 pins the specific `AML.TXXXX` placeholders above against the current [ATLAS matrix](https://atlas.mitre.org/matrices/ATLAS) at the time of authoring — the IDs are version-current and should be refreshed when the matrix revises.

## Boundary with `ai-infra-security`

The peer's crosswalk is the superset; this module's crosswalk is the *fabric slice* of it. Both exist, both are versioned, both are referenced from the enterprise-wide ATLAS adoption document. The division:

- **This module.** Fabric-touching techniques — MACsec on the wire, pKey / VRF for tenant separation, DPU trust-boundary enforcement, the matching posture signals.
- **`ai-infra-security` peer.** Everything else — model artefact integrity, training-data poisoning, prompt injection, adversarial examples, model-stealing via the inference API, the organisational adoption of ATLAS, SIEM integration.

The two crosswalks are *joined* at the ATLAS ID level: each ATLAS technique that touches both layers (e.g., *Exfiltrate via Inference API* — primarily peer-owned, but the fabric contributes egress-bandwidth telemetry) appears in both, with the two sides' contributions distinguished.

## Summary

- MITRE ATLAS is the adversary-technique knowledge base for ML systems. The fabric-side slice is primarily **Credential Access, Discovery, Lateral Movement, Collection**, with secondary contributions on Defense Evasion, Impact, and Persistence.
- Credential-Access fabric controls: MACsec (Ch. 1), DPU-held keys (Ch. 3), 802.1X / per-peer CAK (Ch. 1). The DPU holding keys instead of the host is the single most important Credential-Access control for an AI fabric.
- Discovery fabric controls: tenant-scoped reachability (pKey / VRF, Ch. 2), DPU default-deny (Ch. 3), SM-level SMP filtering (Ch. 2). Detection: per-tenant new-flow-rate and scan-pattern flow telemetry.
- Lateral-Movement fabric controls: all of Chapter 2's path isolation plus Chapter 3's DPU enforcement plus attested DPU firmware so a compromised host cannot pivot to the DPU. The hallmark posture signals are `PKeyViolation`, VRF-ingress drops, and DPU-firewall denies.
- Collection fabric controls: MACsec on cross-site segments (Ch. 1); DPU default-deny egress (Ch. 3); per-tenant egress-bandwidth deviation as a slow-exfil detector. The DPU flow log is the audit artefact.
- The chapter produces an artefact: a crosswalk table, pod-specific, built by Exercise 5. The crosswalk is scoped — it covers ATLAS techniques where the fabric is primary or contributing; the `ai-infra-security` peer's crosswalk is the superset.
- Pin ATLAS IDs to a matrix version in your crosswalk. The content mappings in this chapter are stable even as IDs renumber; the IDs themselves need date-stamped citation.
- This closes the module. Chapters 1–3 built the controls; Chapter 4 mapped them to the ZTA + CISA frameworks a platform is audited against; Chapter 5 mapped them to the adversary-technique knowledge base. The handoff to `ai-infra-security` is a joined crosswalk at the ATLAS-ID level.
