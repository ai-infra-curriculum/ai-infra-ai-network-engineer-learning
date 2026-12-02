# GPUDirect Storage End-to-End — nvidia-fs, cuFile, and the DMA Path

A plain `pread(fd, host_buf, n)` followed by `cudaMemcpy(d_buf, host_buf, n, HostToDevice)` moves every byte through the host CPU + DRAM at least twice: storage NIC → DRAM (via kernel page cache or O_DIRECT), DRAM → PCIe → GPU HBM. On a 400 Gb/s storage NIC, the DRAM copy alone bounds the ingest rate well below line rate and burns one CPU core per ~10 GB/s of bounce traffic.

**GPUDirect Storage (GDS)** replaces that path with one PCIe DMA: storage NIC → GPU HBM, nothing in between. The CPU initiates the I/O but is not on the data path. The protocol is the same RDMA transport the compute fabric already runs — this chapter is the end-to-end engineering of the NIC-to-HBM path, the kernel driver, the user-space API, the platform verification, and the measured deltas.

If a line like "we enabled GDS" ever appears in a design doc without a `gdscheck` + `gdsio` report attached, the design has not actually enabled GDS. This chapter is how to produce that report.

Primary references:

- NVIDIA, *GPUDirect Storage Design Guide* — [docs.nvidia.com/gpudirect-storage/design-guide](https://docs.nvidia.com/gpudirect-storage/design-guide/index.html).
- NVIDIA, *GPUDirect Storage Installation and Troubleshooting Guide* — [docs.nvidia.com/gpudirect-storage/troubleshooting-guide](https://docs.nvidia.com/gpudirect-storage/troubleshooting-guide/index.html).
- NVIDIA, *GPUDirect Storage cuFile API Reference* — [docs.nvidia.com/gpudirect-storage/api-reference-guide](https://docs.nvidia.com/gpudirect-storage/api-reference-guide/index.html).
- NVIDIA, *GPUDirect Storage O_DIRECT and nvidia-fs* — [docs.nvidia.com/gpudirect-storage/overview-guide](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html).
- `nvidia/gpudirect-storage` on GitHub — [github.com/NVIDIA/gpudirect-storage](https://github.com/NVIDIA/gpudirect-storage). Headers, sample code, issue tracker.

## The mental model

```
   Legacy POSIX path                       GPUDirect Storage path

   ┌─────────┐                             ┌─────────┐
   │ Storage │                             │ Storage │
   │   NIC   │                             │   NIC   │
   └────┬────┘                             └────┬────┘
        │ (1) DMA to DRAM                       │ (1) DMA to GPU HBM
        ▼                                       │     (RDMA_WRITE issued
   ┌─────────┐   PCIe                           │      by storage server
   │   RAM   │  ◄──────┐                        │      to pre-registered
   └────┬────┘         │                        │      GPU BAR1 region)
        │ (2) memcpy() │                        │
        │   HtoD       │                        ▼
        ▼              │                   ┌─────────┐
   ┌─────────┐         │                   │   GPU   │
   │   GPU   │         │                   │   HBM   │
   │   HBM   │─────────┘                   └─────────┘
   └─────────┘
```

The legacy path crosses PCIe twice and sits on the DRAM for the duration. The GDS path crosses PCIe once and never touches DRAM.

Two things make this possible:

1. **BAR1 on the GPU.** The GPU exposes a window of HBM to the PCIe fabric via BAR1 (default ~256 GB on H100 / H200, address space mapping). Any PCIe device — including the storage NIC — can DMA directly into that window if the fabric topology allows peer-to-peer (P2P) transactions.
2. **`nvidia-fs` kernel driver.** Sits in the kernel. Translates filesystem reads + cuFile API calls into IB verbs `RDMA_READ` / `RDMA_WRITE` operations that target BAR1 instead of DRAM. Registers the GPU memory region with the storage NIC's HCA.

The user-space API is `cuFile`. The kernel component is `nvidia-fs`. The validation tool is `gdscheck`. The micro-benchmark is `gdsio`.

## The components, in order

### `nvidia-fs` kernel driver

A loadable kernel module (`nvidia-fs.ko`) ships with the `nvidia-gds` DKMS package. It:

- Mediates between a VFS `read()` / cuFile call and the underlying filesystem.
- Registers GPU memory regions with the storage NIC's IB device via `ib_umem` + `ib_reg_mr`.
- Receives completion events and translates them into cuFile return values.
- Enforces filesystem compatibility (not all filesystems are GDS-capable — see the compat matrix below).

Load it with:

```bash
sudo modprobe nvidia-fs
# Confirm
lsmod | grep nvidia-fs
cat /proc/driver/nvidia-fs/stats   # live counters: read_bytes, write_bytes, io_errs
```

Per-filesystem support is a mount-time property: the filesystem registers with `nvidia-fs` via a kernel hook (NFS-oRDMA, WEKA WekaFS, VAST NFS/VASTFS, Lustre with Lustre GDS patch, DAOS DFS, local BeeGFS, XFS/EXT4 via `cuFile` O_DIRECT). The vendor filesystem client is what enables GDS on that mount; the driver itself is the common layer.

### The cuFile API

Four API calls cover the common path:

| Call | Role |
|---|---|
| `cuFileDriverOpen()` | Initialize the cuFile driver (process-level, once). |
| `cuFileHandleRegister(&cf_handle, fd)` | Register an open file descriptor with cuFile. |
| `cuFileBufRegister(gpu_ptr, size, 0)` | Register a GPU memory buffer with the NIC. |
| `cuFileRead(cf_handle, gpu_ptr, size, file_off, buf_off)` | Issue a read directly into `gpu_ptr`. |

Minimal, working, blocking read:

```c
#include <cufile.h>
#include <cuda_runtime.h>
#include <fcntl.h>

void gds_read_demo(const char* path, void* d_buf, size_t n) {
    cuFileDriverOpen();

    int fd = open(path, O_RDONLY | O_DIRECT);
    CUfileDescr_t cf_desc = {
        .handle.fd = fd,
        .type = CU_FILE_HANDLE_TYPE_OPAQUE_FD,
    };
    CUfileHandle_t cf_handle;
    cuFileHandleRegister(&cf_handle, &cf_desc);

    cuFileBufRegister(d_buf, n, 0);

    ssize_t got = cuFileRead(cf_handle, d_buf, n, /*file_off*/0, /*buf_off*/0);

    cuFileBufDeregister(d_buf);
    cuFileHandleDeregister(cf_handle);
    close(fd);
    cuFileDriverClose();
    // `got` == n on success; negative on error
}
```

Three observations:

- `O_DIRECT` is required. GDS bypasses the page cache; the kernel will refuse non-O_DIRECT GDS I/O.
- `cuFileBufRegister` is a non-trivial cost — it pins and registers the GPU memory with the NIC. For streaming workloads, register once and reuse the buffer across many reads.
- Asynchronous forms (`cuFileReadAsync`) exist; they take a CUDA stream so the data arrives in-order with respect to compute kernels on that stream. This is the cleanest integration for a data loader.

### The PyTorch surface

PyTorch does not natively use cuFile. The common pattern:

1. **NVIDIA DALI** (data loader) uses cuFile under the hood for the `file` and `numpy` readers when GDS is detected. This is the easiest plug-in.
2. **`kvikio`** (cuFile Python bindings in RAPIDS) exposes `kvikio.CuFile` + `kvikio.defaults` for direct use — useful for custom loaders.
3. **Vendor-specific loaders** — DeepSpeed FastGen, NVIDIA Riva, Megatron-LM's checkpoint loader — variably support GDS; check per-release.

The pipeline engineer owns the data-loader choice. The fabric engineer's job is to verify GDS is plumbed end-to-end when the pipeline engineer thinks it is.

## Platform requirements

GDS is a platform-wide property; it doesn't "just work" on an arbitrary box. The checklist is specific.

### Hardware

- **GPU that supports BAR1 peer-to-peer with the storage NIC.** NVIDIA data-center GPUs from V100 onward; consumer GPUs generally not.
- **Storage NIC with GPUDirect-aware firmware.** ConnectX-5 and later (ConnectX-6 / 7 / 8 on 100 / 200 / 400 / 800 Gb/s), BlueField-2/3 DPUs, some third-party NICs that declare GDS compatibility.
- **PCIe topology that allows GPU ↔ NIC P2P.** Both devices must sit under the same PCIe switch (or root-complex that supports P2P across root ports). A GPU on root port 0 and a NIC on root port 1 of a server with no PCIe switch will typically not do P2P (vendor-dependent).
- **ACS off on the PCIe switch ports between GPU and NIC.** Access Control Services, when enforced, veto peer-to-peer. The BIOS or `setpci` disables ACS on the relevant switch ports.

### Software

- **NVIDIA GPU driver** ≥ the minimum for the GDS version you are running (consult the release notes for the specific build).
- **`nvidia-gds` or `nvidia-fs-dkms` package** — installs the kernel module and the cuFile user-space library.
- **MLNX_OFED or DOCA** at a build that provides GPUDirect RDMA support. (This is also the prerequisite for GDS: GPUDirect Storage builds on GPUDirect RDMA.)
- **Filesystem client with GDS support.** Vendor-specific.
- **Supported kernel.** NVIDIA ships a compat matrix per release — pinning a kernel version is non-negotiable in production.

### IOMMU and virtualisation

In a bare-metal pod, **IOMMU is typically off** for GDS. Passthrough IOMMU breaks GPU ↔ NIC P2P in some configurations because the DMA address the NIC uses is the IOVA — and if the GPU's BAR1 is not mapped through the IOMMU to a matching IOVA, the DMA fails.

Specifically:

- **Bare-metal**: `iommu=pt` or `iommu=off` is the common default.
- **VFIO / VM pass-through**: GDS inside a VM requires both GPU and NIC to be passed through to the same VM, and the IOMMU inside the VM must map BAR1 correctly. This works on some hypervisors (NVIDIA tests it on specific builds); it is NOT the common AI-training deployment.

If `gdscheck` reports IOMMU as a blocker, the IOMMU mode is wrong for GDS. Fix the kernel command line.

## `gdscheck` — platform validation

`/usr/local/cuda/gds/tools/gdscheck.py` (or `/usr/local/gds/tools/gdscheck` depending on the package) is the first-line validation tool. It walks every requirement and reports pass/fail.

```bash
sudo /usr/local/cuda/gds/tools/gdscheck.py -p
```

Representative output on a healthy H100 + ConnectX-7 box:

```
 GDS release version: 1.9.0.12
 nvidia_fs version:  2.20 libcufile version: 2.12
 Platform: x86_64

 ============
 ENVIRONMENT:
 ============
 =====================
 DRIVER CONFIGURATION:
 =====================
 NVMe               : Supported
 NVMeOF             : Supported
 SCSI               : Unsupported
 ScaleFlux CSD      : Unsupported
 NVMesh             : Unsupported
 DDN EXAScaler      : Supported
 IBM Spectrum Scale : Supported
 NFS                : Supported
 WekaFS             : Supported
 Userspace RDMA     : Supported
 --Mellanox PeerDirect : Enabled
 --rdma library        : Found (libcufile_rdma.so)
 --rdma_device_status  : Up: 8 Down: 0

 ===========
 GPU INFO:
 ===========
 GPU index 0 NVIDIA H100 80GB HBM3 bar:1 bar size (MiB):131072 supports GDS, IOMMU State: Disabled
 ...
 GPU index 7 NVIDIA H100 80GB HBM3 bar:1 bar size (MiB):131072 supports GDS, IOMMU State: Disabled

 ==============
 PLATFORM INFO:
 ==============
 IOMMU: disabled
 ACS: Disabled
 NICs:    0 (mlx5_0) IB Up  1 (mlx5_1) IB Up  2 (mlx5_2) IB Up  3 (mlx5_3) IB Up
 Nvidia Driver Info Status: Supported(Nvidia Open Driver Installed)
 Cuda Driver Version Installed:  12040
 Platform: AMD-Milan, Arch: x86_64 (Linux 5.15.0-nvidia)
 Platform verification succeeded
```

The lines to read carefully:

- **`Platform verification succeeded`** — the TL;DR.
- **`Supports GDS`** on every GPU — if any says it doesn't, that GPU's BAR1 is not reachable.
- **`IOMMU: disabled`** — matches the kernel command-line default.
- **`ACS: Disabled`** — the PCIe ACS override is applied.
- **`Mellanox PeerDirect: Enabled`** — MLNX_OFED's P2P support is active.
- **`rdma_device_status Up: 8`** — eight IB ports up (for a DGX H100, one per GPU).

A `Supported(Nvidia Open Driver Installed)` line is the OS-vendor open driver path; some older configs show `Supported` with a specific proprietary driver version.

### Common failure patterns

1. **`Platform verification failed` because ACS is on.** Reboot with kernel command line `pcie_acs_override=downstream,multifunction` on Ubuntu 22.04 / RHEL 9. Verify with `lspci -vv | grep -i acs`.
2. **`Supports GDS: No` on one GPU, yes on others.** That GPU's PCIe path lacks P2P to any NIC. Inspect `nvidia-smi topo -m` and verify a NIC is under the same `PHB` or `PIX` level.
3. **`IOMMU: enabled`.** Set `iommu=pt` + `intel_iommu=on` with passthrough mode, or `iommu=off`. Then re-check.
4. **`Mellanox PeerDirect: Not Enabled`.** MLNX_OFED or the matching driver version was not installed, or `peer-mem` kernel module did not load. `modprobe nvidia-peermem` (newer) or `nv_peer_mem` (older).
5. **`IB Down` on some ports.** Cabling or port administrative down. Fix the link before proceeding.

### Running `gdscheck` as an SLO

`gdscheck -p` takes ~5 seconds on a DGX H100. Run it as a scheduled job every hour via `cron` or a Kubernetes `DaemonSet`, scrape the output, alert on any state-change diff. A GPU silently losing GDS — because an upgrade left it off, or BAR1 address range shifted — is one of the failure modes in Chapter 1 that is hard to detect otherwise.

## `gdsio` — the micro-benchmark

`/usr/local/cuda/gds/tools/gdsio` is NVIDIA's reference micro-benchmark. Four operating modes:

| Mode flag | What it does |
|---|---|
| `-x 0` | Storage → GPU via GDS (direct DMA path) |
| `-x 1` | Storage → GPU via POSIX (DRAM bounce) |
| `-x 2` | Storage → CPU via POSIX |
| `-x 3` | Storage → GPU via GDS + registered buffer |

The GDS-vs-POSIX measurement that Chapter 1 called the "delta":

```bash
# A representative run against an NFS-oRDMA mount
# 1 MiB block size, 64 concurrent, 4 threads, 60 s duration

# POSIX path
sudo /usr/local/cuda/gds/tools/gdsio \
    -D /mnt/wekafs \
    -w 4 -s 32G -i 1M -x 2 \
    -I 0 -d 0 -T 60 -X 0

# GDS path
sudo /usr/local/cuda/gds/tools/gdsio \
    -D /mnt/wekafs \
    -w 4 -s 32G -i 1M -x 0 \
    -I 0 -d 0 -T 60 -X 0
```

Flags worth knowing:

- `-D <dir>` — where to read/write test files.
- `-w <threads>` — concurrent I/O threads.
- `-s <size>` — file size per thread.
- `-i <blocksize>` — I/O size per op (common: 1M, 4M, 16M).
- `-x <mode>` — the four modes above.
- `-I 0` — read mode (`1` is write).
- `-d <gpu_id>` — target GPU.
- `-T <seconds>` — test duration.

Output: a table per-thread + aggregate throughput, latency percentiles, and CPU utilisation. The KPI is **IoType BW Average** (GB/s) and **Avg Latency** per op.

### Reading the output

A representative GDS-vs-POSIX delta on a single-NIC 400 Gb/s port:

| Mode | Blocksize | Threads | BW (GB/s) | CPU util |
|---|---|---|---|---|
| POSIX (`-x 2`) | 1 MB | 4 | 11 | 100% (one core maxed) |
| GDS (`-x 0`) | 1 MB | 4 | 37 | 10% (one core partial) |

Numbers vary by filesystem, kernel, driver, and generation; what you expect is:

- **POSIX** peaks at the lower of (DRAM memcpy BW / threads) or (one CPU core's bounce bandwidth).
- **GDS** peaks at the lower of (NIC line rate) or (storage server BW).

A 3× uplift at small blocks, 2× uplift at large blocks is representative. If your measured delta is < 20%, something is wrong — GDS path is probably silently falling back to the POSIX path. Common causes: unsupported filesystem on the target mount, unregistered buffer path, kernel module compat issue.

### The acceptance threshold

A production-grade GDS acceptance criterion:

1. `gdscheck -p` passes.
2. `gdsio` shows ≥ 60% of NIC line rate at 4 MB blocks with 4 threads (concrete: ~30 GB/s on a 400 Gb/s port).
3. The GDS BW is ≥ 2× the POSIX BW on the same workload.
4. CPU utilisation on the GDS path is < 25% of one core per I/O thread.

Falling short of any of these is a platform defect; file against the vendor.

## `/etc/cufile.json` — the configuration

The behaviour of cuFile + nvidia-fs is driven by a JSON config:

```jsonc
{
  "logging": {
    "level": "ERROR",             // "ERROR" | "WARN" | "INFO" | "DEBUG" | "TRACE"
    "dir": "/var/log/cufile",
    "size_mb": 100
  },
  "profile": {
    "nvtx": false,
    "cufile_stats": 3,            // 0=off, 1=basic, 2=detailed, 3=full histogram
    "allow_compat_mode": true     // if GDS path fails, fall back to POSIX
  },
  "execution": {
    "max_io_threads": 4,          // threads for async / IO submission
    "max_io_queue_depth": 128,
    "parallel_io": true,
    "min_io_threshold_size_kb": 8192,  // below this, use POSIX
    "max_request_parallelism": 4
  },
  "fs": {
    "generic": {
      "posix_pool_slab_size_kb": [4, 1024, 16384],
      "posix_pool_slab_count": [128, 64, 32]
    },
    "nfs": {
      "rdma_dev_addr_list": ["192.168.1.10", "192.168.1.11"]
    },
    "weka": {
      "rdma_write_support": true
    }
  },
  "rdma": {
    "ddn_wekafs_ctrl": true,
    "cm_max_qp_count": 32         // concurrent QPs
  }
}
```

The knobs that matter for AI training:

- **`allow_compat_mode: true`** in production is the common default. If GDS fails for a specific I/O (unregistered buffer, size below threshold), fall back to POSIX rather than fail. The trade-off: silent regressions. Pair with `cufile_stats: 3` so the compat-mode counter is observable.
- **`cufile_stats: 3`** emits a histogram of (gds-path, posix-path, bytes, latency, p99) per I/O. Scrape it. The counter you most care about is `gds_rd_bytes` vs. `posix_rd_bytes` — any sustained ratio of posix > 0 during a training run is a silent fallback.
- **`min_io_threshold_size_kb`** — reads smaller than this use POSIX. The default of 8 MB trades setup overhead vs. GDS. For many AI datasets this is too high; a 1 MB tensor read falls back to POSIX silently. Lower to 128 or 256 KB if your workload reads smaller blocks, then re-measure.
- **`rdma_dev_addr_list`** — for NFS-oRDMA, which IP addresses of the client's RDMA NICs to bind. If you have multi-NIC per host (DGX H100 has 8), listing all of them lets cuFile multiplex connections across them.
- **`cm_max_qp_count`** — RDMA Connection Manager QP cap. 32 is the default; multi-rail setups benefit from 64 or 128.

Changes take effect per-process on cuFile init. Rolling restart of the data-loader process picks up new values.

## The stats file — how to tell GDS is actually on

With `cufile_stats: 3`, each cuFile-using process writes periodic stats to a JSON file in `logging.dir`. The counters:

```jsonc
{
  "gds_rd_ops":    123456,       // GDS reads initiated
  "gds_rd_bytes":  3.2e13,       // bytes read via GDS
  "gds_wr_ops":    65432,
  "gds_wr_bytes":  1.6e13,
  "posix_rd_ops":  87,           // fallbacks
  "posix_rd_bytes": 2.1e9,       // fallback bytes
  "compat_mode_ops": 3,          // compat-mode activations
  "io_errs":       0,
  "p99_lat_us":    245
}
```

The **production SLI**: `posix_rd_bytes / (gds_rd_bytes + posix_rd_bytes)` < 1%. More than that means GDS is silently falling back.

The alert: `io_errs > 0` over any 5-minute window.

The histogram: `p99_lat_us` by block size — tells you when the fabric is slow vs. when the storage is slow.

## Fabric-side engineering for the GDS path

The GDS path is PCIe + RDMA. The fabric is doing one thing: carrying the `RDMA_WRITE` the storage server emits to the client NIC's QP, which delivers to the pre-registered GPU BAR1 region. The fabric engineer's responsibilities on this path:

1. **MTU** — 9000 B jumbo frames end-to-end. GDS at small MTU puts PCIe transaction count under MTU pressure and halves throughput. Verify host-to-host ping with `-M do -s 8972` (Ethernet) or `ibv_xfer` paths (IB).
2. **PFC + ECN on TC1** — Chapter 1's class contract. GDS traffic lives on TC1.
3. **GPU-NIC locality** — `nvidia-smi topo -m` should show `PIX` or `PXB` between the NIC used for a GPU and that GPU. A `SYS` (through QPI / UPI) path kills GDS performance because P2P isn't possible across the socket interconnect.
4. **NIC-to-rail mapping** — on a DGX H100, NIC 0–3 are rail 0, NIC 4–7 are rail 1 (or similar; check the reference). The GDS IO for GPU 0 should use its paired NIC, not any NIC.
5. **PCIe BAR1 size** — H100 defaults are 128 GB; some older boxes capped at 32 GB. BAR1 is a shared resource; if too small, `cuFileBufRegister` can run out of mapped space for large registered buffers.

`cuFile` tries to pick the "right" NIC for a given GPU via the `GPU_DIRECT_RDMA_WRITING` / `GPU_DIRECT_RDMA_READING` fields exposed through the NIC driver. If your NIC advertises support but you still see cross-rail traffic (PCIe hops through the CPU), the `rdma_dev_addr_list` in `cufile.json` is the override — list only the NICs that can P2P with the local GPUs.

## What this chapter is NOT

- It is not the vendor filesystem integration. Chapter 3 is per-vendor.
- It is not NFS-oRDMA end-to-end. Chapter 4 walks that.
- It is not the data-loader integration (DALI, kvikio, PyTorch). That's `training-pipeline-engineer`'s territory; what we deliver is the plumbing.
- It is not the capacity plan. Chapter 5 does the budget.

## Common anti-patterns

1. **"We enabled GDS, we're good."** Without `gdscheck` passing, `gdsio` showing a measured delta, and the cuFile stats file showing `gds_rd_bytes >> posix_rd_bytes`, the box is not actually doing GDS end-to-end.
2. **Running with `allow_compat_mode: false` in prod.** Any transient failure crashes the loader. Keep compat on; monitor the fallback-ratio SLI.
3. **Not pinning kernel + driver + OFED versions.** GDS's compat matrix is tight. An apt-get upgrade can drop `nvidia-fs` compat and silently fall back for weeks.
4. **ACS left enabled.** The single most common `gdscheck` failure. Fix the kernel command line; don't work around it in software.
5. **Mounting a non-GDS filesystem and expecting GDS.** NFSv3 over TCP is not GDS. NFSv4.1 over RDMA (Chapter 4) is. Vendor default mounts are often not GDS-ready.
6. **One GPU's NIC picks the wrong rail.** `cuFile` chose a NIC that goes through QPI because `rdma_dev_addr_list` was empty. Explicitly list the paired NICs.
7. **No per-process cuFile stats dashboard.** The posix-fallback ratio is the single most actionable GDS SLI; without a dashboard it is invisible.

## Summary

- **GDS replaces storage NIC → DRAM → GPU** (two PCIe crossings + a DRAM touch) **with storage NIC → GPU** (one PCIe crossing, DMA into BAR1).
- The stack is **`nvidia-fs` kernel driver + cuFile user-space API + vendor FS client**. All three must be a supported combination.
- **`gdscheck -p`** is the platform validator — run it at install, run it hourly as a daemon. ACS, IOMMU, PeerDirect, and the per-GPU "Supports GDS" lines are the gates.
- **`gdsio`** is the micro-benchmark — the GDS-vs-POSIX delta is the acceptance criterion. Expect 2–3× at 1 MB blocks, more at smaller blocks; CPU utilisation should drop to a fraction of what the POSIX path burns.
- **`/etc/cufile.json`** governs the runtime behaviour. The knobs that matter in production: `allow_compat_mode`, `cufile_stats`, `min_io_threshold_size_kb`, `rdma_dev_addr_list`, `cm_max_qp_count`.
- **The production SLI** is `posix_rd_bytes / (gds_rd_bytes + posix_rd_bytes)` < 1%. More than that means silent fallback and the "we enabled GDS" line is a lie.
- The fabric engineer's responsibilities on the GDS path: MTU, PFC/ECN on TC1, GPU-NIC locality, NIC-to-rail mapping, PCIe BAR1 size.

Chapter 3 is the per-vendor integration: what Lustre, WEKA, VAST, DAOS, and Ceph each expose, and which knobs matter.
