# nccl-tests Sweeps and Spotting Divergence

Qualifying a cluster's collective performance is a measurement discipline, not a feelings exercise. The tool is [nccl-tests](https://github.com/NVIDIA/nccl-tests), the gold-standard harness NVIDIA ships. The deliverable is a **sweep** — a grid of (collective × message size × rank count) runs — that produces a known-good baseline against which every future configuration change is compared. Learning to run the sweep, interpret the numbers, and spot the first divergence from theoretical is the fabric-side signal that a cluster is healthy.

This chapter teaches you what to measure, how to measure it, and — critically — how to tell "this is the real algorithm's ceiling" from "this is a bug."

Primary references:

- [nccl-tests on GitHub](https://github.com/NVIDIA/nccl-tests) — the harness and its README.
- [NCCL performance tuning blog](https://developer.nvidia.com/blog/doubling-all2all-performance-with-nvidia-collective-communication-library-2-12/) — NVIDIA's own worked examples.
- [Bandwidth model in NCCL source](https://github.com/NVIDIA/nccl/blob/master/src/graph/tuning.cc) — the formulas NCCL uses internally; worth reading.

## Why a sweep and not a point measurement

A single AllReduce number at a single size tells you one point on a curve. The curve itself tells you:

- Whether NCCL's algorithm crossover is where you expect (small → Tree, large → Ring/NVLS, see Chapter 2).
- Whether there is a "shelf" or "cliff" at some message size (algorithm switch, cache / channel effect, PCIe generation boundary).
- Whether the bandwidth plateau at large messages hits the fabric's theoretical ceiling.
- Whether rank-count scaling is linear-ideal, linear-with-overhead, or sub-linear.

A sweep shows all four. A single number tells you none. The 2-hour investment in building a baseline sweep pays back the first time a vendor driver upgrade produces a 20 % regression at 8 MiB AllReduce and you can point to the exact message-size shelf.

## The two numbers: algbw vs. busbw

nccl-tests prints two columns for every run: **algbw** (algorithmic bandwidth) and **busbw** (bus bandwidth). Mixing them up is the most common interpretation mistake.

### algbw — "pretend it's just a copy"

**algbw** is the application-visible bandwidth: how fast, in bytes per second, the collective delivered its result from the *API user's* point of view.

```
algbw = S / t
```

where `S` is the message size per rank and `t` is the time for the collective call. If you call `allreduce` on a 1 GiB tensor and it completes in 100 ms, `algbw = 10 GiB/s`.

**algbw does not scale with `N`.** On `N` ranks, each rank sees its own `S` bytes delivered in time `t`; the algbw per rank is independent of how many other ranks participated. This is the number a *user* of NCCL cares about: "how fast is my gradient sync?"

### busbw — "normalise by the algorithm's wire cost"

**busbw** is algbw rescaled by the per-rank byte cost of the algorithm. The scaling constant is picked so that busbw equals the per-rank-NIC bandwidth when the algorithm is running at hardware line-rate.

For Ring AllReduce, where each rank puts `2(N-1)/N × S` bytes on the wire per call:

```
busbw = algbw × 2(N-1)/N
```

For AllGather and ReduceScatter, where each rank's wire cost is `(N-1)/N × S`:

```
busbw = algbw × (N-1)/N
```

For Broadcast, Reduce — different factors (see the nccl-tests README for the exact table).

**busbw is the number that stays constant across `N` at line-rate.** If your Ring AllReduce is running at NIC line-rate, busbw ≈ NIC line-rate at both `N=8` and `N=1024`. This is the number you compare against hardware spec.

Rule of thumb:

- **Use algbw** to answer "how fast is my workload?"
- **Use busbw** to answer "is my fabric running at line-rate?"

### Why both matter

A classic beginner mistake: "busbw is bigger than NIC line-rate — something's wrong." No — on a job using NVLS or SHARP, where the reduction happens in silicon and bytes-on-wire is *less* than the ring model assumes, busbw *exceeds* the ring-model NIC rate because the formula over-counts the wire cost. That's a feature, not a bug: it signals the algorithm cheat-coded past the ring's bandwidth lower bound.

For Ring: busbw ≤ NIC line-rate always. For NVLS / CollNet: busbw can exceed NIC line-rate — and that's how you confirm NVLS / SHARP engaged.

## Theoretical ceilings

Before you run the sweep, calculate what the ceiling should be. Without a ceiling, you cannot say the measurement is good or bad.

### Intra-node ceiling

The bottleneck between two GPUs in one host:

- **NVLink 4 (A100 generation)** — 600 GB/s bidirectional per GPU to the NVSwitch fabric. Effective per-direction: ~300 GB/s.
- **NVLink 4 (H100 HGX)** — 900 GB/s bidirectional per GPU. Per-direction: ~450 GB/s.
- **NVLink 5 (NVL72, GB200)** — 1.8 TB/s bidirectional per GPU. Per-direction: ~900 GB/s.
- **PCIe Gen5 x16** — 128 GB/s bidirectional (for systems without NVLink).

For an intra-node AllReduce on 8 GPUs, Ring over NVLink saturates when all 8 GPUs sustain their per-direction NVLink rate concurrently. Busbw ≈ per-direction NVLink BW. With NVLS engaged, the reduction in-switch cuts byte-counts and busbw can exceed the ring bound.

### Inter-node ceiling

The bottleneck between two hosts:

- **NDR IB (ConnectX-7)** — 400 Gb/s per port, effective ~388 Gb/s after FEC and framing, application-level ~48 GB/s *per direction, per port*. With 8 ports per host and GPUDirect, ~384 GB/s aggregate per direction.
- **XDR IB (ConnectX-8)** — 800 Gb/s per port, effective ~775 Gb/s, application-level ~96 GB/s per direction per port.
- **EFA v3 (AWS P5)** — effectively ~100 GB/s per direction aggregate per instance (3200 Gbps per instance across 32× NICs).
- **RoCE / Spectrum-X 400 Gb/s** — same math as NDR IB; ~48 GB/s per direction per port minus RoCE-specific headers.

For inter-node AllReduce on N nodes, Ring busbw ≤ per-NIC BW × NICs-per-host. On HGX H100 + NDR, that's ~384 GB/s theoretical, measured ~300-350 GB/s depending on topology and GDR configuration.

### SHARP ceiling

With CollNet / SHARP engaged on IB, the inter-node wire cost drops to roughly `1×S` per rank (rank sends partial, receives result), compared to Ring's `2(N-1)/N × S`. Theoretical busbw with SHARP is ≈ `2 × ring-busbw` at scale. Measured depends on the SHARP tree's balance; at ~1024 GPUs expect 1.5-2× ring-busbw.

### Build the ceiling table before you run the sweep

Fill this in with numbers from your hardware's spec sheet before measuring:

| Topology | Theoretical busbw (ring) | Theoretical busbw (NVLS/SHARP) |
|---|---|---|
| 8× H100 one node, NVLink 4 | ~370 GB/s | ~500 GB/s (NVLS engaged) |
| 64× H100, 8 nodes, NDR IB | ~300 GB/s | ~500 GB/s (SHARP engaged) |
| 1024× H100, 128 nodes, NDR IB | ~280 GB/s | ~500 GB/s (SHARP-at-scale) |

Measured numbers below the theoretical by more than 10-15 % is a divergence. Diagnose before you accept it as the new baseline.

## Running the sweep

### Standard commands

```bash
# AllReduce — the headline
mpirun -np 1024 --hostfile hosts \
    -x NCCL_DEBUG=INFO -x NCCL_IB_HCA -x NCCL_SOCKET_IFNAME \
    -x LD_LIBRARY_PATH \
    ./build/all_reduce_perf \
        -b 8                    # begin at 8 B
        -e 1G                   # end at 1 GiB
        -f 2                    # factor-of-2 steps
        -g 1                    # one GPU per rank
        -n 10                   # 10 iterations per size
        -w 5                    # 5 warmup iterations
        --check 0               # no result verification (faster)

# AllGather
./build/all_gather_perf -b 8 -e 1G -f 2 -g 1 -n 10 -w 5

# ReduceScatter
./build/reduce_scatter_perf -b 8 -e 1G -f 2 -g 1 -n 10 -w 5

# Broadcast
./build/broadcast_perf -b 8 -e 1G -f 2 -g 1 -n 10 -w 5

# SendRecv — pairwise, used in pipeline-parallel measurement
./build/sendrecv_perf -b 8 -e 1G -f 2 -g 1 -n 10 -w 5

# AllToAll
./build/alltoall_perf -b 8 -e 1G -f 2 -g 1 -n 10 -w 5
```

### Output format

Standard nccl-tests output (edited for clarity):

```
#       size         count    type   redop    root    time  algbw  busbw  #wrong
#        (B)    (elements)                             (us)  (GB/s) (GB/s)
         8             2    float     sum      -1    12.34   0.00   0.00      0
       128            32    float     sum      -1    13.11   0.01   0.02      0
     ...
  16777216       4194304    float     sum      -1   421.5   39.8   79.5      0
  33554432       8388608    float     sum      -1   790.2   42.5   85.0      0
  67108864      16777216    float     sum      -1  1551.3   43.3   86.5      0
 134217728      33554432    float     sum      -1  3056.8   43.9   87.8      0
 268435456      67108864    float     sum      -1  6047.5   44.4   88.7      0
 536870912     134217728    float     sum      -1 12008.6   44.7   89.4      0
1073741824     268435456    float     sum      -1 23862.4   45.0   89.9      0
# Out of bounds values : 0 OK
# Avg bus bandwidth    : 45.21 GB/s
```

Numbers to pay attention to:

- **The last few rows (large messages)** — that's the bandwidth-bound regime, closest to theoretical busbw. Compare these against your ceiling.
- **The shape of the busbw column** — should rise with size, plateau around 70-90 % of peak, flat at high sizes. Non-monotonic rise, premature plateau, or a dip at a specific size is the "first divergence" you're looking for.
- **The algorithm NCCL picked at each size** — not in the sweep output; cross-reference with `NCCL_DEBUG=INFO` log's "Using:" line.

### Stride the rank count

Run the sweep at multiple rank counts: 8, 64, 256, 1024. The algbw column should rise with size the same way at every rank count; busbw should be roughly constant across rank counts at large sizes (since busbw is the per-rank-NIC-BW number).

If busbw drops as `N` grows, your fabric is not scaling linearly — either the network is congested (add to the triage list) or NCCL has picked an algorithm that is wire-cost-super-linear (Ring is `2(N-1)/N` which approaches 2 for large `N` — so a small drop is expected).

## Spotting the first divergence

The most important skill in this chapter: given a sweep, spot the one number that is wrong.

### Pattern 1 — the shelf at a specific size

```
   1 MiB :  busbw = 145 GB/s
   2 MiB :  busbw = 148 GB/s
   4 MiB :  busbw =  67 GB/s    ← ← ←
   8 MiB :  busbw =  71 GB/s
  16 MiB :  busbw =  75 GB/s
```

A cliff at 4 MiB. Likely culprit: **algorithm crossover**. At 4 MiB NCCL switches from NVLSTree to Ring (or similar) and the new algorithm's ramp hasn't reached its asymptote yet. Cross-check with `NCCL_DEBUG=INFO` "Using:" line — if the crossover is at 4 MiB and busbw dips, the picked algorithm is sub-optimal for that transition.

Resolution: force a different algorithm for the dip range and re-sweep; if it closes, file a tuning override in the env config.

### Pattern 2 — the premature plateau

```
   16 MiB :  busbw =  55 GB/s
   64 MiB :  busbw =  57 GB/s
  256 MiB :  busbw =  57 GB/s
    1 GiB :  busbw =  57 GB/s
```

Plateau at 57 GB/s, theoretical 300 GB/s. Massive gap. Likely culprit: **wrong transport**. NCCL fell back to TCP or GDR is off. Check `NCCL_DEBUG=INFO | grep -iE 'Transport|GDR'`. If GDR is `Disabled`, re-enable; if transport is `Socket` instead of IB, `NCCL_IB_HCA` is wrong.

### Pattern 3 — the spike at small messages

```
    8 B   :  busbw =  0.01 GB/s     ← expected — latency dominates
  128 B   :  busbw =  0.1 GB/s
    8 KiB :  busbw =  2.3 GB/s
   64 KiB :  busbw =  0.5 GB/s      ← ← ← spike-down
  512 KiB :  busbw =  18 GB/s
```

A dip in the small-message range. Likely culprit: **protocol transition**. NCCL switched from LL to LL128 (or LL128 to Simple) at a message size where the fixed cost of the switch is more than the saved per-chunk overhead. Cross-reference `NCCL_DEBUG=INFO` for protocol per size. Override with `NCCL_PROTO` if needed.

### Pattern 4 — the N-dependent divergence

Same sweep at N=64 and N=1024:

```
   N=64:    1 GiB AllReduce busbw = 290 GB/s
   N=1024:  1 GiB AllReduce busbw = 150 GB/s
```

Busbw halved at scale. Likely culprits in decreasing order:

- **SHARP fell back.** At N=1024 the SHARP tree failed to allocate; Ring is now bandwidth-bound by the `2(N-1)/N` factor approaching 2 instead of SHARP's ~1.
- **Fat-tree congestion.** At N=64 the job fits in one spine group; at N=1024 it crosses spine-to-spine links and congestion builds.
- **Topology discovery wrong at scale.** NCCL built sub-optimal rings for large N.

Verify in order: `NCCL_DEBUG=INFO | grep -i algo` (did NVLS/SHARP engage?); UFM SHARP AM logs (tree allocation granted?); `perfquery` on spine switch ports during the run (congestion indicators?).

### Pattern 5 — asymmetric latency

The latency (time column) at tiny messages is dominated by one-hop round-trip. If one size's time is 10× others' times at the same approximate size:

```
     8 B  :  time = 12 us
    16 B  :  time = 13 us
    32 B  :  time = 118 us    ← ← ←
    64 B  :  time = 13 us
```

That is not a workload characteristic — that is a measurement artefact (one iteration got unlucky with GC or kernel preemption) or a true bug (a specific message-size quantum triggers a code path). Re-run with higher `-n` (more iterations); the median should smooth out an artefact and expose a real bug.

## Comparing against the theoretical algorithm BW

Once you have the sweep, overlay it with the theoretical algorithm BW curve. For Ring AllReduce on bf16 at N ranks, the theoretical curve is:

```
algbw(S) = S / (α + S × 2(N-1)/N / β)
```

Where `α` is per-step latency (microseconds) and `β` is per-link bandwidth (bytes/sec). Fit `α` and `β` from the small-message and large-message ends of your measured curve, then draw the theoretical curve and compare. The ratio of measured-to-theoretical at each size is your efficiency number.

Target efficiency: **>80 %** at the bandwidth-bound regime (large messages); **>50 %** at latency-bound (small messages) is acceptable because the fixed per-step cost dominates. Below those is a divergence.

NCCL's cost-model internals are in [`src/graph/tuning.cc`](https://github.com/NVIDIA/nccl/blob/master/src/graph/tuning.cc). Reading the per-algorithm formulas there tells you what NCCL *expects* each algorithm to achieve on your topology; the measured sweep tells you what it *actually* achieved. The gap is the engineering interest.

## Baseline discipline

A sweep is a static artefact; a baseline is the sweep *you commit to be the reference*.

### Capture

For every cluster, capture at job-start-after-qualification:

- `nccl-tests` output for all six collectives (allreduce, allgather, reduce_scatter, broadcast, sendrecv, alltoall).
- At rank counts: 8 (one node), 64 (one rail group), 256, 1024, full cluster.
- At message sizes: full 8 B to 1 GiB sweep.
- With the production NCCL env config.
- With `NCCL_DEBUG=INFO` log retained alongside.

Store under source control alongside your NCCL env config.

### Compare

After any change — NCCL version, firmware, driver, env-var tweak, topology file edit — re-run the sweep. Diff busbw per size. A >5 % regression at any size in any collective fails the change; roll back or investigate.

### Alert

For running production jobs, run a 5-minute micro-sweep (one collective, three sizes, one rank count) daily. Alert on >10 % deviation from baseline. This catches gradual degradations (optics cleaning schedule, growing BER, slow firmware drift) long before a user notices.

## What the sweep cannot tell you

Four things the sweep does not measure:

- **Tail latency.** The test is a steady-state average. A real workload's step time is the tail of the distribution; a 99th-percentile AllReduce 3× the median breaks training throughput even if the average is fine. For tail: wrap the collective in explicit timers in your workload, histogram.
- **Overlap with compute.** Real training overlaps backward-pass gradients with AllReduce. The sweep runs the collective alone; it tells you the *isolated* performance but not how well it will overlap with your compute kernel.
- **Memory pressure.** Nccl-tests allocates tensors but does not emulate training's memory profile. Whether you have enough room for NCCL's communication buffers under real training's HBM pressure is a different question.
- **Multi-communicator contention.** Training often creates multiple sub-communicators (tensor-parallel, data-parallel, pipeline-parallel) and runs collectives on them concurrently. The sweep uses one communicator.

Each of these is a separate measurement the training-pipeline peer or GPU performance engineer might request from you. Say so explicitly when handing over sweep results: "this is isolated collective BW; overlap and tail are separate measurements."

## Summary

- **Sweep, not a point.** The grid of collective × message size × rank count is the primary deliverable; one number tells you nothing.
- **algbw** is the user-visible bandwidth; **busbw** is algbw rescaled by per-rank wire-cost so it is comparable to NIC line-rate at the bandwidth-bound regime. Use algbw for user-facing; use busbw for fabric-health.
- **Build the ceiling table before measuring.** Per NIC, per NVLink generation, with and without SHARP/NVLS engagement. Measured < 85 % of ceiling at large messages is a divergence.
- **Five divergence patterns:** shelf at a size (algorithm transition), premature plateau (transport fallback), small-message spike (protocol transition), N-dependent divergence (SHARP fallback or congestion at scale), asymmetric latency (measurement artefact or true bug).
- **Baseline discipline:** capture a sweep per cluster after qualification, keep it in source control, re-sweep on every change, alert on daily micro-sweep regressions.
- **What the sweep does not tell you:** tail latency, overlap-with-compute, memory pressure, multi-communicator contention. Say so explicitly when handing off results.
- Nccl-tests is the primary tool; compare against NCCL's internal cost model (`src/graph/tuning.cc`) for theoretical reference.
