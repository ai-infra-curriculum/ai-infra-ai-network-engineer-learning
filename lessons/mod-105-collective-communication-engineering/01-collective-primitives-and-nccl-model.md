# Collective Primitives and the NCCL Model

A **collective** is a group operation across many processes. Point-to-point RDMA (chapters in `mod-103` / `mod-104`) answers *"how do two ranks exchange bytes?"*. Collectives answer *"how do N ranks agree on a combined result?"*. Distributed training is almost entirely collectives — a step is forward, backward, **AllReduce the gradients**, apply, repeat. The box that executes those collectives on GPUs today is **NCCL** (the NVIDIA Collective Communications Library), with **RCCL** as the AMD-GPU port and **oneCCL** as the Intel-GPU alternative. This chapter nails down the vocabulary and the mental model you need before the rest of the module is readable.

The reason this chapter exists before the algorithm chapter is that NCCL's algorithm selection is a function of *what collective you called, with what message size, across what communicator, on what topology*. All four of those terms need to mean something specific before you can reason about why NCCL picked NVLS over Ring at 16 MiB on a 1024-GPU job.

Primary references:

- [NVIDIA NCCL documentation](https://docs.nvidia.com/deeplearning/nccl/) — the API, the env vars, the algorithm selection logic.
- [NVIDIA NCCL source](https://github.com/NVIDIA/nccl) — ground truth when the documentation is ambiguous.
- [MPI 4.1 Standard](https://www.mpi-forum.org/docs/) — the industry baseline definition of every collective NCCL implements. NCCL is not MPI, but the naming and semantics borrow heavily and the MPI definitions are the authoritative source for what AllReduce *means*.

## The eight collectives you must know

NCCL implements a small, opinionated set of collectives — every one of them is in the MPI spec and every one is on the hot path of some AI workload. The [NCCL API reference](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/api/colls.html) is the primary source.

| Collective | What it does (N ranks, local buffer `src`, result `dst`) | Dominant AI use |
|---|---|---|
| **AllReduce** | `dst[i] = op(src_0[i], src_1[i], …, src_{N-1}[i])` on every rank | Gradient synchronisation in data-parallel training. The #1 collective by wall-clock. |
| **ReduceScatter** | AllReduce followed by scatter — each rank gets a `1/N` slice of the reduced tensor | Half of a ring-AllReduce; also the primary collective for **FSDP** / **ZeRO-3** gradient sync. |
| **AllGather** | Concatenate every rank's `src` into every rank's `dst` | Weight gathering in FSDP (the forward half); tensor-parallel activation gather. |
| **Broadcast** | Rank `root`'s `src` copied to every rank's `dst` | Initial weight sync, checkpoint load-time, control signals. |
| **Reduce** | Reduce every rank's `src` to rank `root`'s `dst` only | Rare in AI; appears in some asymmetric-parameter-server designs. |
| **Scatter** | Rank `root` splits a tensor into N slices, one to each rank | Rare on its own; subsumed by ReduceScatter + AllGather patterns. |
| **Gather** | Each rank sends `src` to rank `root`, which concatenates | Rare; mostly diagnostic. |
| **SendRecv / point-to-point** | A matched send on one rank, recv on another — part of NCCL, used for pipeline-parallel | Pipeline-parallel stage boundary transfers; expert routing in MoE. |
| **AllToAll / AllToAllv** | Every rank sends a distinct slice to every other rank | MoE expert dispatch, sequence parallelism. |
| **Barrier** | Semantic sync — all ranks have arrived | Explicit sync points; in NCCL, usually built on AllReduce of a dummy value. |

The two to watch most carefully in modern workloads:

- **AllReduce** — classical data-parallel and the headline NCCL metric. Any regression you see on an LLM training step is first checked against AllReduce busbw.
- **AllToAll** — Mixture-of-Experts routing. Not a ring/tree. The communication pattern is dense and sensitive to topology in ways AllReduce is not. See [NVIDIA NCCL 2.26.3 release notes](https://github.com/NVIDIA/nccl/blob/master/CHANGELOG.md) for ongoing AllToAll work.

### Reduce operators

NCCL supports `sum`, `prod`, `min`, `max`, `avg` (added in NCCL 2.10), and `premulsum`. `sum` is what gradient synchronisation uses. `avg` is `sum` followed by a per-element division by `N` and is a tiny API convenience on top of sum. SHARP currently implements only `sum`, `min`, `max`, `prod`, and a few bit operations in hardware (see `mod-103` Chapter 4); if your op is not in that list, SHARP is unavailable regardless of env vars.

### Dtypes

NCCL supports `int8`, `uint8`, `int32`, `uint32`, `int64`, `uint64`, `float16`, `bfloat16`, `float32`, `float64`, and `float8` variants on newer silicon. The dtype matters for algorithm selection because NVLink-SHARP (NVLS) hardware reduction supports only a subset of dtypes on a given generation — on H100 NVLink Switch System (NVL72), bf16/fp16/fp32 sum is accelerated; on earlier generations fewer dtypes are in the in-switch adder.

## The NCCL object model

Four objects describe the NCCL runtime state. Internalising them pays back every time you read a debug log.

### Communicator (`ncclComm_t`)

A **communicator** is a group of ranks that can call collectives on each other. Think "MPI communicator" — because NCCL borrowed the model. Every collective call takes a `ncclComm_t`. A typical AI job has one global communicator for data-parallel AllReduce and may create sub-communicators for tensor-parallel, pipeline-parallel, expert-parallel, each one spanning a different subset of ranks.

Creation patterns:

```c
ncclGetUniqueId(&id);                   // on rank 0
// broadcast id to all ranks out-of-band (MPI, redis, torch.distributed)
ncclCommInitRank(&comm, nranks, id, rank);
```

The `UniqueId` is the bootstrap handshake — it contains a TCP address and token the ranks use to find each other over the control plane. **`NCCL_SOCKET_IFNAME` (Chapter 3) chooses that TCP interface.** If your bootstrap hangs, 90 % of the time you misconfigured that variable.

### Rank

An integer `0..nranks-1` identifying a process within a communicator. Each rank has its own GPU (usually one-GPU-per-process; NCCL also supports multi-GPU-per-process, but that model is deprecated in favour of one-GPU-per-process launched via `torchrun` / `srun`). A rank's **local rank** is its index within its host; this distinction matters because the NIC you use (`NCCL_IB_HCA`) and the NVLink peer you reach are local-rank-indexed.

### Channel

A **channel** is a parallel execution lane inside the collective. NCCL splits the message into chunks and dispatches them across multiple channels so the GPU's copy engines and the HCA's multiple QPs are kept busy concurrently. The channel count is tuned by NCCL at init time based on topology and scales with `NCCL_MIN_NCHANNELS` / `NCCL_MAX_NCHANNELS`. You will see lines like `NCCL INFO 8 coll channels, 8 nvls channels, 8 p2p channels` in `NCCL_DEBUG=INFO` output. Chapter 2 revisits channels when we unpack how Ring and Tree are laid out in them.

### Transport

NCCL routes data over a **transport** — NVLink (P2P), SHM (same-node shared memory between processes), network (IB verbs via `net_ib`, Ethernet via `net_socket`, or a plugin), and (NCCL 2.19+) **NVLink SHARP / NVLS** for the in-switch reduction path on NVL72-class systems. NCCL picks the transport per-link at init time, based on its view of the topology. A single communicator uses multiple transports — intra-node NVLink, inter-node IB — simultaneously.

The transport picks determine which env vars are load-bearing. `NCCL_IB_HCA`, `NCCL_IB_GID_INDEX`, `NCCL_IB_TC`, `NCCL_IB_SL` govern the `net_ib` transport; `NCCL_P2P_LEVEL`, `NCCL_P2P_DISABLE` govern NVLink/P2P; `NCCL_NVLS_ENABLE` governs the NVLink-SHARP path. You will see them in Chapter 3.

## The data path from Python to the wire

A `torch.distributed.all_reduce(t)` call on a PyTorch training script goes through this stack:

```
torch.distributed.all_reduce
    → ProcessGroupNCCL (PyTorch C++ backend)
        → ncclAllReduce (libnccl.so)
            → NCCL kernel launched on the stream
                → Topology-aware algorithm chosen (Ring / Tree / NVLS / …)
                    → Protocol chosen (Simple / LL / LL128)
                        → Transport per link (P2P over NVLink; net_ib over IB)
                            → ibv_post_send on RC QP (for IB links)
                                → HCA DMA from pinned GPU buffer (GPUDirect RDMA)
                                    → Wire packet on the fabric
```

Every layer has a knob. Every layer can be observed. When you debug a slow AllReduce you walk this stack from top to bottom: PyTorch profiler → `NCCL_DEBUG=INFO` → `nccl-tests` reproducer → Nsight Systems kernel view → `perfquery` IB counters. Chapter 4 does that walk end-to-end.

### The GPU kernel does the reduction

A frequently-missed detail: the *reduction* in an AllReduce (the add operator applied element-wise) is performed by a CUDA kernel that NCCL ships, running on the GPU's SMs. The network transport moves bytes; the SMs do the arithmetic. This is why collectives steal SM cycles from the training kernel — the two are co-tenants on the GPU and NCCL kernels are typically launched on a separate CUDA stream to allow overlap. When SHARP (`mod-103` Chapter 4) or NVLS is engaged the arithmetic moves into the switch silicon and SM time drops; without them, kernel occupancy during AllReduce is non-trivial.

## Topology: what NCCL sees

NCCL inspects the system at `ncclCommInitRank` time and builds an internal graph of GPUs, NVLinks, PCIe lanes, NICs, and (via peer-to-peer tests) which GPUs can reach which. The graph is documented informally in [NCCL source `src/graph/`](https://github.com/NVIDIA/nccl/tree/master/src/graph) and surfaced in `NCCL_DEBUG=INFO` output. Key artefacts:

- **Node topology** — within one host, NCCL discovers NVLinks and PCIe parents by probing `sysfs` (`/sys/class/nvidia/*`) and by trial P2P writes. On DGX / HGX systems with NVLink Switch (NVSwitch), every GPU is one hop from every other GPU inside the node (see `mod-102` Chapter 1).
- **Inter-node topology** — NCCL discovers the IB HCAs assigned to each GPU by walking PCIe from the GPU up to the shared RC complex and down to the HCA. It picks the HCA closest to each GPU. `NCCL_IB_HCA` lets you override this.
- **Topology file** — `NCCL_TOPO_FILE=/path/to/topo.xml` lets you *supply* a topology manually. The format is [documented in NCCL's source](https://github.com/NVIDIA/nccl/blob/master/doc/README.md) and NVIDIA ships reference topo files for DGX systems. On a cloud VM where sysfs lies about PCIe, the topo file is how you tell NCCL the truth.

When NCCL mis-discovers topology, every downstream algorithm pick is wrong. If `NCCL_DEBUG=INFO` shows your rails are not paired to their expected NICs, fix that first; algorithm tuning on top of a bad graph is wasted work.

## Protocols: Simple, LL, LL128

Above the transport and underneath the algorithm, NCCL has a **protocol** layer that governs how it signals readiness of a chunk from one rank to another. You will see this named in logs (`Proto = LL128`) and it is tunable (`NCCL_PROTO`). The three protocols:

- **Simple** — the classical protocol. A writer writes a chunk, flushes, then writes a flag; the reader polls the flag. Lowest overhead at large messages; highest latency on small messages because it requires an explicit flush.
- **LL (Low-Latency)** — pack the flag *into every 8 bytes of data* using a well-known pattern (the "LL8" trick). The reader can start consuming the moment any 8-byte word with a valid flag arrives. 2× the memory bandwidth cost for the data payload (the flag takes half the bandwidth), but no explicit flush. Best for very small messages.
- **LL128** — same idea as LL but packs flags into 128-byte lines (one flag per 120 bytes of data, roughly), giving most of LL's latency win without LL's bandwidth tax. Introduced with the NVLink generation where 128-byte cache lines rule, this is the default protocol on modern NVIDIA hardware for small-to-medium messages. [NCCL protocol documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-proto) covers the semantics; the source in `src/collectives/device/common.h` has the bit layout.

NCCL picks the protocol per-chunk based on an internal cost model. Chapter 2 gets into why.

## Boundary: what belongs to this module vs. up the stack

NCCL sits at the boundary between the fabric (your module's primary responsibility) and the training framework (owned by the **`training-pipeline-engineer`** peer at level 30). The division of labour throughout this module:

- **Yours (fabric side).** Does NCCL see the right topology? Are the NICs assigned correctly? Are the env vars tuned? Is the IB fabric healthy during the collective? Did NCCL fall back from NVLS to Ring because of a SHARP problem? Does an `ibv_post_send` surface in the debug log?
- **Training-pipeline-engineer (framework side).** Is the gradient bucket sizing right? Is the collective on the right CUDA stream? Is `torch.compile` fusing the AllReduce into the backward kernel correctly? Is DDP's bucket-view of parameters appropriate for the model? Is FSDP's `reshard_after_forward` making unnecessary AllGathers?

Chapter 8 writes the handoff explicitly. For now: **when a step is slow, the question is "is the fabric healthy and tuned?" first and "is the framework using the right pattern?" second.** This module teaches you to answer the first question definitively so the peer owns only the second.

## What makes NCCL different from MPI

A frequent source of confusion: *isn't MPI already a collective communication library?* Yes — and NCCL even borrows the API shape. But the design points differ:

- **GPU-aware by construction.** NCCL treats GPU memory as the primary citizen. MPI implementations (CUDA-aware Open MPI, MVAPICH2-GDR) retrofitted GPU-direct support later; NCCL was designed for it.
- **Kernel-fused collectives.** NCCL kernels are launched on the GPU stream and can overlap with compute kernels on separate streams without host involvement; MPI's collective barrier model is harder to overlap.
- **Opinionated algorithm choice.** NCCL picks the algorithm. MPI lets the user pick (or provides a tuning database). For AI's narrow workload — big AllReduce on a known topology — opinionated-but-right is a better product than configurable-but-tedious.
- **No persistent connections to processes.** NCCL has no equivalent of MPI's "communicator split" without cost — reinitialising a communicator is expensive, which is why PyTorch holds onto the default process group.

They coexist in the same job cleanly (Chapter 6): MPI for the launcher / bootstrap, NCCL for the collectives.

## Summary

- A **collective** is a group operation. The important ones in AI are **AllReduce** (data-parallel grads), **ReduceScatter** + **AllGather** (FSDP), **AllToAll** (MoE), and **SendRecv** (pipeline-parallel).
- NCCL's object model is **communicator → rank → channel → transport**. A communicator is group-scoped; a rank is a process; channels are parallel execution lanes; transports are the per-link wire-level path (NVLink / SHM / IB / NVLS).
- Above transports sits the **protocol** (Simple / LL / LL128) which governs small-message signalling; below the API sits an algorithm family selected per message size and topology.
- NCCL discovers topology at init. `NCCL_TOPO_FILE` supplies ground-truth where sysfs cannot.
- The data path is **Python → PyTorch → `ncclAllReduce` → algorithm → protocol → transport → verbs → HCA → wire**. Every layer has a knob and an observable; Chapter 4 walks this stack end-to-end for a hang.
- NCCL is not MPI — but their vocabularies overlap and the two coexist cleanly (MPI launches, NCCL collectivises); Chapter 6 covers coexistence.
- The fabric-side ownership (this module) is: topology, transport, env vars, IB health. The training-framework side (peer role) owns bucketing, stream placement, framework-level optimisations. Chapter 8 writes the boundary.
