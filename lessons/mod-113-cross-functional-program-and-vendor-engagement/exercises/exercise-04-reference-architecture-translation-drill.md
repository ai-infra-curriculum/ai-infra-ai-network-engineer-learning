# exercise-04: Reference Architecture Translation Drill

**Estimated effort:** 2 hours

## Objective

Take **one** vendor reference architecture — DGX SuperPOD or Spectrum-X Cloud (or, with the architect's nod, Arista / Cisco / Juniper AI designs) — and produce the translated design for a specified real-world constraint set. The deliverable is a constraint register, a keep / replace / defer table, and a roadmap-risk register that captures the bets the translation implies.

## Prerequisites

- Chapter [`05-reference-architecture-translation-superpod-spectrumx-meta-rsc-ndv5-ultracluster-supercluster.md`](../05-reference-architecture-translation-superpod-spectrumx-meta-rsc-ndv5-ultracluster-supercluster.md) — the translation workflow.
- Chapter [`03-vendor-landscape-merchant-silicon-platforms-and-optics.md`](../03-vendor-landscape-merchant-silicon-platforms-and-optics.md) — the landscape backdrop.
- Exercise 02 output — the vendor profiles that inform your deviation decisions.
- Exercise 03 output — the matrix that pre-filtered which fabric family to commit to; the translation presupposes a chosen fabric.
- Access to the RA you choose: public reference architecture documents (NVIDIA DGX SuperPOD, Spectrum-X deployment guides, Arista AI validated designs, Cisco AI designs, Juniper Apstra-managed EVPN-VXLAN reference blueprints).

## Problem statement

### The RA and the constraints

**Step 1.** Choose one RA to translate:

- **RA-A.** NVIDIA *DGX SuperPOD* (IB-centric).
- **RA-B.** NVIDIA *Spectrum-X Cloud* (Ethernet-centric with BlueField-3).
- **RA-C.** Arista AI validated design (vendor-vertical Ethernet).
- **RA-D.** Juniper Apstra-managed EVPN-VXLAN (multi-vendor NOS layer). Use with a named silicon choice.

Choose whichever is most consistent with Exercise 3's recommendation. If you didn't commit in Exercise 3, pick RA-A or RA-B — their public documentation is broadest.

**Step 2.** Adopt one constraint scenario (same scenarios as Exercise 3; reuse the scenario you used):

- Scenario A — research cluster, 4,096 GPUs.
- Scenario B — LLM training cluster, 16,384 GPUs.
- Scenario C — inference + fine-tuning cluster, 2,048 GPUs.

**Step 3.** Overlay realistic physical / operational constraints:

- Power per rack: 44 kW (or lower, if your scenario C warrants).
- Cooling: liquid rear-door heat exchanger (or air; name it).
- Cable reach longest: 85 m (or longer if your DC layout warrants).
- Team composition from the Exercise 3 scenario.
- Procurement preferences: dual-sourcing where feasible.
- Software stack: Slurm scheduler, Prometheus / Grafana / Loki monitoring (`mod-109`), Ansible + NetBox automation (`mod-106`, Chapter 6).

### Deliverables

Commit to `mod-113/exercise-04/` in your paired solutions repo:

- `translation/ra-and-scenario.md` — which RA, which scenario, and a 1-page summary of each.
- `translation/constraints.yaml` — the full constraint register.
- `translation/assumptions.md` — your tagged reading of the RA's prescriptive choices.
- `translation/keep-replace-defer.md` — the translation table.
- `translation/roadmap-risks.yaml` — the risk register.
- `translation/README.md` — reading order and co-sign / revision process.

## Requirements

### 1. RA and scenario (`ra-and-scenario.md`)

- Name the RA with its version (e.g., "DGX SuperPOD Reference Architecture, latest public revision").
- One-page summary of the scenario constraints.
- One-page summary of the chosen RA's core design choices.

### 2. Constraint register (`constraints.yaml`)

Per Chapter 5. At minimum:

```yaml
constraints:
  physical:
    power_budget_kw_per_rack: ...
    cooling_type: ...
    rack_count_available: ...
    datacenter_tier: ...
    cable_reach_longest_m: ...
  compute:
    gpu_sku: ...
    gpu_count: ...
    node_sku: ...
  procurement:
    fabric_vendor_preferred: ...
    optics_dual_source: ...
    support_contract_class: ...
  operations:
    team_size_fabric: ...
    ib_experience: ...
    sonic_experience: ...
    change_window_pattern: ...
  software:
    scheduler: ...
    scheduler_integration: ...
    monitoring: ...
  storage_fabric:
    design: ...
    bandwidth_per_node_gbps: ...
```

Add any scenario-specific constraints (multi-tenancy, tenant isolation requirements, SLO classes).

### 3. Assumption inventory (`assumptions.md`)

A tagged list of every prescriptive choice in the RA, grouped by area:

- Topology (leaf, spine, super-spine; rail count; blocking ratio).
- Switch SKU per role.
- HCA / NIC SKU.
- Optics (SR / DR / FR / LR; 400G / 800G; vendor).
- Cable lengths and types.
- NOS, management-plane, in-band management topology.
- Storage fabric topology.
- Monitoring and telemetry stack.
- Burn-in and acceptance process.

Each tagged choice becomes a candidate row in the keep / replace / defer table.

### 4. Keep / Replace / Defer table (`keep-replace-defer.md`)

A table with at least 15 rows, covering:

- Every topology choice in the RA.
- Every SKU choice in the RA.
- The NOS, management-plane, and automation-stack choices.
- The burn-in / acceptance process.
- The scheduler integration + topology manifest.
- At least one DPU / telemetry / isolation choice.

Each row:

- **Choice:** what the RA says.
- **Decision:** KEEP / REPLACE / DEFER.
- **Justification:** cite the constraint register entry or operator preference.
- **Impact:** what changes in your design because of this decision (cost delta, operator-cost delta, performance implication, roadmap implication).

### 5. Roadmap-risk register (`roadmap-risks.yaml`)

Per Chapter 5. At least six registered risks, each with:

- `id`, `category` (replace_decision | defer_decision | keep_decision_with_risk).
- `bet` — the forward-looking claim the translation depends on.
- `source_of_confidence` — cite vendor-roadmap or QBR register or lab validation.
- `confidence_weight` — 0.0–1.0.
- `monitor` — the artefact / event that would update the confidence weight.
- `mitigation_if_slips` — the concrete fallback.

### 6. `README.md`

- Reading order (constraints → assumptions → keep / replace / defer → roadmap risks).
- Co-sign / revision process: who signs (AI-NE lead, architect); how often the translation is re-read (Chapter 1 cadence).

## Starter guidance

- **Read the RA before writing the constraints.** Reading the RA tells you what constraints you need to name. Some operator constraints you would not think of without seeing the RA's assumption.
- **Not every RA choice needs a decision.** Where the RA's choice is already consistent with your constraints, KEEP with a one-line justification is correct. REPLACE and DEFER are the active decisions.
- **A DEFER needs a trigger.** "When X happens, we revisit." Without a trigger, a DEFER becomes a permanent omission.
- **Cite the vendor-landscape chapter and your Exercise 2 vendor profiles.** The translation leans on vendor literacy; avoid repeating facts that are already captured in Exercise 2.
- **The storage fabric is often the easiest to deviate on.** The RA usually assumes a specific storage design; your organisation may already have one. Capture the delta explicitly.
- **The scheduler integration and topology manifest are not usually in the RA.** They are operator-side; they land as REPLACE rows with reference to `mod-111` (scheduler) and `mod-106` (topology).
- **This document is 4–6 pages total.** Longer means it is being used as a design spec, not a translation. Resist.

## Acceptance criteria

You pass if `mod-113/exercise-04/translation/` contains:

- [ ] `ra-and-scenario.md`: named RA + revision, 1-page scenario summary, 1-page RA core-choice summary.
- [ ] `constraints.yaml`: physical, compute, procurement, operations, software, storage sections populated.
- [ ] `assumptions.md`: at least 15 tagged RA choices, grouped by area.
- [ ] `keep-replace-defer.md`: at least 15 rows, each with Choice / Decision / Justification / Impact.
- [ ] `roadmap-risks.yaml`: at least six risks with bet / source / weight / monitor / mitigation.
- [ ] `README.md`: reading order + co-sign process.
- [ ] Any factual claim about vendor roadmap items that cannot be verified is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Compare to an operator-published pattern.** Compare your translation to Meta's RSC public descriptions or to Microsoft's NDv5 architecture material. Note where your translation converges with theirs and where it diverges, and why.
- **Cost delta estimate.** For the top five REPLACE rows, estimate the cost impact (±%) relative to adopting the RA as-is. Grounded in vendor list prices where available.
- **Second-generation translation.** Author a short "generation-plus-one" section that walks through which DEFER rows would convert to REPLACE / KEEP in the next pod.
- **Topology diagram.** Render the translated topology (not the RA's) as a diagram that distinguishes compute fabric, storage fabric, management fabric. Mermaid or SVG.

## Submission format

Commit to your paired solutions repo as `mod-113/exercise-04/`:

- `translation/ra-and-scenario.md`
- `translation/constraints.yaml`
- `translation/assumptions.md`
- `translation/keep-replace-defer.md`
- `translation/roadmap-risks.yaml`
- `translation/README.md`
- Optional: `translation/compare-operator-pattern.md`, `translation/cost-delta.md`, `translation/gen-plus-one.md`, `translation/topology-diagram.mmd` for the stretches.
