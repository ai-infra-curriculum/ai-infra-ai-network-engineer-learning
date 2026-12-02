# exercise-05: Optics and Cabling BOM Authoring

**Estimated effort:** 2 hours

## Objective

Produce a **defensible optics-and-cabling bill of materials** for a 4-SU rail-optimised H100 pod, derived mechanically from the topology description, with per-tier reach-class picks justified against a realistic data-hall floor plan. End state — a one-page BOM-and-justification artefact that survives procurement review and that the installer can turn into a purchase order.

## Prerequisites

- Chapter `06-optics-and-cabling-bom.md`.
- Exercise 02 completed (you have a topology description; the cabling.csv derived from it is your starting point).
- Access to NVIDIA LinkX / vendor data sheets for NDR / XDR optics.
- A rough data-hall floor plan assumption (one given below; invent a reasonable alternative if preferred).

## Problem statement

The 4-SU pod from Exercise 02 is procurement-ready. Procurement needs the optics BOM with every transceiver, cable, and length band itemised and justified. You must deliver this one week before the switch order lands so long-lead optics can be ordered in parallel.

### The floor plan assumption

Use this reference layout (or an equivalent you document):

- **Data hall dimensions**: 60 m × 40 m, raised-floor data centre with structured-cabling MDA at mid-hall.
- **Rack layout**: 16 racks per aisle × 2 aisles per row = 32 racks per row. 4 rows for compute.
- **Servers per rack**: 4 DGX H100 servers per rack × 32 racks × 4 rows = 512 total (overprovisioned; our pod uses 128).
- **Switches per row**: 1 compute leaf rack at the mid-point of each row + 1 compute spine rack at end-of-row.
- **Cable runs**:
  - Server → leaf: same rack or adjacent rack; measure 1–5 m.
  - Leaf → spine: same row, mid-to-end; measure 10–30 m.
  - Spine → super-spine: n/a at 4-SU pod.
- **Fibre paths**: pre-installed structured cabling in overhead cable trays; patch panels at end-of-row MDA.

If your organisation has a canonical floor plan, use that and document the differences from this reference.

### The required deliverable

A `bom.md` plus a `bom.csv` with:

- Every optical transceiver (part number class, quantity, side of the link).
- Every passive cable (DAC / AOC) with length band.
- Every pluggable optic + fibre pair (length band).
- Spares reserve (5–10%, state your choice).
- Total count per line item and per tier.
- Per-tier cost estimate (use list prices from NVIDIA LinkX or an approximation; cite your source).
- Grand total.

Plus a per-tier justification paragraph: why DAC here and not AOC; why DR4 here and not FR4; why this length band and not the next.

## Requirements

Deliver `bom.md` containing:

1. **The topology summary** — repeat the leaf / spine / link counts from Exercise 02 so the BOM is self-contained.

2. **The per-tier optic-class decision table.** For each tier (server→leaf, leaf→spine):
   - Tier name.
   - Link count.
   - Longest planned link in this tier.
   - Chosen optic class.
   - Rationale (one sentence).
   - Transceiver + cable combination used.

3. **The itemised BOM** (`bom.csv` + readable `bom.md` summary):
   - Line items for every distinct SKU (e.g., "NDR 400G DAC, 3 m", "NDR 400G OSFP DR4 transceiver", "500 m SMF LC-LC duplex patch").
   - Quantity.
   - Approximate unit price (cited).
   - Line-item cost.
   - Spares reserve stated and applied.
   - Grand total.

4. **The reach-budget sanity check.** For the longest planned run in each tier, show the reach spec minus the planned length and confirm positive margin (say ≥ 10%).

5. **The design-review slide** — a one-page summary ready to present. Seven items per Chapter 6:
    - Link tally by tier.
    - Longest planned run per tier.
    - Total transceiver count.
    - BOM total cost.
    - Form-factor decision.
    - LPO status (qualified / not / future-consideration).
    - Cable-length-budget pass/fail with margin.

6. **A risk register** — three risks and mitigations:
    - E.g., "Risk: DR4 vendor A ↔ vendor B interop at the leaf-spine tier. Mitigation: single-vendor-sourcing on the first 4-SU build; qualify a second vendor for the next build."
    - E.g., "Risk: LPO 800G procurement lead-time; Mitigation: not qualified yet, so default to DSP-based for this build."

## Starter guidance

- **Start from your `cabling.csv`.** Every row is a cable; aggregate by cable-type to get quantities.
- **Cite prices even if approximate.** NVIDIA LinkX [product pages](https://www.nvidia.com/en-us/networking/interconnect/) list street prices for some SKUs; distributor sites list others. Use the citation; state that the number is approximate. Procurement's actual price will differ (volume discount, etc.) — but having *any* price per line item lets the review happen.
- **Distinguish optics from fibre.** A DR4 pluggable module and the 500 m SMF fibre pair are different SKUs. Count both.
- **Two ends per link.** Easy to forget on the first pass. Every pluggable needs a module at each end.
- **Spares are specific per SKU.** 10 % of a 2000-DAC order is 200 spares; 10 % of a 100-DR4 pluggable order is 10. State the per-SKU spares reserve.
- **Don't pick LR / ER optics.** A 4-SU pod stays within a data hall. If your floor plan has you running 1 km of fibre within the pod, the floor plan is wrong; fix the floor plan before over-specifying the optics.

## Acceptance criteria

You pass if `bom.md` + `bom.csv` have **all** of:

- [ ] Topology summary reproducing Exercise 02's link counts.
- [ ] Per-tier decision table with rationale.
- [ ] Itemised BOM with quantity, unit price (cited), line-item cost, spares, grand total.
- [ ] Reach-budget sanity check with positive margin on every tier.
- [ ] Seven-item design-review slide.
- [ ] Risk register with at least three risks + mitigations.
- [ ] Every price or capability claim cited (NVIDIA LinkX page, NVIDIA data sheet revision, distributor URL).
- [ ] Form-factor decision stated (OSFP given QM9700 and CX-7).
- [ ] LPO status explicitly noted.

## Stretch goals

- **Multi-pod comparison.** Repeat the BOM for the 2-SU version of the pod. Show the per-GPU optics cost at each scale; does the cost scale linearly in GPU count or not? (Spoiler: the per-GPU cost is nearly constant because intra-pod links scale linearly with GPUs. Pod-size discounts come at the super-spine tier.)
- **Floor-plan sensitivity.** Re-derive assuming leaves and spines are on opposite sides of a larger (100 m × 80 m) hall. What tier shifts from AOC to pluggable? What's the cost delta?
- **LPO upgrade path.** For the leaf-to-spine tier, write a one-paragraph plan for qualifying and migrating to 400G LPO (when / if offered for your switch and NIC generation). Reference `mod-112` qualification practice.
- **Alternative form factor.** Re-derive assuming QSFP-DD on everything (purely hypothetical, since the actual QM9700 is OSFP). What changes? Why does the hypothetical hit a wall at 800G? Teaches you why OSFP won the 800G generation.
- **Operational-lifetime cost.** Over 5 years, what's the expected optics-failure replacement rate? (Use industry MTBF benchmarks if you can find a citable number; state the uncertainty.) Multiply to a 5-year TCO addition.

## Submission format

Commit to your paired solutions repo as `mod-106/exercise-05/`:

- `bom.md` — the deliverable.
- `bom.csv` — the machine-readable itemised BOM.
- `generator.py` (if you generated the BOM from `cabling.csv`) — the script.
- `floor-plan.md` — the floor-plan assumptions document.
- `references.md` — cited data sheets, vendor pages, distributor URLs for prices.
- `review-slide.md` — the one-page design-review summary.
