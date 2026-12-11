# Resources — mod-110-fabric-security-and-multi-tenant-isolation

Primary references for the chapters and exercises in this module. Standards first; vendor documentation for the operational detail; policy and guidance documents where they are the authoritative framing. Ordering follows the chapter flow.

## Standards — link-layer encryption (Chapter 1)

- IEEE 802.1AE-2018, *Media Access Control (MAC) Security* — [standards.ieee.org/standard/802_1AE-2018](https://standards.ieee.org/standard/802_1AE-2018.html). Canonical MACsec specification; cipher suites, SecTAG format, cipher-suite negotiation.
- IEEE 802.1X-2020, *Port-Based Network Access Control* — [standards.ieee.org/standard/802_1X-2020](https://standards.ieee.org/standard/802_1X-2020.html). Defines MKA (MACsec Key Agreement); EAP transport for device authentication.
- IEEE 802.1AEbw-2013 — amendment adding extended packet numbering (XPN) — folded into 802.1AE-2018.
- NIST SP 800-38D, *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC* — [doi.org/10.6028/NIST.SP.800-38D](https://doi.org/10.6028/NIST.SP.800-38D). AES-GCM, the AEAD construction under MACsec cipher suites.
- NIST SP 800-38A — classical block-cipher modes reference. Context for AES in CBC / CTR for the MKA key-wrap.
- IETF RFC 5216, *The EAP-TLS Authentication Protocol* — [rfc-editor.org/rfc/rfc5216](https://www.rfc-editor.org/rfc/rfc5216). The EAP method most commonly used under 802.1X for MKA bootstrap.
- IETF RFC 8446, *The Transport Layer Security (TLS) Protocol Version 1.3* — [rfc-editor.org/rfc/rfc8446](https://www.rfc-editor.org/rfc/rfc8446). Context for the TLS handshake inside EAP-TLS.

## Standards — multi-tenant isolation (Chapter 2)

### InfiniBand

- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5* — Chapter 10 "Partitioning" and Chapter 9 "Service Levels and Virtual Lanes" — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Canonical reference for pKeys, SL/VL, VL arbitration.
- OpenSM documentation (Linux `opensm.8` + `partitions.conf.5`) — [github.com/linux-rdma/opensm](https://github.com/linux-rdma/opensm).
- NVIDIA UFM Enterprise User Manual — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/). Partition management via UFM.

### Ethernet / EVPN-VXLAN

- IETF RFC 7432, *BGP MPLS-Based Ethernet VPN* — [rfc-editor.org/rfc/rfc7432](https://www.rfc-editor.org/rfc/rfc7432). EVPN control plane.
- IETF RFC 8365, *A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN)* — [rfc-editor.org/rfc/rfc8365](https://www.rfc-editor.org/rfc/rfc8365). EVPN-VXLAN specifically.
- IETF RFC 7348, *Virtual eXtensible Local Area Network (VXLAN)* — [rfc-editor.org/rfc/rfc7348](https://www.rfc-editor.org/rfc/rfc7348). VXLAN data-plane encapsulation.
- IETF RFC 4364, *BGP/MPLS IP Virtual Private Networks (VPNs)* — [rfc-editor.org/rfc/rfc4364](https://www.rfc-editor.org/rfc/rfc4364). The RT / RD concepts EVPN re-uses.
- IETF RFC 9135, *Integrated Routing and Bridging in Ethernet VPN (EVPN)* — [rfc-editor.org/rfc/rfc9135](https://www.rfc-editor.org/rfc/rfc9135). IRB models; relevant to per-tenant L3 gateway placement.

### QoS and lossless fabric (chapter 2's third leg)

- IEEE 802.1Q-2022 — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html). PFC (ex 802.1Qbb), ETS (ex 802.1Qaz), priority-tagging.
- IETF RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP* — [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168).
- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5*, Chapter 7 "Flow Control". Credit-based flow control; the IB-side analogue of PFC.

## NVIDIA DPU stack (Chapter 3)

- NVIDIA BlueField-3 product brief — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/).
- NVIDIA DOCA SDK documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).
- DOCA Flow programming guide — [docs.nvidia.com/doca/sdk/DOCA-Flow](https://docs.nvidia.com/doca/sdk/DOCA-Flow/index.html) (redirects to the current `networking-docs.nvidia.com` landing page).
- DOCA Telemetry Service — [docs.nvidia.com/doca/sdk/doca-telemetry-service](https://docs.nvidia.com/doca/sdk/doca-telemetry-service/).
- DOCA Argus host-introspection service — [DOCA Argus Service Guide](https://networking-docs.nvidia.com/doca/archive/3-5-0/doca-argus-service-guide). The older [DOCA App Shield](https://docs.nvidia.com/doca/sdk/nvidia-doca-app-shield-agent-application-guide.pdf) library remains available as the lower-level building block beneath Argus.
- NVIDIA *BlueField Modes of Operation* (mode switch, firmware update, OOB management) — [docs.nvidia.com/doca/sdk/bluefield-modes-of-operation](https://docs.nvidia.com/doca/sdk/bluefield-modes-of-operation/index.html).
- NVIDIA MLNX_OFED / DOCA user manual (ConnectX-7 and BlueField-3 integration) — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/).

## AMD Pensando DPU stack (Chapter 3 compare-point)

- AMD Pensando product page — [amd.com/en/products/data-processing-units/pensando](https://www.amd.com/en/products/data-processing-units/pensando.html). Per-SoC product briefs: [Giglio](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-giglio-product-brief.pdf), [Elba](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-elba-product-brief.pdf), [Salina](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-salina-product-brief.pdf).
- Pensando PSM (Policy and Services Manager) documentation — reachable from the product page. The policy plane analogue to NVIDIA DOCA.
- Pensando P4 pipeline references — product briefs and whitepapers from the AMD Pensando page.

## Zero Trust and policy (Chapter 4)

- NIST SP 800-207, *Zero Trust Architecture*, August 2020 — [doi.org/10.6028/NIST.SP.800-207](https://doi.org/10.6028/NIST.SP.800-207). Canonical ZTA reference.
- NIST SP 800-207A, *A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Location Environments*, September 2023 — [doi.org/10.6028/NIST.SP.800-207A](https://doi.org/10.6028/NIST.SP.800-207A). Multi-location extension.
- NIST SP 800-53 Rev. 5, *Security and Privacy Controls for Information Systems and Organizations* — [doi.org/10.6028/NIST.SP.800-53r5](https://doi.org/10.6028/NIST.SP.800-53r5). Control catalogue often referenced alongside SP 800-207.
- CISA / NSA / FBI and allied agencies, *Deploying AI Systems Securely*, April 2024 — [media.defense.gov/2024/Apr/15/2003439257/-1/-1/0/CSI-DEPLOYING-AI-SYSTEMS-SECURELY.PDF](https://media.defense.gov/2024/Apr/15/2003439257/-1/-1/0/CSI-DEPLOYING-AI-SYSTEMS-SECURELY.PDF). The joint CSI.
- NIST AI RMF (AI 100-1), *Artificial Intelligence Risk Management Framework* — [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework). AI-system risk framing; references in the CSI.
- CSA Zero Trust working-group publications — [cloudsecurityalliance.org/research/topics/zero-trust](https://cloudsecurityalliance.org/research/topics/zero-trust/).
- Google BeyondCorp papers — [cloud.google.com/beyondcorp](https://cloud.google.com/beyondcorp/). Operational ZTA that predates SP 800-207 and informs much of it.

## MITRE ATLAS (Chapter 5)

- MITRE ATLAS — *Adversarial Threat Landscape for Artificial-Intelligence Systems* — [atlas.mitre.org](https://atlas.mitre.org/).
- MITRE ATLAS matrix — [atlas.mitre.org/matrices/ATLAS](https://atlas.mitre.org/matrices/ATLAS).
- MITRE ATLAS case studies — [atlas.mitre.org/studies](https://atlas.mitre.org/studies).
- MITRE ATT&CK for Enterprise — [attack.mitre.org](https://attack.mitre.org/). The sibling framework ATLAS extends; many Lateral Movement techniques are shared.
- MITRE D3FEND — [d3fend.mitre.org](https://d3fend.mitre.org/). Defensive countermeasures mapped to ATT&CK/ATLAS; useful cross-reference for the "fabric control that defeats this" column.

## Switch / NIC vendor references on security specifics

- NVIDIA Spectrum-X RoCE security guidance — reach via [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/).
- Arista EOS MACsec guide — [arista.com/en/support/product-documentation](https://www.arista.com/en/support/product-documentation).
- Cisco IOS XR / NX-OS MACsec configuration guides — searchable at [cisco.com](https://www.cisco.com/).
- Juniper Junos MACsec reference — [juniper.net/documentation](https://www.juniper.net/documentation/).
- Cumulus Linux + SONiC: EVPN-VXLAN and VRF guides — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/) and [github.com/sonic-net/SONiC/wiki](https://github.com/sonic-net/SONiC/wiki).
- SONiC MACsec + EVPN state and configuration: see the SONiC `macsec` and `evpn` feature wiki pages.

## Observability + telemetry (overlap with `mod-109`)

- IBTA PortCounters / PortExtendedCounters definitions — IBTA Vol 1 Chapter 16 (as cited in `mod-109`).
- OpenConfig `openconfig-macsec` YANG model — [github.com/openconfig/public](https://github.com/openconfig/public) under `release/models/macsec/`.
- Prometheus-exported MACsec metrics (vendor-exporter-specific).

## Supply-chain and attestation anchors (Chapter 3 + Chapter 4)

- TCG, *TPM 2.0 Library Specification* — [trustedcomputinggroup.org/resource/tpm-library-specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/).
- IETF RATS — *Remote Attestation Procedures* architecture — [datatracker.ietf.org/wg/rats/documents/](https://datatracker.ietf.org/wg/rats/documents/).
- DMTF SPDM, *Security Protocol and Data Model Specification* — [dmtf.org/standards/spdm](https://www.dmtf.org/standards/spdm). The protocol most commonly used for firmware / device attestation on modern server platforms.
- NIST SP 800-193, *Platform Firmware Resiliency Guidelines* — [doi.org/10.6028/NIST.SP.800-193](https://doi.org/10.6028/NIST.SP.800-193).
- NIST SP 800-155, *BIOS Integrity Measurement Guidelines* — [doi.org/10.6028/NIST.SP.800-155](https://doi.org/10.6028/NIST.SP.800-155).

## Operational and research papers

- Guo, Li, Dang, Lin, Eran, Liron, Padhye, Raindel, Yahia, Zhang, *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). Operational lessons informing per-tenant QoS discipline on lossless fabrics.
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/).
- Fillinger, Dworkin, *"Analysis of the SIV, GCM-SIV, and MACsec Modes,"* NIST technical analysis of the AES-GCM AEAD construction MACsec adopts.
- Microsoft, *"Securing the Fleet: Device Identity at Hyperscale"* and companion engineering blog posts on attestation — [azure.microsoft.com/blog](https://azure.microsoft.com/en-us/blog/).

## Related modules (where this module's inputs and outputs live)

- `mod-101-ai-cluster-network-position-and-fundamentals` — the five-fabric model the trust-zone diagrams rest on.
- `mod-103-infiniband-fabric-engineering` — IB SM, SMPs, VL arbitration (Chapter 2's IB machinery).
- `mod-104-rocev2-and-lossless-ethernet-fabric` — RoCE / DCB / PFC (Chapter 2's Ethernet machinery).
- `mod-107-congestion-control-and-routing` — the four-class TC policy Chapter 2's per-tenant QoS extends.
- `mod-108-storage-fabric-for-ai` — the storage-overlay tenancy model Chapter 2 refers to.
- `mod-109-fabric-observability-and-telemetry` — the SLI catalogue; the posture signals in Chapters 4–5 extend this catalogue.
- `mod-111-scheduler-and-platform-integration` — scheduler-side tenant mapping that consumes this module's partitions.
- `mod-112-qualification-benchmarks-and-incident-response` — burn-in validation of the isolation controls; incident-response playbooks invoking Chapter 4's failure-mode playbook and Chapter 5's crosswalk.
- `mod-113-cross-functional-program-and-vendor-engagement` — vendor engagement on MACsec roadmaps, DPU attestation protocols, ATLAS adoption.

## Conferences and venues

- **USENIX Security / IEEE S&P / CCS** — academic security papers on RDMA / fabric attacks; occasional AI-infra threat papers.
- **Black Hat / DEF CON** — operational disclosures on hardware / DPU / supply-chain attacks.
- **RSA Conference** — enterprise Zero Trust and policy framing; audience overlap with the CSI.
- **OCP Global Summit** — hyperscaler disclosures on DPU attestation, signed-firmware practices.
- **IETF plenaries** — RATS working group (attestation), MASQUE (secure-tunnel) adjacent work.
- **MITRE ATLAS Workshop** — ATLAS matrix refreshes and case-study presentations.

## Reading-order recommendation

If you only have three hours:

1. Chapter 1 (MACsec) — 30 min.
2. Chapter 2 (pKey / VRF / QoS) — 50 min.
3. Chapter 3 (DPU trust boundary) — 60 min.
4. Skim Chapters 4–5 for the mapping-table structure — 20 min.

If you have the full 11 hours, the sequence in `README.md` applies.

## When to depart from the reading order

- **If an audit is imminent:** Chapter 4 first, then Exercise 4. The five audit artefacts are the deliverable. Chapters 1–3 are the reference material for the audit.
- **If a MACsec rollout is scheduled:** Chapter 1 + Exercise 1 in that order. The rollout plan is the critical-path artefact.
- **If a new tenant is onboarding:** Chapter 2 + Exercise 2 + the relevant parts of Chapter 3. The isolation drill is the go-live gate.
- **If a BlueField fleet is standing up:** Chapter 3 + Exercise 3. Everything else can wait.
- **If an ATLAS-formatted advisory arrived from threat intel:** Chapter 5 + the pod's existing crosswalk; read Chapter 5's four tactic tables; look for the matching technique.
- **If this is onboarding a new engineer:** Chapters 1–3 in order, then Exercise 2 under supervision. The isolation drill is the fastest way to see every control working.
