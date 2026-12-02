# mod-108-storage-fabric-for-ai: Storage Fabric for AI (GPUDirect Storage, Parallel Filesystems, NFS-over-RDMA)

**Estimated effort:** 12 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model; storage is one of them.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — IB verbs, SL/VL, OpenSM — the substrate under Lustre o2iblnd and DAOS Verbs provider.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — RoCEv2 and the DCB/PFC/ECN primitives that NFS-over-RDMA, WEKA, and RoCE-Lustre ride on.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — the four-class QoS policy; this module owns the **TC1 storage class** on a shared fabric.

## What this module does

Storage is the fabric nobody talks about until a training run misses an epoch waiting for the data loader, or a 1 TB checkpoint restore blows the recovery SLO by 20 minutes. This module is the AI network engineer's ownership of the **storage data plane** — not the data-loader code, not the checkpoint policy, but the fabric-side contract that lets both exist.

By the end you will:

- Engineer **GPUDirect Storage** end-to-end — `nvidia-fs` kernel driver, cuFile API, the DMA path from the storage NIC to GPU HBM, `gdscheck` and `gdsio` verification, `/etc/cufile.json` tuning — and measure the bandwidth delta vs. a POSIX `read()` path.
- Integrate the **parallel filesystems** AI workloads actually use — Lustre over LNET (`o2iblnd` on IB, `kfilnd` on RoCE / CXI), WEKA RDMA client, VAST NFS-over-RDMA with `nconnect`, DAOS `libdaos` on OFI, CephFS with the `async+rdma` messenger — and know the fabric-tuning knobs each vendor exposes.
- Read **RFC 8166** (RPC-over-RDMA v1), **RFC 8167** (bidirectional), **RFC 5661 / 8881** (NFSv4.1 and 4.2 / pNFS), and walk a single `READ` through the Linux `xprtrdma` client + `svcrdma` server.
- Build a **dataset + checkpoint bandwidth budget** — epoch read BW, checkpoint cadence × size × restore-time target, prefetch queue depth — and map that onto the storage-fabric capacity plan.
- Decide **dedicated storage overlay vs. shared fabric**: when a separate storage network wins, when the compute fabric can absorb storage traffic, and the oversubscription + QoS policy that makes the shared case safe.
- Cite the boundary with the `training-pipeline-engineer` peer (level 30, Machine Learning Platforms family): what the data loader and checkpoint scheduler own, what the fabric owns, and how the contract is documented.

The storage fabric is the TC1 class of `mod-107` Chapter 4, instantiated. This module is the full ownership surface behind that class.

## Lecture chapters

1. [`01-storage-fabric-position-and-contract.md`](01-storage-fabric-position-and-contract.md) — Storage in the five-fabric model. Where storage traffic sits, who owns which knob, the TC1 class contract, the peer boundaries.
2. [`02-gpudirect-storage-end-to-end.md`](02-gpudirect-storage-end-to-end.md) — nvidia-fs kernel driver, cuFile API, the PCIe DMA path, `gdscheck` platform validation, `gdsio` benchmarking, `/etc/cufile.json`, measured GDS-vs-POSIX deltas.
3. [`03-parallel-filesystems-on-the-fabric.md`](03-parallel-filesystems-on-the-fabric.md) — Lustre LNET (`o2iblnd`, `kfilnd`, `ksocklnd`), WEKA, VAST, DAOS, CephFS — vendor-by-vendor: what rides the fabric, what the client looks like, which knobs matter.
4. [`04-nfs-rdma-and-rpc-rdma-v1.md`](04-nfs-rdma-and-rpc-rdma-v1.md) — RFC 8166 RPC-over-RDMA v1, RFC 8167 bidirectional, RFC 5661 pNFS; the Linux `xprtrdma` + `svcrdma` stack; a `READ` walked step by step; `nconnect` and mount options.
5. [`05-dataset-and-checkpoint-bandwidth-budget.md`](05-dataset-and-checkpoint-bandwidth-budget.md) — Epoch read BW math; checkpoint size × cadence × restore target; prefetch queue depth; the capacity-plan worksheet.
6. [`06-dedicated-vs-shared-storage-overlay.md`](06-dedicated-vs-shared-storage-overlay.md) — The split decision. Oversubscription math; PFC blast radius; the TC1 QoS policy on a shared fabric; vendor topology constraints.
7. [`07-boundary-with-training-pipeline-engineer.md`](07-boundary-with-training-pipeline-engineer.md) — The peer at level 30. Who owns the data loader; who owns the fabric SLO; the handoff document.

## Exercises

1. [`exercise-01-gpudirect-storage-verification-and-measurement.md`](exercises/exercise-01-gpudirect-storage-verification-and-measurement.md) — Run `gdscheck`, measure a GDS-vs-POSIX bandwidth delta with `gdsio` + a cuFile micro-benchmark, and produce a platform-readiness report. **3 hours.**
2. [`exercise-02-parallel-fs-fabric-integration-drill.md`](exercises/exercise-02-parallel-fs-fabric-integration-drill.md) — Pick one of Lustre / WEKA / VAST / DAOS, document the fabric-side integration for a 1024-GPU pod, and produce the knob + validation table. **3 hours.**
3. [`exercise-03-nfs-over-rdma-and-rpc-over-rdma-v1-walk.md`](exercises/exercise-03-nfs-over-rdma-and-rpc-over-rdma-v1-walk.md) — Walk a single NFS `READ` through RPC-RDMA v1 + `xprtrdma` + `svcrdma`; capture the `rpcdebug` + `rdma-core` traces; write up the result. **2 hours.**
4. [`exercise-04-checkpoint-and-dataset-bandwidth-budget.md`](exercises/exercise-04-checkpoint-and-dataset-bandwidth-budget.md) — Produce a dataset + checkpoint bandwidth budget for a specified training run; map it onto the storage-fabric capacity plan; reconcile with the restore-time SLO. **2 hours.**
5. [`exercise-05-dedicated-vs-shared-storage-overlay-decision.md`](exercises/exercise-05-dedicated-vs-shared-storage-overlay-decision.md) — One-page decision memo: dedicated storage overlay vs. shared TC1 class. Cite the budget, the oversubscription math, the PFC risk, and the QoS policy. **2 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references: NVIDIA GDS and cuFile docs; Lustre / WEKA / VAST / DAOS / Ceph documentation; RFCs 8166, 8167, 5661, 8881; Linux kernel NFS and `xprtrdma` docs; operational storage-fabric papers.

## How to work through it

Suggested path (12 hours):

1. **Hours 1–2.** Read Chapter 1. This sets the ownership model — everything else hangs off whether you understand "who owns the data loader" vs. "who owns the fabric SLO."
2. **Hours 2–5.** Read Chapter 2. Do `exercise-01` (GDS verification). GDS is the single biggest BW uplift this module delivers; the hands-on `gdscheck` + `gdsio` loop is the fastest way to internalise it.
3. **Hours 5–7.** Read Chapter 3. Do `exercise-02` (parallel-FS drill) — pick one vendor and go deep; cross-reference the others as compare-and-contrast.
4. **Hours 7–9.** Read Chapter 4. Do `exercise-03` (NFS-oRDMA walk). The RFC + `xprtrdma` trace is the thing that distinguishes operators who "run NFS-oRDMA" from operators who understand what's on the wire.
5. **Hours 9–11.** Read Chapter 5. Do `exercise-04` (budget worksheet). Read Chapter 6 (overlay vs. shared). Do `exercise-05` (decision memo).
6. **Hour 12.** Read Chapter 7 (boundary) and the related sections of `resources.md`.

If you finish early, start reading [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the TC1 counters this module alerts on are the observability stack's responsibility.

## What comes next

- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the per-TC counter dashboards for the TC1 class, GDS SLIs, storage-tier latency histograms.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — tenant isolation layered on the storage overlay; MACsec and IPsec for storage traffic; VAST / WEKA tenant-isolation knobs.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — scheduler placement with rail + TC + storage-tier awareness.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — storage burn-in protocol (`gdsio`, `fio`, IO500 at pod scale) and the slow-drain + ckpt-storm incident playbooks.
- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — storage-vendor engagement patterns (WEKA / VAST / DDN POCs, procurement questions, SLA language).
