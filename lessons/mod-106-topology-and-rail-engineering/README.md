# mod-106-topology-and-rail-engineering: Topology Engineering: Fat-Tree, Rail-Optimised, DragonFly+, Slingshot

**Estimated effort:** 14 hours

Topology is where a bag of GPUs becomes a cluster. Chapters 1–3 nail down the fat-tree math — Clos first principles, rail-optimised design, and the SU / pod / SuperPOD scaling framework — so you can derive leaf and spine counts, bisection bandwidth, and optics bills for any target cluster size. Chapter 4 puts the fat-tree choice in context against DragonFly+, HPE Cray Slingshot, Google Jupiter + OCS, and Meta's rail-switched Ethernet — the alternative topology families you need to recognise and compare in a vendor review. Chapter 5 is the digital-twin workflow that certifies a topology pre-deploy. Chapter 6 is the optics and cabling BOM behind every drawing. Chapter 7 writes the explicit boundary with the `ai-infra-architect` role — this module owns one pod / one SuperPOD; multi-SuperPOD and multi-region live one level up.

## Learning objectives

- Compute topology parameters for a target cluster — Clos / fat-tree k-ary tree, oversubscription ratio, bisection bandwidth, taper, rail count, pod size, uplink port counts, OSFP port budgets, and the implied cabling and optics bill — from first principles and from the DGX SuperPOD and Spectrum-X Cloud reference numbers
- Engineer a rail-optimised fat-tree — one rail per GPU, one leaf per rail, one spine per rail — and reason about why NCCL's inter-node allreduce benefits
- Compare the fat-tree choice to DragonFly+ (Shpiner et al.), HPE Cray Slingshot, Google Jupiter / Aquila, and Meta's rail-switched Ethernet fabric; reason about the trade-off between cost, bisection bandwidth, locality, and fault-domain shape
- Validate a topology pre-deployment with a digital-twin — NVIDIA Air for Ethernet, Containerlab for FRR / SONiC / Cumulus labs, Mellanox SX-Simulator for IB — and catch cabling / addressing / routing mistakes before the optics arrive
- Reason about optics and cabling — 400G / 800G / 1.6T, OSFP, QSFP-DD, DR8 / FR8 / SR8 / DR4+, DAC / AOC distances, splittable ports, LPO (linear-drive pluggable optics), optical circuit switching perspectives — at enough depth to answer 'why does this cluster cost that much'
- Cite the boundary to `ai-infra-architect` (level 40) — this module owns topology design for one AI pod / cluster; team-of-teams and multi-region fabric architecture is linked out

## Chapters

1. [Clos and Fat-Tree First Principles](01-clos-and-fat-tree-first-principles.md) — Clos / fat-tree math, radix, oversubscription, bisection bandwidth, the three numbers you must compute, worked example of a 1024-GPU H100 pod, DGX SuperPOD reference numbers as evidence.
2. [Rail-Optimised Fat-Tree](02-rail-optimised-fat-tree.md) — what a rail is, "one rail per GPU, one leaf per rail, one spine per rail", why NCCL benefits (PXN), fault-domain shape, interaction with NVLink intra-node, nine-item design-review checklist.
3. [Scaling Units, Pods, and SuperPODs](03-scaling-units-pods-and-superpods.md) — SU / pod / SuperPOD vocabulary, two-tier ceiling, super-spine math, Spectrum-X Cloud, GB200 NVL72 rack-as-node, reading a reference architecture.
4. [Alternative Topologies — DragonFly+, Slingshot, Jupiter, Meta](04-alternative-topologies-dragonfly-slingshot-jupiter-meta.md) — where fat-tree is strong and weak, Dragonfly / DragonFly+ cost argument, HPE Cray Slingshot, Jupiter + OCS, Meta's rail-switched Ethernet, the four decision dimensions.
5. [Digital-Twin Validation — NVIDIA Air, Containerlab, Mellanox SX-Simulator](05-digital-twin-validation.md) — three tools for three jobs, the standard pre-deploy workflow, IB vs. Ethernet simulation, NetQ / UFM day-1 integration, six anti-patterns.
6. [Optics and Cabling — the BOM Behind the Topology](06-optics-and-cabling-bom.md) — vocabulary, 400G / 800G / 1.6T, OSFP vs. QSFP-DD, DAC / AOC / pluggable / LPO, OCS perspective, building a BOM mechanically, cost levers, cabling discipline on the floor.
7. [Boundary with `ai-infra-architect`](07-boundary-with-ai-infra-architect.md) — the pod catalogue, three scenarios, joint design zones, upward/downward handoff shape, promotion path.

## Structure

- `01-…md` … `07-…md`: lecture chapters (above).
- `exercises/`: five hands-on exercise prompts.
- `labs/`: long-form hands-on labs (future autonomous cycle).
- `quizzes/`: knowledge checks (future autonomous cycle).
- `resources.md`: external references (standards, vendor docs, source, papers).

## Exercises

1. [Clos Fat-Tree Parameter Derivation](exercises/exercise-01-clos-fat-tree-parameter-derivation.md) — derive leaves / spines / bisection for four target clusters on two switch generations; produce a defensible comparison worksheet.
2. [Rail-Optimised Topology Authoring](exercises/exercise-02-rail-optimised-topology-authoring.md) — author the machine-readable topology, cabling diagram, NCCL topo file, and design README for a 4-SU H100 pod.
3. [Fat-Tree vs. DragonFly+ vs. Slingshot Compare](exercises/exercise-03-fat-tree-vs-dragonfly-plus-vs-slingshot-compare.md) — three hypothetical cluster missions; produce a decision brief comparing topology families on four axes.
4. [Digital-Twin Validation With NVIDIA Air and Containerlab](exercises/exercise-04-digital-twin-with-nvidia-air-and-containerlab.md) — deploy a 1–2 SU pod in a twin, run the validation suite, inject and catch three deliberate mistakes.
5. [Optics and Cabling BOM Authoring](exercises/exercise-05-optics-and-cabling-bom-authoring.md) — derive the per-tier reach-class picks and itemised BOM for a 4-SU pod against a realistic floor plan.
