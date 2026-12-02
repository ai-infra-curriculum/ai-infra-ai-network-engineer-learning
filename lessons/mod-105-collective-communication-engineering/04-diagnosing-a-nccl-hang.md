# Diagnosing an NCCL Hang End-to-End

"The training job is hung" is the most common distributed-AI incident. In 95 % of real cases the symptom is the same: every GPU on every node shows 100 % utilisation (actually busy-waiting in the NCCL kernel), no progress for minutes, PyTorch's watchdog eventually kills the job with a `NCCL watchdog` traceback. Resolution depends on identifying *which layer* stalled — the fabric, the collective library, the GPU, or the framework on top. The decision tree in this chapter is the one you follow end-to-end.

The goal of the chapter: when the alarm pages you, you can answer "fabric or software?" with evidence, not with a shrug, within 30 minutes.

Primary references:

- [NCCL's own debug guidance](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting.html) — short but authoritative.
- [NCCL `ncclCommGetAsyncError`](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/api/comms.html#ncclcommgetasyncerror) — the NCCL side of error surfacing.
- [PyTorch distributed troubleshooting](https://pytorch.org/docs/stable/distributed.html#troubleshooting) — the framework-side watchdog and debug env vars.
- [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) — the per-kernel timeline tool.
- [linux-rdma perftest](https://github.com/linux-rdma/perftest) — the fabric-side reproducer.

## The hang taxonomy

Hangs cluster into four root-cause buckets. The triage decision tree below maps the signature you see to the bucket.

| Bucket | Root cause | Fabric-side or framework-side? | Signature |
|---|---|---|---|
| **A. Fabric** | Link down, QP error, HCA fault, SHARP tree lost, dropped packet with retries exhausted | Fabric | `NCCL WARN` referencing `ibv_*` error; IB counters moving |
| **B. Collective mismatch** | Ranks called different collectives or different sizes | Framework | NCCL watchdog timeout, traceback at matching `allreduce` / `allgather` line |
| **C. Rank unreachable** | A rank has died or never joined; the rest wait for it | Framework / infra | One rank stuck in `ncclCommInitRank`; `nvidia-smi` shows no process on one host |
| **D. Deadlock in framework** | Two sub-communicators called collectives in different orders; `torch.compile` reordered an op across a group boundary | Framework (handoff to training-pipeline-engineer) | All ranks waiting on different collectives; traceback shows different ops on different ranks |

Your job (fabric-side owner) is to confidently classify into A, and *rule out* A to hand off to the peer who owns B/C/D.

## Step 0 — collect context before touching anything

When paged:

1. **Confirm the job is actually hung** (vs. "slow"). `ps` on each rank: is there progress in the log? Is `nvidia-smi` showing kernels running and GPU memory held? A hang has steady utilisation at 100 % with no step counter advancing.
2. **Capture the state.** Before you touch anything:
   - `dmesg | tail -200` on every node — IB/driver errors frequently land in dmesg.
   - `nvidia-smi` on every node — kernels running? Rank present?
   - `ibstat` on every node — link up? LID assigned?
   - Collect NCCL logs if `NCCL_DEBUG=INFO` was enabled. If it wasn't, learn: the next incident will have them because you will have added them (Chapter 3).
3. **Note the time.** The decision tree depends on *when* the hang started vs. recent changes (deploy, firmware update, model change).

Without `NCCL_DEBUG=INFO`, step 1 of diagnosis is "re-run with it" — which is why Chapter 3 is adamant about setting it everywhere by default.

## Step 1 — the NCCL debug log

The first authoritative source. Grep patterns:

```bash
# Explicit NCCL errors
grep -i 'NCCL WARN\|Call to ibv_' nccl.log

# The algorithm NCCL picked (confirms no silent fallback)
grep -i 'Using\|Algorithm.*Protocol' nccl.log

# The NICs it bound
grep -i 'NIC\|HCA\|GDR' nccl.log

# Topology discovery
grep -i 'Channel 00/\|NCCL INFO Trees' nccl.log
```

### What a healthy init looks like

```
NCCL INFO Bootstrap: Using eth0:10.0.0.42<0>
NCCL INFO Channel 00/08 :    0   1   2   3   4   5   6   7
...
NCCL INFO 8 coll channels, 8 nvls channels, 8 p2p channels
NCCL INFO Connected all rings
NCCL INFO Connected all trees
NCCL INFO Using:  NVLSTree/LL128 (size<=1MB)  NVLS/Simple (size>1MB)
NCCL INFO comm 0x... rank 0 nranks 1024 cudaDev 0 nvmlDev 0 busId ... commId ...
```

If "Connected all rings" / "Connected all trees" does not appear, the communicator did not finish init — the hang is at `ncclCommInitRank`, not at the first collective.

### Common log patterns that resolve to bucket A

```
NCCL WARN NET/IB : Got completion with error 12, opcode 0
NCCL WARN Call to ibv_post_send failed
```

`ibv_*` error in the log → fabric-side (bucket A). The completion error codes (`IBV_WC_RETRY_EXC_ERR = 12`, `IBV_WC_RNR_RETRY_EXC_ERR = 13`, `IBV_WC_REM_ACCESS_ERR = 10`, etc.) are defined in [rdma-core verbs.h](https://github.com/linux-rdma/rdma-core/blob/master/libibverbs/verbs.h). Each has a specific triage path (see below).

```
NCCL INFO ... fell back to Ring from NVLS
```

Silent fallback. Tells you SHARP broke; still potentially a fabric issue (SHARP AM lost tree) or a config issue.

```
NCCL INFO Bootstrap: Error: Connect to 10.0.0.42<34567> failed: Connection refused
```

TCP bootstrap failure — bucket C (rank unreachable) or a `NCCL_SOCKET_IFNAME` misconfig.

### Common log patterns that resolve to bucket B/C/D

```
NCCL WARN Timeout on collective: expected N ranks, received M
```

Rank mismatch — a rank is late or missing. Likely C (rank died) or D (collective-ordering deadlock).

PyTorch watchdog traceback with no NCCL warning:

```
Watchdog caught collective operation timeout: WorkNCCL(SeqNum=12345, OpType=ALLREDUCE, …)
```

Framework-side. The NCCL side is not reporting an error; the collective is blocked waiting for a participant that is doing something else or never arrived. Hand off to the training-pipeline peer with (a) the SeqNum, (b) the op type, (c) whether the mismatch is across ranks.

## Step 2 — fabric-side evidence

If step 1 points toward bucket A (or if you want to rule it out), gather fabric evidence.

### IB counters

On every node holding a participating rank:

```bash
# Current counters
perfquery -x        # extended; shows PortRcvData / PortXmitData / errors

# Delta since reset
perfquery -r        # reset then print — careful, destructive

# UFM web UI or ufm_rest — per-link counter history (preferred for correlation)
```

Counters to inspect:

- **`PortRcvErrors`, `SymbolErrors`, `LocalLinkIntegrityErrors`** — link-layer issues. Non-zero and growing → cable / SerDes / FEC. Correlate with `mlxlink -q`.
- **`PortRcvDiscards`, `PortXmitDiscards`** — the HCA / switch dropped a packet at ingress / egress. Usually buffer-pressure related (congestion).
- **`PortXmitWait`** — cumulative time the port had packets to send but no credits. Elevated means the far-side is not granting credits (link-layer flow control stall).
- **`ExcessiveBufferOverrunErrors`** — PFC/credit broke; packet arrived faster than buffer drained. Usually a configuration bug on RoCEv2 (PFC not propagating).

For RoCEv2 specifically, also pull ECN and PFC counters from the switch CLI (NVIDIA Spectrum / Cumulus: `show interface ethernet X counters priority-flow-control`). PFC misconfiguration manifests here before it manifests in NCCL.

### Link health

```bash
mlxlink -d /dev/mst/mt4125_pciconf0 -p 1 --port_type IB -c   # FEC / BER
iblinkinfo | grep -i down                                    # any link down
ibstat                                                       # per-port health summary
```

On NDR/XDR (PAM4), marginal links show up as elevated FEC correction counts long before they go down. `mlxlink`'s FEC histogram is the early-warning indicator.

### perftest — the fabric reproducer

If NCCL hangs on a specific rank pair, run perftest between those two HCAs to isolate the fabric from the GPU / NCCL stack:

```bash
# On "server" rank's host
ib_write_bw -d mlx5_0 -i 1 --report_gbits --duration=10

# On "client" rank's host
ib_write_bw -d mlx5_0 -i 1 --report_gbits --duration=10 server-hostname

# GPUDirect variant
ib_write_bw -d mlx5_0 -i 1 --use_cuda=0 --use_cuda_bus_id=<GPU busid> server-hostname
```

If perftest fails or runs at a fraction of expected throughput, fabric-side (bucket A). If perftest is clean at full line-rate, fabric between these two HCAs is fine; the problem is in NCCL or above.

Full qualification procedure: `mod-103` Chapter 2 and 6. In an incident, the bandwidth + latency check between the two failing ranks is enough.

## Step 3 — nccl-tests reproducer

Before dragging the full training job into the investigation, reproduce the hang with [nccl-tests](https://github.com/NVIDIA/nccl-tests) — the minimal-surface-area NCCL workload:

```bash
# Launch across the same rank topology as the failing job
mpirun -np 1024 --hostfile hosts \
    -x NCCL_DEBUG=INFO -x NCCL_DEBUG_SUBSYS=NET,TUNING \
    -x LD_LIBRARY_PATH -x NCCL_IB_HCA -x NCCL_SOCKET_IFNAME \
    ./build/all_reduce_perf -b 8 -e 1G -f 2 -g 1
```

Three possible outcomes:

1. **nccl-tests also hangs.** Fabric-side or NCCL-level (not framework). You have simplified the reproducer by eliminating PyTorch.
2. **nccl-tests runs clean but numbers are off.** NCCL is working but something is misconfigured; compare against baseline busbw (Chapter 7).
3. **nccl-tests is clean.** The hang is framework-side (bucket D) or workload-specific. Hand off.

nccl-tests is also the tool for A/B comparisons: run with the known-bad config, run with a tweak, measure the delta.

## Step 4 — Nsight Systems for the per-kernel view

[Nsight Systems](https://developer.nvidia.com/nsight-systems) (`nsys profile`) captures a per-kernel timeline with CUPTI trace of NCCL kernels. When the hang reproduces under a short run:

```bash
nsys profile -o nccl-hang-%p \
    --trace=cuda,nvtx,osrt \
    --cuda-event-trace=true \
    ./your-launcher ./your-job
```

Open the resulting `.nsys-rep` in Nsight Systems GUI. What you are looking for:

- **Which rank is stuck in which kernel.** NCCL kernels are named `ncclKernel_AllReduce_RING_LL128_Sum_bf16` (or similar). If 7 ranks are in AllReduce at seqnum 123 and 1 rank is in AllGather at seqnum 124, you have found a collective-ordering mismatch (bucket D).
- **Per-channel progress.** Multiple channels launch per collective; if one channel never completes while others do, the fault is a per-channel transport issue (bucket A, on a specific NIC/pair).
- **Stream serialisation.** A collective stream blocked waiting on a compute stream is a framework-side (bucket D) issue; a collective stream progressing but never producing a completion record is a transport issue (bucket A).

Nsight evidence pins the hang to a specific kernel, a specific channel, a specific rank — which is the artefact you include in the escalation.

## Step 5 — the triage decision tree

```
                        ┌─────────────────────────┐
                        │   Job appears hung       │
                        └────────────┬────────────┘
                                     │
                       ┌─────────────▼─────────────┐
            YES ◄──── │  NCCL_DEBUG=INFO log       │ ────► NO ─► re-enable and reproduce
                       │  present and readable?     │
                       └─────────────┬─────────────┘
                                     │
                       ┌─────────────▼─────────────┐
                       │  'NCCL WARN' or ibv_*      │
            YES ─────► │  error in log?             │────► NO
             │         └─────────────┬─────────────┘       │
             │                       │                     │
             ▼                       │                     ▼
   ┌─────────────────┐                │        ┌─────────────────────────┐
   │ BUCKET A        │                │        │ Per-rank log tail:       │
   │ Fabric side     │                │        │ all ranks at same        │
   │                 │                │        │ collective seqnum?       │
   │ Collect:        │                │        └──────────┬──────────────┘
   │ - ibstat        │                │                   │
   │ - perfquery     │                │          YES ◄────┤───► NO
   │ - mlxlink       │                │           │       │      │
   │ - UFM / switch  │                │           │       │      ▼
   │   counters      │                │           │       │  BUCKET D
   │                 │                │           │       │  Framework deadlock
   │ perftest between │                │           │       │  → hand off to peer
   │ the failing pair │                │           │       │  (training-pipeline)
   │ to isolate.     │                │           ▼       │
   └────────┬────────┘                │     ┌────────────┴─────┐
             │                        │     │ nvidia-smi on     │
             ▼                        │     │ every host: rank  │
         [root cause]                 │     │ present?          │
                                      │     └────────┬──────────┘
                                      │              │
                                      │      YES ◄───┼───► NO
                                      │       │      │      │
                                      │       ▼      │      ▼
                                      │  BUCKET B    │  BUCKET C
                                      │  Size/op     │  Rank died
                                      │  mismatch    │  → infra/scheduler
                                      │              │
                                      └──────────────┘
```

### Transition table — common NCCL error codes to bucket

| Error / signature | Likely root cause | Bucket | First action |
|---|---|---|---|
| `IBV_WC_RETRY_EXC_ERR (12)` | ACK not received; link / route issue | A | `perfquery` on both ports; check `PortRcvErrors` |
| `IBV_WC_RNR_RETRY_EXC_ERR (13)` | Receiver had no WQEs posted / buffer full | A/B | Check if NCCL version matches; GDR misconfig |
| `IBV_WC_REM_ACCESS_ERR (10)` | Memory region access violation | A | Driver / HCA fault; `dmesg` on remote host |
| `IBV_WC_LOC_LEN_ERR (1)` | WR length mismatch | A/software bug | Likely NCCL bug — upgrade / file |
| `NET/Socket: connect failed` | TCP bootstrap can't reach peer | C | `NCCL_SOCKET_IFNAME` check; rank dead |
| `Rank X has no peer` | Topology / rank-count mismatch | D | Framework misuse — different group sizes |
| `Watchdog caught collective timeout, SeqNum=X` | Collective-ordering mismatch | B/D | Compare per-rank traceback |
| `Fell back to Ring from NVLS` | SHARP engagement broke | A/C | UFM SHARP AM logs; `sharp_am` |

## Ruling out fabric — the "clean certificate"

The handoff to the training-pipeline peer is only credible if fabric is affirmatively clean. "I didn't see an IB error" is not enough. The clean certificate:

1. **`ibstat` on every participating node** — all ports up, Active MTU 4096 (NDR), correct LID assigned.
2. **`perfquery` deltas during the window** — `PortRcvErrors`, `SymbolErrors`, discards all zero; counters stable.
3. **UFM / switch CLI** — no port events in the hang window; no SHARP AM failures.
4. **perftest between a sampled pair** — line-rate bandwidth, expected latency.
5. **nccl-tests reproducer** — runs clean; or reproduces the hang with no fabric errors.

Collect the five artefacts into a ticket and hand off. The peer can trust the fabric is not the cause. Without the artefacts, the loop re-enters with "did you check…?" questions and you lose a day.

## Four common traps

**Trap 1: "The job hung in `ncclCommInitRank`."** This is almost always a TCP bootstrap problem (`NCCL_SOCKET_IFNAME`) or a NIC-not-up issue. The InfiniBand transport has not been touched yet; checking IB counters will show silence. The fix is upstream of IB.

**Trap 2: "One rank has `IBV_WC_RETRY_EXC_ERR` and the others are fine."** The tempting read is "that rank's NIC broke." The equally-likely read is "that rank's *peer* in the current ring/tree failed, and this rank is the one reporting the dead silence." Check the peer rank's host; often the peer has a dmesg entry while the reporting rank's host looks clean.

**Trap 3: "SHARP fell back; treat as fabric."** It is fabric-adjacent, not necessarily fabric-broken. Enumerate the seven-point SHARP enablement chain (`mod-103` Chapter 4). If a UFM failover happened, SHARP AM lost its allocation state — the "break" is UFM-side, not switch-silicon-side.

**Trap 4: "Nsight shows all ranks in the same NCCL kernel; must be transport."** Could be — but could also be a framework-side watchdog that *all* ranks are blocked on, because *one* rank's compute stream is wedged and the others are waiting at the collective. Compute-stream-wedge is a GPU-level problem (kernel panic, OOM, ECC event) that pretends to be a collective hang. Check `nvidia-smi dmon` and `dmesg | grep -i xid` on every host.

## Documentation pattern

Every NCCL hang incident writeup in this module's style has:

- **The decision-tree branch taken** (bucket A/B/C/D), with evidence citations.
- **The command outputs** that proved each branch cut (not "I checked IB counters"; the actual `perfquery -x` output block).
- **The fix applied and why** — one paragraph.
- **The preventive control** — what would catch this earlier next time (new alert on `PortRcvErrors > 0`, add a pre-flight nccl-tests smoke on job launch, raise `NCCL_IB_TIMEOUT` with a documented reason).

The runbook grows one incident at a time. In six months the decision tree above is in your cluster's internal wiki with hyperlinks to specific past tickets.

## Summary

- **Collect context before touching anything** — dmesg, nvidia-smi, ibstat, NCCL logs — then classify.
- **Four buckets:** A = fabric, B = collective mismatch, C = rank unreachable, D = framework deadlock. Fabric-side ownership is A and ruling-out-A for everything else.
- **The decision tree:** NCCL log → NCCL WARN / ibv_* error → fabric evidence (ibstat, perfquery, mlxlink) → perftest reproducer → nccl-tests reproducer → Nsight for per-kernel view.
- **Common error codes map directly to buckets.** `IBV_WC_RETRY_EXC_ERR = 12` → fabric; watchdog timeout with matching seqnums → framework.
- **The clean certificate** is what you hand to the training-pipeline peer: five artefacts (ibstat, perfquery, UFM, perftest, nccl-tests) proving fabric is affirmatively healthy.
- **Four traps** worth memorising: bootstrap hangs are TCP not IB; the reporting rank is often the surviving half of a pair; SHARP fallback is UFM-side as often as switch-side; Nsight "all in same kernel" can be a compute-stream wedge upstream.
