# exercise-02: OFED / rdma-core Qualification with perftest

**Estimated effort:** 3 hours

## Objective

Produce a **per-link qualification report** for an InfiniBand connection between two hosts. End state: a CSV of measured `ib_write_bw` / `ib_write_lat` / `ib_read_bw` numbers for every link under test, each measurement compared against its theoretical ceiling, plus a one-page writeup interpreting the results.

This is **the** foundational operational skill of the role. Everything in `mod-105` through `mod-112` depends on being able to say "the fabric between nodes X and Y is at *this* number against a *that* ceiling". You will do this on every cluster you qualify.

## Prerequisites

- Chapter `02-ib-data-plane-ofed-rdma-core-perftest.md`.
- Two hosts with IB HCAs (ConnectX-6+ recommended for 200 Gb/s+), cabled through at least one switch (or back-to-back), and running a known-good OFED / rdma-core matrix.
- `perftest` installed on both hosts — `apt install perftest` on upstream Ubuntu, bundled with DOCA-OFED otherwise.
- `nvidia_peermem` loaded if you want the GPUDirect portion (one GPU per host).
- `mlxlink`, `ibstat`, `ibv_devinfo`.
- *If you do not have hardware access*, simulate the exercise against vendor-published numbers — see "Simulation mode" below.

## Problem statement

You have been given two newly-cabled GPU nodes claimed to be "ready for qualification". Produce the evidence that the fabric between them is actually healthy at link-rate before any workload runs on them.

## Requirements

Build a qualification report with the following sections:

### 1. Pre-run context

Record and include in the report:

- `ibv_devinfo -v` on each host — HCA generation, firmware version, port state, LID, MTU, active rate.
- `ofed_info -s` on each host (empty if upstream rdma-core).
- `modinfo mlx5_core | grep version`.
- The output of `lspci -vvv` for the HCA, showing the negotiated PCIe gen × width.
- Confirm `nvidia_peermem` loaded on each host (`lsmod | grep nvidia_peermem`) if you intend GPUDirect.
- A diagram or short description of the physical path (host → HCA → cable → switch → cable → HCA → host).

### 2. The qualification run set

Run the following benchmarks between the two hosts. For each, record the full command and the full output.

**Host-memory baselines:**

| Test | Flags | Expected ceiling |
|---|---|---|
| `ib_write_bw` single-QP | `--size 4096 --duration 20 --qp 1 --report_gbits --mtu 4096` | 90-95 % of IB link rate |
| `ib_write_bw` large-msg | `--size 1048576 --duration 20 --qp 1 --report_gbits --mtu 4096` | 90-95 % of IB link rate |
| `ib_write_bw` multi-QP | `--size 4096 --duration 20 --qp 8 --report_gbits --mtu 4096` | Should equal or exceed single-QP |
| `ib_write_lat` | `--size 8 --iters 100000` | Low µs latency, HCA-pair-dependent |
| `ib_read_bw` | `--size 1048576 --duration 20 --report_gbits --mtu 4096` | 70-80 % of write-bw |

**GPUDirect runs (if nvidia_peermem loaded):**

| Test | Flags |
|---|---|
| `ib_write_bw --use_cuda` single-QP | `--use_cuda=0 --size 4096 --duration 20 --qp 1 --report_gbits --mtu 4096` |
| `ib_write_bw --use_cuda` large-msg | `--use_cuda=0 --size 1048576 --duration 20 --qp 1 --report_gbits --mtu 4096` |

### 3. The CSV

Produce a `qualification.csv` with columns:

```
timestamp, src_host, src_hca, src_port, dst_host, dst_hca, dst_port,
test_name, size_bytes, qp_count, mtu, bw_gbits_mean, bw_gbits_p99, lat_us_mean, lat_us_p99,
ceiling_gbits, pct_of_ceiling, notes
```

The CSV is the durable artefact you hand off to whoever maintains the pod's qualification baseline.

### 4. The interpretation

A 1-page writeup addressing each of:

- Did each test meet its ceiling (within ~5 % for bandwidth; within site norms for latency)?
- Was the GPUDirect number within 5 % of the host-memory number? If not, what did you find in `nvidia_peermem` / ACS / IOMMU state?
- Did the PCIe link negotiate at the expected generation × width? If not, what did `lspci -vvv` and `mlxlink` say?
- Is the HCA firmware version within the vendor matrix? If you can't find a matrix, cite what you referenced.
- Any warnings, oddities, or marginal metrics that deserve a watch-item.

### 5. (If a test underperformed) The triage

For *any* test that missed its ceiling by more than 10 %, drive a brief triage:

- `mlxlink -d <hca> --show_counters --show_eye --show_cable` on both ends.
- `perfquery -x <lid> <port>` before/after a traffic burst.
- `ibdiagpath -l <src_lid> -t <dst_lid>` to inspect the route.
- A short writeup: what did you measure, what did it indicate, what did you change, what did the retest show.

### Simulation mode (no hardware)

If no hardware is available, fabricate a *realistic* run book from the vendor documentation. Use NVIDIA's ConnectX-7 product brief for the expected NDR number. Compose an example `qualification.csv` with plausible measured values that are 1-3 % off ceiling. Document that it is simulated and cite your sources.

## Starter guidance

- Always open your `ib_write_bw` server before the client — `tcpdump` on the peer's `18515` if the control channel misbehaves.
- Pass `--mtu 4096` explicitly on every run. The perftest default of 1024 under-reports throughput and you'll waste 20 minutes "finding" a fabric problem that is just the flag.
- Use `--duration 20` rather than `--iters`; it's more meaningful for averaging across transient congestion.
- Take a `perfquery` snapshot *before* and *after* your run set. If any error counters ticked during the run, the fabric is not healthy even if bandwidth looked fine.
- Resist the urge to test every HCA pair in the cluster for this exercise — one pair, done properly, is better than 100 pairs sloppy. Multiply later.
- If you're on cloud GPU instances, check vendor-specific caveats — some providers virtualise the HCA and rate-limit perftest output per tenant.

## Acceptance criteria

You pass if your report has **all** of:

- [ ] The pre-run context section is complete — all tool outputs captured, PCIe negotiation confirmed, firmware versions recorded.
- [ ] Every test in the run set executed and recorded, with full stdout and raw numbers.
- [ ] The `qualification.csv` is populated with real (or convincingly simulated) rows and includes a `pct_of_ceiling` column calculated against the right denominator (link rate after FEC, not marketing rate — see lecture Chapter 1).
- [ ] The GPUDirect test, if run, is within 5 % of the host-memory test *or* an explicit explanation of the gap is in the writeup.
- [ ] The interpretation addresses every acceptance item (ceiling, GPUDirect, PCIe, firmware).
- [ ] If any test underperformed, the triage section traces the problem to at least one specific lower-layer tool (`mlxlink` / `perfquery` / `ibdiagpath`) with cited output.
- [ ] A reader who was not in the lab could, from your report, diagnose the link pair with reasonable confidence as "qualified" or "not qualified".

## Stretch goals

- **Multi-rail qualification.** Qualify all 8 rails of a GPU node pair, not just rail 0. Build the CSV with all 64 pair-wise rows (8 rails on each host, pairing rail-to-rail).
- **Pre-vs-post firmware bump.** Run the full suite, bump firmware (in a staging environment with blessing), re-run. Produce a diff showing which numbers changed and interpret.
- **PCIe-degradation induced failure.** Deliberately force the HCA's PCIe link down to Gen4 x8 via `setpci` or by moving to a different slot. Re-run the single-QP test; show the degradation and tie it to the expected ceiling at the lower PCIe rate.
- **GPUDirect ACS failure.** With permission, enable ACS on the PCIe switch between GPU and HCA (reversing the standard GPUDirect disablement). Observe the drop in `ib_write_bw --use_cuda`. Document the drop and how to recover.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-02/`:

- `report.md` — the writeup.
- `qualification.csv` — the data.
- `pre_run_context/` — `ibv_devinfo`, `ofed_info`, `lspci`, `modinfo` outputs, one per file.
- `test_outputs/` — raw stdout for each perftest run, one per file.
- `triage/` — if applicable, the mlxlink/perfquery/ibdiagpath outputs.
- `sources.md` — vendor documentation and version numbers you cited.
