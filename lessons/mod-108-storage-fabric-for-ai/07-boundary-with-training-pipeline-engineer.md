# Boundary with `training-pipeline-engineer` — the Peer Contract

Every storage incident lands in a cross-team chat with two sets of engineers staring at each other: ours (AI network, "the fabric is healthy") and theirs (`training-pipeline-engineer`, "the data loader is correct"). Without a written contract, the incident drags for hours as each side rules themselves out and nudges the other.

This chapter writes the contract. The peer role is `training-pipeline-engineer` (level 30, Machine Learning Platforms family). Their ownership is the data path **from the file descriptor upward**: loaders, prefetch, augmentation, checkpoint scheduling, tiering policy. Our ownership is **from the file descriptor downward**: the kernel driver, the RDMA transport, the QoS class, the fabric.

The deliverable is a one-page handoff per pod + per major workload family. That document is the single artefact that resolves 80% of storage incidents.

Primary references:

- `mod-101` for the five-fabric mental model and role positioning.
- NVIDIA DALI documentation — [docs.nvidia.com/deeplearning/dali](https://docs.nvidia.com/deeplearning/dali/). The peer's main integration point.
- DeepSpeed Universal Checkpointing — [github.com/microsoft/DeepSpeed](https://github.com/microsoft/DeepSpeed). The peer's checkpoint abstraction.
- PyTorch DataLoader and torch.utils.data — [pytorch.org/docs/stable/data](https://pytorch.org/docs/stable/data.html).

## The peer's role, in their words

`training-pipeline-engineer` is a level-30 role in the Machine Learning Platforms family. Their job summary:

> "Designs the end-to-end training data pipeline: dataset preparation, sharding, data-loader architecture, checkpoint scheduling, and tiering policy. Owns the correctness and efficiency of data getting from storage to the GPU and state getting from the GPU to storage. Partners with AI network engineers on fabric capacity, with ML researchers on dataset characteristics, and with platform engineers on scheduler integration."

They are not a fabric engineer. They may not know what a QP is. They do know what a PyTorch `DataLoader` with `num_workers=8` does and why a stall in `next(dataloader)` is a disaster.

## Ownership split, concretely

### Peer owns (ring 3)

| Thing | What it means |
|---|---|
| Data-loader architecture | PyTorch `DataLoader`, NVIDIA DALI, webdataset, AIStore, Composer, Mosaic — picks one, parameterises, integrates with the training loop |
| Prefetch queue | `num_workers`, prefetch factor, pinned-memory buffer size, double-buffering with CUDA streams |
| Dataset layout | Sharding scheme (ShardedDataset, webdataset tar shards, Parquet row-groups), compression, decoding, random-access pattern |
| Augmentation | Random crop / flip / colour / mixup — happens on CPU or GPU; chooses the location |
| Checkpoint API | `torch.save`, `deepspeed.save_checkpoint`, Nemo saveload, Megatron saveload |
| Checkpoint cadence | Every N steps, elapsed-time-based, cost-vs-restore-time trade-off |
| Checkpoint partitioning | ZeRO-1 / ZeRO-2 / ZeRO-3 shard strategy, replication count, hot-tier promotion policy |
| Tiering policy | Local NVMe cache (if present), parallel FS, cold object store — which layer serves which request |

### Fabric engineer owns (ring 2)

| Thing | What it means |
|---|---|
| GDS end-to-end | `nvidia-fs` installed, `gdscheck` passing, `gdsio` baseline, `cufile.json` tuned, `posix_rd_bytes` ratio SLI |
| RDMA transport | QP state, verbs library, NIC firmware, `xprtrdma` / Lustre LNET / DAOS OFI config |
| TC1 QoS class | DSCP marking, PCP, PFC on, WRED curve, per-TC watchdog counters |
| Fabric capacity | Storage-leaf uplinks, spine BW allocation to TC1, per-port congestion budget |
| MTU & routing | Jumbo frames, correct GID, routing table for multi-NIC `nconnect` scale-out |
| Observability | Per-TC byte counters, per-mount GDS BW SLI, per-port PFC rate, per-storage-server tail latency |
| Platform health | Hourly `gdscheck` as SLO, kernel + driver pinning, OFED compat |

### Shared boundary

Three concerns straddle the boundary — write them down, resolve case-by-case:

1. **`cufile.json` tuning.** The file is in `/etc/`, which is "our" territory; the knobs (prefetch threshold, posix-fallback behaviour) interact with the data loader. **Resolution**: fabric owns the file; peer declares what workload-level behaviour they need.
2. **io_uring + GDS integration.** Modern data loaders use `io_uring` for submission queue management, which must coexist with `cuFile`. **Resolution**: peer writes the loader; fabric validates GDS is still on the path end-to-end.
3. **Checkpoint stream shaping.** Peer decides "write 1 TB in 60 s"; fabric says "TC1 can carry that if ETS weight is 30%." If peer's policy breaks the TC1 budget, either peer changes the window or fabric adds capacity. **Resolution**: the handoff doc is the forcing function — update it when either side changes.

## The one-page handoff doc

A storage fabric + pipeline handoff should fit on one page. Sections:

### 1. Workload identity

```
Pod ID:           us-east-pod-05
GPU count:        1024 (128 × DGX H100)
Workload:         Meta Llama-3 70B pretrain
Owner (pipeline): @jordan-pipeline-eng
Owner (fabric):   @sam-network-eng
Last updated:     2026-11-14
```

### 2. Storage system

```
Vendor:           WEKA (wekafs mount at /mnt/weka/data)
Transport:        RoCEv2 (TC1 class, DSCP 10, PCP 1)
Mount options:    (WEKA-managed; no Linux mount options)
Multi-NIC:        8 client NICs per host, WEKA auto-spread
GDS:              Enabled; cuFile stats enabled; nightly gdscheck job running
POSIX fallback:   Allowed (allow_compat_mode=true); SLI < 1%
```

### 3. Bandwidth budget (from Chapter 5)

```
Dataset read BW   40 MB/s pod (text pretrain, bytes-per-token)
Prefetch overread 1.0 (no augmentation)
Checkpoint:
  Size            1 TB total (70B model × 14 B/param)
  Cadence         Every 1 hour
  Write window    60 s target
  Peak BW         16.6 GB/s pod
  Restore SLO     120 s = 8.3 GB/s pod
Peak TC1 BW       16.6 GB/s pod
Average TC1 BW    377 MB/s pod
```

### 4. Fabric commitment

```
TC1 ETS weight:   30% (shared fabric)
Spine BW to TC1:  3.84 Tb/s per leaf = 480 GB/s per leaf
Headroom:         29× over peak TC1 budget
Per-host GDS BW:  Measured 32 GB/s via gdsio at install
PFC watchdog:     TC1, 200ms detection / 400ms restoration
Three-storm test: Passed 2026-11-01; next quarterly 2027-02-01
```

### 5. Observability + SLOs

```
Per-mount GDS BW SLI:
  Target:  ≥ 30 GB/s per host during active I/O
  Alert:   < 20 GB/s sustained for 5 min → page fabric on-call

GDS POSIX-fallback ratio:
  Target:  < 1%
  Alert:   > 5% over 1 hour → ticket fabric team

Ckpt write latency:
  Target:  ≤ 60 s total write window
  Alert:   > 90 s → page pipeline + fabric

TC1 PFC rate:
  Target:  < 0.1% of port-seconds
  Alert:   > 0.5% sustained 5 min → page fabric

TC1 watchdog storm:
  Target:  0 events
  Alert:   Any event → page immediately
```

### 6. Escalation contract

```
Storage-fabric incident (PFC, watchdog, GDS regression):
  Primary:   fabric on-call (sam-network-eng)
  Secondary: storage-vendor TAM (WEKA support ticket)

Data-loader incident (slow prefetch, OOM, worker starvation):
  Primary:   pipeline on-call (jordan-pipeline-eng)
  Secondary: ML researcher owner

Shared-domain incident (unclear root cause):
  Both on-calls join the bridge; 15-min scope decision
  ("fabric owns" / "pipeline owns") made by pod lead.
```

### 7. Known tradeoffs and open items

```
- Ckpt cadence 1/hour chosen for recovery SLO 1 hour of lost work.
  Pipeline-eng plan: evaluate 30-min cadence in Q2.
  Fabric impact: TC1 peak unchanged, average doubles. Headroom OK.

- Dataset read BW is negligible (text); image-expansion plan would
  push it to ~2 GB/s. Re-budget required. Open ticket: #PLAT-4512.

- GDS POSIX-fallback ratio at 0.3% steady-state. All fallbacks on
  files < 128 KB. Investigating cufile.json min_io_threshold reduction.
```

### 8. Change log

```
2026-11-01  Three-storm validation passed; TC1 on shared fabric certified.
2026-11-10  WEKA client upgraded to 4.3; gdscheck confirmed.
2026-11-14  Cadence change from 2 h to 1 h; fabric budget unchanged.
```

One page. Owned jointly. The pipeline engineer signs off on the budget columns; the fabric engineer signs off on the commitment columns.

## When the contract changes

Three events force a handoff-doc update:

1. **Model size change.** 70B → 405B. Checkpoint size 5×. Budget and headroom re-computed.
2. **Workload class change.** Adding image training to a text-only pod. Dataset read BW goes from negligible to 1–10 GB/s.
3. **Cadence / window change.** Pipeline engineer wants 10 min cadence for finer recovery. Peak BW unchanged, average doubles.

In each case, the fabric engineer re-does Chapter 5's math, confirms Chapter 6's decision still holds (or flags it for review), and the two engineers co-sign the updated document.

## Shared debugging surface

When a storage incident hits both sides, the first-hour debugging checklist is:

**Fabric side (10 min):**

- Any `pfc_watchdog_storm_detected[TC=1]`? → fabric issue.
- Any `pfc_tx[TC=1]` sustained > 1 s? → fabric issue.
- Any TC1 WRED marks sustained > 20%? → fabric capacity or congestion.
- `gdscheck` passing everywhere? → platform regression.
- Per-NIC `cufile_stats` posix-fallback > 10%? → platform regression.

**Pipeline side (10 min):**

- Is the data loader stalled in `next(loader)`? → pipeline issue.
- Is the prefetch queue drained (depth = 0)? → pipeline or fabric.
- Is the checkpoint write still running from the previous cadence? → cadence policy issue.
- Any Python / library exception in the loader? → pipeline issue.

**Together (10 min):**

- GDS BW SLI below baseline *and* pipeline sees stall? → fabric issue most likely.
- GDS BW SLI at baseline *and* pipeline sees stall? → pipeline issue.
- Both normal, training slow? → something else (compute, scheduler, etc.).

This checklist belongs in the shared on-call runbook. When both sides know what they check first, incidents resolve in minutes, not hours.

## What "good" looks like

A healthy fabric ↔ pipeline relationship has:

- A handoff doc per workload family, current within 30 days.
- A joint quarterly review of the bandwidth budget + measured BW.
- A joint incident post-mortem whenever the SLI alerts fire.
- A shared Grafana dashboard with the fabric SLIs and the pipeline SLIs on the same page.
- A shared on-call rotation (not the same person, but a common bridge channel).

If any of these are missing, the two teams are optimising independently against different models of the system. Storage incidents will drag.

## Common anti-patterns

1. **No written handoff.** Two engineers remember the agreement differently six weeks later. Lore drift, not malice.
2. **Fabric engineer tunes `cufile.json` without consulting pipeline.** The peer notices GDS fallback went up but doesn't know why. Co-sign changes to the shared surface.
3. **Pipeline changes checkpoint cadence without re-budgeting.** Fabric sees a sudden 2× TC1 steady-state and alerts fire. The change should have gone through the handoff doc.
4. **One joint dashboard, two sets of alerts.** Alerts that fire only in one team's inbox don't trigger the cross-team response. Shared alerts, shared bridge.
5. **"Storage is the pipeline team's problem."** Said by a fabric engineer who doesn't know how the data loader works. The fabric SLIs are ours; the data loader is theirs; when they intersect, the handoff doc tells us who is first-on.
6. **"The fabric is correct; the pipeline must be wrong."** Said by a fabric engineer who hasn't checked `pfc_tx[TC=1]` in the past hour. Check the SLIs before assigning.
7. **Updating the handoff doc only when things break.** The incident post-mortem is a fine update trigger, but quarterly refresh is the real discipline.

## Summary

- The peer is **`training-pipeline-engineer`** (level 30, Machine Learning Platforms family). They own the data loader, the prefetch, and the checkpoint API + cadence.
- We own the GDS plumbing, the RDMA transport, the TC1 QoS class, the fabric capacity, the SLIs, and the platform health.
- Three concerns **straddle the boundary**: `cufile.json` tuning, io_uring + GDS integration, checkpoint stream shaping. All three resolved via the handoff doc.
- The **handoff doc** is one page per workload family: identity, storage system, bandwidth budget, fabric commitment, observability, escalation, tradeoffs, changelog.
- The doc is **co-owned and co-signed**. Pipeline engineer signs the budget columns; fabric engineer signs the commitment columns.
- Three events **force a doc update**: model-size change, workload-class change, cadence change.
- Incident response uses a **joint 30-minute checklist**: fabric SLIs, pipeline SLIs, and a cross-check at the 20-minute mark.
- "Good" means a current doc, quarterly review, joint dashboard, joint on-call. Lore is the anti-pattern.

That is the module. Chapter 1 set the ownership, Chapters 2–6 built the mechanics, Chapter 7 wrote the contract that ties them to the peer. Everything the AI network engineer owns for the storage fabric lives in these seven chapters.
