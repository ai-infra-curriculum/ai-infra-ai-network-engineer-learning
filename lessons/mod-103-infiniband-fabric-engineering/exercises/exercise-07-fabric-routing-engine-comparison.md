# exercise-07: Fabric Routing Engine Comparison

**Estimated effort:** 2 hours

## Objective

Produce a **routing-engine comparison memo** that justifies a specific choice (`ftree`, `dfsssp`, `updn`, or another engine) for a **given topology**, against a specific set of workload patterns. The memo is modelled on the design-review deliverable a tech-lead would ask for before signing off a new fabric build.

End state: a 2-3 page memo plus a short OpenSM / UFM configuration snippet that implements the recommendation.

## Prerequisites

- Chapter `03-subnet-manager-opensm-ufm.md`, especially the routing-engines section.
- [OpenSM routing documentation](https://github.com/linux-rdma/opensm) — the `doc/` directory and the `opensm.conf.in` file both document the available engines.
- One of these primary sources for a given routing engine's algorithm:
  - [DFSSSP paper](https://dl.acm.org/doi/10.1145/2063384.2063463) (Domke et al.; cited from OpenSM man page).
  - Fat-tree routing references in the OpenSM source + relevant IBTA-adjacent literature.
- Optional: [ibsim](https://github.com/linux-rdma/ibsim) to simulate and compare routing on a synthetic topology.

## Problem statement

Your team has signed off on a specific topology for a new AI pod. You have been asked to recommend the routing engine and defend the recommendation to a design review.

Pick **one** of the following topologies to analyse (each is a realistic AI deployment shape):

- **Topology A: Rail-optimised 3-tier Clos.** 4,096 GPUs across 512 nodes, 32 ToR switches, 64 mid-tier switches, 64 spine switches, 8 rails. Full fat-tree bisection. All Quantum-2 NDR.
- **Topology B: Asymmetric 2-tier Clos.** Grown from a research pod; 1,024 GPUs; some ToR→spine uplinks were not doubled during an expansion; bisection is now 2:1 oversubscribed; mixed HDR and NDR hardware; one straggler rack is 4:1.
- **Topology C: Experimental DragonFly-Plus.** 2,048 GPUs; research deployment; irregular groups, intra-group full-mesh, inter-group tree. Not a clean fat-tree.
- **Topology D: Compact single-tier fat-tree.** 512 GPUs; 64 nodes; 8 switches in one tier; very few hops; single-tenant; the smallest pod in your fleet.

For the chosen topology, produce the memo.

## Requirements

Structure as:

### 1. Topology summary

A short (~150-word) description of the chosen topology:

- Switch counts per tier, ports per switch, link rates.
- Any irregularity worth noting.
- Rail / tenant / workload assumptions.

Optionally include a small Mermaid or ASCII diagram.

### 2. Candidate routing engines

Produce a comparison table with at least three candidate engines. Columns:

- Engine name.
- How it computes LFTs (one sentence).
- Suitability for this topology (bullet list).
- Known pitfalls on this topology.
- References (OpenSM doc / paper / NVIDIA note).

### 3. Workload pattern analysis

Enumerate the traffic patterns the pod will serve:

- Dense AllReduce (training — typical TP=8, DP=high).
- All-to-all (MoE dispatch, FSDP all-gather).
- Point-to-point (pipeline-parallel send/recv).
- Storage-fabric traffic (GPUDirect Storage or Lustre).
- SHARP traffic, if enabled.

For each pattern, name which candidate engine handles it best and why. The bar: your reasoning must be specific enough that a peer could rebut or validate it with evidence.

### 4. The recommendation

A clear one-paragraph recommendation naming the engine, with:

- The three most important reasons.
- The main tradeoff you accept.
- The topology or workload change that would flip your recommendation.

### 5. Configuration snippet

The specific OpenSM configuration fragment that implements the recommendation:

- `routing_engine` line.
- Any engine-specific files (`root_guid_file` for `ftree`, etc.).
- `max_op_vls`, `sweep_interval`, `part_enforce` set in the context of the topology.
- For UFM, the policy-API equivalent is acceptable with a pointer to the exact UFM UI page / API endpoint.

### 6. Validation plan

A short validation plan — how you would verify after rollout that the engine is behaving as designed:

- `ibnetdiscover` + `dump_lfts.sh` to inspect the actual LFTs (OpenSM emits these to a path you configure).
- Representative collective benchmarks (`nccl-tests`, perftest) and expected results if routing is correct.
- Specific anti-patterns to watch for (e.g., "if `ftree` on Topology B hits a dead-end because one spine is missing, `nccl-tests` busbw will fall off a cliff at message sizes > 256 MiB").

### 7. Rollback plan

How you'd switch engines if the recommendation underperforms:

- The specific config diff.
- The SM reload steps (`kill -HUP`).
- The time-window you'd commit to before escalating.

## Starter guidance

- Start by **listing every engine and pruning**. For a fat-tree, most engines are inappropriate — `minhop`, `chain`, `dor`, `torus-2QoS` all can be eliminated quickly. That leaves 2-3 serious candidates.
- Topology B is the most pedagogically productive — asymmetry + heterogeneity is where routing choice bites. `ftree` is unhappy with irregular topologies; `dfsssp` is the usual answer; `updn` is a traditional fallback.
- For `ftree`, the biggest knob is the `root_guid_file`. Without it, `ftree` detects roots heuristically; with it, you force a specific set. For rail-optimised topologies this is essential.
- Cite the DFSSSP paper if you choose `dfsssp` — the deadlock-freedom argument is non-trivial and worth citing precisely.
- For validation, think about *what signal* would prove the engine is doing what you asked. A good signal is a measured collective throughput close to the fabric's theoretical bisection; a poor signal is "`ibdiagnet` says OK".
- The rollback plan is where many design reviews go off the rails — if the engineer can't say "and if this doesn't work, we revert to X in 30 minutes", the design is incomplete. Write it.

## Acceptance criteria

You pass if your memo has **all** of:

- [ ] Topology summary captures switch counts, link rates, oversubscription (if any), rail layout.
- [ ] Routing engine table covers at least three candidates with concrete suitability bullets for this topology.
- [ ] Workload pattern analysis has at least four patterns, each mapped to an engine with reasoning.
- [ ] Recommendation is a specific engine with at least three reasons and an explicit tradeoff.
- [ ] Configuration snippet is syntactically valid (would boot in `opensm` or push via UFM API).
- [ ] Validation plan names at least two concrete signals and the expected values for success.
- [ ] Rollback plan names the config diff, the reload command, and a time-window for the commit.
- [ ] Every claim about a routing engine's behaviour is cited to OpenSM's documentation or to the originating paper — no uncited memory.

## Stretch goals

- **Multi-topology side-by-side.** Produce the memo for *two* of the four topologies and compare the chosen engines. What is similar, what differs, and why?
- **Simulation-backed evidence.** Use `ibsim` to build the topology, boot OpenSM with each candidate engine, dump the LFTs, and compute path-diversity statistics (how many distinct paths between every leaf pair?). Include the measurement in your memo.
- **Policy brief for the organisation.** Generalise from the single-topology recommendation to an organisational "when to pick which engine" one-pager. Think design-partner output.
- **Rail-aware fat-tree annotation.** For Topology A, produce the actual `root_guids.conf` and a text explanation of how it maps rails to roots. Show the LFT this produces on one of the spine switches.
- **Adaptive routing interaction.** NVIDIA Quantum / Quantum-2 switches support adaptive routing on top of the SM's static LFT. Write a paragraph on how your chosen engine interacts with adaptive routing — specifically, which engine's static layout is a *good baseline* for adaptive routing to then modulate. Cite NVIDIA's adaptive routing documentation.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-07/`:

- `memo.md` — the recommendation.
- `topology.md` — the topology summary + diagram.
- `configuration/opensm.conf` (or `configuration/ufm-policy.md`) — the implementation.
- `validation.md` — the validation plan.
- `rollback.md` — the rollback plan.
- `sim/` — if using `ibsim`, the session log and LFT dumps.
- `sources.md` — cited OpenSM docs, papers, NVIDIA notes.
