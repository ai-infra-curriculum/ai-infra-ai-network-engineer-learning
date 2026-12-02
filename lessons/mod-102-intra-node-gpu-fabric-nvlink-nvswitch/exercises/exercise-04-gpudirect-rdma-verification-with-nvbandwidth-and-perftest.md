# exercise-04: GPUDirect RDMA Verification with `nvbandwidth` and `perftest`

**Estimated effort:** 3 hours

## Objective

Design and run a **GPUDirect RDMA verification protocol** on a pair of AI nodes: confirm the kernel-module, IOMMU, PCIe-ACS, and application-layer pieces are all correct; measure the physical ceiling with `nvbandwidth`; measure the GPUDirect RDMA path with `perftest`'s `ib_write_bw --use_cuda`; interpret the measured number against the known PCIe / NIC ceiling, and write a one-page report that a reviewer can accept or reject the node pair on.

This is the hands-on core of `mod-102`. If you cannot run this protocol end-to-end, you cannot accept a new node into production.

## Prerequisites

- Chapters `03-pcie-lanes-switches-cxl.md` and `04-gpudirect-rdma-and-p2p.md`.
- Two AI nodes with NVIDIA GPUs, ConnectX-5 or later NICs, and a working OFED / DOCA installation. If you do not have physical nodes, use a cloud AI instance pair (AWS p5, Azure NDv5, OCI BM.GPU, Lambda 1-Click) and record the instance type. Some cloud instance shapes advertise GPUDirect; others do not. Confirm before you start.
- `nvbandwidth` built locally — [github.com/NVIDIA/nvbandwidth](https://github.com/NVIDIA/nvbandwidth).
- `perftest` built locally with CUDA / ROCm support — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest).
- Root (or equivalent) access to load kernel modules and inspect PCIe/ACS state.

## Problem statement

A new pair of HGX-H100 (or equivalent — HGX-B200, GB200 compute tray, MI300X UBB — pick one and state it) nodes has just been racked. Nothing has run on them yet. Your task is to stand up GPUDirect RDMA on a single pair of NICs between the two nodes and prove that the path is clean.

The acceptance deliverable is a **one-page acceptance report** stating:

1. Yes/no, the path is GPUDirect-RDMA-clean.
2. The measured `nvbandwidth` intra-node numbers for GPU-GPU, host-device, and device-host, against the H100 / B200 / MI300X ceiling.
3. The measured `perftest ib_write_bw --use_cuda` inter-node number against the NIC line-rate ceiling.
4. Any configuration items that had to be corrected to reach the final state.

## Requirements

### 1. Pre-flight checklist

Before running any benchmark, verify and record the following five items. If any is missing, fix it and record what you did.

- [ ] NVIDIA driver installed; `nvidia-smi` reports all GPUs healthy.
- [ ] MLNX_OFED / DOCA installed; `ibv_devinfo` lists the NICs.
- [ ] `nvidia_peermem` (or `nv_peer_mem`) kernel module loaded; `lsmod | grep -E 'peermem|peer_mem'` finds it.
- [ ] IOMMU in passthrough mode or compatible with peer DMA; `cat /proc/cmdline` shows `iommu=pt` (or the platform-equivalent).
- [ ] ACS P2P configured to pass between each GPU and its rail NIC; `lspci -vv` on the intermediate switch(es) shows the expected ACSCtl bits.

### 2. Intra-node measurement with `nvbandwidth`

Run `nvbandwidth` on **each** of the two nodes. At minimum, capture:

- `host_to_device_memcpy_ce` — host-to-device bandwidth per GPU.
- `device_to_host_memcpy_ce` — device-to-host bandwidth per GPU.
- `device_to_device_memcpy_ce` — GPU-to-GPU intra-node, each pair.
- `device_to_device_memcpy_read_ce` and `device_to_device_memcpy_write_ce` if time permits.

For each measurement, record the number and the percentage of the ceiling (Chapter 1 for NVLink, Chapter 3 for PCIe Gen5 x16).

### 3. Inter-node measurement with `perftest ib_write_bw --use_cuda`

Pick one GPU-NIC pair on each node (same rail index — e.g. GPU 0 + NIC 0 on both nodes).

Server side:

```bash
ib_write_bw -F -d mlx5_0 --use_cuda=0 -D 10 -s 4194304
```

Client side:

```bash
ib_write_bw -F -d mlx5_0 --use_cuda=0 -D 10 -s 4194304 <server-ip>
```

Also run the **host-memory** control:

```bash
# Same command without --use_cuda for the host-RDMA baseline.
ib_write_bw -F -d mlx5_0 -D 10 -s 4194304 [<server-ip>]
```

Record both numbers. If `--use_cuda` is slower than the host-RDMA baseline, GPUDirect is silently off — go back to the pre-flight checklist. If `--use_cuda` is roughly the same as (or slightly better than) the host-RDMA baseline, the path is clean.

### 4. Latency pass with `ib_write_lat --use_cuda`

```bash
ib_write_lat -F -d mlx5_0 --use_cuda=0
```

Capture the typical round-trip for a 64-byte message and a 1 MiB message. Note whether the number matches the "low single-digit microseconds" range from Chapter 4.

### 5. Report

Produce `README.md` with:

- The pre-flight checklist with pass/fail per item and a note on any item that was corrected.
- The `nvbandwidth` and `perftest` outputs (raw or clean summary).
- A ceiling-comparison table — measured vs. theoretical — for each of the paths exercised.
- A one-paragraph interpretation: is this pair of nodes GPUDirect-RDMA-clean? If not, what is the specific blocker and the specific next step?

## Starter guidance

- Run the pre-flight checklist *before* building `nvbandwidth` or `perftest`. If `nvidia_peermem` is not loaded, the rest of the exercise is a test of broken plumbing, not a measurement.
- Run `nvbandwidth` *first*, `perftest` *second*. If the intra-node numbers are off (a GPU reporting half of the NVLink ceiling), you have a hardware issue; stop and fix it before touching the inter-node path.
- Use a large message size for bandwidth (`-s 4194304` = 4 MiB) and a 10-second window (`-D 10`) to amortise setup overhead.
- The host-memory `perftest` control is the single most important diagnostic. If the host number is good and the `--use_cuda` number is bad, the fabric is fine and GPUDirect is broken — pre-flight checklist, item by item.
- Record the exact command lines; a reproducible number is the whole point of the acceptance test.

## Acceptance criteria

You pass if:

- [ ] The pre-flight checklist is complete with pass/fail recorded for each item.
- [ ] `nvbandwidth` has been run on both nodes with the four core tests, and the results are tabulated against the per-generation ceiling.
- [ ] `perftest ib_write_bw` has been run both with and without `--use_cuda`, on at least one GPU-NIC pair per node.
- [ ] The report includes a ceiling-comparison table and a single clear yes/no on whether the path is GPUDirect-RDMA-clean.
- [ ] Any corrective action (ACS bit flipped, module loaded, kernel command-line changed) is documented as "state before" → "action" → "state after".

## Stretch goals

- **All 8 rails.** Repeat the `perftest` run for every rail (GPU-NIC pair 0..7) on both nodes. Produce a heat-map of measured vs. ceiling. Any outlier rail is a finding; investigate.
- **AMD counterpart.** If you have an MI300X UBB pair available, redo the exercise with `rocm-bandwidth-test` and `perftest --use_rocm`. Produce a side-by-side NVIDIA / AMD acceptance report.
- **Nccl-tests follow-up.** Once the physical path is clean, run `nccl-tests all_reduce_perf` on the 16-GPU pair and compare busbw to the `perftest` ceiling. Close the loop with the Chapter 6 handoff script: "fabric is clean, if NCCL busbw is below *X* the next step is `ai-infra-performance`".

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-102/exercise-04/`:

- `README.md` — the one-page acceptance report.
- `preflight.md` — the five-item checklist with evidence (command output snippets).
- `measurements/` — raw tool output from `nvbandwidth`, `perftest ib_write_bw`, `perftest ib_write_lat`.
- `fixes.md` — any corrective actions taken, before/after state.
