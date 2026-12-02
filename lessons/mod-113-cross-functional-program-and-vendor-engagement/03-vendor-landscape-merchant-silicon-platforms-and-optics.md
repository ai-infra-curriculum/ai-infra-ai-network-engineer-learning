# Vendor Landscape: Merchant Silicon, Platforms, and Optics

The AI-fabric vendor map has three layers. The **silicon layer** — Broadcom Tomahawk / Jericho, NVIDIA Spectrum / Quantum, Cisco Silicon One, Marvell Teralynx, AMD Pensando. The **platform layer** — vendors who buy or build silicon and ship a NOS / control plane / management-plane stack (Arista, Cisco, Juniper, HPE, NVIDIA Networking, SONiC distributions). And the **optical layer** — the transceiver and DWDM vendors who move bits from one chassis to the next (Coherent, Lumentum, Cisco Acacia, Marvell Inphi, among others). A team-scope AI network engineer engages with all three.

This chapter is not a buyer's guide. It is a map: who plays what role, what their public roadmap signals have been in recent years, what the known failure modes are, and where the field has been moving. Your build-vs-buy matrix (Chapter 4) and reference-architecture translation (Chapter 5) depend on reading this map accurately, including where the map is uncertain.

The specifics in this chapter are grounded in vendor-published material. Where a claim is narrower than the public record (e.g., a specific feature in a specific NOS release), the chapter cites it; where a claim is broader (e.g., a strategic direction), it cites multiple sources. Where a claim cannot be verified against primary sources, it is marked `<!-- needs-research: ... -->` rather than invented.

Primary references:

- NVIDIA Networking product pages. [nvidia.com/en-us/networking](https://www.nvidia.com/en-us/networking/).
- Arista Networks AI Networking portfolio. [arista.com/en/solutions/ai-networking](https://www.arista.com/en/solutions/ai-networking).
- Cisco Silicon One product family. [cisco.com/c/en/us/solutions/silicon-one](https://www.cisco.com/c/en/us/solutions/silicon-one.html).
- Juniper AI Networking (QFX, PTX, Apstra). [juniper.net/us/en/solutions/ai](https://www.juniper.net/us/en/solutions/ai.html).
- HPE Slingshot interconnect. [hpe.com/us/en/compute/hpc/slingshot](https://www.hpe.com/us/en/compute/hpc/slingshot-interconnect.html).
- AMD Pensando. [amd.com/en/products/accelerators/pensando](https://www.amd.com/en/products/accelerators/pensando.html).
- Broadcom networking silicon. [broadcom.com/products/ethernet-connectivity](https://www.broadcom.com/products/ethernet-connectivity/switching).
- Coherent, Lumentum, Cisco Acacia product pages (cited inline).
- Ultra Ethernet Consortium specifications and member list. [ultraethernet.org](https://ultraethernet.org/).

## The silicon layer

Switch silicon is where most of the strategic differentiation in AI-fabric networking actually happens; everything above it is implementation. Four silicon lines dominate operator conversations in 2026:

### Broadcom Tomahawk / Jericho / Trident

Merchant Ethernet silicon. **Tomahawk** is the high-radix low-latency switching line (Tomahawk 4, 5, and successors) used by most hyperscaler white-box AI leafs and spines. **Jericho** is the deep-buffer line used where buffering and HBM-backed packet memory matter (e.g., storage fabric, campus / DCI edge, and increasingly spine roles in loss-sensitive AI designs). **Trident** targets the campus / enterprise line and shows up in general-purpose datacentre switches rather than AI pods.

Adoption pattern: Tomahawk is the default silicon behind most "white-box" 400G / 800G AI-fabric offerings — Edgecore, Celestica, Accton, UfiSpace, and by extension most SONiC-based AI deployments. Jericho shows up in vendor platform offerings (Arista 7800R / 7500R, Cisco 8000-series in some configurations) when deep-buffer behaviour matters.

Operator-relevant properties:

- 51.2 Tb/s per-ASIC bandwidth at the Tomahawk-5 class; higher at Tomahawk-6. Enables 64× 800G per chassis in modern designs.
- Supports Dynamic Load Balancing (DLB) and various packet-spraying / cell-switching modes that are strategically important for AI collective traffic.
- Programmability via SAI and SDK varies by SKU. SONiC coverage is broad but not uniform across Tomahawk / Jericho / Trident generations.

### NVIDIA Spectrum (Ethernet) / Quantum (InfiniBand)

NVIDIA ships both InfiniBand (Quantum line — Quantum-2 NDR 400G, Quantum-X / Quantum-X800 at 800G) and Ethernet (Spectrum line — Spectrum-4 at 400G / 800G, Spectrum-X as the AI-tuned platform built on Spectrum silicon + BlueField DPUs). **Spectrum-X** is NVIDIA's branded "lossless Ethernet for AI" platform, bundling Spectrum switches, BlueField-3 DPUs, adaptive-routing and fine-grained congestion-control features, and the Collective Communications Library integration into a reference-architecture package.

Operator-relevant properties:

- Quantum-2 is NDR-class InfiniBand (400 Gb/s per port) with Adaptive Routing, SHARP in-network reductions (for a subset of collectives), and the full SM / SMA stack IB operators expect (`mod-103`).
- Spectrum-4 is 51.2 Tb/s merchant-class Ethernet with NVIDIA-specific adaptive routing and RoCE enhancements.
- NVUE (NVIDIA User Experience) is the declarative CLI / API across Cumulus Linux and SONiC-NOS-on-Spectrum platforms. Chapter 6 covers NVUE in automation.
- BlueField DPUs expose network offloads, isolation, and host-side policy enforcement (`mod-110`).

Known failure-mode surface:

- IB subnet-manager (SM) behavioural quirks under high-churn environments. The SM is a state machine under load; some operator incidents trace to SM tuning rather than silicon.
- Adaptive routing in Spectrum-X requires specific firmware + driver version alignment across switch, HCA/DPU, and host; version-skew bugs are a recurring QBR item across the industry.
- Spectrum-X as a "turn-key" platform assumes you adopt the reference-architecture blueprint; selective adoption (buy switches, don't buy the DPU story) reduces the integration advantage.

### Cisco Silicon One

Cisco's unified silicon family (Q100, Q200, G100, G200, and successors) targeting service-provider, hyperscaler, and AI roles from a single architecture. Silicon One is positioned as supporting both routed (IP) and switched (Ethernet) deployment modes, with deep-buffer and shallow-buffer variants.

Operator-relevant properties:

- Deployed across Cisco's own Nexus 9000 AI line and 8000-series platforms.
- Supports a range of radix / bandwidth combinations across the family; the G-series targets the 51.2 Tb/s AI-switch class.
- Cisco's AI-fabric platform integration includes Nexus Dashboard (management) and its SONiC offering on Silicon One.

Known failure-mode surface:

- Feature-gap matrix across platform SKUs is more complex than the single-line Broadcom story; verifying a specific feature (specific congestion-control mode, specific gNMI leaf) on a specific SKU is a QBR-grade exercise, not a datasheet read.

### Marvell Teralynx

Marvell's high-radix switching silicon (Teralynx 7, Teralynx 10), targeting hyperscaler disaggregated designs. Shows up in some white-box platforms and in some bespoke hyperscaler stacks. Less common in operator-facing commercial platforms as of 2026 but present on the roadmap of multiple AI build-outs.

### AMD Pensando

Programmable DPU line (Elba, Giglio, and successors) that competes with BlueField in the SmartNIC / DPU space. Particularly after AMD's acquisition of Pensando and alignment with the broader AMD GPU story. Relevant to AI-fabric designs that want host-side policy, telemetry, and encryption offload without committing to NVIDIA's software stack.

## The platform layer

Platforms wrap silicon in a NOS, a control plane, a management-plane stack, a support organisation, and (increasingly) an AI-specific feature package. The team-scope engineer's QBR partners are typically at this layer.

### NVIDIA Networking

- **Products:** Quantum (IB), Spectrum (Ethernet), BlueField DPU, Cumulus Linux and SONiC on Spectrum, NVUE.
- **Reference architecture:** DGX SuperPOD (IB-first), Spectrum-X Cloud (Ethernet-first). Chapter 5.
- **AI-specific differentiators:** SHARP in-network reduction (IB side, on subset of collectives), adaptive routing + Spectrum-X RoCE congestion control, BlueField host-side offloads, NCCL tuning tightly coupled to Quantum / Spectrum features.
- **Known failure modes:** SM behaviour under churn (`mod-103`), firmware-version skew across switch / HCA / host, adaptive-routing bugs exposed by uncommon traffic patterns.

### Arista Networks

- **Products:** 7280R / 7500R / 7800R (deep-buffer, Jericho-based), 7280X / 7050X / 7060X / 7060SX (shallow-buffer, Tomahawk-based), 7800R4 AI Spine (AI-specific), CloudVision (management), EOS (NOS) with the EOS Smart AI Suite add-ons.
- **Reference architecture:** EOS-based leaf-spine with VXLAN-EVPN overlay (general-purpose) or AI-specific designs with cell-switching and DLB. The 7800R4 AI Spine is the flagship for large AI deployments.
- **AI-specific differentiators:** CloudVision telemetry coverage and the EOS Smart AI Suite tools for microburst visibility, correlation to NCCL / collective events, and AI-flow classification. OpenConfig / gNMI support is comparatively mature.
- **Known failure modes:** The Jericho deep-buffer story is strong for microburst absorption but adds latency on average; mis-provisioning the buffer policy per queue is a classic incident pattern.

### Cisco

- **Products:** Nexus 9000 series (with and without Silicon One), Nexus 7000 (campus / enterprise), 8000 series (service provider), Silicon One switches, Nexus Dashboard (management), NX-OS (NOS).
- **Reference architecture:** VXLAN-EVPN with ACI (overlay / fabric manager) or standalone NX-OS. Cisco's AI-fabric designs have grown out of the general-purpose datacentre fabric blueprints.
- **AI-specific differentiators:** Silicon One unification across fabric roles, Nexus Dashboard integration with Day-2 AI operations tooling, co-engineering motion with major AI customers.
- **Known failure modes:** The Nexus feature matrix across SKUs is non-uniform; "does my chosen line support feature X on silicon Y with NX-OS version Z" is a QBR-grade question, not a datasheet-read question.

### Juniper Networks

- **Products:** QFX series (datacentre, AI-ready), PTX series (backbone, deep-buffer), MX series (routing), Apstra (intent-based fabric manager), Junos (NOS). Juniper is particularly associated with **Apstra** — an intent-based, multi-vendor fabric-management product that reads the design intent and renders device configuration.
- **Reference architecture:** EVPN-VXLAN leaf-spine managed via Apstra, with the "intent" authored as a graph model rather than per-switch configuration. Multi-vendor support in Apstra includes Juniper, NVIDIA (Cumulus), SONiC, and others.
- **AI-specific differentiators:** Apstra's intent model is a strong fit for operators who prefer a model-driven approach to fabric configuration. QFX and PTX have strong OpenConfig support.
- **Known failure modes:** Apstra's abstraction has rough edges where device-specific behaviour (e.g., per-queue PFC tuning) is not fully modelled; falling off the intent model into "raw device config" is common and reduces the abstraction's value.

### HPE / Cray (Slingshot)

- **Products:** Slingshot interconnect (Ethernet-compatible but with Cray-specific extensions for HPC workloads — adaptive routing, congestion control, cell-switching).
- **Deployment profile:** Exascale HPC sites (Frontier, El Capitan, Aurora, Lumi); showing up in large AI deployments where the HPC heritage and the Slingshot adaptive-routing story fit.
- **AI-specific differentiators:** Cray-origin adaptive routing, HPC-grade MPI integration, and tight integration with HPE Cray EX compute. Slingshot is Ethernet-compatible at the wire level while running Cray-proprietary control-plane features.
- **Known failure modes:** Smaller ecosystem than merchant silicon; feature lock-in to HPE Cray compute is pronounced.

### AMD (Pensando)

- Platform-layer presence via Pensando DPUs and the AMD-Pensando management plane. AMD's broader AI platform story (Instinct GPUs, ROCm, Pensando DPU) competes with the NVIDIA stack; operators committed to AMD GPU compute often integrate Pensando as the DPU side.

### SONiC and the open-NOS ecosystem

**SONiC** (Software for Open Networking in the Cloud), originated at Microsoft and governed by OCP, is the open NOS most common in large AI deployments. It runs on commodity merchant-silicon white-boxes through **SAI** (Switch Abstraction Interface) as the silicon-abstraction layer. SONiC distributions are shipped by Microsoft (Azure), NVIDIA, Dell, Celestica, Edgecore, Aviz Networks, Hedgehog, and others. SONiC is not a vendor in the traditional sense, but a build-vs-buy choice in the platform layer — adopting SONiC commits you to a stronger operator stance on integration, testing, and vendor-neutral support.

Chapter 6 covers SONiC + SAI in detail on the automation side.

## The optical layer

Transceivers and DWDM optics move bits between chassis. For AI fabrics at 400G / 800G scale, the optical BOM is a non-trivial fraction of the fabric capex; failures at the optical layer are also a disproportionate share of incident volume. The vendors operate on a slower product cycle than switch silicon but face steady pressure to match the per-lane speeds.

### Transceiver vendors

- **Coherent (formerly II-VI + Finisar + others).** Broad portfolio of 100G / 400G / 800G QSFP and OSFP transceivers; Coherent has consolidated several historical players.
- **Lumentum.** Strong presence in 400G / 800G and in coherent DWDM optics; supplies to several hyperscaler programs.
- **Cisco Acacia.** Cisco's coherent-optics line (acquired from Acacia Communications); primarily DWDM / DCI optics but also integrated into Cisco switches as embedded coherent.
- **Marvell Inphi.** DSPs, retimers, and transceivers at 400G / 800G; particularly strong in the IEEE 802.3-defined pluggable optics.
- **Innolight, Eoptolink, HG Genuine, AOI.** Commodity-market suppliers, often qualified via hyperscalers or white-box vendors.

### What matters at the optical layer

- **Multi-source qualification.** A single-vendor optical BOM is a supply-chain risk. Qualify at least two vendors per form factor / reach / speed combination; carry a RMA-aware spare ratio in the capacity plan (Chapter 1).
- **Reach + form factor matrix.** 400G-SR4 (short reach, OM3 / OM4 MMF), 400G-DR4 (500 m), 400G-FR4 (2 km), 400G-LR4 (10 km); 800G variants similarly. Rail / leaf / spine cabling plans depend on reach choices (`mod-106`).
- **Firmware and DDM behaviour.** Transceiver firmware exists; DDM (digital diagnostic monitoring) exposes optical-power, temperature, and voltage telemetry. Vendors differ in how reliably DDM data flows up through the NOS; this is a counter-deficiency pattern worth escalating.
- **FEC alignment.** The link's FEC (RS-FEC for 400G, RS(544,514) at 800G, etc.) is defined by the IEEE standard; most interop is clean but corner cases (interop between a vendor's QSFP-DD and a different vendor's OSFP, link-flap in high-ambient-temperature deployments) do come up (`mod-112` Chapter 9).

### Known failure modes

- **Infant mortality.** A non-trivial fraction of transceivers fail in the first weeks of operation, often due to manufacturing variability. Burn-in catches most; some escape and surface in the first month of production.
- **Thermal runaway.** A marginal transceiver in a hot slot in a hot rack can pass initial qualification and fail after hours of soak. Chapter 5 of `mod-112` (duration sweep) is explicit about this.
- **Link-flap.** A transceiver that oscillates up / down on a schedule (every few minutes, every few hours) is the hardest optical failure to diagnose. Correlation to DDM and to FEC uncorrectable counters is the standard triage path (`mod-112` Chapter 9).

## The DPU and SmartNIC layer

A fourth layer sits logically between compute and network: **DPUs** (Data Processing Units) or SmartNICs. The two most relevant vendors in 2026 are NVIDIA (BlueField-3 and successors) and AMD (Pensando Elba / Giglio and successors). A DPU terminates Ethernet or IB from the switch side, exposes a PCIe interface to the host, and runs an Arm-core software environment that lets operators push policy, telemetry, isolation, and encryption out of the host CPU.

DPUs do not form a complete separate vendor landscape; they are an adjacent product line from the networking vendors (NVIDIA, AMD). But they do appear in the build-vs-buy matrix (Chapter 4): a "Spectrum-X with BlueField-3" fabric choice is architecturally different from a "SONiC on Tomahawk white-box without a DPU" choice. The DPU decision has implications for isolation (`mod-110`), telemetry coverage (`mod-109`), and SRE operability (Chapter 7).

## Reading public roadmap signals

Three signal classes to monitor:

1. **Silicon-generation signals.** Broadcom typically announces each Tomahawk generation at OCP Summit and ships over the next 12–18 months. NVIDIA announces Quantum and Spectrum generations at GTC. Cisco announces Silicon One generations at Cisco Live and in press cycles. Treat these as the "earliest possible" dates, not the "available in your BOM" dates.
2. **Platform-release signals.** Arista, Cisco, Juniper each publish release cycles for their NOS (EOS, NX-OS, Junos). A release cycle with AI-specific feature additions is usually announced at the vendor's own conference and reinforced in press material. Feature availability on a specific SKU is a per-product-page question.
3. **Standards signals.** UEC spec drafts (Chapter 8) are a leading indicator of platform-vendor capability. A vendor committing to UEC 1.0 compatibility in a specific release is a roadmap signal worth capturing in the register (Chapter 2).

## Common misreads

- **"Vendor X has the best Y."** The right question is "for *my* scale and *my* workload mix, which vendor has the best integrated story." The scale and mix are Chapter 4's build-vs-buy inputs; the integrated story requires reading all three layers (silicon, platform, optics), not just one.
- **"Ethernet is winning / InfiniBand is winning."** Both have active operator deployments at scale in 2026. The right framing is which fits *your* operator profile; Chapter 4's matrix is explicit about this.
- **"Merchant silicon is commoditised."** The silicon is similar; the platform integrations around it (NOS, management plane, telemetry coverage, operator tooling) are not. Two 51.2 Tb/s Tomahawk-based platforms can look identical on a datasheet and differ enormously in operator experience.
- **"The optical layer is boring."** It is also 10–20% of fabric capex and a top-three source of incident volume. It deserves a vendor-landscape line per Chapter 2's QBR register.

## Summary

- Three-layer vendor map: silicon (Broadcom Tomahawk / Jericho, NVIDIA Spectrum / Quantum, Cisco Silicon One, Marvell Teralynx, AMD Pensando for DPUs), platform (NVIDIA Networking, Arista, Cisco, Juniper, HPE / Cray, SONiC distributors), optical (Coherent, Lumentum, Cisco Acacia, Marvell Inphi, commodity suppliers).
- Silicon drives most of the strategic differentiation; platform drives most of the operator experience; optics are a non-trivial capex and incident-volume line.
- Each major platform has a reference architecture (DGX SuperPOD, Spectrum-X Cloud, Arista EOS-based AI designs, Cisco Nexus-based AI designs, Juniper Apstra-managed EVPN-VXLAN, HPE Cray Slingshot) and a known failure-mode surface worth capturing in your vendor register.
- The DPU layer is an adjacent product line with its own operator implications; BlueField vs Pensando is a build-vs-buy input, not just a hardware choice.
- Reading roadmap signals requires reading all three layers; a single-layer read misleads about operator reality.

Chapter 4 is the build-vs-buy matrix that turns this landscape into a defensible operator decision.
