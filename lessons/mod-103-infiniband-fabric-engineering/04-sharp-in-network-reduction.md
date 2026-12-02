# SHARP — In-Network Reduction at Switch Scale

NVIDIA's **Scalable Hierarchical Aggregation and Reduction Protocol (SHARP)** moves the arithmetic of collective reductions — the "sum" in AllReduce, the "min" in AllReduce-min, and so on — *into the switch ASIC*. Instead of GPUs passing partials around a ring or tree, every GPU submits its chunk to the aggregation tree once; the switches combine partials in hardware and return the result. The wire traffic drops roughly by a factor of the fan-in, the latency by a factor of the tree depth, and the GPU's SM time spent in the collective kernel drops too.

SHARP is the signature NVIDIA-only InfiniBand feature on top of the IBTA spec. It is why a Quantum switch costs what it does. If your workload is AllReduce-heavy — large LLM training at TP=8, FSDP, DP — SHARP is a meaningful knob. This chapter teaches you how to reason about it.

## Motivation: why in-network reduction matters

A ring AllReduce across `N` GPUs exchanges roughly `2 × (N-1)/N × S` bytes *per GPU* for a tensor of size `S`. At 1024 GPUs and 256 MiB tensors (small-world GPT-3-era), that is *half a gigabyte of NVLink+InfiniBand traffic per GPU per step*. A tree AllReduce reduces that to `~2 S log₂(N) / N` per GPU — better asymptotically — but still N-shaped.

SHARP collapses this to **one `S`-byte send and one `S`-byte receive per GPU, regardless of N**, by delegating the reduction to the switch. Operational implications:

- **Collective latency becomes bandwidth-bound by the slowest link, not by the ring topology.** For small messages, where ring latency is dominated by N hops, SHARP's win is the largest (up to 5x on 1024 GPUs for 64 KiB messages, per NVIDIA SHARP collateral).
- **GPU kernel occupancy improves.** The reduction kernel is doing less work because the switch does the add.
- **Inter-node traffic volume drops.** This matters for shared-fabric multi-tenant deployments where fabric headroom is scarce.

The engineering tax is that SHARP has state — aggregation trees — that is centrally managed, and that trees are consumed resources. Sizing them wrong means your collective silently falls back to a non-SHARP algorithm.

Primary source: [NVIDIA SHARP documentation](https://docs.nvidia.com/networking/display/sharpv340).

## The SHARP tree — the right mental model

A SHARP tree is an overlay on the physical fabric:

- **Root** — a switch chosen by the SHARP aggregation manager (AM).
- **Aggregation nodes (ANs)** — intermediate switches that combine partials from their children.
- **Leaves** — the compute-node HCAs that submit partials.

For an AllReduce of a tensor `S`:

1. Every leaf sends `S` bytes to its parent switch (one SEND per leaf).
2. Each AN waits until it has all its children's partials, then reduces them element-wise.
3. The reduced partial propagates up to the root.
4. The root's final result propagates back down the same tree.

Depth of a typical AI-cluster SHARP tree is 2-4 (leaf → ToR → spine → root). Latency scales with tree depth, not N; and there is only one `S`-byte send per leaf.

### SHARPv1 → SHARPv2 → SHARPv3

- **SHARPv1** (EDR-era, Quantum-SB7xxx) introduced the model. Integer-only reductions, one tree.
- **SHARPv2** (HDR-era, Quantum-QM87xx) added floating-point reductions and streaming semantics; still one tree per job.
- **SHARPv3** (NDR-era, Quantum-2 QM97xx) adds:
  - **Multiple concurrent trees per job** — a big workload can get several, allowing pipelining.
  - **SAT (Streaming Aggregation Trees)** — tree reuse across iterations so SM state does not need to be torn down between steps.
  - **Larger aggregation group sizes** — scales SHARP to tens of thousands of GPUs.
  - **Deeper integration with NCCL** — the `NCCL_ALGO=NVLS` family talks to SHARP natively.

SHARPv3 is what you plan around in 2026 for any new build. Primary source: NVIDIA Quantum-2 product briefs linked in `resources.md`.

### SAT in one paragraph

A Streaming Aggregation Tree is a SHARP tree that stays allocated across many collective calls. The GPU posts its partial into the same tree slot each step; the switch streams reductions through without teardown. This matters because for large models the per-step overhead of SHARP tree *allocation* can rival the per-step compute. SAT is the knob that makes SHARP practical for a steady-state training loop; UFM's SHARP AM allocates it on job start.

## The SHARP aggregation manager (AM)

Trees are not static; they are allocated per job. The **aggregation manager** is a UFM component (or equivalent) that:

- Tracks switch-level AN resources (aggregation group memory, hardware trees per switch).
- Accepts tree-allocation requests from running jobs (via the SHARP job-start protocol).
- Hands out tree IDs that a job's leaves use to join.
- Reclaims trees on job completion.

Operationally the AM is where you look when a job says "SHARP disabled, fell back to ring". `sharp_am` logs the allocation attempt and the reason for a denial (insufficient AN memory on a required path, policy exclusion, etc.).

Tree-allocation units matter:

- **Aggregation group size** — how many leaves a tree supports. NVIDIA Quantum-2 supports up to many thousand leaves per tree; practical AI-cluster deployments allocate trees sized to the job.
- **Concurrent trees per switch** — Quantum-2 silicon supports hundreds of concurrent SHARP trees. UFM reports utilisation.
- **Reserved SHARP capacity** — you can reserve a fraction of switch capacity for SHARP so a greedy job cannot consume all of it.

## Enabling SHARP — the operator's checklist

SHARP is "on" only when every link in the following chain is configured:

1. **Switch silicon supports SHARP for the generation you need.** Quantum-1 does SHARPv1/v2; Quantum-2 does SHARPv3; Quantum-X800 is SHARPv4-class.
2. **Switch firmware has the feature flag enabled.** NVIDIA ONYX / Cumulus Linux flag; `show ib sharp` on the CLI.
3. **UFM is running and SHARP AM is healthy.** `ufm --show sharp` / `sharp_am` systemd service.
4. **The job's launcher knows the SHARP library path.** `libsharp_coll.so` shipped with HPC-X or DOCA SDK.
5. **The collective library is SHARP-aware.** NCCL (recent versions, via NVLS/SHARP integration), Open MPI (SHCOLL), UCC.
6. **Environment variables are set.** `SHARP_COLL_ENABLE_SAT=1`, `NCCL_COLLNET_ENABLE=1`, `NCCL_ALGO=NVLS,NVLSTree,...`.
7. **The pKey of the job allows SHARP.** SHARP uses a reserved service level and pKey; those must be in the job's partition.

If any link breaks, SHARP falls back silently. NCCL's `NCCL_DEBUG=INFO` output will say what algorithm it is actually using (`Algorithm = NVLS` means SHARP engaged; `Algorithm = Ring` means fallback).

### NCCL + SHARP in practice

A full NCCL-with-SHARP environment for an AI training job:

```bash
export NCCL_COLLNET_ENABLE=1                 # Enable the CollNet plugin
export NCCL_ALGO=NVLS,NVLSTree,TREE,RING     # Preference order
export NCCL_PROTO=Simple,LL,LL128            # Let NCCL pick
export SHARP_COLL_LOG_LEVEL=3                # So misconfiguration is visible
export SHARP_COLL_ENABLE_SAT=1               # Streaming Aggregation Trees
export SHARP_COLL_ENABLE_PCI_RELAXED_ORDERING=1
export SHARP_COLL_LOCK_ON_COMM_INIT=1        # Ensure clean tree alloc per job

# The NCCL CollNet plugin — path depends on your HPC-X / DOCA install
export LD_LIBRARY_PATH=$HPCX_SHARP_DIR/lib:$LD_LIBRARY_PATH
```

What to confirm after a run:

- NCCL log mentions `collnet` and `NVLS` for the chosen algorithm on the message sizes where SHARP should win.
- `sharp_am` logs tree allocation lines that match the job's rank count.
- `perfquery` on root-tier switch ports shows elevated multicast / SHARP traffic during the collective.

## The latency delta — when SHARP wins, when it does not

The honest picture:

- **Small messages, large N.** SHARP shines. Latency drops by the ratio of ring hops to tree depth. 1024 GPUs × 64 KiB AllReduce: ring ≈ hundreds of microseconds, SHARP ≈ tens of microseconds.
- **Medium messages (~1-16 MiB).** SHARP is still a win but smaller — the ring's bandwidth was already near line-rate; SHARP just saves the N-2 rotations of the ring.
- **Very large messages (>256 MiB).** SHARP is roughly on par with ring at good tuning. The win is NIC throughput headroom (the GPU-to-HCA traffic was `2(N-1)/N × S` in ring vs. `1×S` + `1×S` in SHARP). If NICs are not the bottleneck, ring is fine.
- **Non-AllReduce collectives.** SHARP covers some (Barrier, AllReduce, Reduce, Broadcast); scatter/gather patterns (AlltoAll) are *not* SHARP primitives in the current silicon.

Rule of thumb: on NDR + Quantum-2 + SHARPv3, enabling SHARP cuts step time by 10-25 % for a typical dense-transformer training job, and more for an inference/serving workload with many small AllReduces. These numbers are workload-dependent — measure on your workload before claiming a specific gain.

## Partition / pKey integration

SHARP trees cross switch boundaries and must respect pKey isolation. Operational consequence: **a SHARP tree is scoped to a pKey**. A multi-tenant cluster with per-tenant pKeys (Chapter 5) will have per-tenant SHARP trees; a tenant cannot aggregate across tenant boundaries. UFM's SHARP AM enforces this.

Second-order: the SHARP service traffic itself rides on a reserved pKey (often the default pKey 0x7FFF or a SHARP-specific one). If you move all compute traffic off the default pKey, the SHARP service pKey must stay in every leaf's pKey table or SHARP fails with no obvious user-facing error.

## Sizing an aggregation group

Three questions, in order:

1. **How many GPUs will participate in the collective?** This is the tree's leaf count and the aggregation group size.
2. **How many simultaneous trees does the job need?** For deep pipelined models, >1 helps overlap. SAT is the enabler.
3. **Does the fabric have the aggregation node resources?** UFM reports per-switch SHARP capacity (AN memory, concurrent trees). If you run multiple SHARP-enabled jobs simultaneously, the resources must sum within the capacity.

Capacity-planning example for a 1024-GPU fat-tree pod on Quantum-2:

- 128 GPU nodes × 8 GPUs = 1024 leaves.
- Rail-optimised wiring means 8 separate SHARP trees (one per rail) may be preferable to one 1024-leaf tree — smaller trees, lower depth, better congestion profile.
- With SAT, trees stay allocated across all training steps; allocation cost is a one-time thing.
- Reserve ~30 % of the switches' SHARP AN capacity for secondary jobs; do not let one job consume all of it.

## Failure modes and triage

Four SHARP-specific failure patterns:

1. **"NCCL fell back to Ring on job start."**
   - Check `NCCL_DEBUG=INFO` for the explicit fallback reason. Common causes: `NCCL_COLLNET_ENABLE` not set, `libsharp_coll.so` not in `LD_LIBRARY_PATH`, SHARP pKey not in the job's partition, SHARP AM unreachable.
   - UFM's SHARP AM log is the source of truth — it either granted or denied the tree.

2. **"SHARP works on small jobs but fails above 256 GPUs."**
   - AN capacity exhausted. UFM SHARP capacity page shows per-switch utilisation. Either reserve capacity differently or split into multiple smaller trees.

3. **"Latency regression on a job that was SHARP-good last week."**
   - A firmware update on a subset of switches may have changed SHARP tree layout. `sharp_am` logs the tree it allocated; compare to last known-good layout.
   - Routing engine change (Chapter 3) can reshape the tree the AM chooses.

4. **"Training works, but `sharp_am` logs show no trees allocated."**
   - The job is not using SHARP. Either the env vars are missing or NCCL does not see the CollNet plugin. `NCCL_DEBUG=INFO` + a `grep -i sharp` on the log tells you.

## What SHARP is not

Two misreadings worth correcting:

- **SHARP is not ethernet-side magic.** Spectrum-X and friends offer in-network aggregation via different protocols (Ethernet-based SHARP in some Spectrum generations). The protocol-level techniques are similar; the tooling is different. Treat SHARP in this chapter as the InfiniBand feature, specifically. `mod-104` picks up the Ethernet equivalent.
- **SHARP does not replace NCCL tuning.** You still need `NCCL_ALGO` / `NCCL_PROTO` right; SHARP is one of the algorithms NCCL can choose. The engineering work of picking algorithm at a given tensor size is still yours (`mod-105`).

## Boundary with `mod-105`

- **Here (`mod-103`).** The fabric-side configuration — is SHARP actually enabled end-to-end, is the AM healthy, are trees sized correctly, is the pKey scope right.
- **`mod-105`.** The NCCL side — how NCCL picks between NVLS / NVLSTree / Tree / Ring for a given message size, how to interpret `nccl-tests` numbers, what env-var sweep to run.

If a collective is slow and SHARP is engaged, the triage hand-off script to the collective-side depth is in `mod-105`. If SHARP is *not engaged when it should be*, that stays here.

## Summary

- **SHARP** moves reduction into the switch. For AllReduce / Barrier / Broadcast / Reduce, it collapses the per-GPU wire traffic to roughly `1×S` and the latency to roughly `log(N)×one-hop`.
- **SHARPv3** on Quantum-2 adds multi-tree concurrency and **SAT** (tree persistence across iterations); it is what you plan around for current builds.
- **Enabling** SHARP requires every link in a seven-item chain. NCCL silently falls back to Ring if any link breaks; **`NCCL_DEBUG=INFO`** is the first triage step.
- **Latency wins** are largest at small messages, large N; and modest at very large messages. Measure on your workload.
- **The AM** (UFM component) tracks tree allocation and switch-side capacity. `sharp_am` logs are the source of truth.
- **pKey scoping** means SHARP trees are per-tenant; the SHARP service pKey must stay in every tenant's pKey table.
- **Four failure modes** — silent fallback, AN exhaustion at scale, post-firmware regression, missing allocation logs — cover almost all SHARP incidents.
