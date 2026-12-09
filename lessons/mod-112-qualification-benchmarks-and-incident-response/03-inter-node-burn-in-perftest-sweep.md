# Inter-Node Burn-In — `perftest` Sweep Across Message Size and QP Count

Tier 1 cleared the chassis. Tier 2 validates what sits between chassis: the HCA, the host-side RDMA stack, the leaf-side port, the cable, and the cross-fabric path between a pair of hosts on the same rail. The tool is `perftest`, the ubiquitous RDMA microbenchmark from the `linux-rdma` project. It is not glamorous and the output is text; it is also the most load-bearing diagnostic in the RDMA operator's toolbox. A pair of hosts that cannot sustain line rate under `perftest` will not sustain it under NCCL. This chapter is about running the sweep deterministically, reading the output, and attributing a failure to HCA / cable / leaf without guessing.

Primary references:

- Linux RDMA, *perftest* — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest). README, per-test man pages.
- NVIDIA, *MLNX_OFED Documentation* — index at [docs.nvidia.com/networking](https://docs.nvidia.com/networking/); current slug follows the `nvidia-mlnx-ofed-documentation-v<version>` pattern (e.g. `v24.10` LTS). Documents `rdma`, `mlxlink`, `show_gids`.
- NVIDIA, *ConnectX-7 / ConnectX-6 Dx product briefs* — [nvidia.com/en-us/networking/ethernet-adapters](https://www.nvidia.com/en-us/networking/ethernet-adapters/). Per-port line rate for 400G / 200G.
- InfiniBand Trade Association, *IBA Volume 1* — [infinibandta.org/ibta-specification](https://www.infinibandta.org/ibta-specification/). RDMA verbs, QP state machine, completion queue semantics.
- IBTA, *Annex A17: RoCEv2* — annex to the IBA Volume 1 specification (originally published with Release 1.2.1 in September 2014; carried forward in later releases). Describes RoCEv2's UDP/IP encapsulation and ECN-based congestion notification.

## What `perftest` actually tests

The `perftest` suite is a family of binaries that each exercise a single RDMA verb:

| Binary | Verb | What it measures |
|---|---|---|
| `ib_write_bw` | RDMA Write | One-sided WRITE throughput; initiator posts, target does not participate in completion. |
| `ib_read_bw` | RDMA Read | One-sided READ throughput; initiator posts RDMA_READ, HCA pulls from target memory. |
| `ib_send_bw` | SEND/RECV | Two-sided SEND throughput; initiator posts SEND, target must post RECV. |
| `ib_write_lat` | RDMA Write | One-sided WRITE half-round-trip latency. |
| `ib_read_lat` | RDMA Read | One-sided READ full-round-trip latency. |
| `ib_send_lat` | SEND/RECV | Two-sided SEND half-round-trip latency. |
| `ib_atomic_bw`, `ib_atomic_lat` | Atomics | Atomic operation throughput / latency; less commonly used in AI burn-in. |

Each binary runs as a client / server pair. Server starts first; client connects. They establish a QP (RC by default — Reliable Connected), exchange an application-level handshake over the socket (not over RDMA), and then drive the RDMA path for a fixed number of iterations or duration. The output is a table of (message size × bandwidth) rows or a single latency summary, depending on the binary.

Three invariants hold across the suite:

1. **Default connection type is RC (Reliable Connected).** This is what NCCL uses by default. Burn-in against RC; test `UD` (unreliable datagram) only if a specific workload requires it.
2. **Default MTU is the device's maximum.** On MLNX_OFED devices this is typically 4096; specify explicitly with `-m 4096` for reproducibility.
3. **Default operation is to use the first HCA / first port.** On multi-rail hosts this is almost never what you want; specify the device explicitly with `-d mlx5_X -i Y` (where X is the device number and Y is the port number).

## Where `perftest` sits in the burn-in — the sweep

The Tier 2 sweep has three nested axes:

- **Host pair** — one `perftest` run per host pair you want to characterise. For a pod of N hosts on R rails, a *complete* Tier 2 sweep is N × (N-1) / 2 host pairs × R rails, which is impractical past a few dozen hosts. The practical sweep is:
  - **Full matrix on a representative subset** — pick a sample (say, 4 host pairs per rail per leaf) and run the full matrix on them. Catches cabling and leaf-side issues.
  - **Pair-against-common-neighbour sweep** — for every host, run `perftest` against one chosen "neighbour" host per rail. Catches HCA / cable issues local to each host.
- **Message size** — sweep from small (4 B) to large (~8 MB). The expected shape: latency flat at small, bandwidth climbing with size, bandwidth plateauing near line rate for messages ≥ ~64 KB. A knee that is lower than expected is a path-MTU issue, a QP-count issue, or a congestion-control issue.
- **QP count** — sweep 1, 2, 4, 8, 16 QPs. One-QP line rate is the pure NIC/path number; higher-QP bandwidth is what NCCL will see under real multi-channel usage. QPs are specified with `-q <count>`.

### The canonical sweep invocation

```
# Server side, bound to HCA mlx5_3 port 1
ib_write_bw -d mlx5_3 -i 1 -s 65536 -q 4 -D 30 --report_gbits

# Client side, connecting to <server-ip>
ib_write_bw -d mlx5_3 -i 1 -s 65536 -q 4 -D 30 --report_gbits <server-ip>
```

Flags that matter:

- `-d mlx5_X` selects the device. On a multi-rail host, map each rail to its device via `rdma link` or `ibv_devices`.
- `-i Y` is the port; multi-port HCAs need this.
- `-s <size>` is the single message size. Alternatively `-a` runs an all-size sweep.
- `-q <count>` is the QP count.
- `-D <seconds>` is the duration; prefer this over `-n <iterations>` for reproducible soak.
- `-x <gid-index>` is mandatory on RoCE — select the GIDv2 entry for IPv4-over-RoCEv2 or the GIDv2 for IPv6; `show_gids` lists them. Default GID index may be wrong and produce silent connectivity loss.
- `--report_gbits` reports throughput in Gbps instead of MB/s. Keep the unit explicit; downstream parsing will thank you.
- `--out_json` (with optional `--out_json_file=<file>`; default filename `perftest_out.json`) writes machine-readable output.

A representative all-size sweep:

```
ib_write_bw -d mlx5_3 -i 1 -a -q 4 -D 10 --report_gbits <server-ip>
```

The `-a` mode walks every power-of-two size from 2 B to 8 MB, printing one line per size:

```
#bytes     #iterations    BW peak[Gb/sec]    BW average[Gb/sec]   MsgRate[Mpps]
2          5000           0.032              0.030                0.00
4          5000           0.063              0.061                0.00
8          5000           0.127              0.124                0.02
...
65536      1000           391.2              390.8                7.45
131072     500            392.1              391.9                3.73
...
8388608    8              392.3              392.3                0.06
```

### Message-size shape — what a clean curve looks like

For a ConnectX-7 at 400 Gbps nominal line rate, a healthy curve has two regimes:

- **Small messages (≤ 1 KB).** Bandwidth is tiny because latency dominates; message rate is high.
- **Large messages (≥ 64 KB).** Bandwidth asymptotes near line rate; message rate falls. At 8 MB with 4+ QPs on ConnectX-7 at 400G NDR, published and reported numbers converge on roughly 390 Gbps (near line rate), with precise values depending on firmware, OFED, and host configuration.

The **knee** is where the curve transitions, typically around 8–16 KB. A knee pushed to higher message sizes, or a plateau that is 20% below line rate, is diagnostic:

- Plateau below line rate → path congestion, PFC-pause-driven slowdown, path MTU wrong, or ECN misconfigured.
- Knee shifted right → small-message handling is slow (buffer thrashing, QP count too low, inefficient CPU-side posting).
- Oscillating bandwidth → PFC pauses are likely on RoCE or a VL-arbitration issue on IB.

## The read vs write vs send distinction

Why run all three? Different failure classes surface in different verbs.

- **`ib_write_bw`** — one-sided. The target does not do any application work. This is the "pure HCA DMA" test; a failure here is almost always NIC / path, not software.
- **`ib_read_bw`** — one-sided, initiator-driven *read*. Requires the target's HCA to walk the completion-queue-less read path; sensitive to PCIe-read performance on the target side. Numbers are typically a few percent below write.
- **`ib_send_bw`** — two-sided. Target must post RECVs and generate completions. Sensitive to QP-depth tuning, completion-queue behaviour, and target-side CPU interrupt handling. Numbers are often a touch below write. A write-vs-send delta larger than 5% is a signal: the target-side software path is the bottleneck.

A pod whose `ib_write_bw` and `ib_read_bw` are fine but whose `ib_send_bw` is markedly worse indicates a target-side software issue — kernel driver, completion-queue sizing, IRQ affinity. The split is diagnostic even before you dig deeper.

## The latency tests

Latency is measured separately. `ib_write_lat` and `ib_read_lat` produce a single summary table:

```
#bytes     #iterations    t_min[usec]    t_max[usec]    t_typical[usec]    t_avg[usec]    t_stdev[usec]    99% percentile[usec]    99.9% percentile[usec]
2          1000           0.98           2.10           1.02               1.05           0.09             1.30                      1.95
```

For burn-in, two numbers matter:

- **`t_typical`** (the median) at 2 B — the fabric's floor. For IB at 400G this is ~1.0 µs HCA-to-HCA on-the-wire plus a few hundred nanoseconds of software; for RoCE at 400G it is similar but switch hop latency adds ~250 ns per hop.
- **`99.9% percentile`** at 2 B — the tail. If `t_typical` is 1 µs and p99.9 is 20 µs, the fabric is bursty — a signal of PFC pauses, SM congestion-notification events, or interrupt coalescing problems.

Thresholds for latency are tighter and more cluster-specific than bandwidth thresholds. The vendor usually publishes a `t_typical` floor; the operator maintains a prior-pod baseline for `p99.9`.

## Multi-rail parallel sweeps

On an eight-GPU host with eight HCAs on four rails (two rails per leaf per standard DGX wiring), the Tier 2 sweep must be *parallelised across rails* — not sequentially — because:

- Running one rail at a time does not catch PCIe-bus contention that bites when eight HCAs post simultaneously.
- Running one rail at a time does not catch leaf-side ECMP collisions that depend on multiple concurrent flows.
- The operational reality that NCCL will exercise all rails at once is only measured by exercising all rails at once.

The canonical multi-rail burn-in runs eight `perftest` instances simultaneously, one per rail, per host:

```
# Host A, server side:
for rail in 0 1 2 3; do
  ib_write_bw -d mlx5_$((rail*2)) -i 1 -s 65536 -q 4 -D 30 -p $((10000+rail)) \
    --report_gbits > perftest-rail${rail}.log &
done
wait
```

Each rail gets its own TCP port and its own log file. The expected result: each rail reports the same per-rail number it would report in isolation, within a couple of percent. A drop when run in parallel vs when run alone is a PCIe-contention or leaf-side ECMP issue.

## HCA-side counters — reading alongside the bandwidth number

`perftest`'s output is the *outcome*. The *why* is in the HCA counters. Capture a counter snapshot before and after the sweep:

```
# Before
ethtool -S enp177s0f0np0 > counters-before.txt
cat /sys/class/infiniband/mlx5_3/ports/1/hw_counters/*  > hwc-before.txt
cat /sys/class/infiniband/mlx5_3/ports/1/counters/*     > ibc-before.txt

# ... run sweep ...

# After
ethtool -S enp177s0f0np0 > counters-after.txt
cat /sys/class/infiniband/mlx5_3/ports/1/hw_counters/*  > hwc-after.txt
cat /sys/class/infiniband/mlx5_3/ports/1/counters/*     > ibc-after.txt
```

The deltas you care about:

- `port_rcv_errors` — generic receive error; should be 0 delta over the run.
- `symbol_error_counter` — PHY layer symbol error; non-zero over a short run is a cable / optic concern.
- `local_link_integrity_errors` — correctable local link integrity events; a non-zero delta is a strong signal of a marginal physical link.
- `excessive_buffer_overrun_errors` — rare; flow control not keeping up. On RoCE this correlates with PFC pause delta.
- `np_cnp_sent`, `rp_cnp_handled` (RoCE) — congestion notification counters. Non-zero during `perftest` means the fabric was congested during the test; the bandwidth number is not a floor.
- `fc_max_sent_pause_duration`, `fc_max_received_pause_duration` (RoCE) — PFC pause duration counters on the host NIC. Non-zero during `perftest` is unambiguous: the fabric paused you.
- `rx_crc_errors` (Ethernet) — direct CRC error at the HCA.

A run that reports "line rate" but has non-zero `symbol_error_counter` or `local_link_integrity_errors` deltas is not a pass; it is a "the physical link is marginal and happened to avoid lost packets this time" result.

For RoCE you additionally want the switch-side counters from UFM / NetQ / gNMI on the port paired to that HCA during the same window. Chapter 9 of `mod-109` is the correlation protocol; here the lightweight version is "did any port on the path have non-zero PFC pause during the run?"

## The sweep matrix as a schema

The results schema for Tier 2:

```yaml
tier: 2
tool: perftest
version: 24.07.0
started: 2026-12-02T03:11:04Z
ended:   2026-12-02T03:58:12Z
runs:
  - host_a: dgx-001
    host_b: dgx-002
    rail: 0
    verb: write
    qp: 4
    duration_s: 30
    results:
      - { msg_bytes: 64,     bw_gbps:   1.8, msg_rate_mpps: 3.5 }
      - { msg_bytes: 1024,   bw_gbps:  28.4, msg_rate_mpps: 3.5 }
      - { msg_bytes: 65536,  bw_gbps: 390.1, msg_rate_mpps: 0.74 }
      - { msg_bytes: 8388608, bw_gbps: 392.3, msg_rate_mpps: 0.058 }
    counters_delta:
      symbol_error_counter: 0
      port_rcv_errors: 0
      local_link_integrity_errors: 0
      np_cnp_sent: 0
      pfc_rx_pause_duration_ns: 0
    verdict: pass
  - host_a: dgx-001
    host_b: dgx-003
    rail: 0
    verb: write
    qp: 4
    ...
```

The schema serves three purposes: machine-readable input for Chapter 6's gate script, archival for the sign-off packet, and a historical corpus for the prior-pod baseline. Keep it minimal, keep it strict, and keep counter deltas alongside the bandwidth numbers.

## Decision tree — what to do when a pair fails

```
pair fails ib_write_bw at 64 KB / 4 QP
    │
    ├── Did `ib_write_lat` at 2 B pass?
    │    ├── Yes → bandwidth-only regression; likely congestion or routing
    │    │    ├── Any port-side PFC pause or ECN mark during the run?
    │    │    │    ├── Yes → RoCE triage (Chapter 8)
    │    │    │    └── No  → QP / MTU / multi-rail contention; retry with -q 1 and see if line rate is reached
    │    └── No → latency floor exceeded; cable/optic/HCA
    │         ├── Non-zero `symbol_error_counter` or `local_link_integrity_errors`?
    │         │    ├── Yes → physical-layer fault; proceed to Chapter 9's cable-swap step
    │         │    └── No  → HCA tuning or firmware; check `mlxfwmanager` / driver version
    │         └── (also check `mlxlink` FEC uncorrectable counter)
    │
    └── Did running one rail alone pass at line rate?
         ├── Yes → multi-rail contention; PCIe root-complex or ECMP collision
         └── No  → per-link issue; proceed with the bad-link triage above
```

The tree is the operational flow. Chapter 6 formalises what "fail" means in the acceptance gate; Chapter 9 picks up the physical-layer triage.

## Soak at the inter-node layer

A pod's compute fabric must sustain its `perftest` line rate for *hours*, not thirty seconds. The inter-node soak:

- Per rail, one host pair per rail, run `ib_write_bw -D 14400` (four hours).
- Or, loop a 10-minute run 24 times and check for drift.

What you are looking for:

- **Bandwidth drift.** A drop of > 2% from the first 10 minutes to the last is a signal of thermal / firmware / optic drift.
- **Counter accumulation.** A non-trivial `symbol_error_counter` accumulation over four hours (single-digit errors is common and ignorable; triple-digit is a cable swap).
- **Latency tail drift.** p99.9 of `ib_write_lat` climbing hour-by-hour is a buffer-management or congestion-control problem that only shows up under sustained load.

Soak catches a class of faults that the short sweep physically cannot catch. Budget hours, not minutes.

## Common failure modes

- **Wrong GID index on RoCE.** `perftest` establishes the connection using the kernel defaults; on a multi-GID device the default may route over the wrong IP. `show_gids` lists the GIDs; pick GID index for GIDv2 / your tenant VLAN explicitly with `-x`. Symptom: connection succeeds but zero bandwidth.
- **Server / client HCA mismatch.** Server launched on `mlx5_0`, client specified `mlx5_3`. The connection establishes if any route exists, but the test is now across a different path than intended. Always specify `-d` on both sides.
- **Port 1 vs port 2.** Multi-port HCAs run `-i 1` or `-i 2`. Running on the wrong port misleads the diagnosis.
- **Firmware floor.** A fresh `perftest` build against new MLNX_OFED can expose a firmware floor that the previous build hid. Keep the `perftest` version pinned per protocol version.
- **Reading peak, not average.** `BW peak` is the maximum burst; `BW average` is the sustained number. Report both; gate on average.
- **Skipping multi-rail parallel.** The pod ships because single-rail sweeps passed; NCCL exercises all rails at once and the pod is slow. This is the most common Tier-2 escape.
- **Ignoring counter deltas.** "Line rate achieved" is not a pass if `symbol_error_counter` went up by 500 during the run. The physical link is marginal.

## Hand-back criteria specific to inter-node

Trigger a hand-back-to-vendor if, for any host:

- Any rail's single-pair `ib_write_bw` at 64 KB / 4 QP falls below 85% of vendor line-rate spec, repeatably across three re-runs.
- Non-zero `symbol_error_counter` or `local_link_integrity_errors` delta over a 30-second run, repeatably.
- `ib_write_lat` `t_typical` at 2 B exceeds vendor floor by more than 20%.
- Multi-rail parallel run drops any rail by > 10% vs isolation (indicates PCIe or ECMP problem; may or may not be host-side).

Chapter 6 catalogues the full hand-back format; Chapter 9 picks up the specific physical-layer diagnosis.

## Summary

- Tier 2 validates HCA + cable + leaf + path for a host pair under RDMA verbs; `perftest` is the tool.
- Run `ib_write_bw`, `ib_read_bw`, `ib_send_bw`, `ib_write_lat` — the four verbs catch different failure classes (write = raw path; read = target PCIe; send = target CPU; lat = physical floor).
- Sweep across message size (2 B to 8 MB) and QP count (1, 2, 4, 8, 16). The knee at ~8–16 KB and the plateau near line rate are the expected shape.
- Run multi-rail in parallel, not sequential. NCCL will exercise all rails together.
- Capture HCA and switch-side counters alongside the bandwidth number; non-zero `symbol_error_counter`, `local_link_integrity_errors`, PFC pause, or CNP events invalidate a nominal pass.
- Soak for hours; drift catches thermal / firmware faults the short sweep misses.
- Hand-back triggers are explicit: line-rate shortfall, physical-error counter non-zero, latency floor exceeded, multi-rail parallel regression.

Chapter 4 picks up the collective layer: `nccl-tests` across node counts, where the fabric-wide ECMP, routing, and rail-affinity signals surface for the first time.
