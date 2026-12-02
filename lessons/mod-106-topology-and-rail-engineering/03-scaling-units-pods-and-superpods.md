# Scaling Units, Pods, and SuperPODs

Chapter 1 gave you the per-rail Clos math. Chapter 2 placed one rail per GPU. This chapter composes those building blocks into the repeatable units that fill a data-hall — the **Scalable Unit (SU)**, the **pod**, and the **SuperPOD** — and shows you where the third tier (a super-spine or core layer) has to appear. By the end you should be able to look at a published reference architecture — DGX H100 SuperPOD, Spectrum-X Cloud, GB200 NVL72 SuperPOD — and read the numbers the way you would read a cookbook: "that's the SU, that's the pod, and that's where they hid the super-spine."

Primary references:

- NVIDIA *DGX H100 SuperPOD Reference Architecture* — [docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-h100](https://docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-h100/latest/index.html). The 32-node Scalable Unit and the four-SU pod.
- NVIDIA *Spectrum-X Networking Platform* — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/) and the Spectrum-X Reference Architectures on [docs.nvidia.com](https://docs.nvidia.com/).
- NVIDIA *GB200 NVL72* overview — [nvidia.com/en-us/data-center/gb200-nvl72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/) and the GB200 SuperPOD reference architecture.
- NVIDIA Quantum-2 switch family — [nvidia.com/en-us/networking/infiniband-switching](https://www.nvidia.com/en-us/networking/infiniband-switching/). QM9700 / QM9790 64-port NDR 400G.
- NVIDIA Quantum-X800 switch family — [nvidia.com/en-us/networking/quantum-x800](https://www.nvidia.com/en-us/networking/quantum-x800/). Q3200 / Q3400 144-port XDR 800G.

## The three unit sizes you need

Nearly every production design uses three layers of granularity. Fix the names in your head; different vendors use slightly different words but the structure is the same.

- **Scalable Unit (SU).** The smallest repeatable block. Fixed GPU count, fixed leaf count per rail, a self-contained set of rack layouts and cable bundles. For DGX H100 the SU is **32 nodes = 256 GPUs**. For GB200 NVL72, one rack *is* the SU-equivalent (72 GPUs); scale-out multiplies racks.
- **Pod.** One or more SUs sharing a spine group. The pod is the biggest thing a single leaf-and-spine (two-tier) Clos can serve. For DGX H100 the reference pod is **4 SU = 1024 GPUs** served by one shared spine group per rail. Some references call this a "SuperPOD"; others reserve SuperPOD for multi-pod.
- **SuperPOD.** One or more pods sharing a super-spine (core) layer. This is where the third tier appears — when a two-tier fabric runs out of leaf-to-spine ports. The *DGX H100 SuperPOD reference* has **4–16 SU** served by a three-tier fabric with per-rail super-spine. Deployments beyond this (NVIDIA's EOS supercomputer, Microsoft Azure's GPU clusters, Meta's internal training clusters) stitch several SuperPODs via external multi-site routing — outside this module's scope.

Boundaries are vendor-specific but the ratio holds: **one SU ≈ 256 GPUs; pod ≈ 1k GPUs; SuperPOD ≈ 4k–16k GPUs**. When somebody says "we're building a 16-pod cluster" interpret that as four digits of GPUs on a three-tier fabric.

## The two-tier ceiling

Why do two-tier (leaf + spine) fabrics stop scaling at some point and need a third tier? The arithmetic is the same radix-limit from Chapter 1.

At 1:1 oversubscription, each `k`-port leaf has `k/2` ports down to servers and `k/2` ports up to spines. Each `k`-port spine has `k` ports total — all facing down to leaves, in a two-tier design. So the maximum number of leaves per rail a spine group can serve is `k` (one port per leaf per spine), and the maximum number of servers per rail per pod is `k × (k/2) = k²/2`.

For `k = 64` (Quantum-2): `64²/2 = 2048` servers per rail per pod, i.e., **2048 GPUs on rail X in a two-tier fabric**. Since every server has 8 rails and the rails are independent, a single pod can serve up to `2048` servers × `8` rails = but each server is counted once because `2048` is the server count. So a two-tier Quantum-2 pod maxes out at **2048 servers × 8 GPUs = 16,384 GPUs** on paper — assuming every leaf-spine port is lit. In practice rack layout, cable lengths, and the need for spare ports push the realistic pod size down. NVIDIA's reference caps the two-tier DGX H100 pod at **4 SU = 1024 GPUs**.

For `k = 144` (Quantum-X800): `144²/2 = 10,368` servers per rail per pod; the realistic reference cap is far higher. 800G-generation designs push the two-tier pod to tens of thousands of GPUs before needing a super-spine.

This is why **pod size roughly doubles every generation**: when `k` doubles, `k²/2` quadruples, and the two-tier ceiling quadruples. The three-tier super-spine comes in only for multi-pod clusters.

## Building the DGX H100 SU

The Scalable Unit for the DGX H100 SuperPOD reference, concretely:

- **32 DGX H100 servers** = 256 H100 GPUs. Each server has 8 CX-7 NICs (400 Gb/s each) on the compute fabric, plus 2 CX-7s on the storage/management fabric.
- **8 compute rails**, aligned with the 8 CX-7 compute NICs per server.
- **8 compute leaves** per SU — one QM9700 per rail. Each leaf has 32 downlinks (one from every server's `nicX`) and 32 uplinks (to spines).
- **Storage network** uses separate leaves on the same QM9700 silicon (or a separate switch class).
- **Compute spines**: shared *across* SUs in the pod — the pod has its own spine group, not per-SU.
- **UFM (subnet manager) nodes** — usually dual-homed on the compute fabric and separately on the management network.

The SU boundary is a packaging and cabling boundary, not a topological one: within the SU, all 32 servers' `nic0`s converge on *one* leaf switch, so the SU is really "32 servers + 8 leaves + rack power + cable harness". Rolling out a cluster is adding SUs.

## Building the 4-SU pod

A reference four-SU pod has:

- **4 × 32 = 128 servers = 1024 GPUs** — matches Chapter 1's worked example.
- **4 × 8 = 32 compute leaves** — `leaves_per_rail = 4`.
- **Compute spines**: `spines_per_rail = 2`; 2 × 8 rails = **16 compute spines**.
- **Full-wiring**: each leaf uses its 32 uplinks to 2 spines (16 uplinks per spine per leaf when each leaf has 2 spines in rail), lighting all 64 ports on every spine (4 leaves × 16 uplinks = 64 downlinks per spine).
- **Bisection**: `(1024 × 400 Gb/s) / 2 = 204.8 Tb/s` per Chapter 1.

The 4-SU pod is a very common milestone in cluster build-outs: it delivers a kilo-GPU cluster without needing a super-spine, uses only Quantum-2 silicon, and fits in a single modest data hall. NVIDIA, Microsoft, Oracle, and several specialty AI clouds have published cluster designs at this size.

## When you need a super-spine

A **super-spine** (third-tier / core) appears when you want more than one pod to be able to allreduce *as if they were one pod*. Two situations force it:

1. **You've run out of leaf uplinks.** When the pod's leaves have `k/2` uplinks and all go to one spine group, you can't connect more leaves to that spine group without exceeding its radix — specifically, the spine group can only connect to `k` leaves (as derived above). Beyond that, add more pods and use a super-spine to join them.
2. **You want to keep the fault domain small per pod** while still allowing large jobs to span pods. A super-spine over several moderately-sized pods gives you both fine-grained blast-radius isolation and a path for an 8k-GPU job if one comes along.

The super-spine is **per-rail** — same rule as before, rails do not cross. A rail-`X` super-spine switch connects only to rail-`X` spines in each pod. This preserves the "a lost rail is a clean 1/8 degradation" property from Chapter 2.

### Super-spine radix math

Let `P` be the number of pods, `S` the number of spines per rail per pod (`spines_per_rail` from Chapter 1). Each pod-spine needs `k/2` uplinks to the super-spine (same 1:1 ratio as leaf-spine). Each super-spine port lands on exactly one pod-spine port, so the super-spine count per rail is:

```
superspines_per_rail = ceil( (P × S × (k/2)) / k )
                     = ceil( P × S / 2 )
```

For the DGX H100 SuperPOD *reference architecture* with 16 SU (4 pods × 4 SU each; `P=4`, `S=2`):

```
superspines_per_rail = ceil(4 × 2 / 2) = 4 super-spines per rail
total super-spines   = 4 × 8 rails     = 32 super-spine QM9700s
```

The total QM9700 count for the 16-SU SuperPOD:

| Tier | Per rail | × rails | Total |
|---|---|---|---|
| Compute leaves | 4 × 4 = 16 | 8 | 128 |
| Compute spines | 2 × 4 = 8 | 8 | 64 |
| Super-spines | 4 | 8 | 32 |
| **Total compute fabric** | | | **224** QM9700 switches |

Plus storage/management switches and UFM/monitoring nodes. The compute fabric alone is a 224-switch build.

### Three-tier bisection

A full 1:1 three-tier fabric has bisection equal to half the aggregate NIC bandwidth, same as the two-tier case:

```
BW_bisection = (G × b_gpu) / 2
```

For 4096 H100s at 400 Gb/s: `(4096 × 400 Gb/s) / 2 = 819.2 Tb/s`. The super-spine does not reduce bisection — if it did, you'd be oversubscribing somewhere, which shows up as a smaller-than-expected number.

## Spectrum-X Cloud: the Ethernet reference

NVIDIA's *Spectrum-X* is the Ethernet counterpart to the IB SuperPOD — same rail-optimised fat-tree, but implemented on Spectrum switches (Spectrum-4 / Spectrum-5 class) with RoCEv2, SONiC/Cumulus-Linux NOS, and a BlueField / SuperNIC-based end-host stack. The *Spectrum-X Networking Platform* and its reference architectures are published on [docs.nvidia.com](https://docs.nvidia.com/). The GPU, NIC, rail-count, and per-rail Clos math are identical to the IB SuperPOD; only the switch silicon and the control-plane protocols change.

Representative Spectrum-X reference pod (from NVIDIA's published designs):

- Compute fabric built on **Spectrum-4** switches (SN5600 class; 51.2 Tb/s silicon; 64 × 800 Gb/s or 128 × 400 Gb/s OSFP depending on port split).
- NICs: **BlueField-3 SuperNIC** or **ConnectX-7 / CX-8**.
- Rail-optimised fat-tree. Per-rail leaves, per-rail spines, same bisection math.
- Adaptive routing and per-packet load balancing are done in the switch (`mod-107`).

The exact leaf/spine counts match Chapter 1's derivation; the difference from IB is in the data-plane protocol (`mod-104`) and the NOS (SONiC / Cumulus vs. NVIDIA's IB firmware with OpenSM/UFM).

## GB200 NVL72: when the node is a rack

Blackwell generation GB200 NVL72 changes the SU math because the server concept is replaced by the **rack**. One NVL72 rack:

- **18 compute trays** (each with 2 × GB200 Grace-Blackwell Superchip modules).
- **2 × GB200 Superchip per tray × 18 trays = 36 Superchips × 2 B200 GPUs per Superchip = 72 B200 GPUs per rack**.
- **1 NVLink Switch System per rack** — 9 NVLink Switch Tray units provide a non-blocking NVLink 5 fabric across all 72 GPUs intra-rack. `mod-102` Chapter 4 covers NVL72 intra-rack in depth.
- **Scale-out NICs**: 1 × 800 Gb/s ConnectX-8 or BlueField-3 Supernic per GPU in the compute fabric (72 compute NICs per rack).

The rail-optimised design still applies — one rail per GPU — but now one rack contributes 72 NICs per rail across the pod, not 8. The SU in the GB200 reference architecture is typically **8 racks = 576 GPUs**. The pod composition and super-spine math follow Chapter 1 with `g = 72` and `b_gpu = 800 Gb/s`.

Two consequences:

1. **Per-rail leaf counts shrink** (relative to GPU count) because each leaf now serves several rack-worth of a single NIC index. A Quantum-X800 leaf with 144 ports at 800 Gb/s has 72 downlinks at 1:1 — exactly one rack-worth of a single rail's NICs.
2. **The rail count stays at the number of GPUs *per logical node***, where "node" is now a rack. If the scale-out topology treats one rack as one node (because NVLink Switch handles intra-rack), the rails number in the tens. If the topology treats each tray or each GPU as a node, you re-derive.

NVIDIA's reference documentation canonicalises one treatment; vendor-specific deployments (Oracle, CoreWeave, et al.) may differ. The formula in Chapter 1 and the alignment rule in Chapter 2 both still apply; only `g` and `b_gpu` change.

## Pods, availability zones, and incident response

When a cluster is rolled out as repeated pods on a shared super-spine, the pods become natural **availability zones** from an incident-response perspective:

- **Blast radius**. A spine switch loss affects one pod; a super-spine loss affects the fraction of inter-pod traffic flowing through it. Draining one pod for maintenance is routine; draining a super-spine requires care.
- **Workload sizing**. Jobs up to pod-size (1k GPUs in the H100 reference) stay within a pod and never touch super-spine. Jobs 1k–4k go cross-pod. The scheduler's placement policy (`mod-111`) should prefer intra-pod when possible.
- **Maintenance windows**. Rolling firmware upgrades of spine switches can be done pod-by-pod. Super-spine upgrades either need a full-cluster drain or a careful N-1 plan.

The pod-boundary shows up again in `mod-109` (observability dashboards grouped by pod) and `mod-112` (incident response treating one pod as one on-call unit).

## Reading a published reference architecture

Final skill: when NVIDIA / Supermicro / Dell / Lenovo publishes a reference architecture, extract the topology in under 15 minutes. The headers you look for:

1. **Server generation and NIC speed.** DGX H100 = 400 Gb/s × 8; DGX B200 HGX = 800 Gb/s × 8; GB200 NVL72 = 800 Gb/s × 72 per rack. Determines `g` and `b_gpu`.
2. **Switch choice.** Quantum-2 (NDR 400G, radix 64); Quantum-X800 (XDR 800G, radix 144); Spectrum-4 (800G variants depending on port split); Spectrum-5 (next-gen). Determines `k`.
3. **SU size.** Usually the first table in the document. Gives you the SU GPU count and leaf count.
4. **Pod size and tiering.** Does the reference show a two-tier or three-tier fabric? If three-tier, how many pods per super-spine? Determines whether you're reading a pod or a SuperPOD reference.
5. **Rail diagram.** Every credible AI reference architecture has a "one rail shown; seven more identical" diagram. If it doesn't, read suspiciously.
6. **Oversubscription ratio.** Should be 1:1 on the compute fabric. If it's not, there should be a paragraph explaining why.
7. **Cable-length budgets.** Usually in an appendix. Tells you optics class (Chapter 6).

Doing this on an unfamiliar vendor's design is the exercise at the end of this chapter (Exercise 03 compares Fat-Tree to DragonFly+ and Slingshot).

## Limits of this module

Writing explicit boundaries, because they come up every design review:

- **Single pod → explicit in this module.** You own the derivation and the wiring plan.
- **Up to the reference SuperPOD (16 SU) → explicit in this module.** Chapter 1's math scales to 4096 GPUs on a three-tier fabric without new ideas.
- **Multi-SuperPOD (team-of-teams, 32k+ GPUs) → Chapter 7 boundary, owned by `ai-infra-architect`.** Cross-site routing, inter-SuperPOD peering, multi-region fabric layout belong one level up. This module stops at the SuperPOD boundary.

Chapter 7 writes that handoff explicitly.

## Summary

- The three unit sizes: **SU (256 GPUs for H100), pod (~1k), SuperPOD (~4–16k)**. Vendor words vary; the ratios are stable.
- **Pod cap** at two tiers is `k² / 2` GPUs per rail per pod, modulo rack / cabling realism. 1024 GPUs is the common H100 pod cap; 800G generation pushes this to tens of thousands.
- **Super-spine** is the third tier added when a pod runs out of spine radix or when multi-pod isolation is desired. Per-rail, same rule — rails never cross.
- `superspines_per_rail = ceil(P × S / 2)` where `P` is pods and `S` is spines per rail per pod. 16-SU DGX H100 SuperPOD = 32 super-spines across 8 rails + 64 spines + 128 leaves = **224 QM9700s in the compute fabric**.
- **Spectrum-X Cloud** is the Ethernet counterpart: same rail-optimised Clos math, Spectrum-4/5 silicon, RoCEv2 data plane, SONiC/Cumulus control plane. `mod-104` is the protocol side.
- **GB200 NVL72** changes the SU math: `g = 72`, `b_gpu = 800 Gb/s`, but the Chapter 1 formula and the Chapter 2 rail alignment still hold. One NVL72 rack ≈ one "node" from a scale-out perspective.
- **Pods become availability zones** — the blast-radius / maintenance / workload-placement boundary is at the pod, not the server.
- **Reading a reference architecture** — server + NIC, switch, SU, pod/SuperPOD tiering, rail diagram, 1:1 declaration, cable budget — is the 7-item checklist.
- **This module's scope ends at the SuperPOD boundary.** Multi-SuperPOD / team-of-teams fabric design belongs to `ai-infra-architect` — Chapter 7.
