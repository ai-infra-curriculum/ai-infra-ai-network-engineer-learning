# The NCCL Algorithm Family — Ring, Tree, NVLS, PAT

NCCL's job is to execute a collective over a known topology at a known message size. Its answer is: pick an **algorithm** (how the ranks exchange data — Ring, Tree, NVLS, PAT) and a **protocol** (how a chunk signals readiness — Simple, LL, LL128) that minimise estimated time. This chapter tells you what each algorithm does, how NCCL picks between them, and what the log line tells you about the pick.

If you can read a `NCCL_DEBUG=INFO` log and say with certainty "at 64 KiB this job will use NVLS over NVLink and Tree over IB with LL128," you can tune NCCL. If you cannot, you are guessing.

Primary references: [NCCL algorithm documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-algo), the [NCCL source in `src/graph/tuning.cc`](https://github.com/NVIDIA/nccl/blob/master/src/graph/tuning.cc) (ground truth for cost model), and Jeaugey's [NCCL 2.4 algorithmic blog post](https://developer.nvidia.com/blog/massively-scale-your-deep-learning-training-with-nccl-2-4/) for the two-tree / double-binary-tree explanation.

## The AllReduce as a case study

Every AllReduce algorithm you will meet implements the same contract:

> Given each of `N` ranks has a tensor of size `S`, after the call every rank's copy of the tensor equals the reduction (sum, typically) of all ranks' initial tensors.

The algorithms differ in **how many bytes each rank must put on the wire** and in **how many steps the communication takes**. A clean mental model: for an AllReduce on `N` ranks of tensor size `S`,

- **Lower bound on bytes per rank:** `~2(N-1)/N × S`. You cannot do better because every rank needs the aggregate.
- **Lower bound on steps (latency):** `Θ(log N)`. You can shrink hops by going from a ring to a tree, but you cannot do better than log depth.
- **Ring hits the byte lower bound; trees hit (or beat) the step lower bound.** The algorithms are duals.

Every NCCL algorithm is an engineered compromise on this bandwidth-vs-latency trade-off, with SHARP as the "cheat code" that hands the reduction to the switch and hits both bounds at once.

## Ring AllReduce

### The idea

Arrange the `N` ranks in a logical ring: rank 0 → rank 1 → rank 2 → … → rank `N-1` → rank 0. Split the tensor into `N` chunks. In phase 1 (**reduce-scatter**), over `N-1` steps, each rank sends one chunk and receives one chunk, reducing as it goes. At the end of phase 1, each rank owns the fully reduced version of *one* chunk. In phase 2 (**allgather**), over another `N-1` steps, each rank rotates its reduced chunk around the ring. At the end, every rank owns every chunk.

The communication cost per rank is `2(N-1)/N × S` bytes and `2(N-1)` steps.

### Why it wins at large messages

Ring hits the byte lower bound. For a ≥16 MiB tensor, the per-step fixed cost is tiny compared to the bytes-on-the-wire and ring is close to optimal — hence "ring is bandwidth-optimal."

### Why it loses at small messages

Ring takes `2(N-1)` steps. At `N = 1024`, that is 2046 sequential hop-latencies. For small `S`, that is minutes of wall-clock on a cluster spread across multiple rails.

### Where you read it in the log

```
NCCL INFO Channel 00/08 :    0   1   2   3   4   5 …
NCCL INFO Algorithm = Ring  Protocol = Simple  ChunkSteps = 2
```

The "Channel 00 :" line enumerates the *rank order around the ring on channel 0*. NCCL constructs one ring per channel — typically 4–8 channels per communicator — so multiple rings run in parallel. If a rank in a channel's ring is mis-ordered relative to the physical topology (e.g., the ring crosses the rail boundary four times instead of once), that is a topology-mapping bug worth fixing (Chapter 3's topology file discussion).

## Tree AllReduce

### The idea

Build a logical tree over the `N` ranks. Reduce-up the tree (log N steps), then broadcast-down (another log N steps). Total steps: `2 log N`. Bytes per rank: `~2 S` for the leaves, `~2 S` for the root, with internal ranks pushing and pulling intermediate results.

The vanilla single-tree variant has a problem: the root and its direct children do far more work than the leaves. The ranks near the top are the bottleneck.

### Double-binary-tree — the one NCCL ships

NCCL implements the **double-binary-tree** algorithm from [Sanders, Speck, Larsson (2009) *Two-tree algorithms for full bandwidth broadcast, reduction and scan*](https://doi.org/10.1016/j.parco.2009.09.001). The key trick: **build two complementary trees over the same ranks**, structured so a rank that is an interior node in tree A is a leaf in tree B and vice versa. Split the tensor in half; reduce one half over tree A and the other over tree B simultaneously. Every rank is doing roughly the same amount of work. Bandwidth is now balanced *and* latency is `log N` — the asymptotic ideal.

Jeaugey's [NCCL 2.4 blog post](https://developer.nvidia.com/blog/massively-scale-your-deep-learning-training-with-nccl-2-4/) walks through the construction with diagrams. This is the "Tree" you see in NCCL logs; "Tree" in NCCL means **double-binary-tree** from 2.4 onward.

### Where you read it in the log

```
NCCL INFO Trees [0] 2/-1/-1->1->0 [1] -1/-1/-1->1->3 …
NCCL INFO Algorithm = Tree  Protocol = LL128
```

The `[0]` and `[1]` are the two trees. The `a/b/c->rank->parent` notation says "my children are a, b, c, I am rank, my parent is parent" per tree. `-1` means "no child" or "no parent" (I'm a leaf or root).

### When Tree wins

Below ~1 MiB, Tree beats Ring on medium-to-large `N`. NCCL's cost model picks Tree for small messages at large N and Ring for large messages — the crossover message size depends on `N` and topology and is computed at init time.

## NVLink SHARP / NVLS — in-switch reduction inside the node

Starting with H100 + NVLink Switch System (NVSwitch 3 + NVL72 / HGX DGX H100), NVIDIA added **in-network reduction inside the NVLink fabric**. The NVLink switch silicon can perform floating-point reductions on streaming data, analogous to what InfiniBand SHARP does for inter-node (`mod-103` Chapter 4), but for intra-node NVLink. NCCL calls this family of algorithms **NVLS** (NVLink SHARP):

- `NVLS` — single-node NVLink SHARP. All GPUs in one NVSwitch domain contribute to a reduction performed in the switch; result broadcast back.
- `NVLSTree` — tree topology where **leaves are NVLink-SHARP groups** (one group per node) and the tree spans nodes over IB. Intra-node reduction is in-switch; inter-node reduction is in-GPU-memory.
- `CollNet` / `CollNetDirect` / `CollNetChain` — the network-side counterpart that talks to InfiniBand SHARP via the CollNet plugin (`collnet/sharp` in the NCCL source). This is how IB-SHARP engagement happens.

### Why NVLS matters

On NVL72-class systems, intra-node AllReduce used to be a ring over the NVLink switch bandwidth. With NVLS, the reduction happens *inside* the NVSwitch — one-and-a-half round trips of data instead of two full rings. For 8-GPU H100 nodes with NVSwitch 3, NVLS is the fastest intra-node algorithm for most message sizes.

### Where you read it in the log

```
NCCL INFO nvls nchannels 8 nvlsIntra 1 nvlsDirect 1
NCCL INFO Algorithm = NVLS  Protocol = Simple
NCCL INFO Algorithm = NVLSTree  Protocol = Simple
```

If you expect NVLS but see Ring, check:

- Hardware generation (NVLS requires NVSwitch 3 — H100 + NVLink Switch System; NVL72 systems are the canonical case).
- `NCCL_NVLS_ENABLE` (default 1 on supported hardware; explicit `=0` disables).
- The dtype and op combination is NVLS-supported (sum/avg of bf16/fp16/fp32 on H100 NVL; other combinations fall back to copy-based).

## PAT — Parallel Aggregation Trees

**PAT** (Parallel Aggregation Trees) was introduced in NCCL 2.23 ([NCCL 2.23 announcement](https://github.com/NVIDIA/nccl/releases/tag/v2.23.4-1)). It is a tree-family algorithm specifically tuned for **AllGather** and **ReduceScatter** on large scales where ring is too long and a single tree is unbalanced.

The short version: PAT builds a *logarithmic-depth tree* with aggregation nodes that each receive from multiple children and forward to multiple parents. For AllGather, every rank's data fans out through the tree with stage-overlapped sends. For ReduceScatter, the inverse. Compared to ring, PAT keeps bandwidth good *and* cuts latency to `log N`. Compared to double-binary-tree-on-AllGather (which NCCL did not previously offer), PAT is purpose-built for the one-to-all-concat shape of AllGather.

PAT's dominant use case is **FSDP at scale** — FSDP's forward pass is AllGather-heavy, and at 1024 GPUs ring AllGather is a measurable tax on step time.

### Where you read it in the log

```
NCCL INFO Algorithm = PAT  Protocol = Simple
```

PAT is selected automatically for AllGather and ReduceScatter at message sizes and rank counts where NCCL's cost model estimates it beats Ring and Tree. On smaller scales (sub-256-GPU), Ring is usually still the pick.

## The algorithm-selection cost model

NCCL at init time builds a cost model for each (algorithm, protocol, collective, message size) combination and picks the minimum. The model lives in `src/graph/tuning.cc` in the NCCL source and is the ground-truth document. It computes:

```
time(algo, proto, size) = latency(algo, proto)       # per-step fixed cost
                       + size × ( 1/bandwidth(algo, proto, link) )
```

with per-algorithm multipliers for bytes-on-the-wire. Each link in the topology contributes a bandwidth number (NVLink: NVLink generation; IB: HCA rate; SHARP: aggregate across tree). The cost is computed for every message size in a logarithmic sweep at init, cached in a table, and used per-collective-call.

Two consequences:

- **Algorithm selection is baked at init, not at call time.** A sub-optimal pick for a specific tensor size is NCCL's model misfiring; you can override with `NCCL_ALGO=…` per-rank env.
- **Topology misconfiguration produces miscalibrated cost.** If NCCL thinks you have 1× 200 Gb/s NIC per GPU when you have 4× 400 Gb/s NICs, the model picks IB at a 16× bandwidth penalty and the algorithm choice follows. Fix topology first; tune algorithms after.

### Protocol selection

In parallel to algorithm selection, NCCL picks a **protocol** per collective + message size. The default order is:

| Message size (rough) | Default protocol |
|---|---|
| < ~4 KiB | LL |
| ~4 KiB – ~1 MiB | LL128 |
| > ~1 MiB | Simple |

`NCCL_PROTO=LL,LL128,Simple` restricts or re-orders the preference. `NCCL_PROTO=Simple` alone forces Simple everywhere — useful as a baseline when you suspect LL128 is misbehaving (rare, but occasionally relevant on DGX-A100-generation hardware).

## The algorithm × protocol × collective selection table

A truncated view of what NCCL picks on a typical 8-node × 8-GPU H100 cluster with NDR IB + NVSwitch 3, for AllReduce on bf16:

| Message size | Likely algorithm | Likely protocol | Why |
|---|---|---|---|
| 8 KiB | Tree | LL | log-depth latency wins; LL packs flag in payload |
| 64 KiB | Tree or NVLSTree | LL128 | still latency-bound; LL128 cuts bw tax |
| 1 MiB | NVLSTree | LL128 | NVLS intra-node + tree inter-node |
| 16 MiB | NVLSTree or NVLS+Ring | Simple | bandwidth matters more than latency |
| 256 MiB | Ring or NVLS | Simple | bandwidth-bound regime |
| 1 GiB | Ring | Simple | ring is bandwidth-optimal at large |

With SHARP engaged (`NCCL_COLLNET_ENABLE=1` + healthy SHARP):

| Message size | Likely algorithm |
|---|---|
| 8 KiB | CollNetChain or NVLSTree |
| 64 KiB – 16 MiB | NVLSTree + CollNet (SHARP) |
| > 16 MiB | NVLS + CollNet (SHARP) or Ring |

Exact crossover sizes vary by `N`, by node count, by HCA generation. The only authoritative answer for your fabric is to run the sweep (Chapter 7) and read the logs.

## Algorithm × collective matrix

Not every algorithm supports every collective:

| Algorithm | AllReduce | AllGather | ReduceScatter | Broadcast | Reduce | SendRecv |
|---|---|---|---|---|---|---|
| Ring | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Tree (double-binary) | ✓ | — | — | ✓ | ✓ | — |
| NVLS | ✓ | ✓ | ✓ | — | — | — |
| NVLSTree | ✓ | — | — | — | — | — |
| PAT | — | ✓ | ✓ | — | — | — |
| CollNet (SHARP) | ✓ | — | — | ✓ | ✓ | — |
| (implicit) P2P | — | — | — | — | — | ✓ |

You will see this reflected in `NCCL_ALGO=` behaviour — forcing `NCCL_ALGO=Tree` for an AllGather job will silently fall back to Ring because Tree does not implement AllGather. The debug log will say so.

## AllToAll and sendrecv

**AllToAll** is not in NCCL's canonical "algorithm" list. It is implemented as a pattern of pairwise SendRecv calls wrapped in `ncclGroupStart()` / `ncclGroupEnd()` to batch the launches. The "algorithm" for AllToAll is effectively:

- Each rank posts N-1 sends and N-1 receives.
- NCCL batches them into a single kernel launch per channel.
- Transport is picked per-pair (NVLink for intra-node, IB for inter-node).

On MoE workloads AllToAll is the dominant cost; the tuning levers are channel count (`NCCL_MAX_NCHANNELS`), QP pre-connect (`NCCL_IB_QPS_PER_CONNECTION`), and ensuring the HCA-to-GPU mapping is topologically sane. Recent NCCL versions have added AllToAllv-specific improvements; follow the [NCCL CHANGELOG](https://github.com/NVIDIA/nccl/blob/master/CHANGELOG.md) for the current state.

## How to read an algorithm-selection log line

A production `NCCL_DEBUG=INFO` log from a healthy 1024-GPU run has lines like:

```
NCCL INFO Channel 00/16 :    0   1   8   9   …
NCCL INFO Channel 01/16 :    0   2  16  18   …
NCCL INFO 16 coll channels, 16 nvls channels, 16 p2p channels
NCCL INFO Connected all rings
NCCL INFO Connected all trees
NCCL INFO threadThresholds 8/8/64 | 8/8/64 | 512 | 512
NCCL INFO Algorithm Table (Latency | Bandwidth)
NCCL INFO AllReduce: 8/Tree/LL=…   8/Tree/LL128=…   8/Ring/Simple=…
NCCL INFO Using:  NVLSTree/LL128 (size<=1MB)   NVLS/Simple (size>1MB)
```

The last two lines are the **selection table**. For each (collective, protocol, algorithm) tuple NCCL prints a modelled time; the `Using:` line summarises which combination wins at which size. Reading that line is how you confirm — before you even run a workload — that NCCL picked what you expected it to pick.

If you expected NVLSTree but the table shows Ring winning at 1 MiB, the cost-model inputs are wrong. The likely causes:

- Topology discovery broken (NVLS unavailable so NCCL never evaluates it).
- `NCCL_ALGO` excluded NVLS.
- HCA bandwidth mis-estimated (NIC model not recognised; `NCCL_TOPO_FILE` can fix).

## NCCL_ALGO — when to override

Default behaviour (`NCCL_ALGO` unset) lets NCCL pick. Override only when:

- You've measured that NCCL's pick is wrong on your workload and know the right one.
- You're forcing a specific algo to characterise a regression (A/B test Ring vs. NVLS at 64 MiB).
- You've disabled a feature intentionally — e.g., `NCCL_ALGO=Ring` to skip NVLS when debugging an NVLS-specific bug.

The syntax is a comma-separated preference list:

```bash
NCCL_ALGO=NVLS,NVLSTree,Tree,Ring
NCCL_ALGO=^NVLS                 # exclude NVLS, allow all others
NCCL_ALGO=Ring                  # force Ring only
```

Document the choice in your job config — the "why" matters when a future operator sees it.

## Summary

- Every AllReduce algorithm trades **bytes-per-rank** against **steps-per-rank**. Ring is bandwidth-optimal; double-binary-tree is latency-optimal and bandwidth-balanced; NVLS/CollNet (SHARP) cheats the trade-off by doing the reduction in silicon.
- **Ring** wins for large messages; **Tree (double-binary)** wins for small-to-medium at scale; **NVLS/NVLSTree** are the intra-node NVLink-SHARP family on NVL72-class systems; **PAT** is a logarithmic-depth tree for AllGather / ReduceScatter at scale, new in NCCL 2.23.
- Below the algorithm sits the **protocol** (Simple / LL / LL128) that governs how a chunk signals readiness. Default: LL for tiny, LL128 for medium, Simple for large.
- NCCL's **cost model** (in `src/graph/tuning.cc`) picks algorithm + protocol per message size at init time. Reading the "Algorithm Table" and "Using:" lines in `NCCL_DEBUG=INFO` confirms the pick.
- The algorithm × collective matrix is **not complete**: Tree does not implement AllGather, NVLSTree is AllReduce-only, PAT is AllGather/ReduceScatter-only. Forcing an unsupported combination silently falls back.
- Algorithm selection is downstream of topology. **Fix topology first, tune algorithms second.**
- `NCCL_ALGO` overrides the pick; use it with measurements, not hope, and document the "why."
