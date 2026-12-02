# Engineering the InfiniBand Data Plane — ConnectX, OFED, rdma-core, perftest

Chapter 1 named the IBTA spec. This chapter is how the spec meets real silicon. Everything downstream of here — SHARP, UFM, pKey isolation, diagnostics — assumes that you can take a pair of nodes with ConnectX HCAs, install the right userspace stack, confirm the HCA is up, qualify every link with `perftest`, and read back the result against a ceiling.

If a cluster fails qualification at this layer, nothing upstream of it works. Chapter 2 is what "the fabric is clean on this pair" actually means operationally.

## Motivation: there is no abstraction above the HCA

An AI cluster's fabric is *most* of what breaks on day one, and almost all of those breakages resolve at this layer: a bad OFED/driver matrix, an HCA in a weird firmware state, a GID mis-advertisement, a PCIe slot that is not really at Gen5 x16, an MTU mismatch between an HCA and a switch, a QP that keeps retrying because peer memory is not registered. The `perftest` suite exists because these failure modes only become visible when a verbs client drives the HCA from userspace.

Three habits:

1. **Qualify every link before you trust any higher-layer metric.** A single `ib_write_bw` run between every rail-pair in a pod, with the result written down, is the definition of "the fabric is up". `nccl-tests` numbers mean nothing without this baseline.
2. **Always record the driver and firmware versions.** The output of `ibv_devinfo` and `ofed_info -s` goes into every incident ticket. 80 % of "why is it slow today" tickets resolve to "someone bumped the driver".
3. **Treat the HCA as the boundary of what you own.** On the host side of the HCA, this is your fabric; on the bus side of the HCA (PCIe, GPU), it is `mod-102`'s territory. Chapter 2 of `mod-102` gave you the GPU path; this chapter gives you the HCA path.

## ConnectX HCA — what is actually on the card

The **ConnectX** line is NVIDIA's (formerly Mellanox's) HCA ASIC family. For AI clusters only the last few generations matter:

| Generation | Max link rate | PCIe gen | Typical AI role |
|---|---|---|---|
| ConnectX-5 | EDR 100 Gb/s | PCIe Gen3 x16 | Legacy; most A100 pods have moved past this |
| ConnectX-6 (Dx) | HDR 200 Gb/s | PCIe Gen4 x16 | A100 pods; still shipping as a cost option |
| ConnectX-7 | NDR 400 Gb/s | PCIe Gen5 x16 | H100 / H200 pods — the current standard |
| ConnectX-8 | XDR 800 Gb/s | PCIe Gen6 x16 | GB200/Blackwell pods; co-announced with Quantum-X800 |

Primary source: [NVIDIA ConnectX adapters](https://www.nvidia.com/en-us/networking/ethernet-adapters/). The important point is that each generation's PCIe bandwidth must match its link bandwidth both-ways. ConnectX-7 at NDR needs PCIe Gen5 x16 (~63 GB/s unidirectional theoretical, ~50 GB/s achievable) to feed a 50 GB/s unidirectional link. If the card is plugged into a Gen4 slot, the link line-rate still *reports* 400 Gb/s but the actual achievable throughput is capped at Gen4 x16 (~31 GB/s unidirectional). `mlxlink` and `lspci -vvv` will show the degradation.

NVIDIA also ships ConnectX in two personality modes: **IB-only, Ethernet-only, or VPI (dual-personality)**. A single port can be in IB or Ethernet mode at a time; `mlxconfig` sets the mode. In an IB cluster every port should report IB mode — a port stuck in Ethernet mode is a common qualification failure.

**BlueField** DPUs are a superset — ConnectX + Arm cores + accelerators. In AI clusters they play roles beyond simple HCA (offload, tenant isolation, storage personality). From the data-plane perspective in this chapter, BlueField's RDMA path behaves like ConnectX.

## OFED / DOCA-OFED / rdma-core — the userspace stack

There are three software stacks on a Linux host that can drive an IB HCA:

1. **Upstream kernel + rdma-core.** The `ib_core`, `mlx5_ib`, and `mlx5_core` kernel modules are upstream; the `rdma-core` userspace (libibverbs, librdmacm, libibumad) is upstream. This is the stack a modern distro (Ubuntu 22.04 / 24.04, RHEL 9.x, SLES 15 SP5+) ships out of the box.
2. **MLNX_OFED (legacy name) / DOCA-OFED (current).** NVIDIA's bundle that ships NVIDIA-tested kernel modules, firmware tools, and sometimes a forked `rdma-core`. Primary source: [NVIDIA DOCA SDK](https://developer.nvidia.com/networking/doca). Favoured on NVIDIA DGX systems and on clusters whose vendor matrix references a specific DOCA version.
3. **Linux-RDMA community tools built against rdma-core.** `perftest`, `rdma-core` user commands (`ibstat`, `ibv_devinfo`, `rdma link`).

**Which do you run?** The answer is dictated by the known-good matrix for your hardware generation and distribution. NVIDIA publishes this in the DOCA release notes and in the DGX / HGX release notes. Divergence from the matrix is the single most common root cause of "day-two" fabric incidents. Pin the matrix in writing; update it deliberately; never let an unattended `apt upgrade` touch `mlx5*` packages.

Three sanity-check commands to get to the matrix quickly:

```bash
ofed_info -s        # DOCA-OFED build string; empty if upstream-only
modinfo mlx5_core   # kernel module version and src
ibv_devinfo         # per-HCA: hw_ver, fw_ver, node_guid
```

If `ofed_info -s` is empty, the host is on upstream rdma-core. That is fine for AI clusters on recent distros — it is the default on Ubuntu 24.04. If it is populated, it must match the DOCA version in your vendor matrix.

## The verbs API, in operational commands

The verbs API is what every RDMA client (NCCL's `net_ib`, UCX, libfabric's verbs provider, OpenMPI's btl openib, perftest) uses. From an operator's standpoint, four `rdma-core` commands tell you everything about the live state:

```bash
ibv_devinfo -v       # every HCA port: state, LID, pKey table, MTU, link layer
ibstat               # same, friendlier format
rdma link            # port-up / port-down, driver / firmware
rdma statistic       # per-port counter dump
```

What to look for:

- **`state: PORT_ACTIVE`** on every port that is cabled. `PORT_DOWN` (no cable or peer) and `PORT_INIT` (cable but no SM / no LID) are both "the port is not usable yet".
- **`port_lid`** — non-zero means the SM has assigned a LID. Zero means the SM is down or has not seen this port.
- **`active_mtu`** — should be 4096 on every NDR/XDR port in an all-ConnectX-7+ cluster. Anything less is a bug — either a transient SM state, a pre-production firmware, or a mis-set `IB_MTU` in your OFED install.
- **`fw_ver`** — pinned by your vendor matrix. Mismatches between HCAs on the same fabric are the single most common silent cause of SHARP / adaptive-routing regressions.

## Memory Region registration — the GPU side matters here

Chapter 1 named `ibv_reg_mr` as the way an RDMA library hands a buffer to the HCA. On a host-only buffer this is `mmap` + pin + build IOMMU mapping, and the HCA can DMA directly to/from it.

On a **GPU** buffer, you need the equivalent GPU-side pin so the HCA can DMA to GPU HBM:

- **`nvidia_peermem`** — the NVIDIA kernel module that implements the peer-memory client interface. Load it on every GPU node. Without it, `ib_write_bw --use_cuda` falls back to a staged copy and loses most of the GPU-direct benefit (sometimes silently).
- **GPUDirect RDMA prerequisites** — IOMMU in pass-through, ACS disabled between the GPU and the HCA on the PCIe tree, same PCIe root complex or an ACS-exempt switch between them. `mod-102` Chapter 4 is the canonical treatment; the ConnectX / HCA side of that conversation is in this module.

A fast health check that confirms the full path:

```bash
# Host 1
sudo modprobe nvidia_peermem
ib_write_bw --use_cuda=0 --port 18515

# Host 2
sudo modprobe nvidia_peermem
ib_write_bw --use_cuda=0 --port 18515 <host1_ip>
```

Expected measured BW on NDR with a healthy GPUDirect path is **48–49 GB/s unidirectional** against a 50 GB/s theoretical ceiling. A reported BW of 20–30 GB/s nearly always means `nvidia_peermem` is not loaded or ACS is blocking the DMA — the HCA is staging through host memory instead of going GPU-direct.

## QP setup, in practice

The verbs call graph from Chapter 1 maps onto real NVIDIA / rdma-core code as follows. You will rarely write this code — the RDMA libraries do it — but you *must* read it when a failure returns an error code.

```c
struct ibv_device **dev_list = ibv_get_device_list(&n);
struct ibv_context *ctx = ibv_open_device(dev_list[0]);
struct ibv_pd *pd = ibv_alloc_pd(ctx);

// Register a buffer the HCA can DMA to.
void *buf = aligned_alloc(4096, size);
struct ibv_mr *mr = ibv_reg_mr(pd, buf, size,
    IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE | IBV_ACCESS_REMOTE_READ);

// Completion queue and queue pair.
struct ibv_cq *cq = ibv_create_cq(ctx, 128, NULL, NULL, 0);
struct ibv_qp_init_attr qp_attr = {
    .send_cq = cq, .recv_cq = cq,
    .qp_type = IBV_QPT_RC,
    .cap = { .max_send_wr = 128, .max_recv_wr = 128,
             .max_send_sge = 1, .max_recv_sge = 1 },
};
struct ibv_qp *qp = ibv_create_qp(pd, &qp_attr);

// INIT → RTR → RTS, exchanging the peer's QPN / LID / GID out of band.
ibv_modify_qp(qp, …, IBV_QP_STATE | IBV_QP_PKEY_INDEX | IBV_QP_PORT | IBV_QP_ACCESS_FLAGS);
ibv_modify_qp(qp, …, IBV_QP_STATE | IBV_QP_PATH_MTU | IBV_QP_DEST_QPN
    | IBV_QP_RQ_PSN | IBV_QP_MAX_DEST_RD_ATOMIC | IBV_QP_MIN_RNR_TIMER | IBV_QP_AV);
ibv_modify_qp(qp, …, IBV_QP_STATE | IBV_QP_SQ_PSN | IBV_QP_TIMEOUT
    | IBV_QP_RETRY_CNT | IBV_QP_RNR_RETRY | IBV_QP_MAX_QP_RD_ATOMIC);
```

The middle `ibv_modify_qp` calls carry the **pKey index**, the **path MTU**, the **destination QPN**, and (crucially) the **Service Level** inside the Address Vector. Every one of these fields maps to a Chapter 1 concept and to a spec section. When NCCL logs `net.cc:XXX NET/IB : Got completion ... with status = 12`, status 12 is `IBV_WC_RETRY_EXC_ERR` — meaning the RC retry counter configured in these `modify_qp` calls was exhausted, almost always because the far side is unreachable or the link is dropping packets. See Chapter 6 for the triage.

`librdmacm` (via `rdma_cm_id`, `rdma_connect`, `rdma_accept`) wraps this state machine with TCP-side connection setup; NCCL uses it for its initial bootstrapping. The underlying QP work is identical.

## perftest — the qualification tool

[linux-rdma/perftest](https://github.com/linux-rdma/perftest) is the canonical microbenchmark suite that drives verbs operations and reports bandwidth / latency. Every link, every port, every HCA pair in a new or recovered cluster gets qualified with perftest before any workload runs on it.

Six binaries matter:

| Binary | What it measures |
|---|---|
| `ib_write_bw` | RDMA WRITE throughput — the default "is this link up?" test. Workload-closest to NCCL AllReduce traffic. |
| `ib_write_lat` | RDMA WRITE round-trip latency. |
| `ib_read_bw` | RDMA READ throughput. READs are RTT-bound; expect ~70-80 % of WRITE BW in the steady state. |
| `ib_send_bw` | SEND/RECV throughput — relevant for small-message collectives and MPI. |
| `ib_atomic_lat` | Compare-and-swap / fetch-and-add latency. Rare but used by some application-layer locks. |
| `ib_write_bw --use_cuda=<dev>` | WRITE throughput from/to GPU memory. The GPUDirect qualification lever. |

### A canonical qualification run

Server:

```bash
# On the server side (Host B)
ib_write_bw \
    --qp 1 \
    --size 4096 \
    --duration 20 \
    --report_gbits \
    --ib-dev mlx5_0 \
    --ib-port 1 \
    --port 18515
```

Client:

```bash
# On the client side (Host A)
ib_write_bw \
    --qp 1 \
    --size 4096 \
    --duration 20 \
    --report_gbits \
    --ib-dev mlx5_0 \
    --ib-port 1 \
    --port 18515 \
    <host-b-ip>
```

Expected steady-state output on a healthy NDR link between ConnectX-7 HCAs, PCIe Gen5 x16, same subnet:

```
#bytes     #iterations    BW peak[Gb/s]    BW average[Gb/s]    MsgRate[Mpps]
 4096        20000000         396.80           395.12              12.06
```

Key numbers to anchor against:

- **~388–396 Gb/s average on NDR 400G.** Lower means a slot bandwidth problem, a cable problem, or a PFC/credit back-pressure problem.
- **4 KB message size** is a good balance between MTU and HCA wash-through; `--size 1048576` is a fair "bulk" number.
- **`--qp 1`** gives you single-QP line-rate; multi-QP (`--qp 8`) gets you closer to the NIC's full rate when single-QP cannot saturate (rare on ConnectX-7, more common on earlier generations).

A GPUDirect variant:

```bash
# Client-side with CUDA
ib_write_bw --use_cuda=0 --qp 1 --size 4096 \
    --duration 20 --report_gbits \
    --ib-dev mlx5_0 --ib-port 1 \
    <host-b-ip>
```

Expected: **within 2–5 % of the host-memory number**. Larger gap means the GPUDirect path is broken (ACS, peermem) or the GPU-NIC pairing on the PCIe tree is wrong.

### What to do with the results

The purpose of qualification is to write a baseline to disk. For every link in a new or recovered pod:

- Run `ib_write_bw` single-QP, size=4096, 20 seconds. Write the average BW to a CSV keyed on (src_hca, src_port, dst_hca, dst_port, timestamp).
- Run `ib_write_lat` size=8. Write 50th and 99th percentile latencies to the same CSV.
- Run `ib_write_bw --use_cuda` for each GPU-NIC pair on every GPU node.

The CSV becomes the pod's qualification baseline. Chapter 6 shows how this baseline interacts with PortCounters when a link later degrades.

### Gotchas that trip up new engineers

- **`--mtu` default.** perftest defaults to 1024 unless you override. On a 4096-MTU fabric the test still runs but underreports. Pass `--mtu 4096`.
- **`--sl` default.** The default Service Level is 0, which is usually fine, but if you have set up differentiated SL-to-VL mapping (Chapter 3) the correct SL for the traffic class must be passed explicitly.
- **GID index.** On multi-port HCAs or routed subnets, pass `--gid-index <n>` to force a specific GID; `show_gids` lists them.
- **Firewall.** The TCP control channel for perftest (default 18515) must be reachable between hosts. On IB-only clusters this often means the IPoIB interface must be up first.
- **`--use_cuda` requires nvidia_peermem.** `lsmod | grep nvidia_peermem` before you run GPUDirect perftest. If it is not loaded, the test "works" but through staged copy — you will not notice the regression until you compare bandwidth numbers and realise GPUDirect is silently disabled.

## Common failure modes and the verbs error they produce

| What you see in logs | Verbs-level cause | Fabric-level cause |
|---|---|---|
| `IBV_WC_LOC_LEN_ERR` | WR length > MTU, or MR too small. | Config bug, not fabric. |
| `IBV_WC_LOC_QP_OP_ERR` | Op not allowed on this QP (e.g., ATOMIC on UC). | Config bug. |
| `IBV_WC_RETRY_EXC_ERR` | RC retransmit counter exhausted. | **Fabric.** Link flap, SM re-route, severe packet drop. |
| `IBV_WC_RNR_RETRY_EXC_ERR` | Receiver had no posted recv WR, retries exhausted. | Application, usually — slow receiver. But can mask a route change. |
| `IBV_WC_REM_ACCESS_ERR` | Peer's rkey is wrong / unregistered. | Config bug or race. |
| `IBV_WC_WR_FLUSH_ERR` | QP went to ERR state, all pending WRs flush. | Downstream of one of the above; chase the *first* non-flush error. |

Chapter 6 maps these back to switch-side PortCounters (`PortRcvErrors`, `SymbolErrors`) and to `mlxlink` physical-layer symptoms.

## A minimal operational runbook

For any fabric-touching incident, the first five commands are the same:

```bash
ibv_devinfo -v | grep -E 'state|rate|active_mtu|fw_ver'
ibstat
rdma link show
iblinkinfo -l
sudo mlxlink -d mlx5_0 --show_counters --show_eye
```

That takes about 90 seconds and tells you the port state, the SM's view of the LID, the firmware version, the inter-switch link states across the subnet, and the PAM4 symbol-error / eye-opening health. If all five are clean, the fabric is not the problem (at least not at this layer). If any is dirty, that is where you go deep.

## What belongs here vs. what belongs elsewhere

- **Here.** Taking a pair of nodes with HCAs and qualifying the link end-to-end with verbs and perftest. QP setup in practice. `nvidia_peermem` loaded, MRs registered, GPUDirect proven.
- **Chapter 3.** The SM's role in making the LID / pKey / SL-to-VL state exist in the first place — if the SM is down, `ibv_devinfo` shows every port in `INIT` and no perftest run will succeed.
- **Chapter 6.** The diagnostic commands when perftest *fails* and you need to understand why at the counter and physical-layer level.
- **`mod-102` Chapter 4.** The GPU side of GPUDirect — ACS, IOMMU, driver pinning. If `ib_write_bw --use_cuda` underperforms, that chapter is where the GPU-side triage lives.

## Summary

- ConnectX-7 at NDR and ConnectX-8 at XDR are the data-plane endpoints of the current and next AI-cluster generations; both demand PCIe Gen5+ x16 to not be the bottleneck.
- Pin the **DOCA-OFED / driver / firmware matrix** to a vendor-known-good set. Never let unattended updates touch `mlx5_*`.
- `ibv_devinfo`, `ibstat`, `rdma link`, `rdma statistic` tell you the full live port state in four commands.
- **Memory region registration is mandatory.** For GPU buffers, `nvidia_peermem` + GPUDirect RDMA prerequisites must be in place, or the HCA silently stages through host memory.
- **`perftest` is the qualification tool.** `ib_write_bw` single-QP, 4 KB, 20 seconds, to an expected ~390 Gb/s on NDR. GPUDirect variants must come within 5 % of host-memory numbers.
- Memorise the top five verbs error codes — each maps to a fabric or application failure class and gates the next triage step.
- The five-command operational scan (devinfo, ibstat, rdma link, iblinkinfo, mlxlink) is the 90-second "is the fabric up?" check. Use it before every deep dive.
