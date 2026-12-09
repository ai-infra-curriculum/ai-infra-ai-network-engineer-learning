# The Acceptance Gate — Thresholds, Straggler-ID, Link Qualification, Hand-Back

The burn-in protocol produces numbers. The acceptance gate is what turns the numbers into a decision. "Does this pod ship?" has to be answerable by a script reading a results file; the decision cannot depend on a reviewer's gut or an operator's memory of what "good enough" looked like last pod. This chapter is the gate design: how to author pass / fail thresholds, how to run the straggler-identification pass that catches the one slow host the fleet-average hides, how to drive link-level qualification (BER, symbol errors, retrain count) on top of the benchmark numbers, and how to compose the hand-back packet when the pod ships short of spec.

The gate itself is small — a few hundred lines of code and a YAML threshold file. The discipline is in treating it as production code: version-controlled, reviewed, and tested with synthesised inputs before it meets a real pod.

Primary references:

- NVIDIA, *ConnectX / Quantum / Spectrum data sheets and firmware release notes* — the authoritative source for per-port BER, FEC, and retrain-event expectations for the specific adapter, switch, and firmware under qualification. Indexed under [nvidia.com/en-us/networking](https://www.nvidia.com/en-us/networking/) and [docs.nvidia.com/networking](https://docs.nvidia.com/networking/).
- IEEE 802.3bs / 802.3cd / 802.3ck — 200G / 400G / 800G Ethernet FEC specifications. [standards.ieee.org/standard/802_3cd-2018](https://standards.ieee.org/standard/802_3cd-2018.html) and sibling standards.
- InfiniBand Trade Association, *IBA Volume 2 — Physical Specifications* (latest release 2.0, published 2025; preceded by Volume 2 Release 1.5 which carried the XDR physical specs) — IBA FEC and BER requirements. [infinibandta.org/ibta-specification](https://www.infinibandta.org/ibta-specification/).
- NVIDIA, *mlxlink* documentation — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/). The HCA tool that reads per-port physical-layer counters including FEC.
- `linux-rdma/infiniband-diags`, *ibportstate*, *perfquery* — [github.com/linux-rdma/infiniband-diags](https://github.com/linux-rdma/infiniband-diags). Port state and performance counters on IB.
- RFC 2544, *Benchmarking Methodology for Network Interconnect Devices* — [datatracker.ietf.org/doc/rfc2544](https://datatracker.ietf.org/doc/html/rfc2544). Older but canonical on measurement discipline.

## The gate as a function

Formally, the acceptance gate is a function:

```
gate: results.yaml, thresholds.yaml → {pass, fail_handback, fail_investigate}
```

- **Inputs** — the machine-readable results files from Tiers 1–4 (Chapters 2–5), and a thresholds file (per-platform, versioned).
- **Outputs** — a verdict, a list of failing hosts (if any), the proximate fault class, the recommended action (ship / hand-back / investigate).

A gate that cannot be run offline against a results tarball is a gate that will have bugs that surface when the pod is live. The first implementation goal is: `cluster-gate --results pod-east-07.yaml --thresholds nd-h100-1.yaml` runs in seconds and emits a JSON verdict.

## Thresholds — where they come from and how they are structured

Thresholds come from three sources, in strict priority order:

1. **Vendor spec for the exact hardware**, as cited in the vendor's acceptance report delivered with the pod.
2. **The operator's prior-pod baseline** — the historical distribution across all pods of the same hardware generation your org has accepted.
3. **Published public reference** — MLPerf reference numbers, HPL / HPL-MxP / HPCG results list, vendor whitepapers.

The thresholds file encodes them per tier and per test:

```yaml
# thresholds/nd-h100-1.yaml
platform: NVIDIA H100 HGX 8-GPU
version: 1.3
source_vendor_report: docs/vendor-acceptance-h100-hgx-r1.3.pdf
source_prior_baselines: baselines/h100-hgx/

tier1_intra_node:
  nvbandwidth:
    device_to_device_memcpy_write_sm:
      min_gbps_per_pair: 620     # vendor floor; theoretical ~900
      regression_pct_vs_baseline: 5
    all_to_all_write_ce:
      min_gbps_per_pair: 180     # dropped in 4x1 pattern, flagged as NVSwitch fault
  p2p_latency:
    max_us_p2p_enabled: 2.4      # vendor floor 2.0, 20% headroom

tier2_inter_node:
  perftest:
    ib_write_bw:
      msg_size_bytes: 65536
      qp_count: 4
      min_gbps: 350              # 87.5% of 400G line rate
      max_latency_us_t_typ: 1.3
    counter_deltas_max:
      symbol_error_counter: 0
      local_link_integrity_errors: 0
      excessive_buffer_overrun_errors: 0

tier3_collective:
  nccl_tests:
    all_reduce_perf:
      msg_size_bytes: 1073741824
      node_counts:
        - { nodes: 32,  min_busbw_gbps: 175 }
        - { nodes: 128, min_busbw_gbps: 165 }
      max_wrong_count: 0
    send_recv_perf:
      msg_size_bytes: 268435456
      node_counts:
        - { nodes: 128, min_busbw_gbps: 85 }

tier4_end_to_end:
  hpl:
    min_efficiency_pct: 80
  hpl_mxp:
    min_fraction_of_vendor_claim: 0.85
  hpcg:
    min_gflops_per_gpu: 0.22
  mlperf_training:
    round: 4.0
    model: gpt3-175b
    max_first_epoch_ratio: 1.10

link_level:
  ber_max: 1.0e-12               # IEEE 802.3bs FEC spec equivalent for 400G
  symbol_errors_per_hour_max: 1
  retrain_events_per_day_max: 1
  fec_uncorrectable_blocks_max: 0

soak:
  tier1_min_minutes: 120
  tier2_min_minutes: 240
  tier3_min_hours: 8
  tier4_min_hours: 24
  max_busbw_drift_pct: 2
  max_latency_tail_drift_pct_p999: 10
```

Three design choices in the schema:

- **Every threshold has a cited source.** The `source_vendor_report` and `source_prior_baselines` fields are mandatory. Any threshold without a source is a threshold a reviewer cannot defend.
- **Thresholds are platform-pinned.** Different platform (H100 vs B200, HGX vs NVL72) means a different file. No "universal" thresholds.
- **Thresholds are versioned.** Every change (new pod reveals a tighter floor; vendor publishes an updated spec; soak catches a drift pattern) is a version bump with a changelog. The current version is pinned per burn-in run.

### Three threshold types — hard, soft, drift

The gate reads three threshold types:

- **Hard thresholds.** Below this → fail. "`ib_write_bw` at 65K / 4 QP below 350 Gbps → hand-back the host." These come from vendor floors.
- **Soft thresholds.** Below this → investigate before accepting. "`busbw` at 128 nodes below 170 GB/s but above 160 → investigate, probably straggler." These come from prior-pod baselines.
- **Drift thresholds.** During soak, a result moves too much over time → investigate. "AllReduce busbw dropped 5% between hour 1 and hour 8 → thermal or firmware drift."

Each threshold must be explicit about which type it is. The gate's verdict logic is deliberately layered: hard fail short-circuits; soft fail accumulates and is reviewed; drift fail is a separate soak output.

## The straggler-identification pass

A fleet-average burn-in result hides stragglers. The 32-node AllReduce busbw was 180 GB/s instead of 185 GB/s — borderline. Was it fleet-wide 2.5% degradation, or was it 95% of the fleet at full speed plus one host at 50%? The two answers imply radically different remediations.

The straggler-ID pass runs after every Tier 3 collective:

1. **Enable per-rank timing** — `NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=COLL` or the NCCL profiler plugin (Chapter 4).
2. **Compute per-rank latency distribution** for each (collective, size, node-count) corner.
3. **Compute the median and p99 across all ranks.**
4. **Flag any rank whose median collective latency exceeds the fleet median by a configurable factor** — typically 1.3× to 1.5×.
5. **Map flagged ranks to hosts.** A rank is one GPU; a host has 8 GPUs; a slow host usually produces 1–8 flagged ranks, not a random distribution.
6. **Run the isolation test** — re-run the Tier 3 sweep *excluding* the flagged host. If the fleet median returns to baseline, the host is confirmed as a straggler.

Formalised in the gate:

```
for host in flagged_hosts:
    baseline = tier3_result.fleet_median()
    isolated = re-run tier3 sweep excluding host
    if isolated.fleet_median() > baseline * 1.05:
        confirmed_straggler.append(host)
    else:
        soft_fail_investigate.append(host)
```

A confirmed straggler goes to the hand-back queue. An unconfirmed straggler is a sign of a transient — a management-plane event, a scheduling collision — and gets re-run.

### What a straggler looks like in per-rank timing

Per-rank timing from `NCCL_DEBUG=INFO`, filtered to the step boundary:

```
Rank  mean_ms  p99_ms  status
0      9.21     11.3   normal
1      9.19     11.2   normal
...
172    9.22     11.4   normal
173   14.8     18.9    SLOW  ← 1.6× fleet median
174   14.7     18.7    SLOW
175   14.9     19.1    SLOW
176   14.8     18.8    SLOW
177   14.9     19.0    SLOW
178   14.8     18.9    SLOW
179   14.9     19.2    SLOW
180   14.8     19.0    SLOW  ← 8 slow ranks = host dgx-022's 8 GPUs
181    9.20    11.3    normal
...
```

Eight contiguous flagged ranks on the same host is a near-certain host-level issue. One scattered flagged rank across the fleet is likely a chip-level or NVLink-level issue on one GPU.

## Link-level qualification — BER, symbol errors, retrain

Burn-in's bandwidth and latency numbers are *consequences* of link health; link-level counters measure the health itself. A pod with nominal bandwidth today but 10× the expected FEC uncorrectable block rate will degrade next quarter. The link-level qualification pass is a mandatory gate; it runs in parallel with Tier 2 and Tier 3, and it reads counters directly from the HCA and the switch.

### The counter catalogue

Per-port, per-rail, per-HCA, over the burn-in run:

| Counter | What it is | Threshold |
|---|---|---|
| Bit error rate (BER) | Error rate post-FEC | ≤ 1e-12 for 400G Ethernet; 1e-15 effective-BER-after-FEC is the target end-to-end on NVIDIA HDR/NDR InfiniBand systems. |
| `symbol_error_counter` | Pre-FEC symbol errors | Several per hour acceptable on a healthy optic; dozens is a cable-swap signal. |
| `local_link_integrity_errors` | LLI events (IB) | Zero; non-zero delta over a short run = marginal link. |
| `fec_uncorrectable_block_counter` | FEC blocks the decoder could not recover | Must be 0 over the burn-in run; any non-zero → packet loss has occurred. |
| `fec_correctable_block_counter` | FEC blocks that FEC fixed | Non-zero is normal; rising rate is a degradation signal. |
| Link retrain events / flap events | Count of times the port renegotiated | Zero over burn-in run; one retrain = investigate; multiple = hand-back. |
| `phy_received_bits` / `phy_corrected_bits` | Raw physical bits sent / corrected | Ratio produces the effective BER. |

### Reading the counters — tools

On NVIDIA / Mellanox HCAs:

```
# FEC and physical counters for HCA mlx5_3 port 1
mlxlink -d /dev/mst/mt4125_pciconf0.1 --rx_fec_histogram
mlxlink -d /dev/mst/mt4125_pciconf0.1 -c
```

`mlxlink` reports per-lane physical signal integrity, the FEC histogram, and the error counters. The FEC histogram is the richest diagnostic — it shows the distribution of FEC errors per codeword. A healthy link has a sharp peak at 0–2 errors per codeword; a marginal link has a heavy tail into higher error counts.

On the switch side, counters come from UFM (IB) or NetQ / gNMI (RoCE):

```
# gNMI subscription for FEC counters on a Spectrum switch
gnmic -a switch-leaf-rail3-07:57400 subscribe \
  --path "/interfaces/interface[name=Ethernet17]/state/counters/fec-uncorrectable-blocks"
```

The burn-in captures these counters at:

1. Time T0 — pod power-on, after link-up, before any traffic.
2. Time T1 — end of Tier 2 sweep.
3. Time T2 — end of Tier 3 sweep.
4. Time T3 — end of Tier 3 soak.
5. Time T4 — end of 24-hour end-to-end soak.

A port whose counters rose during Tier 2 but then stabilised: the Tier 2 load pushed it; now it is quiescent. A port whose counters keep rising across T1 → T2 → T3 → T4: the port is degrading, not just under-sized. Hand-back.

### The link-level sign-off

A port passes link qualification if, over the burn-in window:

- FEC uncorrectable blocks = 0.
- FEC correctable blocks rate ≤ vendor spec for the optic.
- Symbol errors ≤ threshold per hour.
- Link retrain events ≤ 1 over the full burn-in.
- Lane-level signal eye opening (reported by `mlxlink -e`, which prints the per-lane eye-opening height/phase values; add `--port_type PCIE` to read the PCIe side) above threshold on every lane.

A port that fails link qualification but passes the Tier 2 bandwidth test is a near-future failure. Hand-back criteria include link-level failures even if bandwidth and collective tiers passed.

## The hand-back-to-vendor packet

When the gate emits `fail_handback`, it produces a packet the vendor's support team can use without a round-trip for more data. The packet template:

```
Pod ID:                    pod-east-07
Vendor acceptance report:  <ref>
Burn-in protocol version:  2026-11-01
Burn-in result file:       s3://burnin/pod-east-07/results.yaml
Link-level counter files:  s3://burnin/pod-east-07/link-counters/

Failing hosts:
  dgx-317
    tier: 3
    verdict: fail_handback
    signal: AllReduce 128-node busbw = 158 GB/s (threshold 165 GB/s)
    root cause candidate: straggler
    straggler isolation re-run: baseline restored to 174 GB/s (table 4)
    link counters:
      rail 0 HCA mlx5_0 port 1: symbol_errors delta = 2800 over 4-hour run
      rail 0 HCA mlx5_0 port 1: FEC uncorrectable blocks = 3
    recommendation: RMA HCA; also re-seat cable to leaf-rail0-r20 port 23

  dgx-512
    tier: 2
    verdict: fail_handback
    signal: ib_write_bw at 65K/4QP = 268 Gbps (threshold 350 Gbps)
    root cause candidate: marginal link
    link counters:
      rail 2 HCA mlx5_4 port 1: symbol_errors delta = 15200 over 4-hour run
      rail 2 HCA mlx5_4 port 1: FEC uncorrectable blocks = 12
      rail 2 HCA mlx5_4 port 1: retrain events = 3
    recommendation: RMA HCA or cable; vendor to triage

Fabric-side signals correlated:
  leaf-rail0-r20 port 23: pfc_rx_pause = 0; link stable; cable likely issue
  leaf-rail2-r17 port 14: fec_uncorrectable_blocks matches HCA side; consistent

Burn-in protocol gate decision: pod NOT ACCEPTED pending remediation of dgx-317 and dgx-512.

Vendor contact: <ticket URL>
Fabric engineering contact: <engineer + pager>
Signed-off-by: <name> at 2026-12-04T15:22:00Z
```

Three disciplines matter:

- **Correlation between HCA-side and switch-side counters.** The same FEC uncorrectable count on both ends of the link is a stronger signal than either alone.
- **A specific recommendation, not a request.** "RMA HCA" or "reseat cable" is specific; "please investigate" wastes a round-trip.
- **A signed-off-by and timestamp.** Hand-back is an operational transaction; it has to have an author.

## Composite verdicts — when more than one tier failed

The gate has to handle the common case: a pod with one failing host at Tier 2 and a different failing host at Tier 3. The verdict logic:

```
if any_tier_has_correctness_failure(results):      # non-zero #wrong in nccl-tests; any DCGM XID
    return fail_hard, correctness_error_hosts
if any_tier_fails_hard(results):
    return fail_handback, affected_hosts
if any_tier_fails_soft(results):
    return fail_investigate, suspect_hosts
if soak_drift_exceeds_threshold(results):
    return fail_investigate, drift_hosts
return pass
```

Composite handling:

- A pod can be accepted conditionally after specific hosts are RMA'd. The gate emits `pass_conditional` with the excluded host list; the pod is accepted at the reduced inventory.
- A pod cannot be accepted after a correctness failure. Even one `#wrong` or one DCGM XID halts acceptance until the fault is understood. Correctness failures are stop-ship.
- Intermittent faults — a test that fails one run and passes the next — are gated as `fail_investigate`. Re-run with soak; pattern tells you whether it was a transient or a real defect.

## The sign-off packet — what goes to engineering + product review

For pods going to production under SLO commitments, the sign-off packet is a larger document than the hand-back packet. It contains:

- **The gate verdict** — pass / pass_conditional / fail.
- **The results file** — all four tiers, machine-readable.
- **The threshold file version** — immutable.
- **The link-level counter deltas** — proof that physical-layer health is nominal.
- **The soak drift tables** — proof of long-run stability.
- **The straggler ID output** — proof no host is hiding a slow link.
- **The vendor acceptance report cross-reference** — mapping between our tests and theirs.
- **Known deviations** — any test that was skipped, with reason.
- **Signed-off-by** — fabric engineer, SRE peer, platform peer. Three signatures.

Three signatures is not bureaucracy; it is the record. When the pod produces an incident six months later, the sign-off packet is the thing that establishes what was known at acceptance time. A packet signed by only the fabric engineer is a packet that the post-mortem committee will question.

## Regulator-facing considerations

For pods that will host regulated workloads — federally-reviewed customers, EU AI Act-relevant workloads, financial compliance workloads — the sign-off packet must also:

- Include the exact software versions (CUDA, NCCL, OFED, `nccl-tests`, `perftest`, firmware) in use at burn-in.
- Cite the qualification against any relevant third-party reference (MLPerf closed-division result, published vendor acceptance).
- Have a traceable chain from signal to verdict ("counter X at value Y, below threshold Z from source W, therefore pass").
- Preserve raw results for the retention window the regulator requires (often 7 years).

Chapter 10's post-mortem template is the parallel artefact for *after* acceptance; both share the discipline of traceable claims.

## Common failure modes in the gate itself

- **Thresholds in a reviewer's head.** "I know that's a bit low, but the pod is fine" — this is the single most common gate failure. Every threshold in the file; every exception explicitly documented.
- **Fleet-average acceptance.** "The average busbw is fine" — until the straggler-ID pass shows one host at 50%. Fleet-average is a lie; per-rank distribution is the truth.
- **No vendor counter cross-check.** HCA reports clean; switch reports FEC uncorrectable blocks. The pod is marginal; only one side knows. Read both.
- **Soak skipped "because the short sweep was clean."** Thermal drift and firmware drift are not visible in short sweeps. Soak is mandatory.
- **Gate not run offline against a prior results tarball.** A gate that cannot be re-tested on last pod's data is a gate that has silent regressions. Build a regression harness.
- **Hand-back packet missing switch-side counter deltas.** The vendor can refute HCA-only claims; a matched HCA-and-switch-side counter stack is much harder to refute.

## Summary

- The acceptance gate is a function: results.yaml + thresholds.yaml → verdict. Reproducible, offline-runnable, version-controlled.
- Thresholds come from vendor spec, prior-pod baseline, and public reference — in that priority — each with a cited source.
- Three threshold types: hard (fail), soft (investigate), drift (soak). The gate's verdict logic is layered; correctness failures are stop-ship.
- The straggler-ID pass isolates the one slow host that fleet-average hides. Per-rank timing + isolation re-run is the mandatory follow-up on any soft-fail Tier 3.
- Link-level qualification runs in parallel: BER, FEC blocks, symbol errors, retrain events, per-lane eye opening — with HCA and switch sides correlated.
- Hand-back packet has a fixed template: failing host, tier, signal, counter evidence from both ends, specific remediation recommendation, sign-off.
- Sign-off packet to engineering + product review carries the gate verdict, the results, the threshold-file version, soak tables, straggler-ID output, cross-reference to vendor acceptance, and three signatures.
- Regulator-facing pods need traceable claims, pinned software versions, and long-retention raw results.

Chapter 7 picks up the incident-response equivalent: NCCL hang triage end-to-end, where this chapter's discipline runs under pager-time pressure instead of acceptance-time calm.
