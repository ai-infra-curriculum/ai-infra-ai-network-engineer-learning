# Rail-Optimised Fat-Tree

A plain fat-tree (Chapter 1) is correct. A **rail-optimised** fat-tree is correct *and* fast. The difference is one architectural choice — align each GPU's NIC to its own independent per-rail fabric plane so the inter-node AllReduce never needs to cross rails — and the consequence is a ~2× uplift in sustained AllReduce busbw on the same hardware budget. This chapter nails down what a rail is, how you lay out leaves and spines to materialise one rail per GPU, and exactly why NCCL benefits.

If you remember one picture from this module, remember the one in this chapter. If you remember one phrase, remember **"one rail per GPU, one leaf per rail, one spine per rail."**

Primary references:

- NVIDIA *DGX H100 SuperPOD Reference Architecture* — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/). Rail-optimised design is the recommended default.
- NVIDIA technical blog — *"Doubling all2all Performance with NCCL 2.12"* — [developer.nvidia.com/blog/doubling-all2all-performance](https://developer.nvidia.com/blog/doubling-all2all-performance-with-nvidia-collective-communication-library-2-12/) — the PXN (per-rail) traffic pattern NCCL now defaults to on rail-optimised fabrics.
- NVIDIA NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/) — rail- and topology-aware algorithm selection.

## What a "rail" actually is

In a DGX / HGX H100 server there are **8 GPUs** and (on the compute fabric) **8 NICs** — one ConnectX-7 per GPU, PCIe-paired so that each GPU's RDMA traffic prefers its sibling NIC (see `mod-102` Chapter 3 for the intra-node PCIe layout). We label the NICs `nic0..nic7` with `nicX` paired to `gpuX`.

A **rail** is the fabric plane that carries all traffic for a given NIC index. Rail 0 is "everything `nic0` on every server sends and receives". Rail 7 is the same for `nic7`. There are 8 rails in a DGX H100 fabric. On a GB200 NVL72 rack the per-GPU NIC count is still one but the per-rack GPU count is 72, so the rail idea still applies but the leaf-per-rail looks different (Chapter 3).

The design choice that makes this a *rail-optimised* fat-tree is simple:

> **Every NIC on rail `X`, across every server in the pod, plugs into the same set of leaf switches — the rail-`X` leaves — and the rail-`X` leaves only connect to the rail-`X` spines.**

There are 8 independent rail fabrics. They do not cross-connect at the leaf or spine. From rail 0's point of view, rails 1–7 do not exist. You could literally unplug every rail-1 switch and no rail-0 traffic would notice.

## Why not just a single big fabric?

A non-rail-optimised ("rail-blind" or "fully-shared") fat-tree takes the 8 NICs of a server and spreads them across the available leaves without an index-based rule — maybe round-robin, maybe by cable length, maybe by whoever installed the rack. Any GPU can still reach any other GPU, but the path involves crossing an arbitrary number of spine switches. From Chapter 1's math the bisection bandwidth is identical; the fabric is still Clos-correct. What changes is what happens on the inter-node AllReduce step.

Here is the key observation. In NCCL (`mod-105` Chapter 2), an inter-node AllReduce on `N` GPUs is implemented as a ring (or double-binary-tree) of `N` steps. On each step every GPU has one outstanding send-receive pair. **The address of the send target is chosen by NCCL's topology-aware algorithm**: it tries to keep inter-node hops short and to pair up GPUs so that each rank's traffic flows out of its "closest" NIC. In a rail-optimised fabric, "closest" is unambiguous — GPU `X` on server A always sends from NIC `X` on A, and always lands at NIC `X` on server B via the rail-`X` leaves and spines. Every inter-node transmission stays on a single rail.

In the rail-blind fabric, "closest" is a cost-model decision. Some transfers will leave via NIC 3 and arrive at NIC 5 on the peer — **crossing rails via a spine switch**. This has three consequences:

1. **Spine congestion**. All eight rails of the sender server potentially share the same spine switches, so cross-rail flows compete for spine port bandwidth with other cross-rail flows from other servers. On a 1024-GPU AllReduce you can saturate spines in ways the per-rail bisection math predicted you wouldn't.
2. **Longer paths**. A cross-rail transfer takes more hops than a within-rail one (NIC → leaf → spine → different leaf → NIC vs. the shorter NIC → leaf → spine → leaf → NIC on the right rail). More hops = more latency = lower busbw at the small-message end.
3. **Routing conflicts under adaptive routing**. On RoCE / IB fabrics with adaptive routing (`mod-107`), cross-rail flows have more valid paths than within-rail flows, which sounds good but in practice means more opportunity for ECMP hash collisions when multiple flows go cross-rail through the same spine.

The empirical result is the one NVIDIA reports in the *Doubling all2all* blog: on a rail-optimised fabric with NCCL's PXN (Per-rail Cross-Node) pattern, the inter-node AllReduce busbw sustains much closer to the per-NIC line rate than on a rail-blind fabric. The design is not subtle; the payoff is not subtle either.

## The rail-optimised wiring rule

Call the per-rail leaf set `L_0, L_1, …, L_7`. Each `L_X` is itself a set of leaf switches sized by the Chapter 1 derivation (`leaves_per_rail` of them). The wiring rule:

- **Every server has 8 downlinks.** Downlink `X` goes to any leaf in `L_X`. The specific leaf is picked so that the `N/|L_X|` servers assigned to a given `L_X` leaf share that leaf for rail `X`.
- **Each `L_X` connects only to `S_X`.** `S_X` is the spine set for rail `X`. `L_0` has zero connections to `S_1..S_7`.
- **No cross-rail leaf-to-leaf connections**. Rails are completely independent at every tier.

Draw this out on a small example. `G = 256` (one SU, 32 servers × 8 GPUs), `k = 64`:

```
Rail 0:   Server 1 nic0 ──┐     ┌── Server 17 nic0
          Server 2 nic0 ──┤     ├── Server 18 nic0
          …               │     │   …
          Server 16 nic0 ─┘     └── Server 32 nic0
                            L_0 (one 64-port leaf, 32 downlinks used)
                              │  │  …  │  ← k/2 = 32 uplinks
                            ┌─┴──┴─────┴─┐
                            │     S_0    │ (spine set for rail 0; 1 spine fits)
                            └────────────┘

(seven more identical planes for rails 1–7)
```

Every rail is its own 2-tier Clos. The eight planes are drawn in parallel. **A single 1-SU SuperPOD building block, rail-optimised, is 8 leaves + up to 8 spines.** The exact spine count per rail comes from Chapter 1's `spines_per_rail = ceil(leaves_per_rail / 2)` or the fuller "each uplink lands on a distinct spine" accounting.

### Mapping "NIC X" to the right physical port

The wiring rule assumes you know which NIC is which inside each server. The invariant (true on HGX H100 reference platforms) is:

- `/dev/mst/mt_41692_pciconf0` or equivalently the PCIe BDF of `nicX` is fixed by the baseboard design.
- NVIDIA's reference firmware and OS image produce consistent names `mlx5_0..mlx5_7`.
- `NCCL_TOPO_FILE` (see `mod-105` Chapter 3) tells NCCL which NIC is "closest" to which GPU; the OEM ships this file for DGX, and cloud operators generate it per-image.

Your cabling diagram must then obey the rule: **server port `X` cable goes to a leaf in rail-`X` set.** This is boring, mechanical, and the single most frequent on-the-floor mistake. Chapter 5 (digital-twin) exists partly to catch "server 17's nic3 is cabled to a rail-5 leaf" before the data centre's hands leave the aisle.

## Why NCCL's inter-node AllReduce benefits

NCCL's algorithm selection (`mod-105` Chapter 2) runs a cost model at communicator init time. The model takes the topology graph NCCL has built (from sysfs + `NCCL_TOPO_FILE`) and chooses, per message size, between Ring, Tree, NVLS, NVLSTree, PAT, CollNet-whatever-else. For inter-node AllReduce two sub-decisions matter:

1. **Which NIC does this rank use for this step?** On a rail-optimised fabric, NCCL binds rank `X.Y` (server `X`, local GPU `Y`) to `nicY` for every inter-node send. On a rail-blind fabric, NCCL picks the "closest" NIC per link, which may vary mid-collective — a rank might use `nic3` for the ring-step-to-left and `nic5` for ring-step-to-right.
2. **Through which path on the fabric?** NCCL does not pick the path (the fabric does that via adaptive routing or ECMP), but it does pick the *endpoint pair*. On a rail-optimised fabric every endpoint pair is on the same rail, so the fabric's path choice is confined to one plane.

The payoffs on a rail-optimised fabric:

- **The spine bandwidth per rail equals the per-rail NIC aggregate bandwidth.** All inter-node traffic for rail `X` crosses only the rail-`X` spines; no competing cross-rail flows. The theoretical bisection is cleanly matched to the achievable.
- **NCCL's cost model becomes stable.** The same algorithm pick at communicator init survives workload reruns. Rail-blind designs have been observed to flip algorithm picks across runs because the perceived "closest NIC" distance jitters.
- **PXN (Per-rail Cross-Node) is a legal optimisation.** PXN (introduced with NCCL 2.12, documented in the blog cited above) is the pattern "send cross-node over the same-rail NIC, then do an intra-node transfer over NVLink to the final-destination GPU". This requires the cross-node transfer to stay on one rail; a rail-blind fabric cannot offer the guarantee. The blog's "doubling" result is PXN enabled on rail-optimised fabric vs. the naive cross-rail pattern.
- **`NCCL_IB_HCA` honouring is deterministic.** On a rail-blind fabric, forcing `NCCL_IB_HCA=mlx5_3` means rank 7 sends out of rank 3's NIC, pointlessly crossing the PCIe root complex. On a rail-optimised fabric you simply do not override — NCCL's default is correct.

The regression case (what breaks when the design is not rail-optimised) is well documented in NCCL issues and NVIDIA support engagements: AllReduce busbw caps below the per-NIC rate even on a Chapter-1-correct 1:1 fat-tree, and the fix is always a re-cable to realise rail alignment.

## Fault domains and the rail boundary

A rail-optimised fabric also happens to produce a **clean fault domain story**. Losing a single rail — a leaf, a spine, or any cable in rail `X` — takes down GPU `X` on every server in the affected scope, but leaves rails 0 … X-1, X+1 … 7 completely intact. The user-visible behaviour:

- **If the workload uses all 8 rails per server**: the job observes 1/8 of its NICs disappear. Depending on the framework it either runs at 7/8 bandwidth or it hits an NCCL error on the affected rank. Modern NCCL versions do not fail over cross-rail — you lose the affected ranks.
- **If the workload uses a subset of rails** (some inference workloads bind to 4 NICs/server): if the lost rail is in that subset, degradation is proportional; if not, zero impact.
- **If the lost component is multiple spines on the same rail**: the per-rail bisection on that rail degrades. Workloads above the degraded threshold slow proportionally; below, no change.

Compare to the rail-blind fabric. Losing one leaf takes out some servers' some-NICs, in an index-dependent pattern that depends entirely on how the technician cabled the rack. Correlating "which jobs are affected by this failure" against "which GPUs talked through this leaf" requires knowing the full cabling history. Incident response (`mod-112`) becomes a cross-reference exercise instead of a one-line rail-identification.

**The rail boundary is the smallest fault domain in a rail-optimised fabric.** That alone — before any performance consideration — is a design-review argument for rail alignment.

## Rail alignment interacts with the intra-node fabric

One subtlety from `mod-102`: inside a DGX H100 server, the 8 GPUs sit behind 4 NVSwitch chips (NVSwitch 3), each GPU connected to all 4 NVSwitches via 18 NVLink 4 lanes. Intra-node, all GPUs are one NVLink hop from all other GPUs.

For a rail-optimised inter-node AllReduce step, the pattern is:

1. Each rank `(server X, GPU Y)` does the intra-node part of the collective over NVLink first (reduce-scatter across the 8 GPUs of the server).
2. Then each rank sends its sliced reduction over its *own* NIC `Y` to the matched `(server X+1, GPU Y)` — stays on rail `Y`.
3. Finally an intra-node AllGather over NVLink broadcasts the fully-reduced slices back.

This "ReduceScatter over NVLink → SendRecv over rail-aligned NIC → AllGather over NVLink" pattern is the actual compiled schedule NCCL emits on rail-optimised fabrics. It uses NVLink for all intra-node traffic (very high bandwidth, `mod-102`) and the rail-aligned NIC for all inter-node traffic. **Neither step crosses a rail.** PXN (above) extends this pattern by allowing a rank to send on a *different* local NIC when the collective schedule needs that, re-entering via NVLink to the sibling GPU — but this only works because the fabric guarantees that cross-rail traffic never has to leave over the IB fabric.

The implication: rail-optimised fabric design and NVLink Switch intra-node design are mutually reinforcing. Changing one changes the right answer for the other. When Chapter 3 addresses GB200 NVL72 (72 GPUs intra-"node" on a rack-scale NVLink Switch System) the rail idea still works, but the number of per-NIC rails and the leaf fan-out scale change.

## When a rail-optimised fabric is wrong

Three cases where you deviate from rail-optimised and document why:

1. **Mixed-size inference farms** with servers that have 2 or 4 NICs each, not 8, running many independent models. Here the rail boundary is wasted — you don't run large distributed AllReduces. A rail-blind fabric trades the (irrelevant) AllReduce optimisation for easier capacity planning across heterogeneous server shapes. `mod-104` Chapter 8's inference-engineer boundary is where this discussion lives.
2. **Multi-tenant clouds with isolation requirements that cross servers in non-rail-aligned ways.** If your tenant model slices servers in ways that put tenant A on GPU 0–3 of some servers and GPU 4–7 of others, you can't use rail alignment without violating isolation. `mod-110` covers the isolation design.
3. **Specific DragonFly+ / Slingshot deployments** where the vendor's fabric assumes a different topology. HPE Cray EX with Slingshot does not use rail-aligned fat-tree; it uses a DragonFly+ where the "rails" concept does not apply. Chapter 4.

Most AI training deployments avoid all three cases. For them, rail-optimised is the default and leaving it on the design doc without justification is answered with "why would you not?"

## The design-review checklist

A rail-optimised design review answers these in order:

- [ ] **How many rails?** (Usually 8 for H100/HGX, 8 for B200/HGX, variable for GB200 NVL72 — Chapter 3.)
- [ ] **Which NIC index maps to which rail?** (The `NCCL_TOPO_FILE` should already say this; write it down in the design doc too.)
- [ ] **Leaves per rail?** (Chapter 1 formula.)
- [ ] **Spines per rail?** (Chapter 1 formula.)
- [ ] **No cross-rail links at any tier?** (State this explicitly.)
- [ ] **Cabling plan: port X on every server → leaf in rail-X set?** (This is the documented floor plan.)
- [ ] **PXN enabled in the NCCL env var baseline?** (`NCCL_PXN_DISABLE=0` — default; `NCCL_P2P_PXN_LEVEL` tunable.)
- [ ] **Fault-domain documented at the rail boundary?** (Incident runbook references "rail X").
- [ ] **Topology file shipped with the system image?** (`NCCL_TOPO_FILE=/opt/nvidia/nccl/topo.xml` or similar; see `mod-105` Chapter 3.)

Nine checkboxes. Every one of them is objectively verifiable. A design review that passes this is a design review that will not surprise you three months into production.

## A worked example redux: the 1024-GPU H100 cluster as a rail-optimised pod

Taking Chapter 1's worked example (`G=1024`, `k=64`, 1:1):

- **Rails:** 8.
- **Servers:** 128.
- **Leaves per rail:** 4.
- **Spines per rail:** 2.
- **Total leaves:** 32 (split 4 × 8 = 32, one group of 4 per rail).
- **Total spines:** 16 (split 2 × 8 = 16, one group of 2 per rail).
- **Rail-0 leaf-set `L_0`:** 4 QM9700s. Each serves 32 servers' `nic0`. Each has 32 downlinks + 32 uplinks.
- **Rail-0 spine-set `S_0`:** 2 QM9700s. Each has 64 downlinks going to the 4 rail-0 leaves (32 ports used, 32 spare if the rail's uplink ceiling is not met — typical in 1 SU designs).
- **Cabling invariant:** server `s`, NIC `n` → leaf `L_n[s mod 4]` (or whatever the leaf-group's assignment function is; the point is `s`'s rail-`n` traffic lands on *some* leaf in `L_n`).

That cabling invariant plus the PXN env defaults plus a 1:1 Clos per-rail plus the `NCCL_TOPO_FILE` per-DGX is the complete design. Chapter 3 scales it up to a full SuperPOD; Chapter 4 tells you when to walk away from fat-tree entirely.

## Summary

- A **rail** is the fabric plane carrying one NIC index's traffic. For DGX H100 / HGX H100, one NIC per GPU gives 8 rails. GPU `X` on every server talks on rail `X`.
- A **rail-optimised** fat-tree aligns each rail to its own leaf set and spine set. No cross-rail links at any tier.
- The slogan: **one rail per GPU, one leaf per rail, one spine per rail.**
- Rail alignment makes NCCL's inter-node AllReduce fast because (a) every inter-node transfer stays on a single rail, (b) spines are dedicated per rail, (c) NCCL's cost model becomes stable, (d) PXN becomes a legal optimisation (sustained ~2× uplift on AllReduce busbw per NVIDIA's own reporting).
- The **fault domain** is the rail boundary — losing rail `X` takes GPU `X` out on every server but leaves the other 7 rails pristine. Incident response becomes straightforward.
- Rail alignment composes with NVLink Switch intra-node to produce the `NVLink reduce-scatter → rail-aligned NIC exchange → NVLink AllGather` AllReduce schedule.
- Rail-blind is the right call only in (1) heterogeneous inference farms, (2) tenant-isolation models that cross rails, or (3) specific vendor topologies (Slingshot DragonFly+).
- A design review passes this chapter's 9-item checklist. Half the real-world rail incidents are a cable in the wrong leaf.
