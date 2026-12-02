# Reference Architecture Translation: SuperPOD, Spectrum-X, Meta RSC, NDv5, UltraCluster, Supercluster

A vendor reference architecture (RA) is a starting point, not a destination. NVIDIA publishes the **DGX SuperPOD** RA; NVIDIA + Microsoft + partners publish the **Spectrum-X Cloud** RA; Meta has published descriptions of its **RSC** (Research SuperCluster); Microsoft Azure has published **NDv5** (ND H100 v5) architecture material; AWS has published **UltraCluster** architecture; Oracle Cloud has published **Supercluster** architecture. Each is a coherent, documented design that works in the vendor's reference environment. None of them, applied without translation, will match your operator reality.

Your job is the translation. You read the RA for what it is — a well-tested blueprint with explicit assumptions — and produce the delta between that blueprint and your constraints. Which parts of the RA do you keep? Which do you replace, and why? Which do you defer (adopt in the next generation, not this one)? The output is a three-column **keep / replace / defer** table and a **roadmap-risk register** that captures the forward-looking bets the translation implies.

Primary references:

- NVIDIA *DGX SuperPOD Reference Architecture* and *DGX SuperPOD: Deployment Guide*. [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- NVIDIA *Spectrum-X Networking Platform* documentation. [nvidia.com/en-us/networking/spectrumx](https://www.nvidia.com/en-us/networking/spectrumx/).
- Meta Engineering blog, *RSC: Research SuperCluster* and successor posts. [engineering.fb.com/category/ai-research](https://engineering.fb.com/category/ai-research/).
- Microsoft Azure *ND H100 v5-series* documentation. [learn.microsoft.com/azure/virtual-machines/sizes-gpu](https://learn.microsoft.com/azure/virtual-machines/sizes-gpu).
- AWS *EC2 UltraClusters* and EFA documentation. [aws.amazon.com/hpc/ultraclusters](https://aws.amazon.com/hpc/ultraclusters/).
- Oracle Cloud Infrastructure *Supercluster* documentation. [oracle.com/cloud/compute/gpu](https://www.oracle.com/cloud/compute/gpu/).

## How to read a reference architecture

A vendor RA is not neutral documentation. It is an integrated product recommendation, optimised for the vendor's assumptions about the operator. Those assumptions are:

1. **A specific scale.** DGX SuperPOD canonically scales to multi-hundred DGX hosts organised in Scalable Units (SUs); Spectrum-X Cloud similarly has canonical sizes. Running smaller or larger than the RA's canonical range is where the RA stops being a straight-line read.
2. **A specific workload mix.** Transformer training, dense training, mixture-of-experts, large-scale RL. The RA's topology choices are tuned to the mix they expect.
3. **A specific operator stance.** The RA assumes you adopt the vendor's management-plane, their burn-in, their monitoring, their storage-fabric design. Mixing-and-matching is possible; the RA does not describe it.
4. **A specific procurement model.** Hardware + software + support from one vendor, usually with the vendor's integration-partner handling deployment.

Your translation respects those four assumptions and names where you deviate from each.

## The canonical RAs

### DGX SuperPOD (NVIDIA)

A fully specified IB-based design. Canonical building block: the **Scalable Unit** (32 DGX nodes = 256 GPUs with a dedicated set of IB switches). Multiple SUs are glued together via a higher-tier IB spine. Storage fabric is a separate IB network (often Weka / VAST / DDN integration). Management fabric is a separate Ethernet. The RA names specific switches, cable types, rack layouts, power and cooling budgets, PXE / BMC design, and the Base Command Manager stack for cluster management.

The SuperPOD RA is the most prescriptive AI RA in the industry; it is also the most-tested at scale.

### Spectrum-X Cloud (NVIDIA)

An Ethernet-first NVIDIA-integrated design. Spectrum-4 switches, BlueField-3 DPUs, ConnectX-7/8 NICs, and the Spectrum-X-specific RoCE congestion control + adaptive routing. Target scale is similar to SuperPOD (thousands of GPUs). The RA assumes you adopt the BlueField host-side offloads for isolation and telemetry. Storage fabric is typically a separate Ethernet; management fabric is separate.

Spectrum-X is NVIDIA's answer to operators who prefer Ethernet operations over IB operations without giving up the vendor's integration advantages.

### Meta RSC (Research SuperCluster)

Meta's publicly described RSC combines ClueField/HGX DGX nodes (in the initial build) with (by RSC v2 descriptions) a mix of NVLink-backed intra-node and InfiniBand inter-node. Meta has publicly described operational choices around rail design, storage (Weka, Pure), and operator-side automation. The RSC is **not** a vendor RA; it is an operator-published pattern. The translation value is in reading how Meta deviated from the vendor RA.

### Microsoft NDv5 (ND H100 v5)

Azure's publicly documented H100-class VM family running on 8-GPU HGX nodes with InfiniBand inter-node (ConnectX-7 class). Azure's design choices — scheduling integration, VM-level isolation, storage integration — are explicitly cloud-shaped. NDv5 is useful as a translation target for operators trying to produce an on-prem design that is Azure-compatible for workload portability.

### AWS EC2 UltraCluster (and EFA / SRD)

AWS's EC2 UltraCluster pattern uses standard Ethernet with AWS's EFA (Elastic Fabric Adapter) and the custom SRD (Scalable Reliable Datagram) transport. The fabric is not RDMA-over-ConvergedEthernet in the standard sense; it is AWS-specific. The architecture is useful as an input into the build-vs-buy conversation (Chapter 4 Candidate D) but it is **not translatable** to on-prem — SRD is AWS-only.

### Oracle Cloud Supercluster

Oracle Cloud Infrastructure's Supercluster offering bundles bare-metal GPU instances with RoCEv2 fabric; the public documentation describes the architecture at a level useful for comparison. Similar to the AWS case, the cloud offering is useful as a reference point rather than a translatable blueprint for on-prem.

### A translation-worthy pattern

The useful pattern across all six is the **scalable-unit design** — group compute hosts into a well-defined unit with dedicated switches, replicate the unit, glue units together via a higher-tier fabric. The scalable-unit design is the single most portable idea across all AI fabric RAs; `mod-106` teaches the mechanics.

## The translation workflow

Four steps:

### Step 1 — Name your constraints

A constraint register, before you look at the RA:

```yaml
constraints:
  physical:
    power_budget_kw_per_rack: 44
    cooling_type: liquid-rear-door-heat-exchanger   # or air, immersion
    rack_count_available: 24
    datacenter_tier: uptime-tier-3
    cable_reach_longest_m: 85
  compute:
    gpu_sku: h100-sxm5
    gpu_count: 2048
    node_sku: dgx-h100-equivalent
  procurement:
    fabric_vendor_preferred: multi-vendor  # or single-vendor
    optics_dual_source: true
    support_contract_class: 4h-24x7
  operations:
    team_size_fabric: 3
    ib_experience: medium
    sonic_experience: high
    change_window_pattern: canary_plus_staged
  software:
    scheduler: slurm
    scheduler_integration: topology.conf must be auto-generated
    monitoring: prometheus + loki + grafana
  storage_fabric:
    design: separate ethernet, not shared
    bandwidth_per_node_gbps: 100
```

Every RA deviation is measured against the constraint register. If the SuperPOD RA assumes 60 kW per rack and you have 44 kW, that is a named deviation with a named cost (fewer DGX per rack; more racks; more cable; different power design).

### Step 2 — Read the RA line by line, tag every assumption

Open the RA and tag each prescriptive choice:

- Topology (leaf, spine, super-spine; rail count; blocking ratio).
- Switch SKU per role.
- HCA / NIC SKU.
- Optics (SR / DR / FR / LR; 400G / 800G; vendor).
- Cable lengths and types.
- NOS, management-plane, in-band management topology.
- Storage fabric topology.
- Monitoring and telemetry stack.
- Burn-in and acceptance process.

Each tagged choice becomes a row in the translation table.

### Step 3 — Produce the keep / replace / defer table

```
┌────────────────────────────────────────────────────────────────┐
│ Choice                         │ RA says         │ You say     │
├────────────────────────────────┼─────────────────┼─────────────┤
│ Compute fabric topology        │ Rail-optimised  │ KEEP        │
│                                │ 2-rail fat-tree │             │
│ Blocking ratio                 │ 1:1             │ KEEP        │
│ Switch SKU (leaf)              │ Q-X800 NDR      │ REPLACE     │
│                                │                 │ with NDR    │
│                                │                 │ 7800R4 AI   │
│                                │                 │ Spine leaf  │
│ NOS                            │ UFM-managed     │ REPLACE     │
│                                │ IB stack        │ EOS Smart   │
│                                │                 │ AI Suite    │
│ Optics vendor                  │ Single-source   │ REPLACE     │
│                                │ (NVIDIA)        │ dual-source │
│                                │                 │ (Coherent + │
│                                │                 │ Lumentum)   │
│ Storage fabric                 │ Separate IB     │ REPLACE     │
│                                │                 │ with        │
│                                │                 │ separate    │
│                                │                 │ Ethernet    │
│ BlueField-3 DPU                │ Included        │ DEFER       │
│                                │                 │ next gen    │
│ Base Command Manager           │ Included        │ REPLACE     │
│                                │                 │ with in-    │
│                                │                 │ house GitOps│
│                                │                 │ + Ansible   │
│ Burn-in & acceptance process   │ Vendor + ops    │ REPLACE     │
│                                │                 │ with mod-112│
│                                │                 │ protocol    │
│ Topology manifest for Slurm    │ Manually        │ REPLACE     │
│                                │ authored        │ with mod-   │
│                                │                 │ 111 auto    │
│                                │                 │ generation  │
└────────────────────────────────┴─────────────────┴─────────────┘
```

Every REPLACE row carries a **justification** citing your constraint register (why you had to replace) or your operator preference (why you chose to replace). Every DEFER row carries a **trigger** — the condition under which you'll adopt in a later generation ("when BlueField-3 DPU licensing reaches X cost / port and operator-fit of the DPU-native isolation path matures").

### Step 4 — Produce the roadmap-risk register

Every REPLACE and every DEFER is a bet. The register lists those bets:

```yaml
roadmap_risks:
  - id: risk-arista-eos-smartai-coverage
    category: replace_decision
    bet: "EOS Smart AI Suite coverage for our required microburst-triage counters is sufficient"
    source_of_confidence: "Chapter 2 QBR register entry 2026-Q3 — Arista commit to per-queue PFC pause gNMI leaf"
    confidence_weight: 0.8
    monitor: "QBR 2026-Q4 + 2027-Q1 for delivery confirmation"
    mitigation_if_slips: "Hold adoption; carry 25% buffer in capacity plan for alternative NOS path."
  
  - id: risk-dual-source-optics
    category: replace_decision
    bet: "Dual-source optics (Coherent + Lumentum) have interop confidence at 400G-DR4 in our rack layout"
    source_of_confidence: "Field reports from two peer operators; our own lab validation plan in mod-112 Exercise 5"
    confidence_weight: 0.7
    monitor: "Validation lab results before procurement commits"
    mitigation_if_slips: "Single-source with named second-source qualification plan on a 6-month horizon."
  
  - id: risk-defer-bluefield
    category: defer_decision
    bet: "DPU-native isolation path matures to a standard operator model within the next generation"
    source_of_confidence: "UEC WG isolation work (Chapter 8) + vendor QBR signals"
    confidence_weight: 0.5
    monitor: "UEC spec milestones + vendor roadmap for DPU API stability"
    mitigation_if_slips: "Carry the current isolation design (mod-110) through the next pod; reconsider at gen+2."
  
  # ... etc
```

The register is the artefact the architect accepts or revises; it is also the artefact the SRE peer reads to understand which bets drive the operability profile they'll inherit.

## Worked example — translating SuperPOD to a 2,048-GPU on-prem build

**Constraint summary:** 2,048 H100-class GPUs, 44 kW per rack, team of 3 fabric engineers with strong SONiC + medium IB experience, Ethernet-preferred, multi-vendor procurement, 36-month roadmap horizon.

**SuperPOD base:** Assumes 60+ kW per rack, DGX-H100 nodes with NVIDIA-only IB fabric, UFM-managed, SHARP in-network reductions, Weka / VAST / DDN storage over separate IB.

**Translation summary:**

- **Keep.** Rail-optimised 2-rail leaf-spine with 1:1 blocking (`mod-106`). Scalable-unit pattern. Per-pod topology manifest. Burn-in philosophy from the RA (but implemented in `mod-112` protocol).
- **Replace.** IB with lossless Ethernet (Spectrum-X or Arista AI Spine, chosen in Chapter 4's matrix). UFM with EOS CloudVision + in-house GitOps. Single-source optics with dual-source optics. 60+ kW rack density with lower density + more racks. DGX-H100 nodes with HGX-H100 nodes from a different OEM at the same GPU spec. Base Command Manager with in-house Slurm + GitOps + NetBox.
- **Defer.** BlueField-3 DPU adoption. SHARP in-network reductions (Ethernet equivalent is adaptive routing + congestion control; adopt the Ethernet pattern first, revisit in-network-reduction features on the UEC side next gen).

**Roadmap risks registered:**

- Ethernet AI-tuning (Spectrum-X RoCE or Arista) does not match SuperPOD IB performance at our scale in production. Mitigation: `mod-112` Tier 3 burn-in gates must pass at our scale; if they don't, we revisit.
- Multi-vendor optics do not inter-op cleanly at 400G-DR4. Mitigation: pre-procurement lab validation.
- EOS Smart AI Suite / Spectrum-X RoCE do not cover all the counters `mod-109` needs. Mitigation: Chapter 2 escalation path open on specific counter deficiencies.
- Deferring BlueField-3 leaves the DPU-native isolation path on the roadmap; if the SRE peer's isolation needs harden faster than expected, we accelerate. Mitigation: Chapter 7 change-review contract explicitly tracks this.

The translation output is 4–6 pages: constraint register (1 page), keep / replace / defer table (2–3 pages), roadmap-risk register (1–2 pages). It is co-signed by the AI-NE lead and the architect; the SRE peer and Platform peer are consulted.

## Reading operator-published patterns

Operator-published patterns (Meta RSC, hyperscaler Hot Chips talks, OCP Summit sessions, industry case studies) have different translation value than vendor RAs:

- **Vendor RA.** Is the recommended path; translation is "how do I deviate from this safely."
- **Operator pattern.** Is someone else's translation; translation is "what did they keep from the vendor RA, what did they replace, and does their reasoning apply to my constraints."

Reading Meta's RSC posts, the translation question is: Meta replaced the vendor BCM with in-house tooling; is your team big enough to pay the operator-cost of that replacement? Meta chose a specific storage pattern; does it fit your workload mix? The operator-published pattern is one data point in your translation, not a second RA.

## Common anti-patterns

- **Adopting the RA wholesale.** You get the vendor's integration confidence but you also get the vendor's assumptions, which may not match your constraints. The RA is a starting point, not a plan.
- **Deviating without naming the deviation.** A silent deviation shows up in incident post-mortems. Every deviation gets a row in the translation table and a cell in the register.
- **Skipping the roadmap-risk register.** The translation is a set of bets. If you don't register them, you can't monitor them; if you can't monitor them, you'll learn about slippage from a vendor's EOL notice.
- **Treating cloud RAs as translatable.** AWS UltraCluster / Google TPU ICI are cloud-specific; their value is in benchmarking and workload portability, not in translating to on-prem. Oracle Supercluster is bare-metal but still cloud-shaped procurement.
- **Not re-reading the RA after a major vendor release.** The RA is versioned. When NVIDIA ships Quantum-X800, the SuperPOD RA changes; your translation changes too. Chapter 1's quarterly cadence catches this.

## Summary

- A vendor RA is a starting point with explicit assumptions about scale, workload mix, operator stance, and procurement model. Your translation names where you deviate and why.
- Translation workflow: name constraints → tag every RA assumption → produce keep / replace / defer table → produce roadmap-risk register.
- Every REPLACE has a justification citing constraints or operator preference; every DEFER has a trigger condition.
- The scalable-unit pattern is portable across all the major RAs; replicate the unit, glue units together via a higher-tier fabric (`mod-106`).
- Operator-published patterns (Meta RSC) are data points, not RAs. Read them for the operator's translation logic; apply that logic to your constraints.
- Translation output: 4–6 pages, co-signed by AI-NE lead and architect, consulted with SRE + Platform. Re-read the RA when the vendor releases a major update.

Chapter 6 is the next layer: given the translated design, how to automate the fabric with Ansible, NVUE, SONiC, FRR, NetBox, and GitOps.
