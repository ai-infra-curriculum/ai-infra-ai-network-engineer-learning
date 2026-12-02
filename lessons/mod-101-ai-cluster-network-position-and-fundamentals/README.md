# mod-101 — AI Cluster Network Fundamentals and the Role's Position on the Ladder

**Estimated effort:** 10 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Status:** authored content; exercises and resources backfilled.

## What this module does

This is the **orientation** module for the track. By the end of it you will:

- Diagram the AI-cluster fabric stack end-to-end — intra-node, inter-node compute, storage, management, and service fabrics — against the five canonical reference architectures.
- Know exactly what this role owns, what each level-35 peer owns, and what is deferred down to level 20 or up to level 40+.
- Be able to pick between InfiniBand, RoCEv2 (lossless Ethernet), and the Ultra Ethernet Transport (UET) for a given (cluster size × workload × operator profile) tuple and defend the choice.
- Read the hyperscaler / neocloud / enterprise / HPC-centre market direction and know which posting titles map to this role vs. its peers.

Everything downstream in `mod-102` through `mod-113` depends on the stack mental model built here. Do not skip.

## Lecture chapters

1. [`01-the-ai-cluster-fabric-stack.md`](01-the-ai-cluster-fabric-stack.md) — the five fabrics, side by side; one AllReduce step walked end-to-end; the reference diagram.
2. [`02-reference-architectures.md`](02-reference-architectures.md) — DGX SuperPOD, Spectrum-X Cloud, Meta 24K RoCE, AWS UltraCluster / EFA, Oracle Supercluster — same workload, five different builds.
3. [`03-role-position-and-deferral-contract.md`](03-role-position-and-deferral-contract.md) — the level ladder, the four level-35 peer boundaries, and a worked NCCL-hang routing example.
4. [`04-ib-vs-rocev2-vs-uec.md`](04-ib-vs-rocev2-vs-uec.md) — the three-way inter-node fabric decision, the ten-question rubric, and the UEC-timing question.
5. [`05-market-direction.md`](05-market-direction.md) — hyperscaler / neocloud / enterprise / HPC-centre reads; the posting / title market.

## Exercises

- [`exercise-01-ai-cluster-fabric-stack-diagram.md`](exercises/exercise-01-ai-cluster-fabric-stack-diagram.md) — diagram + table + caption for a 1024-GPU neocloud build.
- [`exercise-02-ib-vs-rocev2-vs-uec-decision-drill.md`](exercises/exercise-02-ib-vs-rocev2-vs-uec-decision-drill.md) — three one-page decision memos across three distinct operator scenarios.
- [`exercise-03-role-scope-and-deferral-contract.md`](exercises/exercise-03-role-scope-and-deferral-contract.md) — write your own one-page ownership contract.
- [`exercise-04-reference-architecture-comparative-read.md`](exercises/exercise-04-reference-architecture-comparative-read.md) — primary-source comparative read across six reference architectures.

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; this module is primarily reading + paper exercises; hands-on depth starts in `mod-102`).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references for the chapters and exercises.

## How to work through it

Suggested path (10 hours):

1. **Hours 1–2.** Read Chapters 1 and 2. Do `exercise-01`.
2. **Hours 3–4.** Read Chapter 3. Do `exercise-03`.
3. **Hours 5–7.** Read Chapters 4 and 5. Do `exercise-02`.
4. **Hours 8–10.** Do `exercise-04`. Review the module's `resources.md` and queue the next-module reading (`mod-102-intra-node-gpu-fabric-nvlink-nvswitch`).

If you finish early, reach for the Stretch Goals on each exercise — they map directly to Project 101 and Project 103.

## What comes next

- [`mod-102-intra-node-gpu-fabric-nvlink-nvswitch`](../mod-102-intra-node-gpu-fabric-nvlink-nvswitch/) — the intra-node slice, in depth.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — if you picked IB in your decision drill, this is the deep-dive.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — if you picked RoCEv2 or want to understand UET, this is the deep-dive.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — the NCCL / RCCL / MSCCL / SHARP layer that rides the fabric you chose.
