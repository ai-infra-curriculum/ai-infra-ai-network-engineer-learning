# Optics and Cabling — The BOM Behind the Topology

In an AI pod, optics and cabling are **~30–50% of the fabric cost**. Which transceiver (DR4 vs. FR4 vs. SR8 vs. LR), which cable (DAC vs. AOC vs. structured fibre), which form factor (OSFP vs. QSFP-DD vs. QSFP112) — these decisions determine the actual bill of materials. They also determine whether your pod works at the rack distances in your data hall. A rail-optimised fat-tree with a perfect switch count is a paperweight if the chosen optics can't drive the cable length.

This chapter teaches you enough optics to defend a BOM in design review and to answer the question "why does this cluster cost that much?" You will not emerge an optical engineer; you will emerge someone who can read a transceiver data sheet and pick correctly.

Primary references:

- IEEE 802.3 — [ieee802.org/3](https://www.ieee802.org/3/). The Ethernet PHY standards underneath DR4 / FR4 / LR / SR variants. The 802.3bs (400G) and 802.3df (800G) amendments.
- IBTA (InfiniBand Trade Association) specifications — [infinibandta.org](https://www.infinibandta.org/). PHY specs for NDR / XDR.
- OSFP Multi-Source Agreement — [osfpmsa.org](https://osfpmsa.org/). The 800G / 1.6T form factor.
- QSFP-DD MSA — [qsfp-dd.com](https://www.qsfp-dd.com/). The 400G / 800G form factor.
- NVIDIA LinkX cables and transceivers — [nvidia.com/en-us/networking/interconnect](https://www.nvidia.com/en-us/networking/interconnect/). Vendor-specific NDR / XDR optics.
- Linear-drive Pluggable Optics (LPO) MSA — see industry consortium pages linked from [opticalconnectionsnews.com](https://opticalconnectionsnews.com/) for the public roadmap; vendor-specific LPO docs on NVIDIA and other sites.
- Google / Ciena / Lightmatter public OCS materials, cited in Chapter 4.

## The optics vocabulary — read this once

Transceivers are described by a cryptic alphabet; the alphabet is actually systematic. The parts you need:

- **Line rate**. 400G, 800G, 1.6T. The total payload bit-rate of the module. 400G modules are typically 4×100G or 8×50G internally; 800G modules are 8×100G or 4×200G; 1.6T modules are 8×200G or 16×100G.
- **Form factor**. OSFP, QSFP-DD, QSFP112, SFP56, etc. The physical envelope: pins, latches, size, power envelope. OSFP and QSFP-DD are the two 400G/800G-class form factors you will meet.
- **Reach code** — three letters at the end of the name. Examples from 802.3:
  - **SR** — Short Range. Multi-mode fibre (MMF, OM3/OM4/OM5); up to 100 m depending on grade.
  - **DR** — Datacenter Reach. Single-mode fibre (SMF), 500 m typical. 400G-DR4 = 4 lanes × 100G, parallel SMF.
  - **FR** — Forward Range. SMF, 2 km typical. 400G-FR4 = 4 lanes × 100G, CWDM4 on a duplex fibre.
  - **LR** — Long Range. SMF, 10 km typical. 400G-LR4 = similar to FR4 but longer reach.
  - **ER** — Extended Range. SMF, 40 km. Rare in AI; appears in inter-site interconnect.
- **Lane count**. The number after the reach code (DR4, DR8, FR4, FR8). 4 lanes × 100G = 400G; 8 lanes × 100G = 800G. "DR4+" is NVIDIA / LinkX nomenclature for a particular 400G-DR4 variant with specific interop.
- **Breakouts / splits**. A single high-rate port physically carries multiple lower-rate links. A 400G-DR4 port on an OSFP module can split into 4 × 100G-DR1 modules at the far end, each on its own fibre pair. A 2 × 400G port on an 800G OSFP can split into 2 independent 400G links. This is how you fan out to multiple servers from a single high-speed switch port.
- **Pluggable active vs. passive vs. linear**.
  - **DAC (Direct Attach Copper)** — passive copper cable with fixed transceivers on each end. No optics inside. Cheapest; limited to ~3 m at high speeds.
  - **AOC (Active Optical Cable)** — fibre with fixed, factory-attached optical transceivers at both ends. Longer than DAC; cheaper than separate transceivers because the optical ends are matched.
  - **Pluggable transceivers** — modules you insert into the switch port, connected by separate fibre (or copper) cable.
  - **LPO (Linear-drive Pluggable Optics)** — pluggable optics without a DSP. The electrical signal drives the laser directly. Lower power, lower latency, lower cost — but tighter interop requirements. Introduced in volume at 800G.

Memorise the first three columns (rate, form factor, reach) and you can read 90% of data sheets.

## The optics families you'll actually meet

In a current AI cluster build you encounter a narrow set. The rest of this section is the practical cheat sheet.

### 400G generation (H100, A100-upgraded)

- **400G-DR4 / DR4+** — 4×100G over 4-pair parallel SMF, 500 m. The standard spine-leaf optic for Quantum-2 / Spectrum-4 at 400G.
- **400G-FR4** — 4×100G on CWDM4 duplex SMF, 2 km. Used for inter-row and inter-pod runs.
- **400G-SR4 / SR8** — short-reach MMF variants. Less common in AI (because fat-tree runs push lengths past the MMF reach budget more often than not).
- **NDR 400G DAC** — direct-attach copper, used for intra-rack (server-to-leaf) in the DGX H100 reference, typically up to ~3 m at this rate.
- **NDR 400G AOC** — active optical cable, 3–30 m, used for in-row leaf-to-spine when a rack-to-rack run is short.

### 800G generation (B200, GB200, Spectrum-X and Quantum-X800)

- **800G-DR8** — 8×100G over 8 pairs of SMF, 500 m. The 800G equivalent of DR4.
- **800G-2×FR4** — composite module that drives two 400G-FR4 links, 2 km reach.
- **800G-OSFP transceiver with 2×400G DR4 breakout** — a single OSFP port on the switch exposes 2 × 400G-DR4 links at the far end. Essential for interoperating 800G silicon with 400G endpoints (common on brand-new spines + older leaves).
- **800G LPO** — linear-drive 800G pluggable, lower power / lower latency variants emerging on 800G-DR8 / 2×FR4 reach codes.
- **800G DAC and AOC** — exist but at shorter reach than 400G-era equivalents.

### 1.6T on the horizon

1.6T OSFP optics are specified and starting to ship (16×100G or 8×200G). Relevant for post-2026 generations; mentioned here because your cluster's design-life is likely to see them.

## Form factors: OSFP vs. QSFP-DD vs. QSFP112

- **OSFP** — the physically larger cage. ~15 W to 30 W power envelope depending on generation. Natively supports 800G and 1.6T. The current NVIDIA Quantum-X800, Spectrum-X 800G, and GB200 server NICs are all OSFP. OSFP cages are *not* backward-compatible with QSFP-DD modules without an adapter.
- **QSFP-DD** — the physically smaller cage, lower power envelope (~12 W typical). Used for 400G in many systems and some 800G. QSFP-DD modules can go in QSFP+ cages for lower rates (backward compatible to QSFP, QSFP28, QSFP56).
- **QSFP112** — a 400G-era variant intended for single-switch line rates up to 400G × port-count without the OSFP power overhead. Encountered on specific NICs.

The form factor is **fixed by the switch and NIC**. QM9700 (Quantum-2) is OSFP. SN5600 (Spectrum-4) uses OSFP with 800G or 2×400G breakout. CX-7 NIC is OSFP (though also available in QSFP112 variants). CX-8 is OSFP 800G.

You do not mix form factors. If the switch is OSFP and the NIC is QSFP-DD, you have a procurement problem, not a solvable optics problem.

### Why OSFP won the 800G battle

OSFP has more power headroom (~15–30 W) than QSFP-DD. The jump from 400G to 800G required more power for the laser, the DSP, and the electrical interface — enough that QSFP-DD at 800G runs very hot and limits reach. OSFP's thermal envelope made 800G practical sooner. The 1.6T generation extends this gap further.

## DAC vs. AOC vs. pluggable optics

The cost ordering (at a given link rate) is approximately:

```
DAC  <  AOC  <  structured fibre + pluggable transceivers
```

The reach ordering is the reverse:

```
DAC (up to ~3 m)  <  AOC (up to ~30 m)  <  pluggable + fibre (500 m DR, 2 km FR, 10 km LR)
```

The design question is always "**what is the shortest reach that physically reaches both ends?**" — pick the cheapest option that works. At a GPU server, the cable from NIC to ToR leaf is usually **DAC** (same rack, under 3 m). From one ToR to the next-row spine, **AOC** or short-reach DR. Between pods, **DR4 / FR4** on structured fibre. Only inter-building / inter-site runs justify **LR4 / ER4**.

For the DGX H100 SuperPOD reference, NVIDIA documents a typical cabling profile:

- **Server → compute leaf** — NDR 400G DAC (same rack).
- **Compute leaf → compute spine** — NDR DR4 (adjacent rows, up to 500 m SMF).
- **Compute spine → super-spine** — NDR DR4 or FR4 depending on distance.

A rough rule of thumb: **in a one-SU to 4-SU pod, 60–80 % of links are DAC/AOC; in a full SuperPOD, 60–80 % are DR4.** The crossover is where your optics bill spikes.

## Linear-drive Pluggable Optics (LPO)

LPO strips out the DSP that sits between the host SerDes and the optical PMD in a conventional pluggable module. Benefits:

- **Lower power.** 30–50% less than DSP-based equivalents. At pod scale this is meaningful cooling savings.
- **Lower latency.** The DSP contributes nanoseconds of latency; removing it speeds up the per-hop budget.
- **Lower cost.** Fewer silicon components; smaller board.

Trade-off: the host (switch / NIC) SerDes has to be good enough to drive the optics directly, with no help from a DSP. This tightens interop requirements — not every transceiver vendor's LPO works with every switch vendor's SerDes.

At 800G, LPO is a real option; at 400G it is less common because DSP-based optics already have a good power profile and the LPO tooling was still maturing. Expect LPO to be the default at 1.6T.

Where it matters for the BOM: an LPO option at 800G can reduce fabric power by 30%+ in aggregate, which is a significant operating-cost argument if your facility is power-constrained. It also carries a slight interop risk — never deploy LPO without a qualification run on your specific switch / NIC pairing.

## Optical circuit switching — perspective

The super-spine tier is the first place where **optical circuit switching (OCS)** can replace a tier of packet switches in an AI design. Google's Jupiter uses OCS at the super-spine (Chapter 4). Commercial OCS products (Polatis / Huber+Suhner Cube Optics / Lightmatter / NewPhotonics) are increasingly viable.

From a BOM perspective, OCS changes:

- **Replaces packet switches with optical switches.** Lower cost per port at high radix; no packet-processing logic; very low power per port.
- **Requires photonic control plane.** The SDN that reconfigures the OCS is a serious piece of software.
- **Does not help bandwidth, only cost / power / latency**. An OCS does not multiply bandwidth; it reconfigures existing fibre to match current demand.

For a current AI pod design (2025–2026), OCS is a stretch-goal consideration. For a 2028 design, it will be a first-class option. Chapter 4 cites the Jupiter and Lightmatter references.

## Building a BOM — the mechanical steps

A BOM is a spreadsheet with every optic, cable, and module counted. The generation process:

### Step 1 — Count the links per tier

From Chapter 1 / 3:

| Tier | Link count (for 1024-GPU DGX H100 pod) |
|---|---|
| Server NIC → compute leaf | 1024 (one per GPU) |
| Compute leaf → compute spine | 1024 (32 leaves × 32 uplinks) |
| Compute spine → super-spine (if 3-tier) | varies; 0 at 4-SU |

### Step 2 — Measure the physical distance of each tier

Use the floor plan. Rack A row 1 to rack B row 3: measure. Compute leaf rack in middle-of-row to compute spine in end-of-row: measure.

### Step 3 — Pick the optic class per tier

For each tier, pick the cheapest optic class whose maximum reach ≥ longest planned cable in that tier. DAC for NIC-to-leaf if the leaf is in the same rack; DR4 for inter-row; FR4 for inter-building.

### Step 4 — Count transceivers

Each link needs **two** modules (one each end). Each **cable** is one unit. DAC bundles the cable and modules in one SKU; pluggable splits into cable + 2 modules.

### Step 5 — Add spares

A 5–10% spares reserve is standard. Optics occasionally fail or arrive DOA; spares on-site save a trip.

### Step 6 — Multiply by unit cost; defend

For the design review:

- "DAC cables, NDR 400G, 2-3 m: `X` units × unit_cost → `$Y` total."
- "DR4 pluggable OSFP + fibre, 500 m reach: `A` modules × module_cost + `B` fibre runs × fibre_cost → `$C` total."
- Separate line for spares.
- Total pod optics bill.

A typical 1024-GPU H100 pod has **thousands** of transceivers and a BOM that runs into seven figures. A SuperPOD runs higher. The discipline of itemising every link and defending every optic choice is what makes the BOM auditable.

## Why does this cluster cost that much?

Returning to the question from the chapter intro. For a 1024-GPU rail-optimised H100 pod:

- **GPUs and servers**: dominant line. Tens of millions of dollars.
- **Switches**: millions of dollars; 32 + 16 = 48 QM9700s.
- **Optics and cables**: single to low millions; thousands of transceivers.
- **Storage and management fabric**: hundreds of thousands to low millions.
- **Racks, PDUs, cabling trays, structured cabling**: hundreds of thousands.
- **Cooling and power**: data-centre line item, separate from the fabric BOM but tightly coupled.

Fabric cost (switches + optics) is typically **10–20 % of the all-in pod cost**. Optics alone are typically **5–10 %**. When procurement asks "why does this cluster cost that much?" the fabric is not where to look first — but they always ask about the optics anyway, because optics are the one line item that doesn't show up on a product-page BOM and so it feels mysterious.

Three cost-reduction levers:

1. **Reduce long-cable count**. If you can lay out racks so that most inter-tier links are <30 m, you drop from DR4 to AOC — meaningful savings. Floor-plan work.
2. **Right-size oversubscription**. If the workload genuinely does not need 1:1 above-pod, a 2:1 super-spine halves above-pod optics. Chapter 1 cautioned against this; justify explicitly.
3. **LPO at 800G**. If you qualify LPO on your specific gear, 30% power savings compounds into a meaningful OPEX win. CAPEX savings too.

All three come with tradeoffs; all three are documented in a credible design.

## Cabling discipline on the floor

The optics BOM is only half the story. The other half is labelling, routing, and documentation. The on-floor practices that matter:

- **Every cable labelled at both ends** with the port it belongs in. "Server 17 nic0 / rack 4 leaf-r0 port 17" lives on the cable.
- **Structured cabling** — pre-run fibre bundles from end-of-row MDA (main distribution area) to each rack's HDA (horizontal distribution area). Individual links patch within the rack; the inter-row fibre is a one-time install.
- **Bend radius**. Below a minimum bend radius (datasheet number; typically 30 mm for SMF cables), optical loss spikes. Enforced by trough design and installation discipline.
- **Separate trays for fibre vs. copper**. Crosstalk and physical damage from stepping on fibre.
- **Cable-loss budgets**. Calculated per-run. Spec'd reach is the typical reach; real reach is `(spec - loss)`. Documentable per-link.

These are facility / infrastructure considerations that an AI network engineer must *know about* even if you don't own them. The data-centre team owns the physical install; you own the design that makes their install feasible.

## The design-review summary slide

In a design review, the optics-and-cabling slide (one slide, not a deck) contains:

1. **Link tally by tier** — count, reach class, DAC/AOC/pluggable mix.
2. **Longest planned run per tier** — defends the reach-class choice.
3. **Total transceiver count** — includes spares.
4. **BOM total cost**.
5. **Form-factor decision** — OSFP, QSFP-DD, mixed; justified by switch/NIC choice.
6. **LPO status** — qualified / not-qualified / future-consideration.
7. **Cable-length-budget pass/fail** — "all planned runs fit within reach spec" with margin.

Seven items; every one of them objectively verifiable from the topology description and the floor plan.

## Common optics / cabling mistakes

1. **Wrong reach class on a long run**. A 300 m rack-to-rack run specified with DAC. DAC maxes out below 5 m. Caught in simulation if the topology includes link lengths.
2. **Form-factor mismatch**. Buying QSFP-DD modules for OSFP cages. The modules don't seat. Returned before install.
3. **Mixed optics on one link**. One end FR4, other end DR4. Both are 4-lane 400G, but the wavelengths differ. No link. Caught in bring-up.
4. **DAC at the wrong speed**. A 100G DAC in a 400G port. Negotiates at 100G; cluster runs at 25% of designed bandwidth. Caught in `ethtool -m` / `mlxlink` on bring-up.
5. **Forgetting the breakout**. A single 800G OSFP port fanning out to 2 × 400G requires a breakout cable, not two end-to-end fibres. BOM item missed.
6. **Underspecified spares**. 2 % spares reserve. One rack-shelf full of failed DR4s before the cluster is accepted.
7. **Mixing module vendors without qualifying**. Vendor A's 400G-DR4 and Vendor B's 400G-DR4 should interoperate — *should*. Sometimes they do not interoperate at the required BER. Qualify in digital twin (Chapter 5) and on hardware (`mod-112`).
8. **Not documenting LPO status**. Deploying LPO without an interop run and then seeing random link flaps.

## Summary

- **Optics are ~5–10% of the all-in pod cost and ~30–50% of the fabric cost.** Small to the whole budget; large to the fabric budget.
- **Vocabulary**: line rate (400G / 800G / 1.6T), form factor (OSFP / QSFP-DD / QSFP112), reach code (SR / DR / FR / LR / ER), lane count (DR4 / DR8 / FR4 / FR8), passive vs. active vs. linear (DAC / AOC / pluggable / LPO).
- **Reach-class picking**: use the cheapest class whose reach ≥ longest planned link. DAC intra-rack; AOC in-row; DR4 inter-row; FR4 inter-building; LR4 inter-site.
- **Form factor is fixed by switch and NIC.** OSFP won the 800G battle on thermal headroom. Do not mix form factors.
- **LPO** removes the DSP for lower power / latency / cost at the price of tighter interop. Real option at 800G; default at 1.6T; qualify before deploying.
- **OCS** is a future super-spine replacement. Jupiter does it today; commercial OCS products are increasingly viable. A 2026-vintage AI pod does not require OCS; a 2028-vintage design will consider it.
- **BOM steps**: count links per tier → measure physical distance → pick optic class → count transceivers (2 per link) → add 5–10% spares → defend the total. Seven-item design-review slide.
- **Cost levers**: reduce long-cable count via floor plan; right-size above-pod oversubscription (with caveats from Chapter 1); qualify LPO at 800G.
- **On-floor discipline**: label every cable, pre-run structured cabling, enforce bend radius, separate fibre from copper, defend loss budget per link.
- **Common mistakes** are mechanical: wrong reach, mixed form factors, mixed optics, forgotten breakouts, underspecified spares, unqualified vendor mixes.
