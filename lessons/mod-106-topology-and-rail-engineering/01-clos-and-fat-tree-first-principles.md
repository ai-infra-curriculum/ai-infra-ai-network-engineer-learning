# Clos and Fat-Tree First Principles

The number one question an AI network engineer is asked in a design review is "why do we need *this many* switches and *this many* optics?" The answer lives in a small handful of topology parameters — the number of GPUs you want to connect, the port count of the switches you can buy, the oversubscription ratio you can tolerate at the leaf, and the bisection bandwidth the workload demands. From those four inputs everything else — leaf count, spine count, rail count, pod size, uplink port budget, optics bill — falls out deterministically. This chapter walks you through the derivation from first principles so the final cluster drawing is auditable instead of mysterious.

The model we use is the folded three-stage **Clos network**, which in the data-center / AI vernacular is called a **fat-tree**. The two names describe the same physical object — a leaf-and-spine fabric with equal aggregate bandwidth at every level — and the literature uses them interchangeably. Chapters 2 and 3 specialise the model to AI (one rail per GPU, pod-and-SuperPOD scaling). Everything in those later chapters assumes you have the math from this chapter in your head.

Primary references:

- Charles Clos, *"A Study of Non-Blocking Switching Networks"*, Bell System Technical Journal 1953 — the original three-stage Clos result. [doi.org/10.1002/j.1538-7305.1953.tb01433.x](https://doi.org/10.1002/j.1538-7305.1953.tb01433.x).
- Charles E. Leiserson, *"Fat-Trees: Universal Networks for Hardware-Efficient Supercomputing"*, IEEE Trans. Computers 1985 — the fat-tree construction. [doi.org/10.1109/TC.1985.6312192](https://doi.org/10.1109/TC.1985.6312192).
- Al-Fares, Loukissas, Vahdat, *"A Scalable, Commodity Data Center Network Architecture"*, SIGCOMM 2008 — the k-ary fat-tree you actually build. [doi.org/10.1145/1402958.1402967](https://doi.org/10.1145/1402958.1402967).
- NVIDIA *DGX SuperPOD Reference Architecture* — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/) — the canonical AI fat-tree built in production.

## Why Clos, not a ring or a mesh?

The three-stage Clos result from 1953 is the oldest piece of math in this module. Clos proved that with the right port count at each stage, a three-stage switching network is **strictly non-blocking** — any input port can always reach any free output port without rearranging other calls in progress. The construction uses smaller crossbar switches (expensive, port-count-limited) to build an arbitrarily large non-blocking switch. For telephony this meant you could scale a central office past what one monolithic crossbar could support; for AI networking it means we can build a fabric that approximates a single giant crossbar out of today's 64-port and 128-port silicon.

The alternatives — ring, torus, hypercube, mesh, direct — have their own virtues (lower cost per node, locality-sensitive routing, fewer optics) and we will meet them in Chapter 4. For now the key point: **a Clos / fat-tree is the default because, with 1:1 oversubscription, every rank can talk to every other rank at line rate simultaneously.** That is exactly the property an AllReduce (`mod-105` Chapter 1) needs to run at full busbw, which is why the AI industry has standardised on fat-tree as the baseline.

## The vocabulary

Before the math, fix the words. Different communities use them inconsistently; the definitions below are the ones used in NVIDIA's reference docs, which is the dialect you are most likely to meet in a design review.

- **Leaf (Top-of-Rack, ToR, Edge switch).** The switch each compute host plugs directly into. In a GPU cluster, the leaves fan out downward to the GPU NICs and fan upward to the spine.
- **Spine (Aggregation, Core switch).** The switch that interconnects leaves. In a classical two-tier leaf-and-spine fabric, every leaf connects to every spine.
- **Super-spine / core.** A third tier that interconnects multiple spine groups. Needed only when a single leaf-and-spine pod runs out of ports (Chapter 3).
- **Pod.** A full leaf-and-spine building block that the SuperPOD-class cluster repeats. A pod has a fixed GPU count and a known number of uplinks to the super-spine tier.
- **Rail.** One of the (usually 8) independent fabric planes in an AI fat-tree. GPU #0 of every server is on rail 0; GPU #1 on rail 1; and so on. Each rail has its own leaf, spine, and (if present) super-spine. Chapter 2 is entirely about rails.
- **Uplink / downlink.** Relative to the leaf: downlinks are the ports facing compute; uplinks are the ports facing the spine. Spine switches typically have no uplinks in a two-tier fabric (all ports face downward to leaves).
- **Radix.** A switch's port count. A 64-port 400 Gb/s switch has radix 64. The whole scaling story is a function of switch radix.
- **Oversubscription ratio.** The ratio of total downlink bandwidth to total uplink bandwidth at a leaf. 1:1 means equal: no oversubscription, strictly non-blocking in the Clos sense. 2:1 means twice as much downlink as uplink — the fabric is under-provisioned above the leaf by a factor of two.
- **Taper.** A synonym for oversubscription; a "tapered" fat-tree is oversubscribed.
- **Bisection bandwidth.** The minimum aggregate bandwidth across any cut that divides the hosts into two halves of equal size. A 1:1 fat-tree's bisection equals half the total NIC bandwidth; an oversubscribed one is correspondingly less.
- **Blocking / non-blocking.** A fabric is non-blocking when any permutation of host-to-host connections can run simultaneously at full line rate. A 1:1 fat-tree is **rearrangeably** non-blocking (requires a routing choice that may need to be rearranged if a new flow arrives). Strict non-blocking is stronger and rare in practice.

If you remember one sentence from this list: **radix determines leaf fan-out; oversubscription determines spine fan-out; the product determines how many GPUs fit under one pod before you need a super-spine.**

## The Al-Fares k-ary fat-tree, formally

The construction every data-center fabric descends from is the k-ary fat-tree in Al-Fares 2008. Fix an even integer `k` — the radix of every switch in the fabric. Then the fabric is structured as follows:

- **Core layer** (we'll call it the spine): `(k/2)^2` switches total.
- **Pods**: `k` pods. Each pod has `k/2` aggregation (spine-of-pod) + `k/2` edge (leaf) switches.
- **Within a pod**: the `k/2` edge switches are fully connected to the `k/2` aggregation switches (Clos substructure).
- **Between pods**: each aggregation switch connects to `k/2` core switches; the assignment is such that every pod reaches every core switch.
- **Hosts**: each edge switch has `k/2` downlinks to hosts; total host count = `k^3 / 4`.

For `k = 48` this is 27,648 hosts on a single fabric. For `k = 64` (the current NVIDIA Quantum-2 radix) this is 65,536 hosts. For `k = 128` (the NVIDIA Quantum-X800 radix for 800G NDR-successor) it is 524,288 hosts. You see why Clos scales: the radix enters the host count cubically.

Three warnings about the formula:

1. It assumes **radix is uniform across tiers**. Modern designs mix radices (an 800G spine over a 400G leaf layer, or a higher-radix core over leaves split for different purposes). The real math is "sum of port fan-outs" not "`k^3/4`".
2. It assumes **1:1 oversubscription**. If you accept 2:1 oversubscription you double the hosts per leaf at the cost of halving above-leaf bandwidth; `k^3/4` becomes `k^3/2`.
3. It counts **hosts**, not **GPUs**. For AI, hosts have 8 GPUs each and the rail-optimised design (Chapter 2) replaces one `k`-fabric with `8` separate fabrics each carrying one rail. Different math per rail, and you compose eight of them.

## The three numbers you must compute

For any AI cluster design, the three numbers an architect expects you to produce — and defend — are:

1. **Leaf count per rail** (and the rail count — in AI, almost always 8).
2. **Spine count per rail** (and super-spine count if the design goes to three tiers).
3. **Bisection bandwidth**, usually quoted in Tb/s and as a ratio to full NIC bandwidth.

The derivation is mechanical once you know the inputs:

### Inputs you collect before the math

- `G` — target GPU count (e.g., 1024, 2048, 4096, 16384).
- `g` — GPUs per server (8 for DGX/HGX H100/B100; 72 for GB200 NVL72, where one scale-out port fronts the whole NVL72 rack via a different cabling design — see `mod-102` for the intra-node fabric).
- `b_gpu` — per-GPU NIC bandwidth (400 Gb/s on H100 CX-7; 800 Gb/s on B200 CX-8; 200 Gb/s on A100 CX-6 NDR-upgradable).
- `k` — switch radix on the compute fabric (64 for QM9700/QM9790 Quantum-2; 144 for Quantum-X800 Q3200-RA; see vendor datasheets).
- `OS` — target oversubscription ratio (1:1 for strict AI designs; 2:1 or 3:1 only for cost-sensitive mixed workloads).

### Step 1: Rail count

Almost always `R = g`, one rail per GPU. For an 8-GPU DGX server, `R = 8`. Rail count determines how many parallel per-rail fabrics you build. For the rest of the derivation we compute *per rail* and compose at the end.

### Step 2: Servers and NICs per rail

Each server contributes one NIC to each rail. Let `N = G / g` be the number of servers.

Per rail there are `N` NICs — one per server per rail.

### Step 3: Leaf count per rail

Each rail has its own leaf switches. If every leaf is a `k`-port switch running 1:1 oversubscription, the leaf dedicates `k/2` ports down (to NICs) and `k/2` ports up (to the spine). So each leaf hosts `k/2` NICs on that rail.

```
leaves_per_rail = ceil(N / (k/2))
```

For `G = 1024`, `g = 8`, `k = 64`: `N = 128` servers; `leaves_per_rail = ceil(128 / 32) = 4`. Total leaves across all 8 rails = `32` switches.

### Step 4: Spine count per rail

If every leaf per rail has `k/2` uplinks and must connect to *every* spine (so no leaf is isolated from any part of the fabric), then the number of spines per rail is at most `k/2`:

```
spines_per_rail = ceil((leaves_per_rail × k/2) / k)
                = ceil(leaves_per_rail / 2)
```

Equivalently: each spine switch has `k` ports, and each leaf consumes 1 port per spine. So `spines_per_rail × k ≥ leaves_per_rail × (k/2)`, giving the formula above.

A simpler rule of thumb used in NVIDIA reference architectures: **the number of spines per rail equals the number of uplinks per leaf**, because every uplink from every leaf lands on a distinct spine. For a 64-port leaf with 32 uplinks, that is 32 spines per rail — but this only applies if every leaf is fully populated, which it usually is not. The ceiling formula above is the correct answer when leaves are sparse.

### Step 5: Total switch count

```
total_leaves = R × leaves_per_rail
total_spines = R × spines_per_rail
```

### Step 6: Bisection bandwidth

For 1:1 oversubscription, bisection bandwidth equals half the total NIC bandwidth:

```
BW_bisection = (G × b_gpu) / 2
```

For 1024 H100 GPUs at 400 Gb/s: `(1024 × 400 Gb/s) / 2 = 204.8 Tb/s` bisection. That's the headline number you'll see quoted in press releases. For an oversubscribed fat-tree:

```
BW_bisection = (G × b_gpu) / (2 × OS)
```

A 2:1 oversubscribed cluster of the same size has 102.4 Tb/s bisection — half.

### Step 7: Cabling and optics budget

Every leaf uplink is an optical link. For a 1:1 fabric with `k/2` uplinks per leaf:

```
optics_count ≈ 2 × R × leaves_per_rail × (k/2) + R × spines_per_rail × 0
            = R × leaves_per_rail × k
```

The factor of 2 is because each link has two transceivers (one at each end). Downlink optics add another `G` transceivers at the GPU end plus `G` at the leaf end. In a three-tier (pod + super-spine) design, add the spine-to-super-spine tier similarly.

Fibre length budgets (and therefore DAC vs. AOC vs. DR / FR / LR optics selection) depend on the physical floor plan. Chapter 6 is the full treatment.

## A worked example: 1024-GPU H100 cluster on Quantum-2

Let's run the derivation for a concrete, textbook-common cluster.

- `G` = 1024 H100 GPUs
- `g` = 8 (DGX H100 / HGX H100 server)
- `b_gpu` = 400 Gb/s (ConnectX-7 NDR)
- `k` = 64 (QM9700 Quantum-2 switch)
- `OS` = 1:1

Working through:

| Step | Variable | Formula | Value |
|---|---|---|---|
| 1 | `R` | `g` | 8 rails |
| 2 | `N` | `G / g` | 128 servers |
| 3 | `leaves_per_rail` | `ceil(N / (k/2))` | `ceil(128/32)` = **4** |
| 4 | `spines_per_rail` | `ceil(leaves_per_rail / 2)` | `ceil(4/2)` = **2** |
| 5 | `total_leaves` | `R × leaves_per_rail` | **32** QM9700 leaves |
| 5 | `total_spines` | `R × spines_per_rail` | **16** QM9700 spines |
| 6 | `BW_bisection` | `G × b_gpu / 2` | **204.8 Tb/s** |
| 7 | per-rail uplinks | `leaves_per_rail × k/2` | 4 × 32 = 128 400G links per rail |
| 7 | total uplinks | `R × 128` | 1024 400G uplinks across rails |
| 7 | optics (uplinks only, both ends) | `2 × 1024` | **2048** 400G transceivers for uplinks |

Add 1024 NIC-to-leaf optics (both ends = 2048) for the downlink side. In practice short NIC-to-leaf runs use DAC or AOC (Chapter 6); optical modules are only required for the inter-switch tier. So the pluggable optics bill for this cluster is roughly `2048` 400G modules plus a stock of DAC/AOC for the in-rack portion.

You can sanity-check the switch bill: NVIDIA's DGX SuperPOD reference architecture for a 1024-GPU H100 pod (4× SU, one SU = 256 GPUs) calls for **32 compute leaves + 16 compute spines**, which matches the derivation. The optics count will differ depending on whether NDR-DR4 or NDR 2×400G splitter cables are used (Chapter 6).

## Oversubscription — when, and only when

The temptation of oversubscription is always "halve the above-leaf infrastructure, double the hosts per pod." For AI the answer is almost always **no**: the AllReduce / AllGather pattern makes every rank talk to every other rank in the same wall-clock window, which means above-leaf bandwidth is the bottleneck, not the headroom. An oversubscribed AI fabric runs at `1/OS` of the AllReduce busbw ceiling.

There are two defensible exceptions:

1. **Storage-and-management traffic planes** (separate from the compute fabric) often run at 2:1 or 3:1 because the workload is bursty and sum-rate-limited, not aggregate-permutation-limited. `mod-108` covers the storage fabric specifically.
2. **Cost-constrained general-purpose GPU clusters** with heterogeneous workloads (some training, some inference, some data processing) sometimes accept 2:1 on the compute fabric too — Meta's RSW/CSW design in some generations has used non-1:1 ratios. The tradeoff is explicit: you lose AllReduce busbw at the top end for lower cost per GPU.

For the designs this track trains you to build — single-pod AI training clusters up to ~32k GPUs — **assume 1:1 unless you have a documented exception**. Writing "1:1, AllReduce-dominant" at the top of your design doc kills 80 % of the "could we save money by oversubscribing?" conversation before it starts.

## Bisection bandwidth vs. busbw

An easy confusion: bisection bandwidth is a *fabric* number; busbw is a *collective* number (`mod-105` Chapter 2). They are related but not the same:

- Bisection bandwidth measures the fabric's capacity across a worst-case cut.
- Busbw (bus bandwidth) measures the throughput the collective achieves, normalised against the theoretical bus speed. An AllReduce busbw of 400 GB/s per GPU on a 400 Gb/s NIC fabric is near-optimal.

A 1:1 fat-tree with bisection of `(G × b_gpu)/2` can — in principle — run an N-rank AllReduce at up to `b_gpu × (N-1)/N` per rank (ring-AllReduce), approaching the per-NIC rate as N grows. The bisection is the *upper bound* on bus bandwidth; oversubscription lowers the ceiling proportionally.

If you want one rule of thumb for a design review: **if bisection ≥ aggregate NIC bandwidth / 2, the fabric is not the bottleneck; if less, the fabric caps the collective proportionally.**

## The DGX SuperPOD reference numbers

NVIDIA publishes a *DGX H100 SuperPOD Reference Architecture* document that is the industry's shared baseline. It specifies, for a **Scalable Unit** of 32 DGX H100 servers:

- 32 servers × 8 H100 GPUs = 256 GPUs per SU.
- 8 compute rails; 8 compute leaves per SU (one per rail); 4 compute spines per SU in the 1 SU reference — but the full SuperPOD aggregates up to multiple SUs behind a common spine group.
- Separate storage network and management network planes.
- ConnectX-7 NDR 400 Gb/s per GPU; Quantum-2 QM9700 64-port switches.

Full SuperPOD reference sizes:

- **1 SU** — 256 GPUs.
- **4 SU** — 1024 GPUs (a very common pod size, matching the worked example above).
- **8 SU** — 2048 GPUs.
- **Full H100 SuperPOD** (16 SU in one network) — up to 4096 GPUs in a reference architecture; NVIDIA has publicly described deployments beyond this via multiple SuperPODs stitched via a super-spine.

The exact leaf/spine counts at each tier are tabulated in the reference-architecture PDF; this chapter's math reproduces them from first principles. Treat the reference architecture as **evidence that your math is correct**, not as a magic recipe — different vendor, different radix, different per-NIC bandwidth, and you re-derive.

For the Blackwell generation and beyond, NVIDIA's *GB200 NVL72 Reference Architecture* changes the scale-out math because the node is now 72 GPUs behind an NVLink Switch rather than 8 GPUs behind NVLink. Scale-out NICs still exist (one per GPU, 800 Gb/s with ConnectX-8), and the rail model still applies, but the per-rail NIC count per rack is now 72 rather than 8. Chapter 3 pulls those numbers into the pod / SuperPOD view.

## Common derivation mistakes

1. **Counting ports twice.** A link consumes one port on each end — so a 128-link fabric needs 128 ports on the leaf side *and* 128 ports on the spine side. Easy to miscount in a hurry.
2. **Mixing radix and bandwidth.** A 64-port 400G switch has 25.6 Tb/s of switching capacity; a 32-port 800G switch has the same capacity but half the fan-out. Scaling math is in terms of *ports*, not Tb/s.
3. **Confusing "per rail" with "total".** Your leaf-and-spine drawing is per-rail; the total hardware is 8× that drawing. Always label your diagrams with the rail.
4. **Ignoring reserved ports.** Switches usually dedicate 1–2 ports for management, QSFP breakouts, or spare. Don't plan to use 64 of 64 ports on a 64-port switch in a reference architecture — your BOM will come up short.
5. **Forgetting the UFM / management server.** In an IB fabric you need at least one management node per subnet (`mod-103`). It consumes one NIC-worth of ports per rail it is on, and reduces your usable GPU count. The "127 DGX" — not 128 — detail in the SuperPOD reference comes from leaving slot 128 for UFM.
6. **Forgetting cabling length budget.** 100m limits on OM4 multimode fibre, 30m on passive copper DAC. A pod that fits logically but needs 150m runs will force a different optics class. Chapter 6.

## The hand-wave to avoid

A frequent anti-pattern in design reviews is "we picked a fat-tree because it scales." That sentence is *why the industry defaulted to fat-tree in general*, not *why this particular topology is right for this particular workload*. A credible design reads:

> "For `G` = 1024 H100 GPUs, 1:1 oversubscription, Quantum-2 radix 64, the derivation gives 32 leaves and 16 spines per rail × 8 rails. Bisection is 204.8 Tb/s — matches full NIC bandwidth / 2. This supports the target AllReduce busbw of 380 GB/s per GPU at the largest message size on the reference workload (nccl-tests sweep attached). The alternative DragonFly+ design (Chapter 4) was considered and rejected because the workload's AllReduce dominates and DragonFly+'s locality advantage does not apply."

Every number is defended, every alternative is mentioned, every assumption is documented. That is the quality bar the rest of this module trains you to meet.

## Summary

- A **Clos / fat-tree** is the default topology for AI because, at 1:1 oversubscription, it is rearrangeably non-blocking — every GPU can talk to every other GPU at line rate simultaneously, which matches the AllReduce pattern.
- The three numbers to produce for any design: **leaf count per rail, spine count per rail, bisection bandwidth**. All three derive mechanically from `G`, `g`, `b_gpu`, `k`, `OS`.
- For a `G = 1024`, `k = 64`, 1:1 H100 cluster: 4 leaves + 2 spines per rail × 8 rails = 32 leaves + 16 spines; bisection 204.8 Tb/s. Matches the DGX SuperPOD 4-SU reference.
- **Oversubscription is almost always wrong for the compute fabric in AI.** 1:1 is the default; document explicitly if you deviate.
- **Bisection bandwidth caps collective throughput** — if bisection ≥ aggregate NIC bandwidth / 2, the fabric is not the bottleneck.
- The DGX SuperPOD reference numbers are **evidence that your derivation is correct**, not a recipe — different radix / bandwidth / scale and you re-derive.
- The six common mistakes: counting ports twice, mixing radix with bandwidth, per-rail vs. total, forgetting reserved ports, forgetting the UFM slot, forgetting cable-length budgets.
- A credible design-review answer **states inputs, cites the formula, defends the oversubscription choice, and names the alternative that was considered and rejected**.
