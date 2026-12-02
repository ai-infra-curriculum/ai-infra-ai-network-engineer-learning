# Parallel Filesystems on the AI Fabric — Lustre, WEKA, VAST, DAOS, CephFS

GDS (Chapter 2) is the per-host path. A storage *fabric* is the per-pod data plane: dozens of servers, hundreds of SSDs, thousands of client NICs, one namespace. The vendor ecosystem for AI training storage is small and the shapes are distinct — each product makes a different trade between POSIX semantics, erasure-coding cost, protocol choice, and fabric footprint.

This chapter is the fabric-side integration for the five systems you will actually encounter: **Lustre** (DDN EXAScaler, OpenSFS, Cray / HPE), **WEKA** (WekaFS), **VAST Data**, **DAOS**, and **CephFS**. The ask is not "which is best" — it's "if a workload lands on this vendor, which knobs does the fabric engineer need to understand, measure, and defend."

Primary references:

- Lustre: *Lustre Operations Manual* — [doc.lustre.org](https://doc.lustre.org/lustre_manual.xhtml). Especially chapters on LNET (`lnetctl`), tuning (`llite`, `lctl`), and routing.
- OpenSFS Lustre source — [github.com/whamcloud/lustre-release](https://github.com/whamcloud/lustre-release).
- WEKA: *WEKA Architecture Whitepaper* and the *WEKA Client Reference Guide* — [docs.weka.io](https://docs.weka.io/).
- VAST: *VAST Data DASE Architecture Whitepaper* and *NFS-over-RDMA Configuration Guide* — [vastdata.com](https://vastdata.com/).
- DAOS: *DAOS Administration Guide* and *DAOS User Guide* — [docs.daos.io](https://docs.daos.io/) and the GitHub source [github.com/daos-stack/daos](https://github.com/daos-stack/daos).
- Ceph: *Ceph Documentation — Messenger v2 and async+rdma* — [docs.ceph.com](https://docs.ceph.com/en/latest/).

## The common shape

Despite very different internals, every one of these systems has the same wire-level shape from the AI network engineer's seat:

```
   ┌──────────────┐         ┌────────────┐
   │ GPU host     │─ RDMA ─ │ Storage    │
   │ (FS client   │         │ server(s)  │
   │  on the NIC) │         │            │
   └──────────────┘         └────────────┘
         │                         │
         └── fabric QoS class TC1 ─┘
```

What varies:

1. **The transport.** Native IB verbs (Lustre `o2iblnd`, DAOS Verbs provider), RoCEv2 (WEKA, VAST NFSoRDMA, Lustre `kfilnd` on OFI), OFI over Cxi/CXL, legacy TCP (WEKA TCP mode, Lustre `ksocklnd`).
2. **Where RDMA happens.** Lustre: RDMA from client to OST. WEKA: RDMA from client to SBE (storage backend). VAST: RDMA from client to CBOX via NFS-oRDMA. DAOS: RDMA from client to engine. CephFS: RDMA messenger between client and OSD.
3. **Metadata path.** Separate MDS (Lustre), distributed (WEKA, VAST, DAOS), separate MDS pool (CephFS). This affects small-file performance but is less fabric-visible.
4. **GDS integration.** Each vendor has their own hook into `nvidia-fs`; the vendor's filesystem client is what makes a mount GDS-enabled.

## Lustre — the HPC baseline

Lustre is the longest-running production parallel FS. For AI it shows up as DDN EXAScaler (commercial), Cray ClusterStor E1000 (HPE), and OpenSFS Lustre on commodity (DIY). Across those, the client stack is the same: a Linux kernel module `lustre.ko` that reads from `Object Storage Targets` (OSTs) via `LNET`.

### LNET and the LND types

LNET (Lustre Network) is Lustre's abstraction over the physical transport. One LNET session rides one **LND** (Lustre Network Driver). The LNDs that matter:

| LND | Transport | When to use |
|---|---|---|
| **`o2iblnd`** | Native InfiniBand verbs | IB fabrics (NDR / HDR / EDR Mellanox / NVIDIA). The oldest, most battle-tested. |
| **`kfilnd`** | OFI (libfabric) | Modern RoCEv2 and HPE Slingshot; needs recent Lustre + kernel. |
| **`socklnd`** (`ksocklnd`) | TCP | Fallback / debug. Not for AI performance. |
| **`gnilnd`** | Cray Gemini / Aries | Legacy, mostly retired. |

AI pods pick `o2iblnd` for Quantum / NDR InfiniBand and `kfilnd` for RoCEv2 on Spectrum-X. The engineering cost is identical from the fabric engineer's side: both run RDMA at line rate; both expose peer-mapping, queue-depth, and buffer-size knobs through `lnetctl`.

### The LNET config

LNET config is `yaml` under `/etc/lnet.conf` and tooled with `lnetctl`:

```bash
# Add an o2ib network over ib0
sudo lnetctl net add --net o2ib0 --if ib0

# Show runtime state
sudo lnetctl net show --verbose

# Peer credits + buffer counts
sudo lnetctl set max_intf 4
sudo lnetctl set recovery_interval 10
sudo lnetctl buffers set tiny 2048 small 8192 large 1024
```

The knobs that matter for AI:

- **`peer_credits`** per LND — number of concurrent RPCs per peer. Default 8; bump to 32–63 for high-BW AI reads.
- **`peer_credits_hiw`** — high water mark that triggers flow control. Half of `peer_credits`.
- **`concurrent_sends`** — fast-path send window. 32–64 on modern NICs.
- **`buffers`** (tiny / small / large) — the LNET reassembly pool. Undersized = backpressure under incast.
- **`map_on_demand`** — enables on-the-fly RDMA key registration; essential for jumbo pages.

### LNET routers — bridging IB ↔ Ethernet

When the storage fabric is IB (DDN EXAScaler) but the compute fabric is RoCE, or vice-versa, LNET routers bridge the two. One or more hosts run as `router` with both an `o2ib0` and a `kfilnd` interface; LNET routes RPCs across.

```bash
# On the router host
sudo lnetctl net add --net o2ib0 --if ib0
sudo lnetctl net add --net kfi0  --if eth1
sudo lnetctl set routing 1
sudo lnetctl route add --net o2ib0 --gateway 10.0.1.1@kfi0
```

The router is itself a bottleneck: each router adds BW × router_count up to the per-router line rate. AI pods that cross fabrics typically provision a small router farm (4–8 hosts) with dual NICs.

### The client-side knobs

Once LNET is up, the Lustre client exposes per-mount tuning under `/proc/fs/lustre/`:

- **`osc.*.max_rpcs_in_flight`** — concurrent RPCs per OST. Default 8; set to 32 for AI AllReduce-shaped reads.
- **`osc.*.max_dirty_mb`** — writeback cache. Checkpoint workloads benefit from 1024+ MB.
- **`llite.*.max_read_ahead_mb`** — read-ahead window. Set to 256–1024 MB for dataset streaming.
- **`osc.*.cl_max_read_mb`** — max single read size. Lustre's I/O pipelining depends on this being well above your typical read.

Tune with `lctl set_param`:

```bash
sudo lctl set_param osc.*.max_rpcs_in_flight=32
sudo lctl set_param osc.*.max_dirty_mb=1024
sudo lctl set_param llite.*.max_read_ahead_mb=512
```

### Lustre GDS support

Lustre + GDS is supported via a NVIDIA + DDN co-engineered path on EXAScaler: `nvidia-fs` registers with the Lustre client, and the client issues `RDMA_READ` directly into GPU BAR1. Check the DDN release notes for the specific Lustre + MOFED + `nvidia-fs` triple that is qualified.

On DIY Lustre (upstream), GDS integration is narrower — the common path is read-side only, no write-side GDS on all releases. Confirm with `gdscheck` + `gdsio` on the actual mount before trusting.

### PCC — Persistent Client Cache

Lustre's PCC uses local NVMe on each GPU host as a transparent cache tier. First access hits the OST; subsequent accesses hit local NVMe. For dataset reads on a fixed training set this is enormous — reduces storage-fabric traffic by the cache hit rate.

PCC is orthogonal to GDS: a PCC hit still goes storage NIC → local NVMe → GPU, but it is a different protocol locally. Vendors typically expose PCC as a mount option; configure per-host.

## WEKA — DPDK + RDMA, all-flash

WEKA's product is an all-flash, scale-out POSIX filesystem. Architecturally it is a distributed hash on small SSDs with inline erasure coding, running in DPDK polling mode. The important parts for the fabric engineer:

### The WEKA client

The WEKA client is a user-space process (`weka-agent`) and a kernel module (`wekafs.ko`). The client:

- Runs DPDK in polling mode on dedicated CPU cores.
- Maintains persistent connections to every SBE (Storage Backend) over RDMA.
- Exposes a POSIX namespace via FUSE + kernel shim.
- Has native cuFile integration for GDS.

The client's DPDK polling is the "unusual" part: it pins one or more CPU cores to WEKA, and those cores are 100% busy. On a DGX H100 with 112 cores, giving WEKA 4–8 cores for I/O is normal. The core budget is a scheduler policy — the fabric engineer flags it; `training-pipeline-engineer` and `mod-111` scheduler engineer resolve it.

### Transport modes

WEKA runs on two transports:

| Mode | Transport | Typical config |
|---|---|---|
| **RDMA** | RoCEv2 (ConnectX-5 and later) | Production default. |
| **UDP** | Native UDP (DPDK polling) | Fallback or where RoCEv2 is not available. |
| **TCP** | Kernel TCP | Install-day / diagnostics. |

RoCEv2 is the AI default. The WEKA cluster-side config enables it per-container:

```bash
# On a WEKA server, for a specific container
weka cluster container set <container> --tc-class 1 --rdma-enabled
```

Fabric-side requirements for WEKA RDMA:

- MTU 9000 B end-to-end.
- PFC on TC1 (the WEKA class).
- DSCP 10 (TC1 default) marked from the client.
- Separate CNP class on TC7 (PCP 7 / DSCP 48) — no change from the standard policy.
- One IP per NIC per client; WEKA multiplexes connections across all client NICs.

### Scaling: SBE count and NIC-per-client

Two parameters set the per-client bandwidth:

- **`backend_count`** — number of SBEs; 64–256 in a production cluster.
- **`client_nic_count`** — NICs on the GPU host. 8 on DGX H100.

WEKA fan-out is `backend_count × client_nic_count` TCP-like streams. One stream per `backend × client-NIC` pair saturates somewhere around 25 Gb/s of RDMA BW on current firmware (verify per-release). Reaching 400 Gb/s on a single client NIC means ~16 active streams on that NIC.

The fabric knob: **`nconnect`-style multi-NIC** is handled by WEKA automatically. There is no mount-option you set. What you do set:

- Client-side NIC-to-GPU affinity via NUMA pinning (WEKA respects `/sys/class/net/<iface>/device/numa_node`).
- The `tc-class` attribute per-container so storage traffic lands on TC1.

### GDS on WEKA

WEKA's cuFile integration is first-class. The `cufile.json` block:

```jsonc
"fs": {
  "weka": {
    "rdma_write_support": true,
    "max_direct_io_size_kb": 16384
  }
}
```

A healthy WEKA + GDS mount shows `WekaFS: Supported` in `gdscheck` and ~100% GDS path utilisation (not POSIX) under `cufile_stats`.

## VAST — NFS-over-RDMA + DASE

VAST Data's architecture — "Disaggregated Shared-Everything" (DASE) — separates compute (CBOXes) from capacity (DBOXes, QLC SSDs on NVMe-oF). From the AI fabric engineer's seat, VAST exposes clients via **NFSv4.1 over RDMA with `nconnect`** — regular Linux NFS clients, no VAST-specific kernel driver.

That is genuinely useful: `mod-108`'s NFS-RDMA Chapter 4 largely covers VAST. The VAST-specific bits:

### The VAST client is the stock Linux client

```bash
sudo mount -t nfs -o \
    vers=4.1,proto=rdma,port=20049,nconnect=16 \
    vast-cnode-01:/ai-pool /mnt/vast
```

Key options:

- **`vers=4.1`** — pNFS-capable, recommended by VAST.
- **`proto=rdma`** — uses `xprtrdma` kernel transport.
- **`port=20049`** — the IANA-assigned RDMA NFS port.
- **`nconnect=16`** — 16 parallel RPC-RDMA streams. VAST documents 8–32 as the common range.

Chapter 4 walks `nconnect` and `xprtrdma` in detail.

### CBOX discovery

VAST exposes multiple CBOXes behind a single VIP or a floating IP pool. The client picks a CBOX per mount. For multi-NIC clients (DGX H100), multiple mounts to different CBOXes can be used, or the VAST DNS round-robin gives different CBOX IPs on different mounts.

Fabric-side: the CBOXes sit behind the storage-leaf switches. VAST's recommended config is one CBOX per leaf pair, with ECMP to the pool.

### GDS on VAST

VAST's cuFile support goes through the NFS-oRDMA path: once the NFS-oRDMA mount is up and `gdscheck` says `NFS: Supported`, `cuFileRead` goes end-to-end GDS on VAST.

The `cufile.json` NFS block:

```jsonc
"fs": {
  "nfs": {
    "rdma_dev_addr_list": ["10.0.0.11", "10.0.0.12", "10.0.0.13", "10.0.0.14",
                            "10.0.0.15", "10.0.0.16", "10.0.0.17", "10.0.0.18"]
  }
}
```

List all client-side NIC IPs. The driver uses them to spread RDMA connections.

## DAOS — object store + libdaos on OFI

DAOS (Intel's open-source distributed async-OS) is architecturally different from the POSIX systems above. It stores objects (not files) in a user-space KV store, with a POSIX-fs overlay (`dfuse`) and a native object API. For AI it shows up most often in HPC environments (Argonne Aurora, LANL, HPE Cray clusters) and in Intel / HPE reference AI pods.

### The transport

DAOS runs on **libfabric (OFI)** — the same user-space library that EFA, Slingshot, and HPE kfabric use. Two provider choices:

| Provider | Transport | When |
|---|---|---|
| **`verbs`** | IB verbs + RoCEv2 | Mellanox / NVIDIA NICs |
| **`cxi`** | HPE Slingshot | Cray EX / HPE Cray XD |
| **`sockets`** | TCP | Debug |

Clients link `libdaos` which rides libfabric. There is **no kernel filesystem** on the DAOS data path — the client talks directly to the DAOS engine process via OFI from user space.

### The POSIX overlay — `dfuse`

Legacy applications mount DAOS via `dfuse` (a FUSE filesystem). AI pipelines using `torch.load` or `np.load` ride `dfuse`. `dfuse` is **not** on the GDS path by default; for GDS, applications link `libdaos` directly via the `cuFile` driver's DAOS adapter.

### Fabric-side

DAOS on IB:

- `o2ib0` network, standard MOFED install.
- DAOS engine config `fabric_iface=ib0`, `fabric_iface_port=31416` (default).
- DAOS clients use the same `fabric_iface`.

DAOS on RoCE:

- `kfilnd` or direct OFI `verbs;ofi_rxm` provider.
- RoCE-level PFC + ECN on TC1 (the DAOS class).

### The relevant `libdaos` knobs

- **`DAOS_CTL_CACHE`** — client-side object caching (on/off).
- **`DAOS_CSUM`** — checksum class; crc64 default. Each option costs CPU on the client.
- **`DAOS_IO_BULK_LIMIT`** — threshold above which transfers go through RDMA bulk; below, inline in the OFI SEND.

## CephFS — the generalist

CephFS is a general-purpose distributed FS. For AI it is less common than Lustre / WEKA / VAST / DAOS but worth knowing — it is the default in many on-prem research clusters and a credible path for small-to-medium AI pods.

### The RDMA messenger

Ceph's `async+rdma` messenger (introduced in Luminous, matured in Pacific+) uses RDMA for all inter-OSD + client-OSD traffic:

```ini
# /etc/ceph/ceph.conf
[global]
    ms_type = async+rdma
    ms_async_rdma_device_name = mlx5_0
    ms_async_rdma_port_num = 1
    ms_async_rdma_polling_us = 0
    ms_async_rdma_buffer_size = 131072
    ms_async_rdma_send_buffers = 1024
    ms_async_rdma_receive_buffers = 1024
```

Settings that matter:

- **`ms_async_rdma_device_name`** — which RDMA device (per host).
- **`ms_async_rdma_buffer_size`** — the registered buffer size per connection. Should match typical RBD / CephFS I/O sizes (128 KB default).

### Why Ceph is rare for AI

CephFS's design priorities are durability + general POSIX correctness; AI's priorities are throughput + latency-under-burst. On the same fabric Ceph is roughly 30–50% of WEKA / Lustre / VAST BW for the same NIC count. It is the right choice when the storage is shared with non-AI workloads; it is rarely the right-first choice for a dedicated AI pod.

### GDS on Ceph

As of this writing, GDS on CephFS is not production-grade in the upstream kernel client (`ceph.ko`). Some paths work via `librbd` with a GDS backend prototype, but acceptance testing is thin. Treat CephFS + GDS as a "not yet" item; use Lustre / WEKA / VAST / DAOS for GDS workloads.

## Fabric-side knob cheat sheet

Across the five systems, the knobs an AI network engineer owns:

| Knob | Lustre | WEKA | VAST | DAOS | CephFS |
|---|---|---|---|---|---|
| Transport | `o2iblnd` / `kfilnd` | RoCEv2 (DPDK) | NFSoRDMA | OFI `verbs` | `async+rdma` |
| MTU | 9000 B | 9000 B | 9000 B | 9000 B | 9000 B |
| TC / DSCP | TC1 / DSCP 10 | TC1 / DSCP 10 | TC1 / DSCP 10 | TC1 / DSCP 10 | TC1 / DSCP 10 |
| PFC | Required | Required | Required | Required | Required |
| Multi-NIC | LNET `--if` per NIC | DPDK, automatic | `nconnect=16`, per-NIC IPs | OFI multi-provider | `ms_async_rdma_device_name` per OSD |
| GDS integration | DDN ExaScaler + nvidia-fs | Native cuFile + `WekaFS: Supported` | NFS-oRDMA + `NFS: Supported` | `libdaos` cuFile adapter | Not production-grade |
| Metadata separate? | Yes (MDS) | Distributed | Distributed | Distributed | MDS pool |
| Client-side CPU cost | Kernel | 4–8 cores pinned (DPDK) | Kernel NFS | Kernel + `libdaos` | Kernel |

## The vendor-pick exercise

Workloads will dictate the vendor; capacity planning will dictate the pod size; procurement will dictate the price. The fabric engineer's job is **not** to pick but to:

1. **Document the transport.** IB vs. RoCE vs. OFI — the fabric is an ingredient for the choice.
2. **Measure the per-client achievable BW.** `gdsio` against the mount; compare to NIC line rate.
3. **Validate the GDS path end-to-end.** `gdscheck` + `gdsio` + `cufile_stats` posix-fallback ratio.
4. **Reconcile the TC1 class capacity plan with the vendor's recommended pod size.** Chapter 5 and Chapter 6.
5. **Define the SLIs.** Per-mount read BW, p99 read latency by block size, per-tenant byte-rate on TC1.

## Common anti-patterns

1. **Picking a vendor on a slide deck BW number.** The vendor's number is single-stream, large-block, aligned, and from their lab. Measure on your pod, on your fabric, with your workload. `gdsio` + a representative workload is non-negotiable.
2. **Forgetting LNET tuning on Lustre.** Default `peer_credits=8` + default read-ahead will leave an AI workload at 40% of achievable. Tune Chapter-5 knobs.
3. **Running WEKA without TC1 DSCP marking.** WEKA DPDK will issue RDMA at wire speed; if the DSCP is default, the switch treats it as TC0 (lossy best-effort), hits ECN early, and WEKA throughput drops while PFC never fires. Mark correctly.
4. **One VAST mount, `nconnect=1`.** Linux NFS without `nconnect` uses one TCP-like RPC stream — single-QP on RDMA — capped at ~15–25 Gb/s. Always set `nconnect` to 8–32.
5. **Assuming DAOS `dfuse` is on GDS.** It is not — it is FUSE, in user space. GDS on DAOS requires linking `libdaos` directly, which means the data loader has to know DAOS exists.
6. **Running CephFS + GDS "experimentally" in production.** As of today, not qualified. Use a qualified FS.
7. **Not pinning NIC-to-NUMA.** Any of these clients, on a client host, benefits from the NIC being on the same NUMA node as the GPU. If not, the DMA crosses QPI/UPI and the GDS path either fails or slows.

## Summary

- The five AI storage filesystems — **Lustre, WEKA, VAST, DAOS, CephFS** — all ride RDMA on the fabric; they differ in transport (verbs / OFI / NFSoRDMA / async+rdma), client architecture (kernel / DPDK / FUSE / native library), and GDS maturity.
- **Lustre** runs LNET with LNDs (`o2iblnd`, `kfilnd`, `ksocklnd`); the AI knobs are `peer_credits`, `max_rpcs_in_flight`, `max_read_ahead_mb`, and PCC for local NVMe cache.
- **WEKA** is DPDK-polled, all-flash, native cuFile; dedicates 4–8 client cores; auto-spreads across client NICs when NICs are configured with WEKA.
- **VAST** uses NFSv4.1 over RDMA + `nconnect`; the client is stock Linux NFS, which makes Chapter 4 largely the VAST configuration guide.
- **DAOS** rides libfabric (OFI) with `verbs` / `cxi` providers; is object-store at heart with `dfuse` for POSIX; GDS requires linking `libdaos` directly.
- **CephFS** uses the `async+rdma` messenger; general-purpose but trailing on BW and GDS maturity.
- **The fabric-side knobs are the same for all five**: MTU, TC1 / DSCP 10, PFC on, multi-NIC spread, GDS path validated. The per-vendor knobs sit on top.
- The fabric engineer **validates**, **measures**, and **defends the capacity plan**; vendor selection is done by the broader platform team.

Chapter 4 is the deep walk of NFS-over-RDMA + RPC-over-RDMA v1 — the transport that VAST uses and that any NFS workload on the fabric rides.
