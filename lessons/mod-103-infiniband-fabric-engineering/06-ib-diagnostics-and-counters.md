# Diagnosing InfiniBand at Fluency — ibdiagnet, PortCounters, mlxlink

An InfiniBand fabric has a unified diagnostic stack. Every tool is a thin wrapper over a well-defined IBTA primitive: SMPs for subnet management state, GMPs / PerfMgr for per-port counters, physical-layer registers for FEC and PAM4 health. There is no vendor-blackbox layer between you and the hardware the way there is on some Ethernet silicon.

That means IB fluency is less about memorising vendor commands and more about **reading the counter definitions once** (IBTA Volume 1 Chapter 16, PortCounters and PortRcvErrorDetails) and then driving them from whatever tool is convenient. This chapter walks the full diagnostic toolbox, maps each tool back to the underlying primitive, and gives you the triage flow for the common incident shapes.

## Motivation: the fabric can be partially broken

A fabric does not fail cleanly. The most expensive incidents are the ones where the fabric *mostly* works — collectives still complete, applications still run, SLOs mostly hold — but some fraction of flows is paying a 10x tail-latency tax. Diagnostic fluency is what separates "we have a healthy cluster" from "we have a cluster that passes `nccl-tests` because the test is forgiving".

Three habits:

1. **Scan first, drill down second.** A full fabric scan (`ibdiagnet`, `iblinkinfo`) takes under a minute and tells you if anything is obviously bad. Diving into `perfquery` on a single port before scanning is misspent time.
2. **Counters are stateful — read with `-r` (reset) or snapshot twice.** A counter at value 42 tells you nothing without knowing "42 over what period." Either reset it (which is destructive to anyone else watching) or read twice and diff.
3. **FEC errors are the earliest warning.** PAM4 links do not fail abruptly; they accumulate FEC-corrected errors for hours or days first. `mlxlink --show_counters` is the leading indicator.

## The full toolbox, categorised

| Tool | Layer | What it tells you |
|---|---|---|
| `ibstat` | Any | Local HCA port state, LID, pKey table, MTU, link rate |
| `ibv_devinfo` | Verbs | Same but via verbs API; includes firmware version |
| `ibhosts` | Subnet | List of HCA ports the SM knows about |
| `ibswitches` | Subnet | List of switches the SM knows about |
| `ibnetdiscover` | Subnet | Full topology dump — every link, every port |
| `iblinkinfo` | Link | Per-inter-switch link rate, state, width |
| `ibdiagnet` | Everything | Full fabric scan — runs most of the above, aggregates, grades |
| `perfquery` | Link + transport | Per-port PortCounters (16-bit) and PortCountersExtended (64-bit) |
| `mlxlink` | Physical | PAM4 BER, FEC histograms, eye-opening metrics, link-training state |
| `mst` / `mst status` | HCA | PCIe device enumeration for Mellanox tooling |
| `flint` | HCA | Firmware inspection, image install, factory reset |
| `mlxconfig` | HCA | Non-volatile HCA configuration (IB vs. Eth mode, SR-IOV, etc.) |
| `smpquery` | Subnet mgmt | Raw SMP query — pkey table, port info, lid info |
| `saquery` | Subnet admin | Path record, node record, service record queries |
| `sminfo` | Subnet mgmt | Who is master SM, sweep state |
| `ibtracert` | Subnet | Route trace from a src LID to a dst LID |
| `rdma link` / `rdma statistic` | Verbs | Linux rdma-netlink interface to port state and counters |

The *rdma-core* set (`ibstat`, `ibv_devinfo`, `rdma link`) is upstream; the diagnostic suite (`ibdiagnet`, `perfquery`, `ibhosts`, `ibswitches`, `smpquery`, `saquery`) is upstream as `infiniband-diags`; the `mlx*` tooling (`mlxlink`, `mst`, `flint`, `mlxconfig`) ships with DOCA-OFED / MFT (Mellanox Firmware Tools).

## The 90-second fabric scan

The canonical first-move when you get paged to "the fabric looks funny":

```bash
# 1. Confirm the subnet manager is alive and master.
sminfo

# 2. How many HCAs and switches does the SM see? Compare with expected.
ibhosts | wc -l
ibswitches | wc -l

# 3. What is the state of every inter-switch link? Pipe through grep for anomalies.
iblinkinfo | grep -v "Active"      # any line not "Active" is suspect

# 4. Run the big fabric health check.
sudo ibdiagnet                     # prints to /var/tmp/ibdiagnet2.db_csv, stdout summary

# 5. Local HCA scan on the node you logged into.
ibstat
```

Expected outputs for a healthy fabric of N nodes and S switches:

- `sminfo` prints one master, state `MASTER`.
- `ibhosts` has N × (HCA ports per node) entries.
- `ibswitches` has S entries.
- `iblinkinfo` shows every ISL as `Active / LinkUp` at the expected rate (e.g., `400 Gb/sec (4X NDR)`).
- `ibdiagnet` prints a short summary; non-zero in any of the *error* categories warrants digging.

## PortCounters — the heart of the matter

Every IB port maintains a set of 16-bit counters defined in IBTA Volume 1 Chapter 16. These are the atoms of fabric observability. Read via `perfquery` or SNMP-style scrape.

### The 10 counters you must know

| Counter | What it means | When it ticks |
|---|---|---|
| `PortRcvErrors` | Packets received with invalid framing / content. | Marginal link, bad cable, PAM4 marginality past FEC. **Leading indicator.** |
| `SymbolErrors` | Lane-level symbol decoding errors. | Cable, SFP, serdes. Pre-FEC indicator. |
| `LinkDownedCounter` | Count of port transitions from Active to Down. | Link flaps. Hard failures. |
| `LinkRecovers` | Internal link-level recoveries. | Marginal link that keeps renegotiating. |
| `LinkIntegrityErrors` | Errors that violated link-layer integrity. | Severe cabling problem. |
| `ExcessiveBufferOverruns` | Buffer overrun events. | Credit configuration problem; back-pressure failure. |
| `PortRcvRemotePhysicalErrors` | Remote side signaled a phy error. | Problem on the *other end* of the link. |
| `PortRcvSwitchRelayErrors` | Switch dropped a packet due to relay-level error. | Routing anomaly, MTU mismatch. |
| `PortXmitDiscards` | Packets dropped at egress (buffer full, timeout, or SL/VL arbitration). | Congestion, bad QoS config. |
| `PortRcvDiscards` | Packets dropped at ingress (pKey mismatch, routing table miss). | **pKey enforcement**, routing table out of date. Chapter 5 cause. |

Primary reference: [IBTA spec, Volume 1, Chapter 16: Subnet Management for Performance](https://www.infinibandta.org/ibta-specifications-download/) and the `perfquery(8)` man page.

### Reading counters, properly

```bash
# Simple: current counter values on a port
perfquery <lid_or_guid> <port_number>

# Extended counters (64-bit, non-wrapping over a reasonable window)
perfquery -x <lid> <port>

# Reset all counters on this port after reading (destructive — tell other operators)
perfquery -R <lid> <port>

# Only print selected counters
perfquery -A 1 -c <lid> <port>
```

A real-world recipe — take two snapshots 60 seconds apart to measure the rate:

```bash
perfquery -x <lid> <port> > /tmp/snap1
sleep 60
perfquery -x <lid> <port> > /tmp/snap2
diff /tmp/snap1 /tmp/snap2
```

Thresholds you can apply:

- `PortRcvErrors` or `SymbolErrors` rising at >10 per 60 s → likely marginal cable; schedule replacement.
- `LinkDownedCounter` non-zero on any port in 24 h → investigate immediately.
- `PortRcvSwitchRelayErrors` non-zero → routing problem or MTU mismatch; check SM state.
- `PortRcvDiscards` rising → pKey enforcement dropping traffic, or stale LFT. Cross-check with `ibtracert` from the source.
- `PortXmitDiscards` on a heavily-loaded ISL → genuine congestion or VL arbitration misconfiguration.

### PerfMgr — the automated scraper

OpenSM ships with PerfMgr, a background component that polls PortCounters across the subnet on a configurable interval and writes to a database. UFM's telemetry stack does the same with higher sampling rate and correlation. The tool you *actually* use in production is whichever your observability team has wired to Prometheus / your TSDB (`mod-109` is the full picture).

Enable PerfMgr in `opensm.conf`:

```ini
perfmgr                  TRUE
perfmgr_sweep_time_s     10
event_db_dump_file       /var/log/perfmgr-events.csv
```

Then plot the counters over time. A ticking counter on *one* port stands out instantly; chasing the same counter port-by-port with `perfquery` is a fool's errand.

## `ibdiagnet` — the fabric-wide health report

`ibdiagnet` runs the subnet-manager topology discovery and a battery of health checks in one pass. It is the single most important diagnostic command you own.

```bash
sudo ibdiagnet \
    --get_cable_info \
    --pc \
    --pm_pause_time 15 \
    --pm_per_port
```

What it does:

- Discovers the full topology (equivalent to `ibnetdiscover`).
- Grabs PortCounters on every port, snapshots, waits 15 s, re-snapshots.
- Reports the delta per port; flags ports with any non-zero error counter.
- Fetches cable info (SFP/QSFP DDMI — temp, RX power per lane, vendor, part number).
- Writes a full report to `/var/tmp/ibdiagnet2.db_csv` with per-port and per-link detail.

Output grading (abbreviated):

```
---------------------------------------------
Summary:
...
-I- Links
-I-   LinkWidth not Active:            0
-I-   LinkSpeed not Active:            0
-W-   PortErrors not 0:                3  <--- investigate
-I-   LinkDownedCounter not 0:         0
...
```

Any `-W-` or `-E-` line is a port worth investigating. The `/var/tmp/ibdiagnet2.db_csv` is a spreadsheet of port state; grep it for the flagged ports and compare against the topology to understand which GPU / which switch is involved.

The sister command, `ibdiagpath`, drills into a specific source-destination pair:

```bash
sudo ibdiagpath -l <src_lid> -t <dst_lid>
```

That walks the path and reports counters on each hop — exactly the triage path for "node A can't talk to node B".

## `mlxlink` — the physical layer

PAM4 is loss-sensitive. Before a NDR/XDR link dies, it degrades. `mlxlink` is the tool that reads the HCA's or switch port's physical-layer registers and tells you how much headroom is left.

```bash
sudo mlxlink -d mlx5_0 --show_counters --show_eye --show_cable
```

Three outputs to notice:

1. **`show_counters`** — per-lane FEC-corrected and FEC-uncorrected error counts. Corrected errors are "silent FEC did its job" — low counts are normal, but a lane trending up over days is a bad lane. Uncorrected errors turn into `PortRcvErrors`.

2. **`show_eye`** — eye-opening metric per lane. Healthy NDR links have eye heights measured in millivolts. Shrinking eye heights predict link failure.

3. **`show_cable`** — the cable's DDMI (Digital Diagnostic Monitoring Interface): temp, TX / RX power per lane, vendor, part number, and the failure count from the cable firmware itself. A cable that has recorded internal errors is often your culprit.

A canonical "is this cable going bad?" check:

```bash
# On both ends of the suspect link
sudo mlxlink -d mlx5_0 --show_counters --show_eye --show_cable > /tmp/mlxlink.before
# Run some traffic through the link
ib_write_bw --duration 60 ...
sudo mlxlink -d mlx5_0 --show_counters --show_eye --show_cable > /tmp/mlxlink.after
diff /tmp/mlxlink.before /tmp/mlxlink.after
```

If FEC-corrected errors grew during traffic, the cable is marginal. Replace before it fails.

Switch-side `mlxlink` is the same conceptual command invoked from the switch CLI (NVIDIA ONYX or Cumulus Linux).

## HCA state tools — `mst`, `flint`, `mlxconfig`

Three tools you use once per cluster, or once per incident involving an HCA:

### `mst` — enumerate Mellanox devices

```bash
sudo mst start                 # start the mst kernel module
sudo mst status                # list detected HCAs + their mst device nodes
```

`mst` creates `/dev/mst/*` nodes that `flint` and `mlxconfig` use. If `mst status` does not show your HCA, nothing downstream will work — the kernel is not seeing the card.

### `flint` — firmware inspection and install

```bash
sudo flint -d /dev/mst/mt4125_pciconf0 query     # current firmware version
sudo flint -d /dev/mst/mt4125_pciconf0 verify    # validate firmware signature
sudo flint -d /dev/mst/mt4125_pciconf0 -i fw.bin burn   # install new firmware
```

Firmware update is a planned maintenance operation, never done ad-hoc during triage — the burn takes a minute and a half, then the HCA needs a PCIe reset or a host reboot. Pin the firmware version to your vendor matrix (Chapter 2) and only bump it with change control.

### `mlxconfig` — non-volatile HCA configuration

```bash
sudo mlxconfig -d /dev/mst/mt4125_pciconf0 query
sudo mlxconfig -d /dev/mst/mt4125_pciconf0 set LINK_TYPE_P1=IB
sudo mlxconfig -d /dev/mst/mt4125_pciconf0 set SRIOV_EN=1 NUM_OF_VFS=8
```

Key knobs (per NVIDIA docs — see `resources.md`):

- `LINK_TYPE_P1 / _P2` — port mode: `IB`, `ETH`, `AUTO` (default).
- `SRIOV_EN`, `NUM_OF_VFS` — SR-IOV configuration for Kubernetes / tenant isolation (`mod-110`).
- `PCI_ATOMIC_MODE_CAS_CNT_ONLY_ENABLE` — PCIe atomic support configuration.
- `NUM_PF_MSIX_VALID` — interrupt vector limits.

Any mlxconfig change requires a PCIe-level reset (`mlxfwreset` or a host reboot) to take effect. Document changes in your fabric runbook.

## A canonical triage flow

Scenario: training job on nodes 42-57 is reporting NCCL timeouts and the oncall has paged you.

### Step 1 — fabric scan

```bash
sminfo; ibhosts | wc -l; ibswitches | wc -l
iblinkinfo | grep -v Active
```

If any ISL is down, you have a topology problem — find the specific link, run `mlxlink` on both ends, consider failover state.

### Step 2 — focused `ibdiagnet`

```bash
sudo ibdiagnet --pc --pm_pause_time 30 --pm_per_port
grep -E "PortErrors|PortRcvDiscards|PortXmitDiscards" /var/tmp/ibdiagnet2.pm > /tmp/errors.txt
```

Which ports are hot? Correlate port LIDs back to nodes via `ibnetdiscover` or your CMDB.

### Step 3 — path trace between a reporting node pair

Pick two of the affected nodes; get their LIDs; `ibtracert` or `ibdiagpath`:

```bash
sudo ibdiagpath -l <node42_lid> -t <node57_lid>
```

Does it show a clean path? Any errors on intermediate switches?

### Step 4 — verbs-level check on one node

```bash
# On node 42
ibstat
rdma link show
ib_write_bw --duration 10 --qp 1 <node43_ip>    # pair with a healthy neighbour
```

If verbs works, the fabric is at least partially functional for that node — the scope is narrower than "whole pod down".

### Step 5 — Physical layer on the suspect link

```bash
# On both ends
sudo mlxlink -d mlx5_0 --show_counters --show_eye --show_cable
```

If FEC errors or shrinking eyes — tag the cable for replacement, failover traffic around the link.

### Step 6 — write the handoff to SRE (Chapter 7)

Specific: "Scan shows 3 ports with elevated PortRcvErrors on switch QM97xx-14-rack-3; `mlxlink` confirms FEC-corrected errors trending up on cable LC12 between switches rack-3 ToR and rack-3 spine; I've instructed UFM to isolate the cable, routes will fail over in <15 s. Monitoring the affected jobs for ongoing fault; can retire the cable in next maintenance window."

## Counter-level deep dives for specific symptoms

### "NCCL timeouts, no visible link errors"

Likely cause: `PortRcvDiscards` ticking on a switch port due to pKey mismatch after a partition change. The fabric is up; traffic is being silently dropped.

Confirm with `perfquery -x` on the suspect switch's port. If `PortRcvDiscards` is rising and `SymbolErrors` / `PortRcvErrors` are flat, pKey/SL configuration is the cause. Re-check `partitions.conf` and re-HUP the SM.

### "AllReduce latency doubled overnight"

Likely cause: a cable degraded, SM re-routed, new path is longer and crosses a congested spine.

Confirm by comparing `ibnetdiscover` output with yesterday's. Diff reveals topology changes (ports that flipped state). Match to recent `LinkDownedCounter` increments to find the cause.

### "Node reports `IBV_WC_RETRY_EXC_ERR`"

Likely cause: the retry counter exhausted because the far side is unreachable, down, or the link is intermittently losing packets.

Confirm by `ibtracert` from the reporting node to the destination QP's HCA; `mlxlink` on every hop; `perfquery -x` for `PortRcvErrors` ticking during traffic.

### "A new rack came online; some ports are `INIT` not `ACTIVE`"

Likely cause: the SM has not reached them. Either the physical ISL between new rack and existing fabric is down (check `iblinkinfo`), or the new GPU nodes are not in `partitions.conf` under any pKey.

## Boundary with `mod-109`

- **Here (`mod-103`).** The commands — ad-hoc diagnostic fluency. Reading counters by hand, interpreting mlxlink output, running ibdiagnet.
- **`mod-109`.** The *catalogue* of fabric SLIs — which counters feed Prometheus, what thresholds alert, what the SLO looks like for fabric availability. Automated, not ad-hoc.

In an incident you reach for the Chapter 6 commands. In building the alerting system, you reach for `mod-109`.

## Summary

- Memorise the toolbox: `ibstat`, `ibhosts`, `ibswitches`, `iblinkinfo`, `ibdiagnet`, `perfquery`, `mlxlink`, `mst`, `flint`, `mlxconfig`, `smpquery`, `saquery`, `sminfo`, `ibtracert`.
- **PortCounters** is the heart of the fabric observability story. Ten counters cover 95 % of incidents. **Snapshot twice and diff**; raw values without a time window are noise.
- **`ibdiagnet`** is the 60-second fabric scan. Run it first.
- **`mlxlink` + FEC counters** are the leading indicators for PAM4 link degradation. They warn hours before a `LinkDowned`.
- **Firmware and HCA config** (`mst`, `flint`, `mlxconfig`) are pinned to the vendor matrix; never touched during incident response.
- Follow the canonical triage order: **fabric scan → ibdiagnet → path trace → verbs check → physical layer → write handoff**. The sequence matters.
- Chapter 7 writes the handoff to SRE explicitly — the sentence you say when triage is done and ownership of the resolution goes somewhere else.
