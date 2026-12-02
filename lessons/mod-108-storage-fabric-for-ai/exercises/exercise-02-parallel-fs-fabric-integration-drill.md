# exercise-02: Parallel Filesystem Fabric-Integration Drill

**Estimated effort:** 3 hours

## Objective

For one chosen parallel filesystem — **Lustre**, **WEKA**, **VAST**, or **DAOS** (CephFS is out-of-scope here due to its immature AI-side story) — produce a **fabric-side integration document** for a 1024-GPU H100 pod. The document should be the thing you'd hand to a peer who is replicating the deployment, or defending it in a code-review-grade read.

End state: a per-vendor knob + validation table that could sit beside the vendor's deployment guide and provide the AI network engineer's side of the contract.

## Prerequisites

- Chapter `03-parallel-filesystems-on-the-fabric.md` (the vendor-by-vendor shape).
- Chapter `02-gpudirect-storage-end-to-end.md` for the GDS integration surface.
- Chapter `01-storage-fabric-position-and-contract.md` for TC1 and the ownership rings.
- Access to the chosen vendor's documentation (open-source in all four cases; Lustre doc, WEKA docs, VAST public docs, DAOS docs).
- Pick ONE vendor. Depth over breadth. (Second vendor is a stretch goal.)

## Problem statement

You are the AI network engineer for a 1024-GPU H100 pod with the following platform:

| Component | Model |
|---|---|
| GPU | 128 × DGX H100 (1024 GPUs) |
| Compute NIC | ConnectX-7 NDR 400 Gb/s × 8 per host |
| Compute fabric | Spectrum-4 SN5600 leaves + Spectrum-4 spines on RoCEv2 |
| Storage path | **Shared TC1 overlay on the same fabric** |
| Storage vendor | *Your pick: Lustre / WEKA / VAST / DAOS* |
| MTU | 9000 B |
| Target workload | Mixed: 2 × LLM pretrain (70B) + 1 × image vision (10B ResNet) |
| Peak TC1 budget | 50 GB/s pod (from Chapter 5 worksheet) |

Build and document the fabric-side integration for your chosen FS. Specifically the knobs the AI network engineer owns; cite (do not duplicate) what the storage-vendor side owns.

## Requirements

Deliver `exercise-02/<vendor>-fabric-integration.md` with the following seven sections.

### Section 1 — Vendor + transport identity

- Vendor product + version chosen. Minimum viable version (release date).
- Transport: LNET LND (`o2iblnd` / `kfilnd` / `ksocklnd`) for Lustre; WEKA RDMA mode; NFS-oRDMA for VAST; DAOS OFI provider (`verbs` / `cxi` / `sockets`).
- Fabric substrate: IB vs. RoCEv2.
- Why this transport for this pod? (One sentence of rationale.)

### Section 2 — Client-side knobs

- The Linux kernel module / user-space library loaded on the GPU host. Command to load.
- Per-client parameters relevant to AI:
  - **Lustre**: `osc.*.max_rpcs_in_flight`, `llite.*.max_read_ahead_mb`, `osc.*.max_dirty_mb`, LNET `peer_credits` / `concurrent_sends`.
  - **WEKA**: DPDK core count, `tc-class`, NIC-to-NUMA pinning.
  - **VAST**: `nconnect`, `rsize`/`wsize`, `vers`, `proto`, `port`.
  - **DAOS**: `libdaos` env vars, `DAOS_CTL_CACHE`, `DAOS_CSUM`, `DAOS_IO_BULK_LIMIT`.
- For each parameter: chosen value, one-sentence rationale, and the command / config to set it.

### Section 3 — Fabric-side (switch) knobs

- QoS class: PCP + DSCP + ETS weight + PFC on? (From Chapter 1 / Chapter 6.)
- TC1 WRED curve: `Kmin` / `Kmax` / `Pmax` at 400 Gb/s.
- Per-TC PFC watchdog thresholds.
- MTU verification (end-to-end, host → leaf → spine → leaf → host).
- For IB-substrate choices (Lustre `o2iblnd`, DAOS verbs on IB): OpenSM SL/VL mapping for the storage class.
- For RoCEv2 choices: RoCE GID index selection, lossless priority mapping.

Commit the switch config snippets for your chosen NOS (SONiC or Cumulus).

### Section 4 — Multi-NIC scale-out

For a DGX H100 with 8 compute+storage NICs per host:

- Which NIC(s) carry storage traffic? One, some, all?
- Routing / `nconnect` setup to spread across them.
- How does the client FS know about multiple NICs?
  - Lustre LNET: `--if ib0 --if ib1 ...`
  - WEKA: automatic DPDK multi-NIC
  - VAST: `nconnect=N` + multi-source routing
  - DAOS: `libdaos` + multi-provider libfabric
- NIC-to-GPU NUMA / PCIe affinity: how to confirm, how to enforce.

### Section 5 — GDS integration surface

- Which cuFile mode: `WekaFS` / `NFS` / `IBM Spectrum Scale` / vendor-specific?
- `gdscheck` expected lines for your choice.
- `/etc/cufile.json` keys relevant to this vendor (reference the full `cufile.json` from exercise-01 if possible).
- The vendor's GDS maturity: which filesystems + releases support GDS read, write, both.
- `cufile_stats` posix-fallback target for this vendor (should be < 1%).

### Section 6 — Observability + SLIs

Per-fabric counters the TC1 class demands:

- Per-port `pfc_tx[TC=1]` rate.
- Per-port `wred_marked[TC=1]` rate.
- Per-port `rx_prio1_discards`.
- Per-port `pfc_watchdog_storm_detected[TC=1]`.
- Per-host cuFile `gds_rd_bytes`, `posix_rd_bytes`, `io_errs`, `p99_lat_us`.
- Per-vendor: Lustre `/proc/fs/lustre/*/stats`; WEKA `weka stats`; VAST exports via `mountstats`; DAOS daos_metrics.

Alert thresholds for each counter.

### Section 7 — Validation protocol

Three tests to run before declaring the integration production-ready:

1. **Baseline BW** — `gdsio` or vendor benchmark; target BW vs. NIC line rate.
2. **Multi-rank scale test** — N ranks each reading simultaneously; target aggregate vs. per-rank.
3. **Slow-drain simulation** — fault-inject a slow storage server (or simulated backpressure); confirm TC1 PFC fires, TC1 watchdog does *not* trigger within tolerance, compute (TC3) traffic unaffected.

For each, document: setup, command, expected result, pass/fail criterion.

## Starter guidance

- **Pick the vendor you'll actually deploy.** The exercise reads a lot deeper on a vendor you have operational context for.
- **The order of the sections is from the client, out to the switch, back through the fabric, up to the SLIs.** Resist the urge to jump around.
- **Cite the vendor doc.** Every chosen value should have a doc reference. If a value is undocumented, mark with `<!-- needs-research: -->`; do not guess.
- **The WRED curve from `mod-107` Chapter 2** (150 KB / 1.5 MB / 5% at 400 Gb/s) is the baseline for TC1. Defend any deviation.
- **Section 7's slow-drain test is the hardest.** On a real pod it requires vendor cooperation. In a lab, you can approximate with `tc netem delay` or `ebtables` pause-generation. Document the approach you'd use in prod vs. the lab approximation.
- **Keep CephFS out.** It is not a production AI choice; the exercise is deliberately narrow.
- **Where the vendor has multiple options** (e.g. Lustre `o2iblnd` vs. `kfilnd`; DAOS `verbs` vs. `cxi`): defend the choice.

## Acceptance criteria

You pass if `exercise-02/<vendor>-fabric-integration.md` has **all** of:

- [ ] All seven sections present.
- [ ] A chosen vendor + transport named and defended in Section 1.
- [ ] Client knobs in Section 2 are listed with value + rationale + command.
- [ ] Switch knobs in Section 3 cite the WRED curve from `mod-107` Ch 2 as the reference and defend any deviation.
- [ ] Multi-NIC scale-out in Section 4 explains how 8-NIC fan-out happens for this vendor.
- [ ] GDS mode in Section 5 is identified and the `gdscheck` line is quoted.
- [ ] Section 6 lists at least five counters with alert thresholds.
- [ ] Section 7 includes a slow-drain validation protocol.
- [ ] Every chosen value either has a doc reference or a `<!-- needs-research: -->` marker.
- [ ] Total length 2,000–4,000 words.

## Stretch goals

- **Second vendor comparison.** Pick a second vendor and write a 1-page compare-and-contrast against your primary choice.
- **IB substrate.** Redo Section 3 for IB (Quantum-2 + OpenSM) instead of RoCE. What changes? Which values stay the same?
- **Multi-tenant isolation.** Add a Section 8: how would you isolate two tenants on the same TC1 class (VRF, VLAN, DSCP-sub-class, vendor-native tenant namespaces)? Pair with `mod-110`.
- **Incident playbook.** Pair this with `mod-112`: write the slow-drain incident playbook for your vendor + fabric.
- **Lustre LNET router design.** If you picked Lustre and the compute fabric is IB but the storage fabric is RoCE (or vice-versa), design the LNET router farm: count, placement, config.

## Submission format

Commit to your paired solutions repo as `mod-108/exercise-02/`:

- `<vendor>-fabric-integration.md` — the main deliverable.
- `switch-config/` — the switch config snippets for your NOS.
- `client-config/` — the mount / client-config files.
- `validation-plan.md` — Section 7 fleshed out as a runbook.
- `(optional) compare-vendors.md` — stretch goal.
