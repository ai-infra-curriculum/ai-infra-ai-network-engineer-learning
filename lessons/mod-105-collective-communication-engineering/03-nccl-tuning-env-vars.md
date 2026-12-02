# Tuning NCCL at Production Quality

NCCL ships with sensible defaults. "Production quality" means two things on top of sensible defaults: **the tuning is correct for *your* topology** (rather than NCCL's best guess), and **the tuning survives operator turnover** (the next person who touches this knows *why* each variable is set). Most clusters get the first thing right and the second thing wrong, which is how a cluster ends up with 40 cargo-culted env vars nobody can explain.

This chapter is the tuning cookbook — which variables matter, what each one does, when to set it — and the discipline that keeps the tuning auditable.

Primary references:

- [NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html) — the authoritative list. Read it every NCCL release because new vars appear.
- [NCCL source `src/init.cc` and `src/transport/net_ib.cc`](https://github.com/NVIDIA/nccl) — the ground truth when a doc entry is ambiguous.

## The tuning hierarchy

NCCL has ~100 env variables. They fall into tiers by how often you need to touch them:

| Tier | Frequency | Examples |
|---|---|---|
| **Tier 1 — Every job** | Set in every production job | `NCCL_DEBUG`, `NCCL_IB_HCA`, `NCCL_SOCKET_IFNAME` |
| **Tier 2 — Topology-level** | Set once per cluster | `NCCL_TOPO_FILE`, `NCCL_IB_GID_INDEX`, `NCCL_IB_TC`, `NCCL_IB_SL`, `NCCL_P2P_LEVEL` |
| **Tier 3 — Workload-level** | Set per workload class | `NCCL_ALGO`, `NCCL_PROTO`, `NCCL_NVLS_ENABLE`, `NCCL_COLLNET_ENABLE` |
| **Tier 4 — Diagnostic / rare** | Short-lived, debug-only | `NCCL_DEBUG_SUBSYS`, `NCCL_DEBUG_FILE`, `NCCL_IB_TIMEOUT`, `NCCL_ASYNC_ERROR_HANDLING` |

Everything else is a Tier-4 or lower variable that you touch during a specific incident and then unset. If a variable is in your base job env that is not in Tier 1–3, you owe it an audit.

## Tier 1 — every job

### `NCCL_DEBUG` and `NCCL_DEBUG_SUBSYS`

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET,TUNING    # optional focus
export NCCL_DEBUG_FILE=/var/log/nccl/%h-%p.log  # redirect per-host-per-pid
```

Everything in this module assumes `NCCL_DEBUG=INFO`. Without it you cannot see which algorithm NCCL picked, which transport it is using, or which HCA it chose. The cost is a few hundred extra lines of output at init time and (because NCCL only logs at init, not per-op) near-zero steady-state overhead.

Levels: `VERSION` (one line), `WARN` (errors only — the default), `INFO` (operational), `TRACE` (debug-only, high-volume).

`NCCL_DEBUG_SUBSYS` filters by subsystem: `INIT` (startup), `NET` (IB / socket transport), `GRAPH` (topology discovery), `TUNING` (cost-model), `COLL` (per-collective), `P2P` (NVLink). Combine comma-separated. `ALL` is everything.

`NCCL_DEBUG_FILE` with `%h` (host) and `%p` (PID) tokens produces one file per rank — which is what you want on a multi-node job where stderr gets interleaved.

### `NCCL_IB_HCA`

```bash
export NCCL_IB_HCA=mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7
export NCCL_IB_HCA==mlx5_0:1,mlx5_1:1    # exact-match (==) with port specifier
export NCCL_IB_HCA=^mlx5_bond_0           # prefix-exclude
```

Which HCAs NCCL may use. **Missing or wrong value is the #1 cause of "NCCL didn't use my fast NICs" bugs.**

Three syntaxes:

- `NCCL_IB_HCA=mlx5_0,mlx5_1` — prefix-match list. `mlx5_0` matches `mlx5_0`, `mlx5_0b`, `mlx5_0_whatever`.
- `NCCL_IB_HCA==mlx5_0:1` — exact-match with a leading `==`. `:1` means port 1 of the device. Prefer exact-match on clusters with device naming that might collide.
- `NCCL_IB_HCA=^mlx5_bond_0` — exclude prefix. Useful on systems that have a bonded interface you want NCCL to ignore.

On an 8-GPU HGX / DGX node with one NIC per GPU, you want all eight NICs enumerated here. NCCL assigns one to each local-rank based on PCIe proximity; `NCCL_DEBUG=INFO | grep NIC` shows the mapping.

### `NCCL_SOCKET_IFNAME`

```bash
export NCCL_SOCKET_IFNAME=eth0,bond0       # include prefixes
export NCCL_SOCKET_IFNAME=^docker,lo       # exclude Docker/loopback
```

The **bootstrap TCP interface**. NCCL uses a TCP control-plane during `ncclCommInitRank` to exchange UniqueId and discover peers. If NCCL picks the wrong interface (e.g., the Docker bridge, or a management LAN that routes but has 100 ms latency), bootstrap hangs or times out and you see no further logs — the job just stalls.

Rule of thumb: whitelist the data-plane management interface (often `eth0` or a specific VLAN); blacklist everything else.

```
NCCL INFO Bootstrap: Using eth0:10.0.0.42<0>
```

in the log confirms the right pick.

### `NCCL_HOME` / `LD_LIBRARY_PATH` discipline

Not an NCCL env var per se — but critical. The NCCL version actually loaded is `ldd $(python -c 'import torch; print(torch.__file__)') | grep nccl` for PyTorch, or `ldd your-mpi-binary | grep nccl` for MPI. Multiple NCCL versions floating around (one from torch-pip-install, one from the HPC-X module, one in `/usr/lib`) is a recurring source of "the env var that worked yesterday stopped working." Pin the version explicitly in your job startup script.

## Tier 2 — topology-level, set once per cluster

### `NCCL_TOPO_FILE`

```bash
export NCCL_TOPO_FILE=/opt/nccl/topo-dgx-h100.xml
```

An XML description of the local-node topology (GPUs, NVLinks, PCIe switches, NICs). NCCL discovers topology by walking `sysfs` — which works on bare-metal DGX / HGX, but is often lying on virtualised clouds (Azure NDv5, AWS P5, GCP A3) because the hypervisor obscures PCIe. `NCCL_TOPO_FILE` lets you *supply* the truth.

NVIDIA ships reference topology files for DGX systems inside the NCCL repo (`doc/dgx-h100.xml` and similar) — start from the one closest to your hardware and modify. Cloud vendors publish their own topo files; use the vendor's recommended file as-is unless you have strong evidence it is wrong.

Format reference: [NCCL's source `src/graph/xml.h`](https://github.com/NVIDIA/nccl/blob/master/src/graph/xml.h). The minimal useful structure: `<system>` → `<cpu>` → `<pci>` → `<gpu>` / `<nic>`, with explicit NVLink edges.

**If `NCCL_DEBUG=INFO | grep NIC` shows NICs paired to the wrong GPUs, fix topo file before touching anything else.** All algorithm tuning depends on this being right.

### `NCCL_IB_GID_INDEX`

```bash
export NCCL_IB_GID_INDEX=3
```

Which GID entry on the HCA to use for the RC QP. On an InfiniBand-native fabric with no RoCE involvement this usually does not matter (default 0 is fine). On a RoCEv2 fabric it matters a lot: a mis-selected GID picks an IPv6 link-local address, the RoCE connection cannot route, and your inter-node collectives fail with `IBV_WC_RETRY_EXC_ERR`.

To find the right index:

```bash
show_gids   # from infiniband-diags
# or
cat /sys/class/infiniband/mlx5_0/ports/1/gids/{0,1,2,3,…}
cat /sys/class/infiniband/mlx5_0/ports/1/gid_attrs/types/{0,1,2,3,…}
```

On RoCEv2, pick the GID whose `type` is `RoCE v2` and whose IPv4 address is on the data-plane VLAN. On most Mellanox CX-6/7 default setups that is GID index 3 (IPv4 RoCE v2). Confirm; do not guess.

### `NCCL_IB_TC` and `NCCL_IB_SL`

```bash
export NCCL_IB_TC=96        # DSCP × 4; 96 → DSCP 24, Expedited Forwarding
export NCCL_IB_SL=3         # Service Level
```

**`NCCL_IB_TC`** sets the Traffic Class field in the GRH on RoCEv2 — i.e., the DSCP × 4 for QoS on the Ethernet fabric. If your lossless-Ethernet fabric uses DSCP 26 for RDMA (common Spectrum-X / Spectrum-4 setup), `NCCL_IB_TC = 26 × 4 = 104`. The switch's PFC and ECN classification depend on this.

**`NCCL_IB_SL`** sets the Service Level — the IB-native QoS field (see `mod-103` Chapter 1). SL maps to VL at the switch. If your cluster separates compute traffic (SL 0 → VL 0) from storage traffic (SL 1 → VL 1) you want compute NCCL on SL 0.

### `NCCL_P2P_LEVEL`

```bash
export NCCL_P2P_LEVEL=NVL        # only use P2P over NVLink; disable PCIe P2P
```

Controls when NCCL uses peer-to-peer (GPU-direct) between two GPUs. Levels:

| Value | Meaning |
|---|---|
| `LOC` | P2P only within the same NUMA node |
| `PIX` | P2P only across the same PCIe switch |
| `PXB` | P2P across multiple PCIe switches but same CPU |
| `PHB` | P2P across the same Host Bridge |
| `SYS` | P2P across any system boundary (default) |
| `NVL` | P2P only over NVLink (disables PCIe P2P entirely) |

On NVSwitch-equipped systems (HGX / NVL72), `NVL` is a reasonable explicit choice — it forces NCCL to use NVLink-SHARP-capable NVLink paths and not fall back to PCIe. On air-gapped PCIe-only systems the default is right.

Debug value: `NCCL_P2P_DISABLE=1` disables P2P entirely (useful when you suspect a NVLink is flapping).

### `NCCL_NET_GDR_LEVEL`

```bash
export NCCL_NET_GDR_LEVEL=PHB
```

Controls when NCCL uses **GPUDirect RDMA** — NIC-direct-to-GPU DMA without staging through host memory. Same level system as `NCCL_P2P_LEVEL`. Default `PHB` is usually right; if GDR is available (nvidia_peermem loaded, HCA on same PCIe tree as GPU) NCCL picks it automatically.

Confirm engagement with `NCCL_DEBUG=INFO | grep -i gdr`:

```
NCCL INFO NET/IB : GPU Direct RDMA Enabled for HCA mlx5_0
```

Without that line GDR is off and you are copying through host memory — a measurable regression.

## Tier 3 — workload-level

### `NCCL_ALGO`

```bash
export NCCL_ALGO=NVLS,NVLSTree,Tree,Ring,CollNetChain,CollNetDirect
export NCCL_ALGO=^Ring              # exclude Ring
```

Chapter 2 covered algorithm selection. Set this only when you've measured that NCCL's default is wrong for your workload. Document the tensor sizes and the measured win in a comment next to the export.

### `NCCL_PROTO`

```bash
export NCCL_PROTO=Simple,LL,LL128   # default: all three
export NCCL_PROTO=Simple            # force Simple everywhere
```

Protocol override. Rarely needed. The exception: when LL128 has a known-bug interaction with a specific HCA or NVLink generation (very rare on current hardware), you force Simple to rule it out.

### `NCCL_COLLNET_ENABLE` and `NCCL_NVLS_ENABLE`

```bash
export NCCL_COLLNET_ENABLE=1        # Enable SHARP (IB CollNet plugin)
export NCCL_NVLS_ENABLE=1           # Enable NVLink SHARP (default on where supported)
```

SHARP engagement toggles. `NCCL_COLLNET_ENABLE=1` opts into the CollNet plugin path that talks to InfiniBand SHARP (`mod-103` Chapter 4). `NCCL_NVLS_ENABLE=1` is the NVLink-SHARP default-on on supported hardware; setting it `=0` forces a fallback (useful to A/B measure the NVLS gain).

### `NCCL_MIN_NCHANNELS` / `NCCL_MAX_NCHANNELS`

```bash
export NCCL_MIN_NCHANNELS=8
export NCCL_MAX_NCHANNELS=32
```

Caps on the number of parallel communication channels. Default is topology-derived. Raising `MAX` can help bandwidth-bound AllToAll workloads with many small chunks; lowering `MAX` reduces per-rank QP count on very large jobs.

### `NCCL_BUFFSIZE`

```bash
export NCCL_BUFFSIZE=8388608        # 8 MiB; default 4 MiB
```

Size of the staging buffer per channel. Larger buffer helps bandwidth at the cost of GPU memory. Rarely tuned.

## Tier 4 — diagnostic

A short list, each only set during an incident and then unset:

- `NCCL_IB_TIMEOUT=<x>` — the exponential back-off timer on IB QP retries. Default is low (18, ~4 s). Raise to 22 or higher on fabrics with transient drops to let the HCA retry through. Note: hides the underlying problem — only a diagnostic tool.
- `NCCL_IB_RETRY_CNT=<n>` — retry count. Default 7. Raising hides problems; useful only to prove whether retries are happening.
- `NCCL_ASYNC_ERROR_HANDLING=1` — surface NCCL errors asynchronously so PyTorch can catch them. Standard for long-running training.
- `NCCL_LAUNCH_MODE=GROUP|PARALLEL` — governs kernel-launch pattern. Rarely tuned; defaults are right.

## The tuning discipline — making it survive operator turnover

Env vars without rationale are landmines. The person who set them is gone; the comment is absent; the next person either leaves them alone (because touching them might break something) or rips them out (and discovers at 3am that one of them was load-bearing).

A tuning file that survives has three properties:

### Property 1: every variable is justified in a comment

```bash
# Enable GPUDirect RDMA explicitly — on this cluster the default inference
# (which depends on nvidia_peermem being loaded at boot) has failed once
# after a kernel update. This makes the intent explicit so a regression is loud.
export NCCL_NET_GDR_LEVEL=PHB

# RoCEv2 on Spectrum-X; DSCP 26 maps to the ROCE_PFC PG at the switch.
# Changed from TC=96 (DSCP 24) on 2026-09-14 after fabric team reconfigured
# the DSCP → PG mapping; see runbook RB-FABRIC-204.
export NCCL_IB_TC=104
```

The "why" is a sentence on each line. Link to a runbook, a ticket, a date. The export is not the documentation; the comment is. A tuning file that is 300 lines of `export` statements and zero comments is a liability.

### Property 2: known-good baseline, pinned to a NCCL version

```bash
# nccl-env.sh — pinned baseline
# Last re-qualified: 2026-10-02 against NCCL 2.26.3 on ndv5-h100-01..12.
# Changes require: (a) measured in nccl-tests sweep, (b) review by SRE on-call.
export NCCL_HOME=/opt/nccl-2.26.3
# ...
```

Header-comment the file with (a) the date it was last re-qualified, (b) the NCCL version it was validated against, and (c) the change procedure. When NCCL 2.27 lands and someone upgrades, the header makes the re-qualification requirement loud.

### Property 3: workload-specific overlays, not monolithic configs

```
nccl-env-baseline.sh      # topology + IB basics; sourced by every job
nccl-env-training.sh      # NCCL_ALGO=NVLSTree,... for training; overlay
nccl-env-inference.sh     # NCCL_ALGO=Tree for small-message inference; overlay
nccl-env-moe.sh           # higher channel count for AllToAll; overlay
```

Base config everyone uses. Overlays per workload class. Not "one giant env file that tries to be all things to all jobs" — that is how you get the forty-cargo-culted-vars antipattern.

### Property 4: regression guard — a smoke test on every change

Any change to the base config runs `nccl-tests all_reduce_perf` across a canonical message-size sweep (Chapter 7) and compares `busbw` at each size to the baseline. A >5 % regression at any size aborts the rollout. This turns "operator tuning" into "engineering change management."

## A worked production env for an H100 NDR cluster

Composite example, annotated:

```bash
#!/bin/bash
# nccl-env-baseline.sh
# Cluster: 128× HGX H100 + NDR Quantum-2 + UFM; RoCE not in use (IB native).
# Last validated: 2026-11-14 against NCCL 2.26.3.
# Change procedure: run smoke-test sweep (Chapter 7), compare to baseline-2026-11.

# ---- Tier 1: every job ----
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,GRAPH,TUNING,NET
export NCCL_DEBUG_FILE=/var/log/nccl/%h-%p.log

# 8 NICs per node, one per GPU, PCIe-paired.
export NCCL_IB_HCA==mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1,mlx5_4:1,mlx5_5:1,mlx5_6:1,mlx5_7:1

# Bootstrap on the data-plane control VLAN; block Docker/management interfaces.
export NCCL_SOCKET_IFNAME=eth0
# (Alternative: ^docker,lo,eno1)

# ---- Tier 2: topology ----
# Site-authored topo file; captures NIC ↔ GPU PCIe affinity for this HGX revision.
export NCCL_TOPO_FILE=/opt/nccl-topo/hgx-h100-rev-c.xml

# IB native, not RoCE; default GID 0 is correct. Kept explicit for grep-ability.
export NCCL_IB_GID_INDEX=0

# Compute on SL 0 / VL 0; storage traffic is on SL 1 / VL 1 (mod-108).
export NCCL_IB_SL=0

# Force NVLink-only P2P; this cluster has NVSwitch 3 so PCIe P2P is a regression.
export NCCL_P2P_LEVEL=NVL

# GDR auto-selected based on PCIe. Explicit for clarity.
export NCCL_NET_GDR_LEVEL=PHB

# ---- Tier 3: workload (overlay per-workload; baseline sets default) ----
# SHARP engaged for AllReduce-heavy training.
export NCCL_COLLNET_ENABLE=1
export NCCL_NVLS_ENABLE=1

# HPC-X SHARP library path (the CollNet plugin).
export LD_LIBRARY_PATH=/opt/hpcx-2.18/sharp/lib:$LD_LIBRARY_PATH

# Default channel count is correct for AllReduce; AllToAll overlay raises MAX.
# No explicit cap here.
```

Every line has a comment. The header pins version and procedure. Overlays handle workload-specific overrides. This is a sustainable config.

## What *not* to set

Common anti-patterns that appear on production configs and should be removed when you find them:

- **`NCCL_IB_DISABLE=1`** — disables IB transport entirely. If you see this in a prod config, someone was debugging something in 2023 and never unset it. Your inter-node collectives are running over TCP.
- **`NCCL_P2P_DISABLE=1`** — same shape; disables NVLink P2P. Your intra-node collectives are copying through host memory.
- **`NCCL_IB_TIMEOUT=28`** (or any high value) — hides fabric problems. If this is permanent, you are papering over an unhealthy link.
- **`NCCL_ALGO=Ring`** forced globally — your Tree / NVLS / PAT algorithms are disabled for all message sizes. Once-reasonable for debugging; never reasonable permanently.
- **`NCCL_DEBUG=TRACE`** in production — several MB per rank per init, crushes log shippers.

When you find one, verify no one still needs it (there is usually a stale ticket) and remove.

## Summary

- NCCL has ~100 env vars; organise them into **Tier 1 (every job)**, **Tier 2 (topology)**, **Tier 3 (workload)**, **Tier 4 (diagnostic)**. Everything outside Tier 1–3 in a production config is suspicious.
- **Tier 1:** `NCCL_DEBUG=INFO`, `NCCL_IB_HCA`, `NCCL_SOCKET_IFNAME`, pinned NCCL version.
- **Tier 2:** `NCCL_TOPO_FILE`, `NCCL_IB_GID_INDEX`, `NCCL_IB_TC`, `NCCL_IB_SL`, `NCCL_P2P_LEVEL`, `NCCL_NET_GDR_LEVEL` — set once per cluster.
- **Tier 3:** `NCCL_ALGO`, `NCCL_PROTO`, `NCCL_COLLNET_ENABLE`, `NCCL_NVLS_ENABLE`, channel caps — per-workload overlays.
- **Discipline:** every env export has a comment explaining why; base + overlay files, not one monolith; header pins NCCL version and re-qualification date; any change runs a regression sweep.
- Anti-patterns to remove on sight: `NCCL_IB_DISABLE=1`, `NCCL_P2P_DISABLE=1`, permanently-raised `NCCL_IB_TIMEOUT`, globally-forced `NCCL_ALGO=Ring`.
- Topology misconfiguration poisons everything downstream. Confirm `NCCL_DEBUG=INFO` shows the right NIC-to-GPU mapping and the right algorithm before tuning anything else.
