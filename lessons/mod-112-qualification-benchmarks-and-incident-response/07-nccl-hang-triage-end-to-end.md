# NCCL Hang Triage — End to End

The pod is accepted. Six weeks later, at 2 a.m., the pager fires: `train-llama-70b-r4` has had no step progress for 12 minutes and PyTorch is about to hit its watchdog timeout. The researchers are asking when they can resume. You have one shot at keeping the job alive — a well-executed triage produces a specific rank, a specific NIC, a specific port, and a one-line remediation inside the watchdog window. A poorly-executed triage kills the job, drops the checkpoint back to the last epoch, and costs the training team hours or days.

This chapter is the triage protocol for NCCL hangs: how to reproduce reliably, how to pin the stuck collective and rank pair, how to map rank to host to NIC to port, how to read the IB and RoCE counter signatures, how to cross-check with Nsight Systems, and how to decide between fabric, software, and GPU as root cause. The discipline is the same as burn-in: cited evidence, traceable claims, no guessing. The clock is different.

Primary references:

- NVIDIA, *NCCL environment variables* — [docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html). `NCCL_DEBUG`, `NCCL_DEBUG_SUBSYS`, async-error behaviour.
- NVIDIA, *NCCL troubleshooting* — [docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting.html](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting.html).
- PyTorch, *distributed Flight Recorder* — [pytorch.org/docs/stable/distributed.html](https://pytorch.org/docs/stable/distributed.html). `TORCH_NCCL_DUMP_ON_TIMEOUT`, `TORCH_NCCL_TRACE_BUFFER_SIZE`.
- PyTorch Blog, *Flight Recorder: A New Lens for Understanding NCCL Watchdog Timeouts* — [pytorch.org/blog/flight-recorder-a-new-lens-for-understanding-nccl-watchdog-timeouts](https://pytorch.org/blog/flight-recorder-a-new-lens-for-understanding-nccl-watchdog-timeouts/).
- NVIDIA, *Nsight Systems user guide* — [docs.nvidia.com/nsight-systems](https://docs.nvidia.com/nsight-systems/). CUDA / NCCL timeline analysis.
- IBTA, *IB port counter definitions* — in Volume 1. [infinibandta.org/ibta-specification](https://www.infinibandta.org/ibta-specification/).
- `linux-rdma/infiniband-diags`, *perfquery* — [github.com/linux-rdma/infiniband-diags](https://github.com/linux-rdma/infiniband-diags). Reads IB `PortCounters`.
- IEEE 802.1Q-2018 — PFC definition (`MAC Control Frame` for `Pause`). [standards.ieee.org/standard/802_1Q-2018](https://standards.ieee.org/standard/802_1Q-2018.html).

## What a NCCL hang actually is

NCCL collectives are *synchronous*. A rank enters a collective; it waits until every participant has entered and the collective's payload has moved; it exits. If one participant does not reach the collective, every other participant blocks indefinitely (or until the host-side watchdog — PyTorch's `TORCH_NCCL_TIMEOUT_SEC`, default ~30 minutes — fires and the process dies).

"NCCL hang" is therefore shorthand for one of a small set of underlying conditions:

1. **One rank never entered the collective.** Its training loop blocked on something else — a data loader, a CUDA kernel stall, an OS-level freeze.
2. **A rank entered but its NIC never acknowledged the message.** The HCA / NIC is stuck; QP went into error state; completion never fired.
3. **The fabric lost a packet and never delivered it.** On RoCE, a PFC watchdog storm; on IB, a routing event; on either, a cable flap during a transfer.
4. **The collective started and all ranks entered, but one rank's GPU kernel will not complete.** CUDA kernel stuck (DCGM XID 31, 79, 94 or similar).

Each of these presents as "the job is hung." The triage protocol's first job is to tell them apart.

## Step 0 — Gather the fast facts first

Before launching any new diagnostic, capture what is already available. The job has been hanging; the evidence is already in the system.

```
# Scheduler state — is the job alive?
squeue -j $JOBID -o "%i %T %M %N"
kubectl get job -n training $JOBNAME -o yaml

# Process state across the allocation
pdsh -w $NODELIST "ps -o pid,stat,etime,cmd -p $(pgrep -f python)"

# Recent dmesg across the allocation
pdsh -w $NODELIST "dmesg -T | tail -50" | grep -Ei 'xid|nvlink|mlx|cuda'

# NCCL watcher log — if your training stack writes one
tail -200 $LOG_DIR/train-llama-70b-r4.nccl.log
```

The outcome: a tight, time-stamped snapshot of the whole allocation's state. Without it the subsequent steps are guesses.

## Step 1 — Capture the Flight Recorder / async-error dump

If the training stack had `TORCH_NCCL_DUMP_ON_TIMEOUT=1` enabled (it should be by default on production training jobs), each rank's trace buffer is written to disk at the PyTorch watchdog deadline. The buffer contains the last `TORCH_NCCL_TRACE_BUFFER_SIZE` NCCL calls per rank with:

- Collective name (AllReduce, AllGather, SendRecv, ...).
- Rank, comm, message size.
- Enqueue time, start time, completion time (if completed).
- QP state at the time of the call.

The value: when 1,024 ranks are hung, the Flight Recorder shows you which rank's last collective did *not* complete, while every other rank's did. That rank is the entry point.

```
# After hang, dumps land in $TORCH_NCCL_FR_DUMP_DIR (or similar)
for host in $NODELIST; do
    scp ${host}:/tmp/nccl-fr-dump.*.json ./fr-dumps/
done

# Find ranks whose last entry is pending (no complete_time)
python analyze-fr.py ./fr-dumps/ --missing-complete
```

The output is the list of ranks whose last recorded collective never reported completion. Usually it is one, two, or all-but-one ranks; the latter two cases are diagnostic:

- **All ranks pending the same collective** → waiting for one rank to enter. Go to step 2 to find the one that did not.
- **One rank pending, rest completed that collective** → that rank is the stuck one. Go to step 3.
- **Two ranks pending (and they are paired in SendRecv)** → point-to-point stuck pair. Go to step 3 with the pair.

If Flight Recorder was not enabled, fall back to `NCCL_DEBUG=WARN` tails and the live `py-spy dump --pid` output from each rank — slower, but the same information eventually.

## Step 2 — Find the rank that never entered the collective

If the Flight Recorder shows most ranks waiting for one to join, you need to find the one.

```
# py-spy stack dump of every Python process in the allocation
pdsh -w $NODELIST "sudo py-spy dump --pid \$(pgrep -f python) 2>&1 | head -40" \
  > stacks.txt
```

Group the stacks. Most will look like:

```
Thread 0x7f... (active)
    allreduce_ring (<nccl>)
    AllReduce (torch/distributed/*)
    _reduce_grads (user code)
    backward (torch/autograd/*)
    forward (model.py:142)
```

One rank's stack will look *different*:

```
Thread 0x7f... (active)
    _wait_for_data (torch/utils/data/dataloader.py)
    next (user code)
    train_loop (train.py:118)
```

This rank is stuck in the data loader; it never reached the AllReduce. The hang is a **data-pipeline** issue, not a fabric issue. Chapter 10 of `mod-108` (storage-fabric triage) is the next stop. The fabric is innocent; close the fabric investigation and hand off.

If every rank's stack says "waiting in AllReduce" and Flight Recorder says one rank never completed, the rank's *process* entered but its *NCCL enqueue* did not. The host is in trouble at a level below Python; investigate the host.

## Step 3 — Reproduce the hang deterministically with `nccl-tests`

Once the rank (or rank pair) is identified, re-run the same collective shape through `nccl-tests` with just the nodes involved. The goal is *deterministic reproduction*: same collective, same size, same ranks, outside the training stack.

```
# Hang is on AllReduce 4 MB with ranks on dgx-022 and dgx-317
mpirun -N 8 -H dgx-022,dgx-317 \
  -x NCCL_DEBUG=INFO \
  -x NCCL_DEBUG_SUBSYS=INIT,NET,COLL \
  -x NCCL_ASYNC_ERROR_HANDLING=1 \
  ./nccl-tests/build/all_reduce_perf -b 4M -e 4M -n 10000
```

Three outcomes:

- **Reproduces immediately.** Great — you have a stable repro. Capture stdout + stderr with full `NCCL_DEBUG` logging and move to step 4.
- **Reproduces intermittently.** Loop until it does. Capture the run that hangs.
- **Does not reproduce.** The hang depended on the training stack's specific communication pattern (multi-communicator, overlapping collectives, mixed sizes). Expand to more collectives, or use the `nccl-tests` `-c 1` to run concurrent collectives.

Deterministic reproduction is the single highest-value artefact of the triage. A hang that reproduces outside the training stack is a hang the vendor cannot dismiss. A hang that only reproduces inside the training stack still has a repro — just a slower one.

## Step 4 — Read the NCCL debug log for the rank-pair signature

A hanging NCCL log has a characteristic signature. The relevant lines from `NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=NET,COLL`:

```
dgx-022:4321:4455 [3] NCCL INFO Ring 00 : 23[3] -> 24[0] via NET/IB/0/GDRDMA
dgx-022:4321:4455 [3] NCCL INFO AllReduce : opCount 42 sendbuff 0x7f12... recvbuff 0x7f13... count 1048576 datatype 7 op 0 root 0 comm 0x7f14... [nranks=1024] stream 0x7f15...
dgx-022:4321:4455 [3] NCCL INFO AllReduce : ring 00 step 0 send 23->24
...
```

In a healthy run, each collective's `step` lines proceed to completion. In a hung run, the `step` lines stop at some point:

```
dgx-022:4321:4455 [3] NCCL INFO AllReduce : ring 00 step 1023 send 23->24
dgx-022:4321:4455 [3] NCCL INFO AllReduce : ring 00 step 1024 send 23->24
# ... silence, no further step lines ...
```

Between `step 1024 send 23→24` and the next expected `step 1025 recv 24→23` is where the hang lives. Rank 23 sent; rank 24 never received. The rank-pair is **23 → 24**, and the offending direction is **23 sending to 24**.

From here, map ranks to hosts to NICs. The NCCL log has already done part of this (`Ring 00 : 23[3] -> 24[0] via NET/IB/0/GDRDMA`). Rank 23 is GPU 3 on some host; rank 24 is GPU 0 on another. The job's `MPI_HOST_FILE` or scheduler assignment tells you which host. On the two hosts, the `NCCL_IB_HCA` env says which HCA was used.

**Result after step 4:** rank pair (23, 24), direction 23→24, HCAs `dgx-022 mlx5_3` (rail 0) and `dgx-317 mlx5_0` (rail 0).

## Step 5 — Walk the IB counter signature (IB clusters)

With the rank pair and HCAs identified, read the IB `PortCounters` on both HCAs (sender and receiver) and on the switches between them.

```
# Sender HCA side
for c in symbol_error_counter port_rcv_errors port_rcv_remote_physical_errors \
         local_link_integrity_errors excessive_buffer_overrun_errors \
         port_xmit_discards port_rcv_discards; do
    echo -n "$c: "
    cat /sys/class/infiniband/mlx5_3/ports/1/counters/$c
done
```

The receiver HCA, and then every switch port on the path (use `ibtracert <src-lid> <dst-lid>` to enumerate the path).

### The IB hang signature table

| Counter non-zero (sender HCA, receiver HCA, switch) | Likely cause |
|---|---|
| `port_rcv_errors` on receiver / path switch | CRC or symbol error en route; packet dropped; retransmit storm or hang depending on QP recovery. |
| `local_link_integrity_errors` on path switch | Link integrity issue between two switches; marginal cable. |
| `excessive_buffer_overrun_errors` on receiver | Flow control not keeping up; buffer overrun; typically indicates SM / credit-arbitration issue. |
| `port_xmit_discards` on sender HCA | HCA could not transmit (buffer full on receiver, QP in error). |
| `port_rcv_remote_physical_errors` on receiver | Symbol error signalled from far end; cable or optic issue on the sender side. |
| `symbol_error_counter` rising during repro | Physical layer bit errors; cable / optic degradation. |
| All counters clean | Not a per-link physical issue; look at SM events (`saquery`), routing changes, or software. |

A clean IB counter stack with the rank pair hung is diagnostic: the fabric is not the problem; proceed to step 7 (software / GPU). A clean stack but with SM events in the time window is a routing-level issue; proceed to the SM / UFM log.

## Step 6 — Walk the RoCE counter signature (RoCE clusters)

RoCE's counter stack is deeper. On the HCA:

```
for c in rx_pause_duration tx_pause_duration rx_discards_phy tx_discards_phy \
         np_cnp_sent rp_cnp_handled roce_slow_restart roce_slow_restart_cnps \
         req_cqe_error resp_cqe_error np_ecn_marked_roce_packets; do
    echo -n "$c: "
    cat /sys/class/infiniband/mlx5_3/ports/1/hw_counters/$c
done
```

On the switch (gNMI / NetQ):

```
# PFC pause counters on leaf port
gnmic -a leaf-rail0-r20:57400 get \
  --path "/interfaces/interface[name=Ethernet17]/ethernet/state/counters/in-pause-frames"
# WRED / ECN marks
gnmic -a leaf-rail0-r20:57400 get \
  --path "/interfaces/interface[name=Ethernet17]/qos/interface-queues/state/ecn-marked-packets"
```

### The RoCE hang signature table

| Signal | Likely cause |
|---|---|
| **PFC pause duration storm** — sender HCA `tx_pause_duration` high AND receiver switch `in-pause-frames` spiking | Head-of-line blocking; receiver congested; PFC watchdog may fire. |
| **PFC watchdog event** on receiver switch | Receiver was paused too long; switch dropped the traffic class, creating a packet loss. |
| **CNP spike** `np_cnp_sent` high | Congestion-notification burst; fabric is pushing backoff; if sustained, DCQCN tuning may be wrong. |
| `req_cqe_error` or `resp_cqe_error` non-zero | QP went into error state; software-visible NCCL error (`NCCL_ASYNC_ERROR_HANDLING=1` surfaces it). |
| `roce_slow_restart` incremented | DCQCN slow-restart fired on the sender; high-latency recovery. |
| `rx_discards_phy` or `tx_discards_phy` non-zero | Physical-layer packet drop; cable or optic. |
| All counters clean, no PFC storm | Software or GPU, not fabric. |

The classic RoCE hang signature: a sustained PFC pause storm on one leaf port, aligned in time with the NCCL log's "step N send 23→24" boundary. Step N triggered a microburst; the microburst caused PFC pause; PFC pause triggered a PFC watchdog event on an upstream switch; the watchdog dropped traffic; NCCL's reliable transport retried, hit timeout, and the whole collective is stuck.

Chapter 8 is the full microburst triage — if the RoCE signature is clearly a pause-driven event, swap to that playbook.

## Step 7 — Cross-check with Nsight Systems

If you still have doubt, Nsight Systems' trace is the ground truth. Run the training job (or the reproduced `nccl-tests`) under `nsys profile` and inspect the timeline.

```
mpirun -N 8 -H dgx-022,dgx-317 \
  nsys profile --output=nccl-hang-repro.nsys-rep -t cuda,nvtx,osrt,nccl \
  ./nccl-tests/build/all_reduce_perf -b 4M -e 4M -n 10
```

Open the trace in `nsys-ui`. What to look for:

- **A CUDA kernel on one rank's GPU that never completes.** GPU-side hang. Check DCGM XID.
- **A NCCL send kernel that completes but no matching receive on the peer.** Confirms the "NIC ate the packet" theory; fabric side.
- **A long gap in the GPU timeline with the CPU waiting for a CUDA event.** Host-side blocking, not fabric.
- **A CUDA kernel that launched and is "running" indefinitely.** Likely a kernel that hit an infinite loop or a memory fault; XID 31 or 79 territory.

Nsight Systems is particularly good at distinguishing GPU-kernel hangs from fabric hangs — a distinction the counter-level evidence can leave ambiguous.

## The fabric / software / GPU decision

With the evidence from steps 1–7, render the root-cause verdict.

### Fabric root cause

Evidence pattern:

- Fabric counter non-zero (IB `port_rcv_errors`, `symbol_error_counter`, `local_link_integrity_errors`; RoCE PFC pause storm, `req_cqe_error`, CNP spike, `rx_discards_phy`).
- Flight Recorder shows the specific collective and rank pair stuck.
- `nccl-tests` reproduces the hang on the same pair.
- Nsight shows the send kernel completing with no matching receive.
- Isolation re-run on a different host pair *does not* reproduce the hang.

Remediation path: fix the fabric. Specific host or link named. Quarantine the host from the scheduler (`scontrol update NodeName=dgx-022 State=DRAIN Reason="NCCL hang repro; HCA under investigation"`). Chapter 8 (microburst) or Chapter 9 (link-level) is the detailed next step.

### Software root cause

Evidence pattern:

- Fabric counters clean.
- Flight Recorder shows the collective enqueued but never completed on all ranks (not just one).
- `nccl-tests` reproduces the hang only under specific NCCL algorithm / tuner settings.
- Hang reproduces across different hosts (the hang is not host-local).

Remediation path: NCCL version, tuner table, env variable. Open an issue with NVIDIA (`github.com/NVIDIA/nccl`); work around with specific env variables (e.g., force `NCCL_ALGO=Ring` to bypass a broken Tree path). Chapter 13 (vendor engagement, `mod-113`) is the follow-on for escalation.

### GPU root cause

Evidence pattern:

- Fabric counters clean.
- Nsight shows a CUDA kernel that never completes on one rank's GPU.
- `nvidia-smi dmon` shows the GPU at 100% utilisation with no step progress.
- `dmesg` shows a recent DCGM XID (31, 79, 94, 48, ...; the specific XID depends on the fault). The authoritative XID-to-fault mapping is in NVIDIA's XID Errors documentation at [docs.nvidia.com/deploy/xid-errors/latest](https://docs.nvidia.com/deploy/xid-errors/latest/analyzing-xid-catalog.html).
- The hang reproduces only on jobs that include that specific GPU.

Remediation path: GPU quarantine, RMA. Chapter 9 (silent data corruption and link errors) is adjacent because the same hardware signals often appear in both workflows.

### When the evidence is ambiguous

The common ambiguous case: fabric counters clean but no clear GPU or software signal. The default action: expand the capture window, run longer repros, enable higher-verbosity logging (`NCCL_DEBUG=TRACE`). Ambiguity is a signal that the fault is rare — re-run until it reproduces with a signature, or until a soak catches it.

## The remediation + verification loop

Once the root cause is identified:

1. **Apply remediation** — quarantine host, roll back tuner, reset QP, replace cable (planned).
2. **Re-run the repro** — same `nccl-tests` invocation; must now complete.
3. **Re-run the training job's first few steps** — the real training stack must also complete the equivalent collective.
4. **Snapshot the counters** — new baseline for comparison.
5. **Document the remediation** — ticket, post-mortem contribution, gate promotion (Chapter 10).

A remediation that passes step 2 but not step 3 means the fault is only partially understood. Do not declare it resolved until the real workload runs.

## The handoff back to the training team

After remediation, the hand-off:

- Time hang started, time resolved.
- Specific root cause (one line).
- Specific remediation (one line).
- Which checkpoint the job can resume from.
- What has changed in the pod's software / hardware state.
- The ticket for follow-up (RMA, NCCL issue, vendor engagement).

Keep it short. The training team does not need the counter printouts; the SRE peer and vendor do (Chapter 10).

## Common failure modes in NCCL hang triage

- **Skipping the Flight Recorder.** Without it, you are debugging with stacks and guesswork. Enable it by default in production training.
- **Running `nccl-tests` without `NCCL_DEBUG=INFO`.** The hang reproduces, but you have no log; wasted run.
- **Reading only HCA-side counters.** The switch's view can tell a different story (the HCA says "all clean"; the switch says "I dropped 400 packets to this port"). Correlate both ends.
- **Assuming the first slow rank is the culprit.** The slow rank's slowness may be a *symptom* — it is slow because it is waiting on the actually-stuck rank. The Flight Recorder's rank with no completion time is the primary suspect.
- **Not isolating in a smaller repro.** A hang at 1,024 ranks is harder to debug than the same hang at 2 ranks. If the Flight Recorder points at a rank pair, reduce to that pair.
- **Jumping to "it's a bad cable" without counter evidence.** Half the "bad cable" diagnoses are actually DCQCN tuning bugs that have been papered over by cable swaps.
- **Mixing up `NCCL_ASYNC_ERROR_HANDLING` behaviour.** With it set, NCCL raises async errors on timeout; without it, the hang is silent. Production training should set it; burn-in / repro runs definitely should.
- **Not re-verifying with the real training stack.** A `nccl-tests` fix that does not fix the real job is not a fix.

## Summary

- A NCCL hang is one of four conditions: a rank never entered the collective; an HCA / NIC stuck; the fabric dropped a packet; a GPU kernel will not complete. The triage distinguishes them.
- Step 0: scheduler / process / `dmesg` snapshot before anything else.
- Step 1: Flight Recorder dump identifies ranks with pending collectives.
- Step 2: `py-spy` stacks tell you if a rank never even entered the collective (data-loader or host-level stall; fabric innocent).
- Step 3: reproduce deterministically with `nccl-tests` restricted to the affected rank pair.
- Step 4: read `NCCL_DEBUG=INFO` log for the exact collective, step, and send/recv pair.
- Steps 5 / 6: IB or RoCE counter signatures tell you fabric vs not-fabric; the per-counter table is the lookup.
- Step 7: Nsight Systems cross-check for GPU-kernel-stall vs software-vs-fabric distinction.
- Fabric / software / GPU verdict is based on the counter chain, the repro behaviour, and the Nsight trace. Each has a distinct evidence pattern.
- Remediation is incomplete until the real training workload runs. The hand-off to the training team is a short, specific set of facts.

Chapter 8 picks up the RoCE microburst scenario — the subset of hangs and performance regressions that live specifically in PFC pause and ECN mark correlations, where the fixed-vs-flapping-link decision is the operational hinge.
