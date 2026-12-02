# exercise-01: GPUDirect Storage Verification and Measurement

**Estimated effort:** 3 hours

## Objective

Produce a **platform-readiness report** for GPUDirect Storage on a target host (or a simulated / lab box), covering:

1. `gdscheck -p` result and resolution of any failures.
2. A measured **GDS-vs-POSIX bandwidth delta** via `gdsio`.
3. A short cuFile micro-benchmark whose stats confirm the GDS data path.
4. A `/etc/cufile.json` committed with per-knob rationale.

End state: a report a peer could read and immediately know (a) whether the box is GDS-capable, (b) what bandwidth it delivers, and (c) what the configured runtime behaviour is.

This is the artefact Chapter 2 calls out as mandatory before anyone claims "we enabled GDS."

## Prerequisites

- Chapter `02-gpudirect-storage-end-to-end.md` (the mechanics).
- Chapter `01-storage-fabric-position-and-contract.md` for the TC1 ownership context.
- Access to a Linux host with:
  - At least one NVIDIA data-center GPU (V100 / A100 / H100 / H200 / B100).
  - At least one ConnectX-5 or later NIC (preferably on the same PCIe switch as the GPU).
  - `nvidia-gds` or `nvidia-fs-dkms` package installed.
  - MLNX_OFED or DOCA installed at a GDS-compatible version.
  - A mounted parallel FS or NFS-over-RDMA target (WEKA / VAST / Lustre / NFS-oRDMA / BeeGFS).
- Root or sudo for `gdscheck`, `modprobe`, and `/etc/cufile.json` edits.

Simulated / lab alternative: a single H100 or A100 box with an NFS-oRDMA export and a loopback mount is sufficient. The exercise is not measuring vendor-max throughput — it is measuring that GDS is on the path end-to-end.

## Problem statement

You are the AI network engineer for a new pod coming online. The hardware is nominally GDS-capable. Before the pipeline engineer integrates DALI / kvikio / Nemo, you must certify:

1. The platform passes `gdscheck -p` without warnings.
2. Measured GDS BW on the target mount is at least 2× POSIX BW on the same workload.
3. The cuFile stats file shows the GDS data path actually used.
4. The committed `/etc/cufile.json` documents each tuning choice.

Any one of these failing is grounds to block pipeline integration until resolved.

## Requirements

Deliver `exercise-01/gds-readiness-report.md` structured as the following five sections. Commit the actual command outputs (anonymised if needed) alongside the report.

### Section 1 — Platform state

- Host identity: GPU model, GPU count, NIC model, NIC count, kernel, OFED version, GDS version.
- Output of `nvidia-smi topo -m` showing GPU ↔ NIC PCIe topology (`PIX`, `PXB`, `PHB`, `NODE`, `SYS`).
- Output of `gdscheck -p` in full. Call out every line that is not pass / enabled / supported.
- IOMMU state (`dmesg | grep -i iommu`) and ACS state (`lspci -vv | grep -i acs`).
- Kernel modules loaded: `lsmod | grep -E "nvidia_fs|nvidia_peermem|mlx5_core"`.

If `gdscheck` fails, fix it before Section 2. Document the fix in Section 5.

### Section 2 — GDS vs POSIX bandwidth delta

- Target mount: FS type (WekaFS, NFS-oRDMA to VAST, Lustre, …), mount options, local path, MTU.
- Run `gdsio` in both POSIX and GDS modes at three block sizes: 64 KB, 1 MB, 16 MB. Use `-w 4 -T 30`. Document the command for each.
- Table of results: block size, mode, BW (GB/s), p99 latency (μs), CPU %.
- Compute the GDS / POSIX ratio per block size.

Target: at ≥ 1 MB block size, the ratio must be ≥ 2.0. At 16 MB, closer to 3.0. If the ratio is below 1.5, something is wrong — diagnose.

### Section 3 — cuFile micro-benchmark

Write a short (< 100 LoC) C or C++ cuFile program that:

- Opens a test file (pre-created with ~1 GB of random data).
- Registers a 64 MB GPU buffer with `cuFileBufRegister`.
- Reads 1024 × 64 MB chunks (sequentially or at random offsets, document choice) into GPU memory via `cuFileRead`.
- Times the total elapsed and computes BW.
- Prints `gds_rd_bytes` / `posix_rd_bytes` from the stats file after completion.

Commit: `exercise-01/cufile_microbench.c` + the Makefile or `gcc` compile line.

The acceptance criterion for Section 3:

- Measured BW within 20% of the `gdsio` 1 MB block-size result.
- `posix_rd_bytes / (gds_rd_bytes + posix_rd_bytes)` < 1%.

### Section 4 — `/etc/cufile.json` with rationale

Commit `exercise-01/cufile.json`. For each top-level key you touched (every key, not just the modified ones), document:

- Value chosen.
- Rationale: one sentence on *why* this value for this platform and workload.
- Validation: what runtime behaviour tells you this setting is correct.

Minimum keys to cover:

- `logging.level`, `logging.dir`
- `profile.cufile_stats`, `profile.allow_compat_mode`
- `execution.max_io_threads`, `execution.max_io_queue_depth`, `execution.min_io_threshold_size_kb`
- `fs.nfs.rdma_dev_addr_list` (if NFS-oRDMA) or `fs.weka.rdma_write_support` (if WEKA)
- `rdma.cm_max_qp_count`

### Section 5 — Issues, fixes, and open items

- Any `gdscheck` warnings resolved. Document each issue and the fix.
- Any surprising measurement result (very low delta, high fallback ratio). Hypothesise and either resolve or file a `<!-- needs-research: -->` note.
- Known-limitations list: filesystems on this host that do not support GDS; GPU slots that don't P2P with any NIC; cabling anomalies.
- Open items for the pipeline engineer: things they need to know to pick the right data loader + loader options.

## Starter guidance

- **Run `gdscheck -p` first.** Everything else depends on it. If it fails, resolution comes before measurement.
- **Fix ACS before IOMMU.** ACS is a BIOS / kernel command-line one-liner (`pcie_acs_override=downstream,multifunction`). IOMMU-off is a similar kernel command-line change. Both require reboot.
- **For `gdsio`, use `-T 30` minimum** — short runs are dominated by setup / warmup. Longer runs smooth the variance.
- **For the micro-benchmark, pre-register the buffer once outside the timed loop.** `cuFileBufRegister` is not cheap; registering per-op kills throughput.
- **Set `cufile_stats: 3`** in `/etc/cufile.json`. Without stats, Section 3's SLI check is impossible.
- **If you measure a low delta (ratio < 1.5), check:**
  - `allow_compat_mode: true` with `min_io_threshold_size_kb` higher than your block size → silent POSIX fallback.
  - NIC on a different PCIe root complex from the GPU.
  - OFED version mismatched with GDS version.
  - Mount is NFSv3 over TCP (not GDS-capable).
- **Document everything.** The report is the deliverable; the measurements are evidence.

## Acceptance criteria

You pass if `exercise-01/gds-readiness-report.md` has **all** of:

- [ ] Section 1 includes full `gdscheck -p` output, topology map, IOMMU + ACS status.
- [ ] `gdscheck -p` reports `Platform verification succeeded` with no outstanding warnings.
- [ ] Section 2 includes 6 `gdsio` runs (3 block sizes × 2 modes) with a BW / latency table.
- [ ] GDS BW is ≥ 2× POSIX BW at ≥ 1 MB block size.
- [ ] Section 3 commits a working cuFile micro-benchmark + its measured result.
- [ ] Section 3 shows `posix_rd_bytes / total < 1%` from the stats file.
- [ ] Section 4 commits `/etc/cufile.json` with per-key rationale.
- [ ] Section 5 names every open item and uses `<!-- needs-research: -->` for values that cannot be verified from this host.
- [ ] Total length 1,500–3,000 words. Commit the raw outputs alongside.

## Stretch goals

- **Multi-NIC fan-out.** Pin `cuFileBufRegister` buffers to multiple GPU memories, use `rdma_dev_addr_list` to route each through a different NIC. Measure the scale-out BW. Does it scale linearly to 8 NICs?
- **Latency histogram.** Enable `profile.nvtx` + capture with Nsight Systems. Show the per-op latency CDF at 64 KB, 1 MB, 16 MB. Does GDS have a heavier tail than POSIX, or lighter?
- **Hourly `gdscheck` as SLO.** Write a systemd unit or Kubernetes DaemonSet that runs `gdscheck` hourly and emits a Prometheus metric. State transitions trigger an alert. Commit the unit file.
- **Virtualised GDS.** If you have access to a hypervisor, pass both GPU and NIC through to a VM and attempt GDS inside. Document what works, what doesn't, which hypervisor.

## Submission format

Commit to your paired solutions repo as `mod-108/exercise-01/`:

- `gds-readiness-report.md` — the main deliverable.
- `gdscheck-output.txt` — full output of `gdscheck -p`.
- `gdsio-results/` — directory of `gdsio` command outputs.
- `cufile_microbench.c` + `Makefile` — the micro-benchmark.
- `cufile.json` — the committed configuration (sensitive paths anonymised if needed).
- `issues-and-fixes.md` — long-form notes if your box needed non-trivial fixes to pass.
