# Boundary with `ai-infra-architect`

Topology design does not stop at the SuperPOD boundary — but *your* topology design does. A single AI pod up to the reference SuperPOD (one or several thousand GPUs on one super-spine) is the scope of this track. A fabric that spans multiple SuperPODs, multiple data halls, multiple regions, or multiple vendor stacks is owned one level up, by the **`ai-infra-architect`** role (level 40 in the AI-infra organisation). This chapter writes the boundary explicitly so you know which decisions are yours, which belong one level up, and what the hand-off looks like.

## Role definitions

**You (AI-network-engineer, level 35 AI-infra):**

Own the design and delivery of the network fabric for a single AI pod or cluster — up to and including the reference SuperPOD boundary (approximately 4096 GPUs in a current H100-generation reference, higher in later generations). You decide: rail count and alignment, pod sizing, switch SKU, oversubscription ratio, routing / adaptive-routing choice, optics class, cabling plan, digital-twin certification. You deliver a fabric that passes qualification (`mod-112`).

**AI-infra architect (`ai-infra-architect`, level 40 AI-infra):**

Owns the **team-of-teams and multi-region fabric architecture** — multiple SuperPODs, cross-site routing, capacity allocation across pods, disaster-recovery topology, global load balancing, shared storage architecture at the hyperscale tier. They decide: how many pods, where they sit geographically, how traffic flows between them, how failures of entire pods are handled, which vendor stacks to standardise on across years.

The level difference (35 vs. 40) reflects that the architect role spans multi-year, multi-system, multi-vendor design horizons. Your role spans the single-pod-to-single-SuperPOD horizon. The architect writes the catalogue of pod designs you then ship.

## Where the line is drawn

| Question | Owner | Hand-off trigger |
|---|---|---|
| "What's the rail count for this pod?" | You | Never (you own) |
| "Spine count per rail?" | You | Never (you own) |
| "Which Quantum / Spectrum SKU?" | You | Never (you own, within the architect-approved catalogue) |
| "DR4 or FR4 at the super-spine tier?" | You | Never (you own) |
| "What's the SuperPOD's super-spine design?" | You | Never (you own, within one SuperPOD) |
| "How many SuperPODs do we deploy in this region?" | Architect | When demand planning crosses a SuperPOD boundary |
| "How do SuperPOD A and SuperPOD B interconnect?" | Architect | Always |
| "Which data hall gets the next SuperPOD?" | Architect | Site planning is theirs |
| "What's the disaster-recovery topology between regions?" | Architect | Always |
| "Should we move to a DragonFly+ fabric globally?" | Architect | Topology-family-level decisions cross your boundary |
| "Which vendor stack do we standardise on for the next three years?" | Architect | Multi-year strategic decisions |
| "What is the shared storage architecture serving six SuperPODs?" | Architect (with `mod-108` input from you) | Multi-SuperPOD storage is theirs |
| "How do we lay out capacity so the biggest job fits?" | Joint — you draw the pod; they draw the multi-pod placement | When job size exceeds one SuperPOD |

The compressed version: **you own one pod / one SuperPOD; the architect owns the system of pods**.

## Three concrete scenarios

### Scenario 1 — "We need a 2k-GPU training cluster for Team X by Q2"

A product team needs a GPU training environment.

**Your work:**

1. Receive the sized requirement (2k GPUs, 400 Gb/s per GPU, workload AllReduce-dominated).
2. Pick from the architect-approved pod catalogue: "this is a 2-SU DGX H100 pod design, rail-optimised, 1:1."
3. Apply Chapter 1's derivation; produce switch / spine / optics counts.
4. Run through Chapter 5's digital twin.
5. Deliver the pod.

**The architect's work:**

1. Decides the deployment slot (which data hall; which room; which power/cooling budget).
2. Approves the pod-catalogue entry that applies.
3. Integrates the new pod into the regional routing plan (so jobs can route to it).

**The boundary:** you do not pick the data hall; they do not pick the specific QM9700 count.

### Scenario 2 — "We need to run a 12k-GPU job that spans multiple SuperPODs"

A workload exceeds any one SuperPOD's capacity.

**Your work:**

1. Characterise the collective pattern (what fraction of traffic will cross the SuperPOD boundary? AllReduce is usually sensitive; AllGather less so; MoE AllToAll very much so).
2. Report back to the architect: "a cross-SuperPOD AllReduce on 12k GPUs at the proposed bandwidth will take `X ms` per step, which is `Y`% slower than a within-SuperPOD comparison."
3. Participate in the design conversation about whether the workload should instead be split, or whether an upgraded cross-SuperPOD fabric is justified.

**The architect's work:**

1. Decides whether to accept the latency cost, split the workload, or invest in an inter-SuperPOD fabric upgrade.
2. If investing: specifies the inter-SuperPOD topology (likely some form of OCS or a dedicated high-radix core; probably multi-year).
3. Coordinates with the data-centre team on the physical fabric install.

**The boundary:** the architect writes the "we will build an inter-SuperPOD fabric" decision; you build the single-SuperPOD pieces that compose into it.

### Scenario 3 — "Should the next generation standardise on 800G IB or 800G Spectrum-X?"

A multi-year platform-strategy question.

**Your work:**

1. Share operational data from the single-pod builds you've shipped. Qualification runs, incident history, operational patterns, vendor-support experience.
2. Participate in vendor reviews and PoCs.
3. Contribute to the comparison matrix: performance delta, operational complexity, ecosystem (NCCL / UCC / SHARP / MSCCL support on each).

**The architect's work:**

1. Weighs multi-year cost / risk / strategic alignment.
2. Decides.
3. Updates the pod catalogue.

**The boundary:** you are a key stakeholder in the decision but you do not make the decision alone — because it crosses the multi-year, multi-system horizon the architect owns.

## The pod catalogue

A healthy AI-infra organisation maintains a **pod catalogue** — a short list of blessed pod designs the AI-network-engineer picks from. Example entries:

- **H100-SU-rail** — 256 GPUs, 1-SU DGX H100 rail-optimised. 8 QM9700 leaves. Bisection 51.2 Tb/s.
- **H100-POD-4SU** — 1024 GPUs, 4-SU pod. 32 leaves + 16 spines. Bisection 204.8 Tb/s.
- **H100-SUPERPOD-16SU** — 4096 GPUs, three-tier. 128 + 64 + 32 QM9700. Bisection 819.2 Tb/s.
- **B200-SU-rail** — equivalent 1-SU at 800G.
- **GB200-RACK** — 72 GPUs per NVL72 rack; the rack *is* the SU.
- **H100-Spectrum-X-POD-4SU** — Ethernet equivalent of the 4SU pod.

Each entry has a one-page design specification: switch SKUs, rail layout, BOM range, floor-plan dimensions, cable budget, acceptance criteria.

**The architect owns the catalogue; you consume it.** When a new generation lands (B200, GB200, GB300, …) the architect decides which catalogue entries to publish; you pilot one and promote it to catalogue status.

Jumping out of catalogue is a design-review question that crosses your boundary. Legitimate reasons exist — a new workload class, a novel topology, a pilot — but the design must get architect approval before you build it.

## What a credible hand-off upward looks like

When you escalate to the architect, bring the evidence:

1. **The question in one sentence.** Not a situation report; a specific decision point.
2. **The operational data from your shipped pods.** Qualification sweeps, incident rate, MTBF data.
3. **The design options under consideration.** Two or three, not more. For each: expected benefit, expected cost, main risk.
4. **Your recommendation**, with reasoning.

The architect's time is spent on hundreds of these; the ones that arrive with evidence and a clean recommendation get the fastest answer. Compare to showing up with "we've been thinking about stuff, what do you think?" — the answer is "come back when you've done the work."

## What a credible hand-off downward looks like

When the architect gives you a pod to build:

1. **A pod-catalogue entry (or a pointer to a new one).**
2. **Target delivery date.**
3. **Any special constraints** — power envelope, floor-plan corner, cost constraint, firmware policy.
4. **Peer handoffs expected** — "this pod will host training for Team X with a specific collective-library version; coordinate with `mod-105`'s tune-up expectations."

You then execute: derivation → digital-twin certification → cable plan → BOM → deployment → qualification. One pod, one owner, one timeline.

## Joint design zones

Three zones belong to both sides:

### Joint zone 1 — pod shape vs. workload

The architect specifies the target workload class (LLM training, MoE training, inference, mixed). You specify the fabric that serves it. But "which pod shape matches this workload?" is joint:

- A workload with a 10k-GPU AllReduce needs a pod shape that fits that AllReduce within one SuperPOD, or an explicit cross-SuperPOD plan.
- A workload with asymmetric parallelism (16-way TP × 64-way DP × 8-way PP) needs rail alignment that matches the parallelism.
- A workload with MoE AllToAll has different fabric demands than one without.

You produce the fabric implication; the architect weighs it against the broader portfolio.

### Joint zone 2 — generation transitions

When moving from H100 to B200 to GB200 to future-generation:

- The architect decides *when* to move.
- You decide *how* to execute the move for each pod.

A healthy pattern: architect publishes a one-year generation-transition plan; you execute per-pod with your own detailed schedule; both review monthly.

### Joint zone 3 — incident learnings

When a pod has an incident (`mod-112`), the postmortem's single-pod root cause is yours. The postmortem's multi-pod / policy / catalogue implication (e.g., "we need to pin firmware across pods going forward") is the architect's. Both sides contribute to the postmortem document.

## What you own that a software engineer doesn't

A frequent question from adjacent peers ("isn't the network just infrastructure the SREs handle?"). The answer:

- You own the **design decisions** — rail alignment, pod sizing, oversubscription, topology family choice.
- You own the **pre-deploy certification** via digital twin.
- You own the **vendor relationships** at the pod-fabric level — NVIDIA / Supermicro / Dell / Arista field engineers and their proposals.
- You own the **qualification** — the nccl-tests sweep (`mod-105`), the IBdiag / NetQ checks, the handoff to the AI-infra-SRE on-call.
- You own the **incident runbook** for the fabric layer (`mod-112`).

The AI-infra-SRE peer (not covered in this module; separate track) runs the pod in production — telemetry, paging, rolling upgrades. They inherit a fabric you designed, certified, and documented.

The level-30 training-pipeline-engineer peer (covered in `mod-105` Chapter 8) uses the fabric. They inherit a working allreduce.

The level-40 architect gave you the pod design brief. They receive a pod from you.

Four roles, four boundaries, one working cluster.

## When you promote to level 40

Hypothetically (because career paths are personal). A promotion from level-35 AI-network-engineer to level-40 ai-infra-architect involves:

- Taking ownership of the pod catalogue across generations.
- Owning the multi-SuperPOD topology (DragonFly+ / OCS / Jupiter-style choices).
- Being responsible for multi-year vendor strategy.
- Mentoring level-35s who are shipping single pods.

Nothing in this module teaches you that leap; what this module teaches is the operational excellence that makes the leap credible. If you ship three SuperPODs that pass qualification cleanly, you have the evidence to apply. If you ship three that need weekend firefights, you do not.

## Summary

- **You own one pod to one SuperPOD. The architect owns the system of pods.**
- The boundary is drawn by scope: single-pod decisions (rail alignment, pod sizing, SKU choice, oversubscription, topology within one SuperPOD) are yours; cross-SuperPOD, multi-region, multi-year decisions (pod catalogue, inter-SuperPOD topology, vendor strategy) are the architect's.
- The **pod catalogue** is the shared artefact — the architect writes it; you consume it. Going out of catalogue requires their approval.
- **Three concrete scenarios** show the division: standard pod build (you), multi-SuperPOD job (architect decides, you supply data), generation strategy (architect decides, you inform).
- **Three joint zones**: pod shape vs. workload, generation transitions, incident learnings.
- Credible **upward handoff**: question in one sentence, operational data, 2–3 options with recommendations, evidence.
- Credible **downward handoff**: catalogue entry, timeline, constraints, peer expectations.
- Four-role boundary: level-40 architect (pod catalogue), level-35 you (pod delivery), level-30 training-pipeline-engineer (uses the allreduce — `mod-105` boundary), AI-infra-SRE peer (operates the pod in production).
- **Promotion path**: three clean SuperPOD deliveries' worth of evidence makes you a credible architect candidate.
