# Dataset and Checkpoint Bandwidth Budget — The Capacity-Plan Worksheet

A storage fabric is sized to a **budget**: how many bytes per second does a pod need to pull from storage into GPU HBM, and how many bytes per second does it need to push back out when the checkpoint fires? Chapters 2–4 built the mechanics; this chapter builds the arithmetic. Without this worksheet, Chapter 6's overlay-vs-shared decision is a coin flip.

The budget is three line items:

1. **Dataset read bandwidth**, averaged over the training loop + burst at epoch boundaries.
2. **Checkpoint write bandwidth**, averaged over the save cadence + the instantaneous burst during a save.
3. **Checkpoint restore bandwidth**, bounded by the restart-time SLO.

Below these sit a fourth: **evaluation / inference-time reads**, usually a smaller fraction of training read BW.

You do this math per training job, roll up to per-pod, and roll up again to per-fabric. The output is the TC1 capacity the storage fabric must deliver.

Primary references:

- NVIDIA, *DGX H100 Reference Architecture — Storage and Network* sections — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- NVIDIA DALI documentation — [docs.nvidia.com/deeplearning/dali](https://docs.nvidia.com/deeplearning/dali/).
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/).
- Mohan et al., *"Analyzing and Mitigating Data Stalls in DNN Training,"* VLDB 2021 — [vldb.org/pvldb/vol14/p771-mohan.pdf](http://www.vldb.org/pvldb/vol14/p771-mohan.pdf). The CoorDL paper; still the canonical source on data-stall analysis.
- Nicolae, *"CheckFreq: Frequent, Fine-Grained DNN Checkpointing,"* FAST 2021 — [usenix.org/conference/fast21/presentation/eisenman](https://www.usenix.org/conference/fast21/presentation/eisenman).
- DeepSpeed, *"Universal Checkpointing"* — [github.com/microsoft/DeepSpeed](https://github.com/microsoft/DeepSpeed). Contains the per-phase checkpoint sizing used below.

## The ownership note

The budget is **our ownership**: the fabric capacity for TC1 to deliver it. The policy decisions that generate the budget — "how often do we checkpoint," "how much prefetch do we use" — are `training-pipeline-engineer`'s. Chapter 7 is the handoff. This chapter's worksheet is what we present back to the peer: "given your policy, here is the fabric we need."

## Dataset read bandwidth

### First-principles formula

```
dataset_read_BW (GB/s) = epoch_bytes / epoch_time
                       ≈ (dataset_size × samples_per_epoch_frac) / (steps × step_time)
                       = samples_per_step × bytes_per_sample / step_time
```

For an LLM pre-training job on tokenised text:

```
samples_per_step     = global_batch_size            (e.g. 2048 sequences)
bytes_per_sample     = seq_len × bytes_per_token    (e.g. 4096 tokens × 2 bytes = 8 KB per sequence; tokens are u16)
dataset_read_BW      = 2048 × 8 KB / step_time

For an H100 pod with step_time = 0.4 s:
  = 2048 × 8 KB / 0.4 s = 40.96 MB/s per pod. Negligible — LLM text data is small.
```

For an image-training job:

```
samples_per_step     = 2048 images
bytes_per_sample     = 256 KB (JPEG-decoded, 640x640 → bytes of raw tensor)
dataset_read_BW      = 2048 × 256 KB / 0.4 s = 1.3 GB/s per pod.
```

For a multi-modal vision+language job with video frames:

```
samples_per_step     = 512 clips × 16 frames × 1 MB/frame = 8 GB per step
dataset_read_BW      = 8 GB / 1 s = 8 GB/s per pod.
```

Three observations from the arithmetic:

1. **Pure LLM pretraining is nearly storage-free.** Text tokens are tiny. A 70B-parameter LLM training on a 1 trillion token dataset at BF16 reads ~2 TB over the lifetime of training, at single-digit GB/s rate.
2. **Image and multi-modal are I/O-heavy.** Raw JPEG + decode + augmentation can push dataset read BW into the tens of GB/s per pod.
3. **Step time is the denominator.** A faster compute path raises the storage demand per unit time. Blackwell generation pods will need more TC1 BW than H100 pods for the same workload — the compute got faster but dataset size didn't drop.

### Prefetch queue BW multiplier

Every modern data loader (PyTorch DataLoader, NVIDIA DALI, AIStore, webdataset) uses a **prefetch queue** — look-ahead reads that keep a few batches queued on the GPU-adjacent memory so the training step is never waiting on I/O.

The fabric cost of prefetch:

```
effective_fabric_BW = dataset_read_BW × prefetch_overread_factor
```

Where `prefetch_overread_factor`:

- 1.0 if every byte read is used (no augmentation, no filtering, no dropout).
- 2.0–4.0 if augmentation discards or crops a large fraction (image training).
- > 1.0 anywhere the loader reads speculatively and doesn't use the result.

For an image job with aggressive random-crop + random-flip augmentation, `prefetch_overread_factor = 1.5` is common. The fabric needs to carry the speculative bytes too.

### The "data stall" question

Mohan et al. (VLDB 2021) show that training time is dominated by **data stalls** when the data loader can't keep the prefetch queue full. The queue-full condition requires:

```
dataset_read_BW × prefetch_overread_factor ≤ fabric_delivered_BW
```

If the inequality fails for even brief periods, the step waits and GPU utilisation drops. The practical implication for the budget: **provision 1.3–1.5× headroom** on dataset read BW to cover short bursts of slow-storage behaviour (SSD rebuild, erasure-code parity recomputation, network reconvergence).

### Multi-job and multi-tenant

A 4000-GPU pod rarely runs one job. The worksheet scales linearly in the base case, but multi-tenant has one subtle effect: **tenants' burst windows may align** (end-of-epoch, scheduled checkpoint). Burst coincidence is the capacity-planning risk. Either:

- Enforce staggered checkpoint cadences across tenants (`training-pipeline-engineer` + scheduler).
- Provision for `max(tenant_burst)` instead of `sum(tenant_steady_state)`.

In practice, both. The budget worksheet should include a **burst-coincidence row** at the pod level.

## Checkpoint bandwidth

### Checkpoint size math

The total state saved per checkpoint depends on the optimiser:

| Component | FP16/BF16 only | Adam (FP32 master) | Adam + mixed precision |
|---|---|---|---|
| Model weights | 2 B/param | 2 B/param | 2 B/param |
| Optimizer state (Adam m, v) | — | 2 × 4 B/param = 8 B/param | 2 × 4 B/param = 8 B/param |
| FP32 master weights | — | 4 B/param | 4 B/param |
| Grad accumulation buffers | — | 4 B/param | — |
| **Total** | **2 B/param** | **~18 B/param** | **~14 B/param** |

For a 70B-parameter LLM with BF16 training + FP32 Adam:

```
ckpt_size ≈ 70e9 × 14 B/param = 980 GB ≈ 1 TB per checkpoint.
```

For a 405B-parameter model:

```
ckpt_size ≈ 405e9 × 14 = 5.67 TB per checkpoint.
```

That is **per checkpoint, total**. Shards across ranks:

- **ZeRO-1** (optimiser-state partitioned): each rank holds (model + optimizer / N_ranks). Checkpoint is sharded N_ranks ways.
- **ZeRO-3** (everything partitioned): each rank holds everything / N_ranks. Checkpoint is sharded.
- **Fully replicated**: each rank saves the full state. Prohibitive at scale; usually not used.

With ZeRO-3 on 1024 ranks, each rank writes 1 TB / 1024 ≈ 1 GB. Parallel writes from 1024 ranks hit storage simultaneously.

### Checkpoint burst bandwidth

The policy decision: "how long is the checkpoint write window?"

- **Synchronous save** — training pauses during ckpt write. Shorter window means less idle GPU time. The pipeline-engineer wants this small.
- **Async save** — training continues while a background thread writes. Larger allowed window, less compute-wall-clock penalty.

For a 1 TB checkpoint with a 60-second synchronous write window:

```
ckpt_write_BW = 1 TB / 60 s = 16.6 GB/s pod aggregate = ~133 Gb/s.
```

For a 5 TB checkpoint with a 60-second window:

```
ckpt_write_BW = 5 TB / 60 s = 83 GB/s pod aggregate = ~670 Gb/s.
```

Per rank, divide by rank count:

```
per_rank_ckpt_BW = ckpt_write_BW / N_ranks = 83 GB/s / 1024 = 81 MB/s per rank.
```

This is a **burst** value. For the fabric capacity plan, you need:

1. **Peak** — the burst rate during the write window.
2. **Average** — the time-averaged rate across cadence intervals.

```
avg_ckpt_BW = ckpt_write_BW × (ckpt_window / cadence_interval)

For a 60 s write window every 1 h:
  = 83 GB/s × (60 / 3600) = 1.4 GB/s average.
```

The fabric is sized for **peak**, not average, because TC1 must survive the burst with the latency SLO intact.

### Checkpoint cadence policy

Not our policy, but we need the number to size the budget. The cadence is governed by:

```
cadence_interval ≈ time_to_lose_acceptable_work / failure_rate
```

- `time_to_lose_acceptable_work` — product policy; often 1 hour (lose up to 1 hour of training) to 15 min (very expensive runs).
- `failure_rate` — observed MTBF. For large pods, on the order of one failure per ~24–72 hours per pod.

Nicolae (FAST 2021) argues for much finer granularity (every step). For AI pretraining today, hourly or step-based (every N steps) is the common pattern. Record the policy; don't invent it.

### Restore-time SLO

The restart time after a failure is a **business decision**: how long can the run be paused? A 5 TB checkpoint restored at 100 GB/s = 50 s. Restored at 10 GB/s = 500 s = 8 minutes.

For a critical training run, the restore-time SLO might be < 2 minutes (because every minute of idle GPU is expensive). Working backward:

```
restore_BW ≥ ckpt_size / restore_time_SLO

For 5 TB in 120 s:
  = 5 TB / 120 s = 42 GB/s pod aggregate = ~335 Gb/s.
```

Restore is an **asymmetric read burst**: all 1024 ranks read their shard simultaneously. Fabric must sustain the read burst at this rate.

### Checkpoint tiering

A real deployment tiers checkpoints:

- **Hot tier** — recent checkpoint, local NVMe + storage, fast restore. Typically the last 1–3.
- **Warm tier** — recent historical, parallel FS. Cost-efficient, still fast.
- **Cold tier** — all older, object store (S3 / GCS / Ceph RGW). Slow restore but cheap.

The fabric plan is for the **hot and warm tiers** — which both ride TC1. Cold is usually a different path (on a mgmt fabric or over a WAN link), not sized by this worksheet.

## The worksheet, laid out

For one training job on a pod, the budget table:

| Line item | Value | Rationale |
|---|---|---|
| Model size (params) | 70B | Workload spec |
| Optimizer | Adam + BF16 master | Workload spec |
| Rank count | 1024 | Pod size |
| Ckpt size (sharded) | 1 TB total, 1 GB/rank | model × 14 B/param |
| Ckpt cadence | 1/hour | Pipeline-engineer policy |
| Ckpt write window | 60 s | Pipeline-engineer policy |
| Ckpt write BW peak | 16.6 GB/s pod | Size / window |
| Ckpt write BW avg | 277 MB/s pod | Peak × (window / cadence) |
| Restore SLO | 2 min | Business SLO |
| Ckpt restore BW | 8.3 GB/s pod | Size / SLO |
| Dataset size | 1T tokens | Workload spec |
| Bytes / token | 2 | u16 token ID |
| Steps | 250,000 | Workload spec |
| Step time | 0.4 s | Pod performance |
| Dataset read BW | 40 MB/s pod | Size / (steps × step_time) |
| Prefetch overread | 1.0 | Text — no augmentation |
| Dataset read BW effective | 40 MB/s pod | × overread |
| Eval read BW | 50 MB/s pod | Workload spec |
| **Fabric TC1 peak** | **16.6 GB/s** | max(ckpt_write_peak, restore_peak, dataset+eval) |
| **Fabric TC1 average** | **377 MB/s** | sum of averages |

For an image job (same pod size):

| Line item | Value |
|---|---|
| Ckpt size | 2 TB (ResNet-scale 10B) — smaller model, bigger dataset |
| Dataset size | 1 PB image corpus |
| Steps | 500,000 |
| Step time | 0.3 s |
| Dataset read BW | 1.3 GB/s pod |
| Prefetch overread | 1.5 (augmentation) |
| Dataset read BW effective | 2.0 GB/s pod |
| Ckpt write BW peak | 33 GB/s pod |
| Restore BW | 16.6 GB/s pod |
| **Fabric TC1 peak** | **33 GB/s** |

### Rolling up to a pod

A pod runs multiple jobs. Say the 1024-GPU pod carries:

- 4 LLM pre-training jobs × 16.6 GB/s peak ckpt = 66 GB/s if coincident.
- 2 image jobs × 33 GB/s = 66 GB/s if coincident.
- 1 eval workload at 10 GB/s steady.

```
worst case coincidence  = 66 + 66 + 10 = 142 GB/s pod aggregate.
```

Converting to Gb/s: **142 × 8 = 1136 Gb/s**. On a pod with 128 hosts × 8 × 400 Gb/s NICs = 410 Tb/s nominal line-rate aggregate, this is a small fraction (~0.3%) — **but** it is concentrated at the storage leaf uplinks, not spread across the fabric.

That concentration is Chapter 6's point: TC1 BW is the fraction of the spine (or dedicated storage spine) that the storage leaf can push upstream. If the storage leaf has 32 × 400 Gb/s uplinks = 12.8 Tb/s, 1.1 Tb/s TC1 is 8–9%. Plenty of headroom — if TC1 doesn't starve TC3.

## Mapping onto the fabric

Three things the budget feeds into:

1. **Storage-leaf uplink count.** If the budget says 1.1 Tb/s TC1 peak and each leaf-to-spine uplink is 400 Gb/s, you need at least 3 (1:1 non-blocking) or 6+ (3:1 oversubscription) uplinks dedicated to TC1. In a shared-fabric model, you partition the uplinks logically via ETS weights.
2. **ETS weight for TC1.** Chapter 1's class policy says TC1 gets 30%. If TC1's peak is 142 GB/s pod and the leaf-to-spine capacity is 12.8 Tb/s = 1600 GB/s, 142 / 1600 = 9%. The 30% ETS weight is well above the peak — safe. If the peak were 500 GB/s (bigger ckpt, tighter restore), 500 / 1600 = 31%, and you've hit the edge of the ETS allocation — you need either more uplinks or a dedicated overlay.
3. **GDS bandwidth per host.** `fabric_delivered_BW` per host = GDS BW per host × active jobs. If `gdsio` measures 30 GB/s per host and you need 10 GB/s per host for a ckpt burst, you have 3× headroom. If `gdsio` measures 20 GB/s and you need 30 GB/s, you have a problem.

## The burst-coincidence policy

If jobs stagger their checkpoints, the pod never sees coincident peaks. The policy is **cadence offsets**: job 1 writes at 10:00, 11:00, 12:00; job 2 writes at 10:20, 11:20, 12:20; job 3 at 10:40, 11:40, 12:40. The fabric engineer is NOT the owner of this policy — the scheduler / pipeline engineer is. But we should ask for it when the coincident-peak budget exceeds the fabric's TC1 headroom.

The scheduler can enforce cadence-offset via:

- A global ckpt lock (one job writing at a time, tightest).
- Cadence-stagger offsets on job submission.
- `training-pipeline-engineer`-provided checkpoint-rate-limit APIs.

We hand off the required coincidence policy. They enforce it. The alternative — provision for worst-case — is usually cheaper than enforcing a policy, so most pods are provisioned for coincident peak.

## Common anti-patterns

1. **Sizing to average, not peak.** The ckpt burst is where the SLO breaks. Peak is the capacity-plan input.
2. **Treating dataset BW as negligible for all workloads.** True for LLM-text; false for multi-modal, image, video, or anything with large sample tensors. Always do the arithmetic.
3. **Ignoring the prefetch overread.** DALI with heavy augmentation reads 2–4× more than the model consumes. Budget the raw read BW, not the consumed.
4. **Ignoring restore-time SLO.** A 10-min restore on a pod costing $100 / GPU-hour means $100 × 1024 × 10 / 60 ≈ $17 k per restart. The SLO is a business decision; the fabric capacity is the engineering one.
5. **Flat per-tenant budgets.** Burst coincidence can 2× the pod-level peak. Either provision for it or enforce staggered policy.
6. **No budget document.** Without the worksheet above, the storage procurement decision is "what the vendor's slide deck says." Vendor sizing is for their best case, not yours.
7. **Not updating the budget on model-size changes.** A workload scaling from 70B → 405B is a 5× ckpt-size change. The budget worksheet must be re-done, not reused.

## Summary

- The storage-fabric capacity plan is a **three-line budget**: dataset read BW, checkpoint write BW (peak + average), checkpoint restore BW.
- **Dataset read BW** = `samples_per_step × bytes_per_sample / step_time × prefetch_overread_factor`. Negligible for text LLMs; 1–10 GB/s pod for image / multi-modal.
- **Checkpoint size** = `params × bytes_per_param_with_optimizer_state`. For Adam + BF16 master: ~14 B/param. 70B model = ~1 TB; 405B = ~5.7 TB.
- **Write peak BW** = `ckpt_size / write_window`. The window is pipeline-engineer policy; the peak is what the fabric must survive.
- **Restore BW** = `ckpt_size / restore_time_SLO`. Asymmetric read burst from all ranks simultaneously.
- The **pod-level roll-up** multiplies per-job budgets by tenant count and sums at the worst-case coincidence. Multi-tenant coincident bursts are the planning risk.
- The budget maps onto **storage-leaf uplinks + ETS weight + per-host GDS BW**. Chapter 6 decides whether to meet it on a dedicated overlay or a shared fabric.

Chapter 6 is the overlay-vs-shared decision, with this budget as the key input.
