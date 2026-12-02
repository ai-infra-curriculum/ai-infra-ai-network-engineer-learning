# Storage in the Five-Fabric Model — Position and the TC1 Contract

A training run has three ways to run slower than it should: the compute fabric is wrong, the collective library is wrong, or the **data path is wrong**. The first two chew up the attention of most AI network engineers. The third — the storage fabric — is where a well-tuned 1024-GPU pod loses a sustained 15% of wall-clock to a data loader that is waiting on `read()` and nobody is sure why.

This chapter is the ownership map. Before any mechanics (GDS, Lustre, NFS-RDMA, budgets) the module needs a clear answer to two questions:

1. **Where does storage traffic live** in the five-fabric mental model from `mod-101`?
2. **Who owns which knob** — the AI network engineer, the storage vendor, the `training-pipeline-engineer` peer, or the scheduler?

Everything else is the mechanics of fulfilling the contract this chapter writes.

Primary references:

- `mod-101-ai-cluster-network-position-and-fundamentals` — the five-fabric model, for the position argument.
- `mod-107-congestion-control-and-routing` Chapter 4 — the four-class QoS policy; storage is the **TC1** class on a shared fabric.
- NVIDIA DGX SuperPOD Reference Architecture — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/) — the documented storage-fabric split patterns.
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/).

## The five fabrics, revisited for storage

The five-fabric model from `mod-101`:

| Fabric | Who talks | Primary payload | Latency goal | Lossless? |
|---|---|---|---|---|
| **Compute (scale-out)** | GPU → GPU across hosts | NCCL AllReduce, AllGather, point-to-point | sub-10 μs per hop | Yes (PFC) |
| **Scale-up (intra-node)** | GPU ↔ GPU via NVLink / NVSwitch | SHARP-accelerated collectives | sub-μs | No (credit-based FC internal) |
| **Storage** | GPU host ↔ storage system | GDS / parallel FS / NFS-RDMA | 10s–100s μs | Usually (PFC class) |
| **Management** | Mgmt plane, SSH, Ansible, telemetry | gRPC / TCP | ms acceptable | No |
| **Out-of-band** | BMC, console | IPMI, Redfish | seconds acceptable | No |

Storage can run on three physical configurations:

1. **Overlay on the compute fabric.** One NIC pair per GPU, storage shares link + switch with NCCL. Isolated by TC1 class (PFC enabled, separate DSCP, separate WRED curve, separate PFC watchdog counter). Lower NIC cost, higher risk of interference.
2. **Dedicated storage fabric.** Separate NICs, separate switches. Independent oversubscription, independent PFC domain, independent topology. Higher NIC + switch cost, much lower blast radius.
3. **Hybrid.** Dedicated inside the DC row (storage leaf + GPU host has a second NIC), overlay across rows. Common in retrofits.

Chapter 6 is the full decision framework. This chapter's point is only: **storage traffic exists**, it is real East-West traffic, and it needs its own column in the fabric plan.

### What storage traffic is, in bytes

Four things move on the storage fabric:

| Workload | Direction | Burst profile | Typical scale on a 1024-GPU H100 pod |
|---|---|---|---|
| **Training dataset reads** | Storage → GPU | Steady-state, bursts at epoch boundaries | 1–50 GB/s pod aggregate (depends on dataset size, epoch length) |
| **Checkpoint writes** | GPU → Storage | Burst, every N steps, 1024 ranks simultaneously | 100 GB – 10 TB per checkpoint, 10–100 GB/s during the write window |
| **Checkpoint reads (restore)** | Storage → GPU | Restart or fail-over only, time-bounded SLO | same size as write; usually a 5–10 minute SLO |
| **Eval / validation reads** | Storage → GPU | Steady but lower rate than training | 100 MB – 1 GB/s pod aggregate |

Compare to NCCL AllReduce: a 1 GB message on 1024 ranks produces ~400 Gb/s per GPU of in-flight bytes during the collective, but almost zero storage traffic. Storage traffic is **bursty-and-persistent**: it's never the aggregate peak that compute hits, but it never goes to zero either, and the ckpt burst is as sharp a mode shift as the fabric ever sees.

## The TC1 class contract

`mod-107` Chapter 4 defines the four-class policy:

| Class | PCP | DSCP | PFC | ETS weight | Purpose |
|---|---|---|---|---|---|
| **TC0** | 0 | 0 | No | 20% | Management, control, lossy best-effort |
| **TC1** | 1 | 10 | **Yes** | 30% | **Storage (RDMA data)** |
| **TC3** | 3 | 26 | **Yes** | 40% | Compute (RoCE AllReduce / point-to-point) |
| **TC7** | 7 | 48 | No | 10% strict-priority | CNP + control, strict priority |

**TC1 is the storage class.** On a shared fabric it is the overlay. On a dedicated fabric it is still the data class on the storage NIC; dedicated means "no TC3" rather than "no TC1."

The contract this module owns on TC1:

1. **Capacity.** Sufficient leaf-to-spine and spine-to-super-spine bandwidth to meet the storage budget (Chapter 5) without blocking TC3 compute.
2. **QoS.** Correct DSCP marking at the storage NIC; correct DSCP → TC mapping at every hop; separate WRED curve, PFC threshold, PFC watchdog counter.
3. **Lossless guarantee.** PFC on, headroom auto-sized, watchdog on, zero PFC watchdog storms in 72-hour burn-in.
4. **Isolation.** Slow storage drain does not cause PFC backpressure into TC3. If a storage server goes slow-drain, TC1 PFC fires upstream, but TC3 traffic routes around — no cross-class bleed.
5. **Observability.** Per-port `pfc_tx[TC1]`, `wred_marked[TC1]`, `rx_prio1_discards`, end-to-end GDS BW SLI, per-tenant TC1 byte-rate. (`mod-109`.)

What TC1 does **not** cover:

- The semantic contract — "what does `fs.read(fd, n)` return?" — belongs to the vendor + the POSIX / NFS / cuFile API.
- The scheduling — "when does checkpoint fire?" — belongs to `training-pipeline-engineer`.
- The storage-server internals — buffer pool, parity reconstruction, erasure-coding plan — belongs to the storage vendor (WEKA, VAST, DDN) or the storage-SRE org.

If a tenant sees a 500 ms tail on a `cuFileRead`, your TC1 counters are the first stop: was there PFC at that time, was WRED elevated, was the storage leaf uplink saturated? If none of those fire, the ball is in the vendor's court.

## The three ownership tiers

Think of storage ownership as three concentric rings:

```
            ┌───────────────────────────────────────┐
            │  Ring 1: Storage vendor               │
            │    (WEKA / VAST / DDN / Red Hat)      │
            │  - Server internals                   │
            │  - Parity / erasure coding            │
            │  - Metadata semantics                 │
            │  - Software client                    │
            │                                       │
            │   ┌─────────────────────────────┐     │
            │   │ Ring 2: Fabric (this module)│     │
            │   │  - TC1 QoS policy           │     │
            │   │  - LNET / OFI / RPC-RDMA    │     │
            │   │    transport config         │     │
            │   │  - GDS NIC-path validation  │     │
            │   │  - Capacity plan            │     │
            │   │  - Fabric SLIs              │     │
            │   │                             │     │
            │   │   ┌─────────────────────┐   │     │
            │   │   │ Ring 3: Pipeline    │   │     │
            │   │   │   (peer, level 30)  │   │     │
            │   │   │  - Data loader      │   │     │
            │   │   │  - Prefetch depth   │   │     │
            │   │   │  - Checkpoint cadence│  │     │
            │   │   │  - Tiering policy   │   │     │
            │   │   └─────────────────────┘   │     │
            │   └─────────────────────────────┘     │
            └───────────────────────────────────────┘
```

**Ring 2 is the module.** Chapters 2–6 are mechanics inside ring 2. Chapter 7 is the ring 2 ↔ ring 3 handoff.

### Ring 1: where we hand off to the vendor

The vendor owns everything inside their storage node: SSD layout, metadata server design, parity, cluster-side scaling. The AI network engineer hands off at the wire:

- "I will deliver line-rate RDMA at 400 Gb/s to every storage client NIC."
- "I will deliver TC1 lossless with the WRED curve and PFC settings documented in the cookbook."
- "I will deliver `nconnect`-ready fan-out to N sessions per client NIC."
- "I will deliver matching MTU (typically 9000 B) and LLDP-visible neighbor info."

Everything beyond the server NIC — "did the metadata server write the inode atomically," "did the replication quorum ack," "was the tier migration timely" — is the vendor's.

### Ring 3: where the peer picks up

`training-pipeline-engineer` (level 30, Machine Learning Platforms family) owns:

- Data loader architecture (PyTorch DataLoader, NVIDIA DALI, webdataset, aistore).
- Prefetch queue depth, worker count, pinned-memory staging.
- Checkpoint API surface (torch.save, DeepSpeed ZeRO checkpoint, Nemo / Megatron saveload).
- Checkpoint cadence policy (every N steps, elapsed-time-based, cost-vs-restore-time trade-off).
- Dataset preparation and sharding scheme.

Chapter 7 is the full boundary. The one-line version: **data-loader and checkpoint software is the peer's. The fabric + the transport + the NIC are ours.**

## The three failure modes we stop

A good ownership model is what prevents an outage from becoming an incident. On the storage fabric, three failure modes are ours:

### Failure mode 1: silent interference with compute

Checkpoint burst and NCCL AllReduce step hit the same spine link. PFC on TC1 kicks in. Without a per-TC separation, the head-of-line blocks TC3 too. Compute throughput drops 20% during the checkpoint window. Because the ckpt window is ~10 seconds and the training step is ~1 second, nobody sees it on 10s averages — only on a 1 s latency histogram.

**Our ownership:** separate WRED curves per TC, separate PFC watchdog counters per TC, per-TC byte counters at 1-second granularity. Without them this is invisible.

### Failure mode 2: slow-drain storm

One storage server goes slow (SSD rebuild, firmware stall). Client-side TCP would drop and retry; RDMA holds the QP open, refills credit, and the switch's ingress buffer fills. PFC XOFF propagates back toward the clients, then toward the spine. If nothing contains it, PFC storms across the storage leaf and into the compute leaf.

**Our ownership:** PFC watchdog on every port with 100–200 ms detection; per-TC watchdog storm alert; dedicated or isolated spine capacity for TC1.

### Failure mode 3: GDS platform regression

A kernel upgrade bumps `nvidia-fs` to a version the storage vendor hasn't qualified. `gdscheck` returns `supported=yes` on the box but the DMA path silently falls back to CPU bounce. Measured BW drops by 60% and nobody notices for two sprints because the training loop still completes.

**Our ownership:** GDS SLI — "measured cuFile bandwidth per NIC per hour" — compared against a baseline. `gdscheck` as a scheduled job, output diffed against yesterday's.

## What this module does not cover

- **Compute-fabric transport (RoCE AllReduce, NCCL tuning).** `mod-105` and `mod-104` Ch 2 own this.
- **Scheduler integration with storage tiers.** `mod-111` owns this.
- **Security policy for tenant data isolation.** `mod-110` owns this — we will note that WEKA and VAST expose tenant-namespace knobs and that MACsec / IPsec on the storage overlay is possible.
- **Benchmarking methodology for the whole pod.** `mod-112` owns this.

What this module covers is between the GPU HBM (via `cuFile` or POSIX) and the storage server's wire protocol: the data path and its tuning.

## Summary

- Storage is one of the **five fabrics**. It has its own bandwidth profile (steady reads + burst checkpoints), its own QoS class (TC1), and its own failure modes (slow-drain, GDS regression, silent interference).
- The **TC1 class** from `mod-107` Chapter 4 is this module's primary unit of ownership. Capacity, QoS, lossless, isolation, observability — all on TC1.
- Ownership is **three concentric rings**: vendor (server internals), fabric (this module), pipeline (`training-pipeline-engineer`). Chapter 7 is the handoff with ring 3.
- The three failure modes **ours to stop**: silent cross-class interference, slow-drain storm, GDS platform regression. Each has a specific SLI pattern.
- This module does **not** cover compute transport, scheduler integration, security isolation, or whole-pod benchmarking — those are owned by other modules, cited where relevant.

Chapter 2 starts the mechanics: GPUDirect Storage end-to-end.
