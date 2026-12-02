# Alternatives — RCCL, oneCCL, MSCCL / MSCCL++, UCX, libfabric

NCCL dominates NVIDIA GPU collective communication, but it does not exist in a vacuum. **RCCL** is the AMD-GPU port — a near-API-compatible fork of NCCL. **oneCCL** is Intel's answer for Xe / Ponte Vecchio / Gaudi. **MSCCL** and its successor **MSCCL++** add *programmable* collective algorithms on top of NCCL. **UCX** and **libfabric** are transport frameworks that sit at a layer below or beside NCCL, used by MPI implementations and increasingly by newer collective libraries.

Knowing these matters for two reasons: (1) you will run into them when a workload or a hardware vendor moves off NVIDIA, and (2) MSCCL / MSCCL++ is the escape hatch when NCCL's built-in algorithm is wrong for your topology and `NCCL_ALGO` cannot fix it. This chapter maps the landscape so you can pick the right tool.

Primary references:

- [AMD RCCL](https://github.com/ROCm/rccl) — the fork.
- [Intel oneCCL](https://github.com/uxlfoundation/oneCCL) and [UXL Foundation oneCCL](https://oneapi-src.github.io/oneCCL/) — the spec and implementation.
- [Microsoft MSCCL](https://github.com/microsoft/msccl) and [MSCCL++](https://github.com/microsoft/mscclpp) — programmable collectives.
- [UCX project](https://openucx.org/) and [UCX GitHub](https://github.com/openucx/ucx).
- [OpenFabrics libfabric](https://ofiwg.github.io/libfabric/) and the [OpenFabrics Interfaces working group](https://www.openfabrics.org/).

## RCCL — the AMD-GPU port of NCCL

### What it is

**RCCL** (ROCm Collective Communications Library) is a near-API-compatible fork of NCCL ported to AMD GPUs (CDNA / Instinct MI250X, MI300X / MI300A). The API matches NCCL's — `ncclAllReduce` is replaced by `rcclAllReduce` for native ROCm code, but the common PyTorch `torch.distributed` path abstracts over which one is present. Framework code written against NCCL ports to AMD by rebuilding against RCCL with no source change.

[RCCL source](https://github.com/ROCm/rccl) is public. The project tracks upstream NCCL releases, usually within a release behind.

### What differs from NCCL

- **Transport.** RCCL uses ROCm RDMA (ROCr RDMA) + the AMD-OFED-equivalent (modern ROCm + Broadcom Thor / Pollara and Mellanox CX HCAs). RoCEv2 is the common inter-node transport (AMD InfiniBand deployments exist but are rarer).
- **Intra-node fabric.** AMD's Infinity Fabric (xGMI on MI300X / MI300A — the Infinity-Fabric-over-coherent-link) is the NVLink analogue. RCCL has intra-node topology discovery over Infinity Fabric and PCIe.
- **In-network reduction.** RCCL does *not* have a direct equivalent to NVIDIA's NVLS (NVLink SHARP) or IB SHARP CollNet plugin as of ROCm 6.x. The AMD-side fabric in-network reduction story is less developed; MI300X-class deployments typically rely on ring / tree algorithms with the transport-level win coming from Infinity Fabric's cross-socket bandwidth.
- **Env variables.** Mostly `NCCL_*` → `RCCL_*` prefix swap. Some NCCL-only features (NVLS, CollNet/SHARP) do not have RCCL equivalents, so the equivalents are absent or no-ops.

### When you touch it

If your cluster has AMD Instinct GPUs. Two scenarios where this becomes your concern:

- **Heterogeneous fleet.** You run a mixed NVIDIA + AMD cluster; the tuning and triage paths for each need to be documented separately.
- **AMD-primary deployment.** Clear majority of GPUs are AMD; you own fabric tuning for RCCL end-to-end.

The *fabric-side* concerns are largely the same (RoCEv2 / IB health, DSCP / PFC, HCA PCIe pairing). The algorithm-selection and env-var vocabulary differs — expect to port mental model, not rewrite it.

### Triage differences

- There is no `rccl-tests` strictly separate from NCCL conventions — the benchmark is called the same thing (`all_reduce_perf`) and ships as [rccl-tests](https://github.com/ROCm/rccl-tests).
- Debug output: `RCCL_DEBUG=INFO` works and the line format is similar; no NVLS lines; no CollNet/SHARP lines.
- `rocm-smi` replaces `nvidia-smi`; `/sys/class/infiniband/` is identical because the IB subsystem is upstream.

## oneCCL — Intel's collective library

### What it is

**oneCCL** (`oneAPI Collective Communications Library`) is Intel's cross-device collective library. Historically it targets Intel Xeon (CPU collectives), Intel GPU (Xe-HPG / Ponte Vecchio), and Intel Gaudi (via a plugin). Part of the Intel [oneAPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html) umbrella; recently governed under the [UXL Foundation](https://uxlfoundation.org/).

API is OpenAPI-style, deliberately distinct from NCCL — `ccl::allreduce(…)` returning a request that you wait on. CPU-fallback is first-class (NCCL has no CPU path).

### What differs from NCCL

- **Transport.** oneCCL rides **libfabric** or **MPI** underneath. The transport is not baked in — `CCL_ATL_TRANSPORT=ofi|mpi` selects it. This is a *very different* design than NCCL (which has its own transport plugins).
- **Hardware.** Intel GPUs (Xe-HPG, Ponte Vecchio, upcoming Falcon Shores) and Intel-connect fabrics (XeLink intra-node, Omni-Path / IB inter-node on Intel reference systems).
- **MPI integration.** oneCCL was designed to coexist with Intel MPI; a oneCCL job frequently *is* an MPI job with oneCCL for collectives. The two libraries are co-tenants, not alternatives.

### When you touch it

Intel GPU clusters (Argonne's Aurora, large Intel-primary HPC centres). Rare in commercial AI training today; growing for inference. For an AI-network-engineer at an NVIDIA-primary shop, oneCCL is a reference point — "there is an alternative ecosystem" — rather than a daily tool.

## MSCCL / MSCCL++ — programmable collective algorithms

### Why programmable collectives exist

NCCL's built-in algorithm set (Ring, Tree, NVLS, PAT, CollNet) covers most cases well. But: production fabrics have corner cases NCCL does not nail:

- A fat-tree with asymmetric rails where "one ring per channel" is suboptimal.
- A workload where AllToAll dominates and NCCL's pairwise sendrecv pattern is 2× slower than a hand-written aggregator pattern.
- An intra-node topology with 4 NVSwitches and specific NUMA affinities that NCCL's generic Ring misses.
- An all-to-all-v pattern in MoE where the worst-case sender/receiver dominates.

Rather than patch NCCL with one more built-in algorithm, Microsoft Research built **MSCCL** — an *external* collective algorithm specification + runtime that NCCL can execute.

### MSCCL (classic)

[MSCCL](https://github.com/microsoft/msccl) is a two-part system:

1. **Algorithm specification** — an XML-like description of "at step t, rank r sends N bytes to rank r', with these dependencies." The DSL is called `MSCCL-TOOLS`; you compile a high-level Python description into the XML.
2. **Runtime** — a modified NCCL that reads the XML at init and executes it instead of the built-in ring/tree.

The classic MSCCL workflow:

```python
# Pseudo-code: describe AllReduce for a specific topology
from msccl import *
topo = fully_connected(8)  # or custom topo matching your fabric
algo = Collective(topo, allreduce)
# ... define chunks, scheduling constraints ...
xml = algo.compile()
```

Then run NCCL with `NCCL_ALGO=MSCCL` + `MSCCL_XML_FILES=path/to/algo.xml` (via the MSCCL-patched NCCL build).

### MSCCL++ — the successor

[MSCCL++](https://github.com/microsoft/mscclpp) is a rewrite with a GPU-kernel-level programming model. Where MSCCL adds an XML-driven algorithm, MSCCL++ provides:

- **Proxy channels.** GPU threads can directly post ops to remote memory without going through the CPU-side NCCL send/recv proxy.
- **Low-level collective kernels.** You write the collective as a CUDA kernel using MSCCL++ primitives, with explicit buffer management.
- **Composable with NCCL.** MSCCL++ provides a `ncclComm_t`-compatible wrapper so existing code can call MSCCL++ collectives through the familiar API.

Use cases emphasised in Microsoft deployments: AllToAll for MoE (where latency and fine-grained scheduling matter), AllReduce on NVLS-unavailable topologies, custom collectives for specific model shapes.

### When to reach for a programmable collective

- NCCL-tests shows your workload is 20 %+ off theoretical on a specific collective at specific size, and no `NCCL_ALGO` setting closes the gap.
- Your topology is non-standard (not a textbook fat-tree; something with custom rails or multi-plane).
- You have a hot collective pattern (MoE AllToAll is the canonical case) that NCCL's pairwise sendrecv does not match.

**Not a first-line tool.** Programmable collectives are a specialist knob. The hand-off expectation: an AI-network-engineer flags *when* NCCL's built-in is not enough; the MSCCL / MSCCL++ authorship may be done by a collective-library specialist, a GPU kernel engineer, or a Microsoft Research team's existing XML. The AI-network-engineer owns the measurement that justifies the deviation and the validation that the custom algorithm stays faster across topology changes.

## UCX — unified communication framework

### What it is

[UCX](https://openucx.org/) (Unified Communication X) is a transport framework — a library that abstracts over multiple underlying transports (IB verbs, RoCE, TCP, shared memory, CUDA IPC, ROCm IPC, Cray uGNI, etc.) and provides a common API for sending messages, posting RDMA, and (in UCC, see below) running collectives.

UCX lives below the collective layer:

```
Collective library (NCCL / MPI / UCC / MSCCL++)
     ↓
Transport framework (UCX or libfabric or NCCL's own net_ib)
     ↓
Device-specific drivers (rdma-core / libfabric providers)
     ↓
Hardware (HCA / NIC / shared memory)
```

NCCL does *not* use UCX — it has its own transport layer (`net_ib`, `net_socket`, and plugin). Open MPI and MPICH **do** use UCX (via their UCX BTL / MTL). This is the first big reason UCX matters to an AI-network-engineer: if your MPI implementation talks IB via UCX, your MPI tuning landscape intersects UCX tuning.

### UCC — the collective layer on top of UCX

[UCC](https://github.com/openucx/ucc) is UCX's Unified Collective Communication library. Open MPI's `coll/ucc` component delegates collectives to UCC, which can use **either** NCCL under the hood (when on NVIDIA GPU) **or** its own CPU/GPU collective implementations. UCC is where NVIDIA's HPC-X SDK knits MPI collectives onto SHARP + NCCL — SHARP-aware collective reductions through UCC can engage NVIDIA's CollNet plugin.

Practical consequence: in an HPC-X-based MPI job, `UCX_TLS`, `UCC_TLS`, and `UCC_CL_*` env vars tune collectives in a way that is parallel-but-distinct from the `NCCL_*` env vars. If you tune one and ignore the other you will have incoherent behaviour.

### UCX env vars you may encounter

- `UCX_TLS=rc,cuda_copy,gdr_copy,cuda_ipc` — transport-layer selection (RC verbs, CUDA IPC for intra-node, GDR copy, etc.).
- `UCX_NET_DEVICES=mlx5_0:1,mlx5_1:1` — the UCX equivalent of `NCCL_IB_HCA`.
- `UCX_IB_GID_INDEX` — the UCX equivalent of `NCCL_IB_GID_INDEX`.
- `UCX_LOG_LEVEL=info` — equivalent of `NCCL_DEBUG=INFO`.

Pattern: when both NCCL and UCX are active in the same job (NCCL for PyTorch collectives + UCX under MPI for e.g. checkpoint I/O), they must agree on the right HCAs and GID index. Misalignment produces partial failures that look random.

## libfabric — the OpenFabrics transport framework

### What it is

[libfabric](https://ofiwg.github.io/libfabric/) is the OpenFabrics Interfaces (OFI) working group's transport abstraction. Similar role to UCX — one API, many underlying providers (verbs, Cray / HPE Slingshot, Intel Omni-Path, AWS EFA, shared memory, TCP, cxi for Slingshot-11).

Providers of practical interest:

- **`verbs`** — IB / RoCE via rdma-core.
- **`efa`** — Amazon's Elastic Fabric Adapter transport. [AWS EFA documentation](https://docs.aws.amazon.com/parallelcluster/latest/ug/efa-v3.html).
- **`cxi`** — HPE Slingshot-11, used on Frontier, Aurora, El Capitan.
- **`psm2` / `opx`** — Intel Omni-Path lineage.
- **`shm`** — local shared memory.

Open MPI can use libfabric via the `mtl/ofi` component. NCCL has an **`aws-ofi-nccl`** plugin ([github.com/aws/aws-ofi-nccl](https://github.com/aws/aws-ofi-nccl)) that lets NCCL use libfabric as its network transport — this is how NCCL runs over EFA on AWS P5 instances. HPE similarly has a libfabric-backed NCCL plugin for Slingshot.

### When you touch libfabric

- **On AWS.** EFA uses libfabric exclusively. NCCL-on-EFA runs through `aws-ofi-nccl` which uses libfabric's `efa` provider. The env vars (`FI_EFA_*`, `NCCL_NET_PLUGIN`) and the behaviour (SRD transport, no ordered RC semantics the same way) differ from InfiniBand.
- **On Slingshot.** Similar pattern — NCCL uses a libfabric plugin pointed at the `cxi` provider.
- **In mixed-vendor fabrics.** Some HPC centres run libfabric universally and expect Open MPI + NCCL to use libfabric as the common transport.

libfabric is not a competitor to NCCL. It is a competitor (or alternative) to NCCL's built-in `net_ib` transport when the HCA / fabric is not InfiniBand-verbs-native.

## Deciding which stack you're on

A quick decision tree:

| Fabric | Collective library | Transport library |
|---|---|---|
| InfiniBand (NDR Quantum-2, XDR Quantum-X800) | NCCL | NCCL's `net_ib` (built-in) |
| InfiniBand + SHARP engaged | NCCL + CollNet plugin | NCCL's `net_ib` + CollNet via HPC-X |
| RoCEv2 (Spectrum-X, generic) | NCCL | NCCL's `net_ib` (over RoCE) |
| AWS EFA | NCCL via `aws-ofi-nccl` | libfabric (efa provider) |
| HPE Slingshot-11 | NCCL via HPE's plugin | libfabric (cxi provider) |
| Generic Ethernet (no RDMA) | NCCL `net_socket` (TCP) | n/a (direct sockets) |
| AMD Instinct over RoCE | RCCL | RCCL's own net stack |
| Intel GPU + oneCCL + MPI | oneCCL (via MPI) | libfabric or Intel MPI's own |

If you're asked "which transport am I on?" the answer is a two-command check:

```bash
ldd $(python -c 'import torch; print(torch.__file__)') | grep -E 'nccl|ucx|ofi'
NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=NET ./smoke-run | head -50
```

The log will name the plugin (`NET/IB`, `NET/Plugin : OFI`, `NET/Socket`) — definitive answer.

## Inter-op and the "which to pick" question

Three heuristics:

1. **Default to NCCL (or RCCL/oneCCL per GPU vendor) unless a specific gap is measured.** NCCL's tuning gets most of the way on standard topologies; the gap-closing stacks (MSCCL / MSCCL++ / UCC-with-SHARP) are specialist tools for when measurement justifies them.
2. **Match transport to fabric.** On EFA, use `aws-ofi-nccl`; on Slingshot, use HPE's plugin; on InfiniBand, use NCCL's built-in `net_ib`. Picking the wrong plugin loses 20-50 % bandwidth.
3. **If MPI is already in the launcher,** confirm you know what MPI is doing with its collective component — it may be delegating to NCCL via UCC, or running its own collectives over UCX/libfabric. The two must agree on HCA / GID / QoS.

## Diagnostic implications

Each alternative stack has its own debug counterpart to `NCCL_DEBUG=INFO`:

| Stack | Debug env |
|---|---|
| NCCL | `NCCL_DEBUG=INFO`, `NCCL_DEBUG_SUBSYS=NET` |
| RCCL | `RCCL_DEBUG=INFO` (semantically identical) |
| UCX | `UCX_LOG_LEVEL=info`, `UCX_LOG_FILE=…` |
| UCC | `UCC_LOG_LEVEL=info` |
| libfabric | `FI_LOG_LEVEL=info`, `FI_LOG_PROV=efa` (filter per provider) |
| MSCCL++ | compiled-in logging; inspection via `MSCCLPP_DEBUG_LEVEL` |

On a mixed-stack job, you may need several of these on simultaneously to understand where a hang started. Keep each one scoped to a short reproducer.

## Summary

- **RCCL** is NCCL on AMD GPUs — near-API-compatible fork; most differences are "feature absent" (no NVLS / SHARP CollNet) rather than "feature different." Transport story is RoCEv2 + Infinity Fabric.
- **oneCCL** is Intel's collective library; rides libfabric or MPI underneath; relevant on Intel GPU HPC deployments, rare in commercial AI training.
- **MSCCL / MSCCL++** add programmable collective algorithms on top of NCCL. Reach for them when (a) measurement shows NCCL's built-in is 20%+ off theoretical, (b) no `NCCL_ALGO` setting closes the gap, (c) a custom algorithm matched to your topology would help.
- **UCX** is a transport framework used by Open MPI / MPICH. **UCC** is UCX's collective layer. NCCL does not use UCX; MPI does. In a mixed job, both stacks need consistent HCA/GID/QoS config.
- **libfabric** is the alternative transport framework — essential on AWS EFA (via `aws-ofi-nccl`) and HPE Slingshot. One API, many providers.
- Decision rule: **default to NCCL/RCCL/oneCCL per GPU vendor; match transport to fabric; reach for programmable collectives only when measurement justifies.**
- Each alternative has its own `_DEBUG` env var; on mixed-stack jobs, enable the relevant ones concurrently.
