# The Boundary with `ai-infra-inference-engineer`: Lossless Ethernet vs. InfiniBand

Every major fabric decision in this track eventually lands at the same three-way question:

> For *this particular* workload, does the cluster fabric need to be **InfiniBand**, **RoCEv2 on lossless Ethernet**, or **plain TCP/IP on standard Ethernet**?

Training is easier: all-reduce / all-to-all / pipeline-parallel at trillion-parameter scale, running for weeks, is one of a small handful of workloads that justifies the full RDMA stack. The hard side of the decision is **inference** — multi-node tensor-parallel serving, disaggregated prefill/decode, MoE token routing. Modern serving has evolved to look more like training, and the fabric question has evolved along with it.

This chapter is written to the **boundary** between the AI Network Engineer (you, level 35, AI Infrastructure family) and the **AI Infrastructure Inference Engineer** (peer, level 35, same family). They own the serving workload; you own the fabric. The boundary is where you jointly decide whether lossless Ethernet is sufficient, whether InfiniBand is required, or whether plain TCP is good enough.

## The three fabric options, compactly

| Fabric | Lossless? | RDMA? | NCCL path | Cost per 400 Gb/s port (indicative) | When it's the right answer |
|---|---|---|---|---|---|
| **Plain Ethernet + TCP** | No | No | `NCCL_IB_DISABLE=1`, falls back to sockets | Lowest | Workloads tolerant of μs-scale extra latency; most serving paths with single-node tensor-parallel. |
| **Lossless Ethernet + RoCEv2 (this module)** | Yes (PFC+ECN) | Yes | `NCCL_IB_HCA` + DCQCN path | Mid | Most multi-node training; most disaggregated serving at scale. |
| **InfiniBand (`mod-103`)** | Yes (credits) | Yes | `NCCL_IB_HCA` native | Highest (NVIDIA-locked) | Largest training at the state-of-the-art frontier; workloads requiring SHARP; InfiniBand-native sites. |

The boundary's job is not to recite this table — you both already know it. The boundary's job is the **decision rubric**: given the workload, which column.

## Where the workload lands

### Pure single-node inference

A single Grand Teton or DGX H100 (8 GPUs) running Llama-70B-class inference serves many requests via NVLink/NVSwitch intra-node (`mod-102`). The inter-node fabric is used only for scheduler updates, model-loading, and metrics.

**Fabric decision**: TCP is sufficient. Use whatever the site has. No RoCE investment required.

### Multi-node tensor-parallel inference (TP > 8)

Model does not fit on one node. TP shards cross the inter-node fabric: all-reduce or all-gather operations per token (prefill) or per output token (decode). NCCL carries the collective. At latency-critical sizes (small batches, interactive serving), **μs-scale collective latency matters** — extra 50 μs on a decode token compounds over the output length.

**Fabric decision**: RoCEv2 is **sufficient** when:

- The fabric is well-tuned (Chapters 1–3 of this module applied).
- Collective tail latency has been measured and meets SLO.
- Workload does not require SHARP-level in-network reduction.

**Fabric decision**: InfiniBand is **preferred** when:

- SLO on tail collective latency is tighter than RoCEv2 can deliver under contention.
- Site is InfiniBand-native and the operational muscle memory lives there.
- SHARP integration delivers measurable gains for the specific collective pattern.

### Disaggregated prefill/decode (PD)

A newer serving architecture: prefill nodes compute KV-cache for prompts, send the cache to decode nodes that generate tokens. The inter-node transfer is a large RDMA transfer per request. Pattern described in recent serving papers (Splitwise, DistServe, Mooncake).

**Fabric decision**: RoCEv2 is almost always the right answer. The KV-cache transfer is bursty, bandwidth-dominant, and tolerant of ~RTT CC latency. The RDMA WRITE pattern maps cleanly to ConnectX / BlueField stacks.

### Mixture-of-Experts token routing

Each expert's activation is routed across nodes based on router scores. Pattern looks like all-to-all with sparse participation. Can be bandwidth-dominated or latency-dominated depending on expert count and batch size.

**Fabric decision**: RoCEv2 is **sufficient** with careful tuning (adaptive routing or Spectrum-X helps). InfiniBand with SHARP can do better on specific token-routing primitives but is rarely necessary.

### Serving at scale with many-node parallelism

Very large production serving fleets (10k+ GPUs) doing continuous batched inference. Here the fabric question re-converges with training: the fleet is large, workload is sustained, and serving pod efficiency pays back fabric investment.

**Fabric decision**: Match the training-fabric choice. If training is InfiniBand, inference on the same site is InfiniBand. If training is RoCE, serving is RoCE. Operational consistency outweighs small per-workload optimisation.

## The decision rubric (a five-question checklist)

When an inference engineer asks "do I need the lossless fabric for my service?", walk the following five questions. Each answer narrows the decision.

### 1. What is the collective operation and the message size?

- All-reduce of small (<1 MB) tensors with latency sensitivity → fabric matters a lot.
- All-gather / reduce-scatter of large (>100 MB) tensors with bandwidth demand → fabric matters a lot.
- Point-to-point KV-cache transfer → fabric matters moderately.
- Scheduler heartbeats → fabric doesn't matter.

### 2. What is the SLO on tail latency?

- p99 token latency < 10 ms: fabric matters; RoCE or IB.
- p99 token latency ~ 100 ms: TCP may be fine; RoCE for scaling headroom.
- p99 request latency in seconds: TCP is fine.

### 3. What is the batch size and concurrency?

- Small batch (1–8 req): latency-sensitive; fabric is on the critical path.
- Large batch (64+ req): throughput-dominated; fabric choice matters less per request.

### 4. What is the site's existing fabric investment?

- IB-native site with operational staff: IB is the lowest-friction answer.
- RoCE-native hyperscaler (Azure, Meta, Alibaba): RoCE is the lowest-friction answer.
- Greenfield site: the cost/complexity trade-off is open; see the next question.

### 5. What is the operational maturity requirement?

- Service must be stable in weeks, not months: pick the fabric your team operates today.
- Novel service, allowed to iterate on fabric choices: evaluate RoCE vs. IB vs. UET-ready silicon.

The checklist is not a formula. It is a conversation template. The right answer is often "it depends" plus "let's measure on a pilot."

## The joint responsibility model

What the **inference engineer** owns:

- The workload definition (model, batch, SLO, concurrency, scheduling).
- The NCCL / vLLM / SGLang / TensorRT-LLM configuration that calls the fabric.
- Measurement of serving-side latency, throughput, token-level tail SLOs.
- The business case for fabric investment.

What **you (the AI Network Engineer)** own:

- The fabric configuration (PFC/ECN/DCQCN on RoCE; SM + pKey + SL on IB).
- The per-fabric SLI: latency, loss, PFC storm count, CNP rate, queue depth.
- The qualification run (`mod-112`) that proves the fabric meets its SLI before production traffic.
- The joint runbook for incidents where "the collective slowed down" could be a fabric or workload issue.

The **joint** zone — where neither of you can deliver alone:

- NCCL tuning (NIC-side knobs are fabric; algorithm selection is workload).
- Serving-pod topology (rail-optimised mapping of workers to NICs is both fabric-aware and workload-aware).
- Incident command when serving degrades. Who drives: the inference engineer owns the SLO; you own fabric triage; incident command rotates.
- Capacity planning for the next fabric generation (UET?). The business case is theirs; the technical path is yours; the decision is shared.

The analogous boundary on the training side is `mod-103`'s SRE boundary. Both boundaries converge on the same pattern: the person running the workload defines "healthy"; the person running the fabric defines "working"; the runbook spans both.

## The four-sentence handoff

When the inference engineer files a ticket saying "my service is slow," your first-30-seconds triage is:

> "Which collective is slow? What is the fabric SLI for that TC right now (ECN marks per sec, PFC frames per sec, tail queue depth)? What is the NIC-side CNP rate per QP for this service? If fabric SLIs are green and the CNP rate is normal, the workload pointer stays with you; if either is red, I take the triage lead."

Four sentences. Rehearse this with your inference-engineer peer. This is the artefact that saves you a 2 am war room.

## What the inference engineer should learn from this module

- Chapter 1 — the RoCEv2 header and DSCP/ECN story — so that `NCCL_IB_TC` and `NCCL_IB_SL` env-vars are not black boxes.
- Chapter 2 — DCQCN and PFC — so the inference engineer can reason about *why* a congested fabric causes serving latency tails to blow up.
- Chapter 5 — the Meta and Microsoft case studies — so they can anchor their mental model in what hyperscalers actually run.
- Chapters 4 and 7 (Spectrum-X and UEC) at a scouting-report level — so they know what the next generation changes.

## What you should learn from `ai-infra-inference-engineer`

- The serving-latency decomposition — prefill, decode, KV transfer, network — so you understand which fabric-side latency component matters for which SLO.
- The vLLM / SGLang / TRT-LLM collective-call patterns so you can predict which PFC class gets loaded.
- The disaggregated prefill/decode architecture so your multi-tenant isolation (Chapter 6) accommodates the traffic shape.
- The scheduler-driven worker placement so your rail-optimised topology (`mod-106`) matches worker layout.

Your learning track and theirs intersect most densely at `mod-105` (collectives) and `mod-111` (scheduler integration). This chapter is the *boundary* framing; those modules are the operational joint work.

## The hardest honest sentence

> "RoCEv2 on tuned lossless Ethernet is sufficient for the vast majority of multi-node AI workloads in 2026, including most multi-node inference. InfiniBand is still the right answer for the largest training frontier and for SHARP-dependent workloads. The gap between the two is narrowing, and UEC v1.0 will close more of it over 2027–2028. The fabric is rarely the bottleneck for well-tuned RoCEv2 inference; algorithmic serving choices and GPU-side scheduling usually dominate."

Say this honestly to your inference-engineer peers. It saves everyone a quarter of pointless architecture meetings.

## Summary

- The boundary with `ai-infra-inference-engineer` is where the fabric choice for a workload is **jointly** made.
- Three fabric options: **plain TCP** (good enough for most single-node and non-latency-critical serving), **RoCEv2 lossless Ethernet** (right for most multi-node training and inference), **InfiniBand** (right for the largest training and for SHARP-dependent collectives).
- The decision rubric is five questions: collective and message size, latency SLO, batch and concurrency, site investment, operational maturity. There is no formula — only a conversation.
- Joint responsibility: inference engineer owns SLO + workload; you own fabric SLIs; incident command rotates; runbook spans both.
- Rehearse the four-sentence triage handoff. It is the single most valuable artefact of the boundary.
- RoCEv2 is sufficient for most inference in 2026. Be honest about this — it saves time.

This chapter closes the module. The next module in the track is [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL, RCCL, MSCCL — which is the algorithmic layer that consumes everything in Chapters 1–7 and which the inference engineer and you tune together.
