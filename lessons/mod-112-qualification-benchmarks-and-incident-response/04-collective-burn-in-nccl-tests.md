# Collective Burn-In — `nccl-tests` Across Node Counts

Intra-node and inter-node tiers measured components in isolation. The collective tier is the first one that measures the pod *as a pod*. `nccl-tests` runs the five dominant NCCL collectives — AllReduce, AllGather, ReduceScatter, Broadcast, SendRecv — across a range of node counts and message sizes, and the resulting curves reveal regressions that per-pair `perftest` cannot see: ECMP imbalance, rail-crossing paths, tree-vs-ring algorithm selection, straggler contamination, tuner-file drift. This chapter is about running the sweep so the curves are interpretable, reading algbw vs busbw correctly, and recognising the straggler signature.

Primary references:

- NVIDIA, *nccl-tests* — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). README, build instructions, invocation patterns.
- NVIDIA, *NCCL documentation* — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Environment variables, tuner API, collective algorithms.
- NVIDIA, *nccl-tests `PERFORMANCE.md`* — [github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md). The authoritative definition of `busbw` (the useful bandwidth number, directly comparable to the hardware ceiling) vs `algbw` (the raw payload bandwidth).
- NVIDIA, *nccl-tests performance guide* — [github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md). Per-collective busbw formulas.
- Horovod team / MPI Forum discussions of ring vs tree algorithms for AllReduce — general distributed-training context.
- Rabenseifner, R., *Optimization of Collective Reduction Operations*, ICCS 2004, Lecture Notes in Computer Science vol. 3036 — foundational paper on tree / ring algorithm selection for MPI reductions; relevant to understanding why `nccl-tests` plots curve knees where it does. [link.springer.com/chapter/10.1007/978-3-540-24685-5_1](https://link.springer.com/chapter/10.1007/978-3-540-24685-5_1).

## The five collectives — why each matters

NCCL defines several collective APIs; `nccl-tests` ships five binaries that cover the collective classes a training stack will actually invoke.

| Binary | Collective | What training uses it for |
|---|---|---|
| `all_reduce_perf` | AllReduce | Gradient sync in data-parallel; the single most important collective for most workloads. |
| `all_gather_perf` | AllGather | Sharded parameter gather (ZeRO-3, FSDP); activations in tensor parallel. |
| `reduce_scatter_perf` | ReduceScatter | Gradient shard in FSDP; often paired with AllGather. |
| `broadcast_perf` | Broadcast | Initial parameter sync at job start; checkpoint restoration. |
| `sendrecv_perf` | SendRecv (point-to-point) | Pipeline-parallel stage boundary; MoE-style gather/scatter. |

A burn-in that only exercises AllReduce misses ReduceScatter failures that only appear at ZeRO-3 scale and misses SendRecv regressions that bite pipeline-parallel jobs. All five must run.

## `algbw` vs `busbw` — the single most-confused number

`nccl-tests` prints two bandwidth columns per row:

- **`algbw`** (algorithm bandwidth) = `data_size / time`. This is the "user-visible" bandwidth: how fast the payload *appears* to move.
- **`busbw`** (bus bandwidth) = `algbw × factor`, where `factor` depends on the collective. For AllReduce ring, `factor = 2(n-1)/n` where `n` is the number of ranks; at large `n` this asymptotes to 2. For AllGather / ReduceScatter, `factor = (n-1)/n`. For SendRecv, `factor = 1`.

`busbw` is what you compare against the hardware's per-link bandwidth. If each rank's NIC is 400 Gbps nominal, each rank can push ~50 GB/s per direction; the theoretical AllReduce `busbw` ceiling is therefore ~100 GB/s (bidirectional) or ~50 GB/s (unidirectional; depends on which convention your platform's reference book uses). The number you actually measure will be lower; the gap is overhead + tree/ring choice + topology. `algbw` is a vanity metric for comparing across collectives (an AllGather `algbw` is not directly comparable to an AllReduce `algbw`).

The `busbw` ceiling you should compare against is **per-GPU NIC bandwidth**, not aggregate pod bandwidth. A 32-node AllReduce at 1 GB that reports 180 GB/s `busbw` is doing well on 400G NICs; the same test reporting 180 GB/s on 800G NICs is under-performing.

### The per-collective busbw formulas

From the `nccl-tests` performance doc, for `n` ranks:

| Collective | busbw factor | Interpretation |
|---|---|---|
| AllReduce (ring) | `2 × (n-1) / n` | Approximately 2 at large n; each byte of payload traverses each rank's NIC twice. |
| AllGather | `(n-1) / n` | Approximately 1 at large n. |
| ReduceScatter | `(n-1) / n` | Approximately 1 at large n. |
| Broadcast | `(n-1) / n` | Approximately 1 at large n. |
| SendRecv | `1` | Direct one-sender one-receiver. |

Reading: for a 64-rank AllReduce, `busbw / algbw ≈ 1.97`. Two runs with the same busbw can have different algbw depending on rank count; always compare busbw across runs.

## The sweep matrix

The Tier 3 sweep nests three axes:

- **Collective** — all five binaries.
- **Message size** — the `-b 8` (begin) to `-e 8G` (end) range, doubling with `-f 2`. Typical: 8 B to 8 GB.
- **Node count** — 2, 4, 8, 16, 32, 64, 128, 256, ..., N. A Tier-3 run at every power of two from 2 to N is the burn-in's spine.

### The canonical invocation

```
mpirun -n 1024 -N 8 \
  --bind-to none \
  -x NCCL_DEBUG=INFO \
  -x NCCL_IB_HCA=mlx5 \
  -x NCCL_TOPO_FILE=/etc/nccl-topo.xml \
  ./build/all_reduce_perf -b 8 -e 8G -f 2 -g 1 -w 20 -n 100
```

Flag catalogue:

- `-n <N>` total ranks; `-N <k>` ranks per node (set to 8 for 8-GPU hosts). `-g 1` is GPUs per thread (one GPU per MPI rank).
- `-b 8` begin size (bytes), `-e 8G` end size, `-f 2` factor (doubles). This produces one row per power-of-two size.
- `-w 20` warmup iterations, `-n 100` test iterations. Longer warmup for soak; shorter for quick sweeps.
- Launcher env is critical and often where burn-in drifts from training reality. Pin `NCCL_IB_HCA`, `NCCL_SOCKET_IFNAME`, `NCCL_TOPO_FILE`, `NCCL_ALGO` (if a specific algorithm is being validated) in the protocol script.

### The expected output shape

```
# Collective test with NCCL built into:
#
# Function: all_reduce
# Type   : float
# Redop  : sum
#
#       size         count    type   redop     root       time   algbw   busbw #wrong    time   algbw   busbw #wrong
#        (B)    (elements)                                      (us)  (GB/s)  (GB/s)              (us)  (GB/s)  (GB/s)
           8             2   float     sum       -1        31.8    0.00    0.00      0    30.7    0.00    0.00      0
          16             4   float     sum       -1        32.0    0.00    0.00      0    31.6    0.00    0.00      0
...
     1048576        262144   float     sum       -1       245.1    4.28    8.54      0   244.0    4.30    8.57      0
     4194304       1048576   float     sum       -1       821.5    5.11   10.19      0   819.1    5.12   10.22      0
   16777216       4194304   float     sum       -1      2941.0    5.70   11.37      0  2934.8    5.72   11.40      0
   67108864      16777216   float     sum       -1     11300.0    5.94   11.87      0 11270.9    5.96   11.90      0
  268435456      67108864   float     sum       -1     44692.1    6.01   11.98      0 44622.0    6.02   12.01      0
 1073741824     268435456   float     sum       -1    179126.0    5.99   11.96      0 178844.5    6.00   11.97      0
```

(This output is from a small 2-node 16-GPU AllReduce on a hypothetical fabric; numbers are illustrative.) The two three-column groups are two timing modes: "out-of-place" and "in-place." For burn-in, read the out-of-place side.

The shape:

- **Small messages.** Latency-dominated; busbw near zero.
- **Rising region.** Bus bandwidth climbs with size.
- **Plateau.** The pod hits its sustainable busbw; from here, bigger messages do not go faster.

The *knee* and the *plateau level* are the two numbers you track. The knee is where NCCL transitions from tree-dominant to ring-dominant algorithm selection; the plateau is the achievable AllReduce bandwidth on the given topology. Both are platform specific and both are what you record for the prior-pod baseline.

## The scale sweep — reading the (node count × message size) surface

The Tier 3 sweep produces a two-dimensional surface: for each node count, one busbw-vs-size curve. A healthy surface has three properties:

1. **Monotonicity in message size.** For fixed node count, busbw rises then plateaus; it does not drop off.
2. **Sub-linear degradation in node count.** As node count doubles from 8 to 16 to 32, plateau busbw should degrade by a small single-digit percent (not 2×). An AllReduce ring at 1024 ranks is only slightly slower per-byte than at 32 ranks, if the topology and tuner are right.
3. **Consistent knee position.** The knee at 8 nodes and at 64 nodes should be at comparable message sizes (within a factor of 2). A knee that shifts right at scale indicates that the small-message path is leaking into the fabric at larger scale.

A surface that violates monotonicity — busbw at 1 MB higher than busbw at 4 MB — is almost always an NCCL tuning problem: the `NCCL_ALGO` / `NCCL_PROTO` mix is forcing a bad algorithm for the "cliff" region, or `NCCL_IB_DISABLE_RDWR_LARGE` is firing when it should not. The burn-in's job is to surface the shape; the tuner fix lives in `mod-105`.

### The straggler-contaminated curve

The signal every burn-in has to recognise: one slow node drags the whole AllReduce.

A clean 32-node AllReduce at 1 GB message might be 185 GB/s busbw. The same run with one host operating at 75% of the others — perhaps because of a thermally-throttled optic, or a firmware issue on one HCA — can produce **~140 GB/s busbw**. The reduction is because ring AllReduce is as slow as its slowest link; a tree AllReduce is as slow as its slowest sub-tree. Both algorithms are straggler-limited.

The straggler signature:

- **Plateau below baseline by 10–30%.** Not a small-percentage noise; a real step down.
- **Stable.** The slow busbw is sustained; it is not a transient spike. Transient spikes are congestion; sustained slowdowns are stragglers.
- **Correlated with the slow host.** Repeating the run *excluding* the suspect host returns the baseline number. This is the straggler-isolation test.

A burn-in that reports "collective busbw is 20% lower than previous pod" without isolating to a specific host is not done. The straggler-isolation pass — detailed in Chapter 6 — is the acceptance gate's mandatory follow-up.

## The algorithm dimension — ring vs tree

NCCL chooses between **Ring** and **Tree** AllReduce algorithms dynamically, based on message size, node count, and the tuner table. `nccl-tests` by default lets NCCL choose; the burn-in can force either with `NCCL_ALGO=Tree` or `NCCL_ALGO=Ring`.

- **Ring** — each byte traverses every link in a ring. Optimal bandwidth usage at large messages; higher latency at small messages.
- **Tree** — hierarchical reduction; lower latency at small messages, worse bandwidth at large.
- **NVLS (NVLink SHARP)** — on Hopper/Blackwell NVSwitch-equipped chassis (H100, H200, and B200 HGX/DGX) NCCL supports in-switch reductions to cut intra-node traffic; NCCL enables NVLS automatically on supported hardware, and `NCCL_NVLS_ENABLE` / `NCCL_ALGO=NVLS` can be used to control or force it.
- **CollNet** (SHARP on IB) — on IB fabrics with SHARP-capable switches (e.g. Quantum-2) and the NCCL-SHARP plugin installed, NCCL can reduce inside the IB fabric when opted in with `NCCL_COLLNET_ENABLE=1`.

The Tier 3 sweep should run **each algorithm you intend production to use** explicitly:

- Default (tuner-chosen) — the "what users will see" curve.
- Ring forced — the pure-ring baseline.
- Tree forced — the tree baseline at small sizes.
- NVLS / CollNet if supported — the reduction-offload curves.

Comparing the four curves makes tuner regressions visible. If the tuner chooses Ring at a message size where Tree is clearly faster, the tuner file is out of date.

## Per-rank timing — pinning the straggler

AllReduce is synchronous; the reported busbw reflects the slowest rank. Pinning the slow rank requires per-rank timing. Two paths.

### Path 1 — NCCL profiler plugin

NCCL exposes a profiler plugin API that lets you emit per-collective per-rank timing. If the pipeline includes it, `coll_allreduce_rank_latency_seconds` is a Prometheus series indexed by `rank`. This is the production-grade signal.

### Path 2 — PyTorch Flight Recorder

Even without the profiler plugin, PyTorch's distributed Flight Recorder can be enabled on the training job:

```
export TORCH_NCCL_DUMP_ON_TIMEOUT=1
export TORCH_NCCL_TRACE_BUFFER_SIZE=20000
```

The recorder captures the last N NCCL calls per rank with timing and arguments; on timeout, each rank dumps its buffer. For burn-in this is not continuous; it is an incident-response tool. Chapter 7 uses it extensively.

### Path 3 — nccl-tests direct per-rank print

The simplest path: run `nccl-tests` with `NCCL_DEBUG=INFO` and `NCCL_DEBUG_SUBSYS=COLL`; the NCCL debug log emits per-rank per-collective timing lines. Aggregate them in post-processing:

```
NCCL INFO ... Rank 173 allreduce dur 101.2 ms  ring 0  step 4082
NCCL INFO ... Rank 174 allreduce dur 54.8  ms  ring 0  step 4082
```

Rank 173 is consistently 2× the ring mean over hundreds of steps; it is the straggler. See Chapter 6 of `mod-109` for the correlation walk from rank-ID to host.

## Multi-rail and rail-affinity burn-in

For a rail-optimised fabric, NCCL's choice of which rail to use depends on `NCCL_IB_HCA`, `NCCL_TOPO_FILE`, and the GPU ↔ NIC affinity in the topology. A burn-in that does not explicitly validate rail affinity can ship a cluster where NCCL picks the wrong rail and cross-leaf paths bite.

The explicit check:

- With `NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=NET`, look for lines like `NET/IB : Using interface ib3 for communication`. There should be one line per rank; the `ib` interface it names should be the rail the topology map says to use.
- Read the topology XML (Chapter 2) and confirm `<nic>` nodes are paired with the correct `<gpu>` nodes under the right PCIe root.

A broken topology XML can silently route all ranks through one rail instead of distributing across four. The burn-in catches this because the collective busbw will be 4× below spec; the `NCCL_DEBUG` log makes the cause legible.

## Correctness in addition to performance

`nccl-tests` reports `#wrong` — the number of mismatched elements in the result. On every row, this must be zero. A non-zero `#wrong` is silent data corruption at the collective layer — somewhere a byte flipped, a reduction produced the wrong sum, or a memory region was overwritten mid-operation. This is a Tier 3 signal that something upstream (DMA, HCA, GPU memory) is corrupting data.

A `#wrong` ≥ 1 is an immediate stop. The pod does not ship. The triage is Chapter 9's silent-data-corruption workflow; the inputs are the DCGM XID log, the HCA counter deltas, the NVLink error log.

## Soak at the collective layer

Tier 3 soak is the most load-bearing soak in the module.

- Full-cluster AllReduce, worst-message-size, run for 8–12 hours. Watch for:
  - **busbw drift** — a drop over the soak window.
  - **periodic dips** — a dip every 15 minutes points at a periodic management-plane event (SM sweep, telemetry poll, a cron job).
  - **non-zero `#wrong`** — silent data corruption under soak.
- Full-cluster SendRecv in a pipeline-parallel shape, 8–12 hours. Catches pipeline-stage stalls that AllReduce does not exercise.

The 12-hour cluster-wide AllReduce is the most expensive single run in the protocol and the one that catches the most subtle regressions. Budget the GPU-hours.

## Results schema for Tier 3

```yaml
tier: 3
tool: nccl-tests
version: 2.14.1
nccl_version: 2.22.3
started: 2026-12-02T04:11:04Z
ended:   2026-12-02T09:23:12Z
runs:
  - collective: all_reduce
    nodes: 32
    ranks: 256
    algo: auto
    results:
      - { msg_bytes: 1073741824, time_us: 12043, algbw_gbps: 712, busbw_gbps: 183 }
    verdict: pass
    #wrong: 0
    per_rank_timing: s3://burnin/pod-east-07/nccl-allreduce-32node-ranks.jsonl.gz
    straggler_candidates: []
  - collective: all_reduce
    nodes: 128
    ranks: 1024
    algo: auto
    results:
      - { msg_bytes: 1073741824, time_us: 14821, algbw_gbps: 579, busbw_gbps: 172 }
    verdict: investigate
    #wrong: 0
    per_rank_timing: s3://burnin/pod-east-07/nccl-allreduce-128node-ranks.jsonl.gz
    straggler_candidates: [dgx-317]
    notes: |
      128-node busbw plateau 172 GB/s, 6% below 32-node extrapolation of 183.
      Per-rank distribution shows dgx-317 ranks consistently 1.7× slower than fleet median.
  - collective: send_recv
    ...
```

Chapter 6's gate consumes this file verbatim.

## Common failure modes

- **Reading algbw as "bandwidth."** Someone reports "AllReduce bandwidth is 580 GB/s"; `algbw` at 1024 ranks is almost 2× `busbw`. Always cite busbw.
- **Comparing busbw across different node counts.** At small node count, busbw is lower because the `(n-1)/n` factor is further from 1. Compare at equal node count.
- **No per-rank timing collection.** A regression surfaces at 128 nodes; without per-rank timing, you have no way to attribute it. Enable `NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=COLL` for every burn-in run that matters; archive the log.
- **Wrong `NCCL_IB_HCA` glob.** `NCCL_IB_HCA=mlx5` matches every HCA, including storage rails. `NCCL_IB_HCA=mlx5_0,mlx5_1,mlx5_2,mlx5_3` picks the compute rails explicitly. Validate in the `NCCL_DEBUG` log.
- **Skipping SendRecv.** Pipeline-parallel workloads invoke SendRecv, not AllReduce. A burn-in without SendRecv ships a cluster that passes "the AllReduce test" but breaks pipeline-parallel jobs.
- **Ignoring `#wrong`.** Non-zero `#wrong` is a correctness failure, not a performance failure. Stop and triage.
- **Running only `-N 8 -g 1`.** Some setups invoke `nccl-tests` with one process per node and `-g 8`; this changes the host-to-NIC mapping. Match the mode your training stack uses (per-GPU process is the common case).

## Hand-back criteria specific to collective

- Any collective reports non-zero `#wrong` at any (size, node count): correctness failure; stop.
- Full-cluster AllReduce plateau busbw below 85% of prior-pod baseline or vendor pod-spec: hand-back to vendor, with the per-rank timing attached.
- Straggler identified by per-rank timing, isolation test confirms: specific host handed back.
- Full-cluster soak drift > 5% busbw loss over 8 hours: investigate; if attributable to a specific host, hand-back.
- Rail-affinity verification shows NCCL picking the wrong rail on any rank: fix topology XML; do not accept the pod with the bug.

## Summary

- Tier 3 validates the full cluster running the collectives the training stack will actually invoke. Five binaries, three axes (collective × message size × node count).
- `busbw` is the comparable bandwidth; `algbw` is a per-rank figure that cannot be compared across collectives or node counts.
- The sweep surface should be monotonic in message size, sub-linear in node count, and have a stable knee. Violations are tuner / topology / straggler bugs.
- The straggler signature is a plateau below baseline, sustained, and reproducible after excluding one host.
- Pin per-rank timing for every run that matters; without it, regressions cannot be attributed.
- Correctness: `#wrong` must be zero. Any non-zero result stops the burn-in.
- Rail affinity: validate `NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=NET` output. One rail per rank; right rail per topology.
- 8–12 hour cluster soak is the module's most load-bearing stability check.

Chapter 5 picks up with the end-to-end tier: OSU microbenchmarks, MLPerf Training / HPC, HPL and HPL-MxP, and HPCG — the integrating tests whose published rules give the burn-in its external reference points.
