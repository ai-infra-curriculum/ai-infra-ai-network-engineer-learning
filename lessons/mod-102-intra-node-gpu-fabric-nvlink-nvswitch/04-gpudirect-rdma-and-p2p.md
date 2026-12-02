# GPUDirect RDMA and GPUDirect P2P — Engineering and Verifying the Path

GPUDirect is the umbrella name for a family of DMA paths that let data move **in and out of GPU memory without touching host CPU memory as a staging buffer**. Three of the paths matter on an AI fabric:

- **GPUDirect P2P** — GPU-to-GPU DMA across PCIe (when NVLink does not apply — PCIe-form-factor cards or non-HGX servers).
- **GPUDirect RDMA** — NIC-to-GPU DMA. The NIC reads from and writes to GPU HBM directly over PCIe, so RDMA `send` / `recv` goes NIC → PCIe → GPU without bouncing through system memory.
- **GPUDirect Storage** — NVMe-to-GPU DMA. Handled in depth in `mod-108`; only referenced here.

This chapter engineers GPUDirect RDMA correctly: the kernel modules, the IOMMU and ACS configuration, the memory-pinning contract, and the measurement toolchain (`nvbandwidth` and `perftest`'s `ib_write_bw --use_cuda`). By the end you should be able to stand up a known-good GPUDirect path and interpret a measurement against the theoretical ceiling.

## Motivation: GPUDirect is not a feature flag, it is a contract

Every day someone says "GPUDirect RDMA is on" and means "we installed the `nvidia_peermem` module". GPUDirect RDMA working *end-to-end* requires all of the following, and each has its own failure mode:

1. The **NVIDIA driver** is installed, the **MLNX_OFED** / **DOCA-OFED** stack is installed, and the **`nvidia_peermem` (or the older `nvidia-peer-memory`) kernel module** is loaded. This is the plumbing.
2. The **PCIe topology** permits peer-to-peer DMA between the GPU and the NIC — same root complex, or through a PCIe switch with ACS P2P passing.
3. The **IOMMU** is configured so that the NIC can address GPU HBM without being blocked by an IOMMU unit that only maps host RAM.
4. The **application** pins GPU memory with `cudaHostRegister` or allocates it as a CUDA memory region, and hands the right dmabuf / virtual address to the RDMA verb.
5. The **NIC and the verbs stack** support GPU memory as a DMA target — true for all ConnectX-5 and later NICs with an OFED build that enables `peerdirect`.

Fail any one and GPUDirect is *silently off*. The RDMA verbs still succeed; the bytes still flow; the system bounces them through host memory. Bandwidth is 2–8× lower than the theoretical ceiling, latency is higher, and the top of the kernel is burning CPU cycles you cannot account for. This is why the work in this chapter is primarily *verification*: you build the path, then you measure it against the ceiling, and if it is wrong you go back and find which of the five points broke.

## The pieces, in order

### 1. The kernel-module side — `nvidia_peermem`

GPUDirect RDMA on Linux works by registering GPU memory as peer memory with the RDMA subsystem. The historical module was `nvidia-peer-memory`, maintained as a DKMS build on top of OFED; the modern path (since recent NVIDIA driver releases) is `nvidia_peermem`, shipped with the NVIDIA driver and enabled when the OFED/DOCA stack is present. The [NVIDIA GPUDirect RDMA developer docs](https://docs.nvidia.com/cuda/gpudirect-rdma/) are the primary source; the DOCA package overview in `resources.md` is the current canonical bundle.

Verification:

```bash
# Is the module loaded?
lsmod | grep -E 'nvidia_peermem|nv_peer_mem'
# nvidia_peermem        16384  0

# Is the RDMA core built with peer-memory support?
cat /sys/kernel/mm/memory_peers/nvidia_peermem/version 2>/dev/null || \
  dmesg | grep -i 'peer_mem'
```

If `nvidia_peermem` is not loaded, nothing else in this chapter works. If the OFED or RDMA-core build does not have peer-memory support, you will see "peer memory client not registered" style messages in `dmesg` when the RDMA app tries to register CUDA memory.

### 2. The PCIe-topology side — ACS and the same-switch rule

Chapter 3 established the physical requirement: GPU and NIC on the same PCIe switch, or at worst the same root complex; and ACS peer-to-peer redirection disabled on the ports between them. Verify with:

```bash
# Confirm the GPU and the NIC are on the same switch upstream.
lspci -tv

# ACS state on each downstream port — look at ACSCtl, specifically ACSTranslationBlockingEnable
# and ACSUpstreamForwardingEnable. Both should be unset on the ports in a GPUDirect path.
sudo lspci -vvv -s 0000:15:00.0 | grep -E 'ACSCap|ACSCtl'

# A convenience script maintained by NVIDIA tests the "GPU ↔ NIC can P2P?" question end-to-end.
# See docs.nvidia.com/cuda/gpudirect-rdma/ for the current recommended check.
```

Common server BIOSes default to "ACS enabled for all downstream ports" for IOMMU-isolation reasons. On a single-tenant AI node this setting is usually overridden in the BIOS, via a Linux kernel command-line parameter (`pci=noacs` in some kernels, `pcie_acs_override=` in modified Ubuntu kernels), or with a systemd oneshot that writes to `/sys` before the RDMA stack comes up. Treat this as a boot-time invariant, not an at-runtime tweak.

### 3. The IOMMU side

For GPUDirect RDMA, the IOMMU *does not have to be off* — the kernel-mode driver handles peer-memory IOMMU mappings — but it must not be in a mode that *forbids* peer DMA. On Intel platforms you will see `intel_iommu=on iommu=pt` (passthrough) as the known-good kernel command-line for AI nodes; on AMD platforms `amd_iommu=on iommu=pt`. The `iommu=pt` mode leaves the IOMMU mapped for CPU-initiated DMA but uses passthrough for GPU-initiated peer DMA — no bounce buffers, no translation overhead.

If the IOMMU is in strict mode (`iommu=strict` or default on some SKUs) and peer DMA is not explicitly allowed, GPUDirect RDMA falls back to CPU staging; `dmesg` typically shows "peer memory registration failed" or the bandwidth measurement is capped at host-memory PCIe throughput.

Virtualised (SR-IOV) tenants have an additional constraint: the hypervisor's VFIO configuration must permit the VF representing the NIC to peer-DMA with the GPU passed through to the same VM. Hyperscalers solve this by shipping a validated image; on-prem shops have to do this themselves.

### 4. The application side — pinning GPU memory

RDMA verbs require a memory region (`ibv_reg_mr`) that is pinned and physically addressable. With GPUDirect, that memory can be GPU memory, registered with the special flag `IBV_ACCESS_RELAXED_ORDERING | IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE | IBV_ACCESS_REMOTE_READ` (plus the `IBV_ACCESS_ON_DEMAND` variant or the newer `ibv_reg_mr_iova2` paths on modern OFED).

Three application-side gotchas:

1. **`cudaHostRegister` is for host memory.** GPUDirect RDMA registers *device* memory, allocated with `cudaMalloc`, with `ibv_reg_mr`. A common mistake is to `cudaHostRegister` an existing host buffer and expect GPUDirect — that path goes NIC → host, not NIC → GPU.
2. **Memory must be page-aligned and sized to a multiple of the GPU page size.** The GPU's MMU pages are 2 MiB (default) or 64 KiB; the RDMA verb will reject a region that straddles a GPU page boundary in a way the peer-memory driver cannot map.
3. **Relaxed ordering matters.** On ConnectX-5+ with an H100, enabling `IBV_ACCESS_RELAXED_ORDERING` on the MR is often the difference between 80 % and 95 % of the PCIe ceiling. See the [perftest README](https://github.com/linux-rdma/perftest) for the `--use_cuda` flag's interaction with relaxed ordering.

### 5. The `verbs` side — the NIC and the OFED stack

For GPUDirect RDMA to work the OFED (or DOCA-OFED) build must have been compiled with `peer-memory` / `peerdirect` support. Mellanox/NVIDIA OFED has this on by default; vanilla `rdma-core` historically did not, though recent kernels and `rdma-core` releases are converging. If you build your own stack, use the NVIDIA-shipped DOCA / MLNX_OFED build rather than piecing it together from upstream.

## Measurement — `nvbandwidth` and `perftest ib_write_bw --use_cuda`

Once the path is built, measure it. Two tools cover 90 % of the verification:

### `nvbandwidth` — the NVIDIA tool

[NVIDIA nvbandwidth](https://github.com/NVIDIA/nvbandwidth) exercises every path a GPU can use: host-to-device, device-to-host, device-to-device (NVLink and PCIe), and multi-GPU concurrent patterns. For intra-node verification it is the first tool you reach for.

```bash
# Build once; it is CUDA-only, no RDMA needed.
cd nvbandwidth && cmake . && make

# List available tests.
./nvbandwidth --list

# NVLink all-to-all read bandwidth, intra-node.
./nvbandwidth -t device_to_device_read_bidirectional_memcpy_ce

# PCIe host-to-device read bandwidth for every GPU — useful to spot the Gen5-vs-Gen4
# retrained-down case from Chapter 3.
./nvbandwidth -t host_to_device_memcpy_ce
```

What "good" looks like, as a first-order sanity check:

- **HGX-H100 NVLink pair** should report ≥400 GB/s per direction, approaching the 450 GB/s unidirectional ceiling.
- **PCIe Gen5 x16 host-to-device** should report ≥45 GB/s per direction on each GPU.
- **An outlier GPU reporting half** of the above is the hardware or BIOS problem. Chapter 3's `lspci LnkSta` check is the next step.

### `perftest`'s `ib_write_bw --use_cuda`

[perftest](https://github.com/linux-rdma/perftest) is the canonical RDMA micro-benchmark, maintained by linux-rdma. The `--use_cuda` flag instructs it to allocate the memory region on a specific GPU instead of in host RAM, which is exactly the GPUDirect RDMA path.

Two-node, single-NIC-pair verification:

```bash
# On the server node — pick a GPU and a NIC on the same PCIe switch.
# --use_cuda <gpu_ordinal> selects the GPU; -d <dev> selects the NIC.
ib_write_bw -F -d mlx5_0 --use_cuda=0

# On the client node — point at the server by hostname / IP.
ib_write_bw -F -d mlx5_0 --use_cuda=0 <server-ip>
```

Interpretation — a ConnectX-7 NDR (400 Gb/s) card:

- **Theoretical ceiling:** ~50 GB/s per direction (400 Gb/s / 8).
- **Healthy GPUDirect RDMA:** roughly 45–49 GB/s on a large-message run (`-s 4194304`, `-D 10` for a 10-second window).
- **Healthy host-RDMA (no `--use_cuda`):** roughly the same — an NDR NIC saturates its PCIe Gen5 x16 slot with host-memory traffic too.
- **Broken GPUDirect:** typically 10–25 GB/s. The byte path is going NIC → host → GPU over PCIe-twice; the extra hop halves the throughput.

If `--use_cuda` is *slower* than the host-memory run, GPUDirect is not actually active. Walk back through the five pieces. The most common culprits, in order of frequency:

1. ACS P2P enabled on an intermediate PCIe switch port (Chapter 3's gotcha).
2. GPU and NIC on different root complexes (Pattern A node where the wiring is wrong).
3. `nvidia_peermem` not loaded or the module version mismatched with the driver.
4. IOMMU in a mode that forbids peer DMA.
5. Message size too small (sub-µs launch overhead dominates); re-run with `-s 1048576` or larger.

### Latency — `ib_write_lat --use_cuda`

The latency complement of `ib_write_bw`. On a healthy GPUDirect path the GPU-to-GPU inter-node write latency is in the low single-digit microseconds (dominated by the fabric itself and not by the DMA steering). Numbers substantially higher — tens of microseconds on short messages — are also a GPUDirect misconfiguration signal. The CPU-bounce path adds a context switch and a memory copy, both of which show up in a latency run.

## Interpreting results against the ceiling — the budget frame

Every measurement is read against a budget. For a NIC-to-GPU RDMA write on a ConnectX-7 NDR running at Gen5 x16:

| Limit | Numerical | Source |
|---|---|---|
| NIC line rate | 400 Gb/s = 50 GB/s each direction | NIC spec sheet |
| PCIe Gen5 x16 link | ~63 GB/s each direction | PCI-SIG |
| HBM bandwidth on H100 | ~3 TB/s per GPU | H100 spec |
| NVLink per-GPU | 900 GB/s bidirectional | Chapter 1 |

The **bottleneck** is the NIC line rate — the GPU and the PCIe slot and the HBM all have headroom. A measurement at 45–49 GB/s is at 90–98 % of the bottleneck and is healthy. Anything substantially below is a path problem.

For GPU-to-GPU **within** the node, the budget frame is Chapter 1's NVLink numbers; `nvbandwidth`'s `device_to_device_memcpy_ce` is the measurement.

For GPU-to-GPU **across** nodes, the budget frame is the NIC line rate again — because the inter-node fabric is the bottleneck, not the GPU or the PCIe link. `nccl-tests` `all_reduce_perf` on 16 or 32 GPUs with per-GPU busbw near the NIC ceiling is a healthy end-to-end number. If NCCL busbw is 60 % of the NIC ceiling, the first question is "is this GPUDirect or is this CPU-bounce?" and the answer is a `perftest` run on the same pair.

## When GPUDirect is *not* the right path

Three cases:

1. **Tiny messages.** Below ~64 KiB, the kernel-launch and verbs-post overhead dominates GPUDirect's bandwidth win. The inference-engine peer may deliberately use CPU-staged paths for latency-sensitive KV-cache gossip. That is their call, not a bug.
2. **Data that is not actually in GPU memory.** If the training loop produced a tensor on the CPU, moving it to the GPU to RDMA-send it is nonsense — RDMA-send from host memory. The `--use_cuda` switch is only correct when the source is already resident on the GPU.
3. **Multi-tenant SR-IOV environments where IOMMU isolation forbids peer DMA.** Some hyperscaler VM shapes advertise GPUDirect; some do not. Read the instance-type documentation; do not assume.

## How this connects to the chapters around it

- **Chapter 3** gave you the PCIe tree. This chapter sits on top: the same tree, now carrying NIC-to-GPU DMA.
- **`mod-105`** depends on GPUDirect working — every NCCL run assumes the intra-node fabric is clean and the GPU-to-NIC path is GPUDirect. If NCCL busbw is below expectation, this chapter is the first place to look.
- **`mod-109`** reuses the same tooling family for telemetry — `nvbandwidth` as a routine burn-in check, `perftest` as an acceptance gate.
- **`ai-infra-performance` (peer, level 35)** owns the kernel-side *compute-communication overlap*. If the fabric is clean and the overlap is bad, that peer owns the next step.

## Summary

- GPUDirect RDMA is a five-point contract: `nvidia_peermem` loaded, PCIe topology permits P2P, IOMMU is in passthrough or compatible mode, application pins GPU memory and hands the right MR to verbs, OFED/DOCA has peer-memory support.
- Fail any one and GPUDirect is silently off; the verbs succeed but bytes bounce through host memory at half or less of the PCIe ceiling.
- `nvbandwidth` measures the intra-node ceilings; `perftest ib_write_bw --use_cuda` measures the inter-node GPUDirect path. Compare measured against the known ceiling; a result within 90 % of the ceiling is healthy.
- `lspci -vv`, `lsmod | grep peermem`, kernel command-line `iommu=pt`, and ACS-disabled downstream ports are the four check-items that fail most often on a new node.
- Exercise 04 of this module walks you through the full verification end-to-end.
