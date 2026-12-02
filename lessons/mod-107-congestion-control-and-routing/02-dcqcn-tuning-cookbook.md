# DCQCN Tuning Cookbook — Spectrum + ConnectX at Production Quality

Chapter 1 located DCQCN in the research family. This chapter is the engineering bench: the parameters you actually turn, in what order, on what evidence, and what each knob does to queue depth, CNP rate, PFC pressure, and achievable busbw.

If `mod-104` Chapter 2 was "turn on PFC + ECN + DCQCN enough to not drop packets," this chapter is **production-quality tuning**: the WRED curve matched to the switch's buffer architecture, the NIC-side rate parameters adjusted for the collective's burst profile, PFC watchdog thresholds set high enough not to false-trip, and the whole thing instrumented with the three counter families that tell you whether you are in the goldilocks zone or on either side of it.

Primary references:

- Zhu et al., *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — the original DCQCN paper. [doi.org/10.1145/2785956.2787484](https://doi.org/10.1145/2785956.2787484).
- NVIDIA MLNX_OFED / DOCA RoCE Congestion Control documentation — [docs.nvidia.com/networking/display/mlnxofed](https://docs.nvidia.com/networking/display/mlnxofedv) (search "RoCE Congestion Control" and "DCQCN parameters").
- NVIDIA Spectrum / Cumulus / SONiC RoCE configuration — [enterprise-support.nvidia.com](https://enterprise-support.nvidia.com/s/article/roce-configuration) and [docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/).
- SONiC community RoCE recipes and ECN/PFC configuration — [github.com/sonic-net/SONiC/wiki](https://github.com/sonic-net/SONiC/wiki) (search "QoS and ACL").
- Microsoft deployment experience: Guo et al., *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The lessons that produced the defaults ConnectX ships with.

## The mental model

DCQCN is three nested feedback loops, each on its own timescale:

```
   100 μs   ─ switch WRED marks CE ─ receiver emits CNP ─ sender NIC drops rate
                                                           │
    10 μs   ─ PFC XOFF from ingress buffer, link-local backpressure
                                                           │
   100 ms+  ─ PFC watchdog: pause-held-too-long → flush + alert
```

Your job is to tune the *outer* loop (ECN + DCQCN) so the middle loop (PFC) rarely engages, and the inner loop (watchdog) *never* engages except for genuine faults. If PFC is firing in steady state, the outer loop is too loose — the queue grows past `Kmax` before the rate controller catches up. If you see no WRED marks and no PFC, you are either not actually congested or ECN is miswired.

The tuning order is **fixed and from outside in:**

1. **Buffer admission policy first.** Pick a vendor buffer profile. Allocate dedicated headroom for the lossless pool.
2. **PFC thresholds next.** Headroom per link speed; XOFF / XON on the lossless pool.
3. **ECN WRED curve.** `Kmin`, `Kmax`, `Pmax` per TC.
4. **NIC-side DCQCN parameters.** `Rai`, `Rhai`, `α` update rate, `T`, `F`, CNP rate limit.
5. **PFC watchdog thresholds last.** Pause-held timeout; recovery time.

Tuning in a different order is faster to run but produces nonsense. If you change WRED before you have fixed the buffer profile, your marks are being generated relative to a buffer pool that changes under you; nothing converges.

## Step 1 — Buffer admission

### Why this is Step 1

Every switch ASIC (Spectrum-4, Tomahawk-5, Jericho-3 AI, Silicon One A100) has a finite on-chip packet buffer (12–100+ MB). That buffer is sliced into pools:

| Pool | Purpose | Source of allocation |
|---|---|---|
| **Dynamic shared** | All lossy traffic + overflow for lossless | Dynamic alpha scheme |
| **Lossless dedicated** | Reserved per-ingress-PG for RoCE (PG3) | Static |
| **Lossless headroom** | Absorbs in-flight bytes after PFC XOFF | Static, per port speed |
| **Egress reserved** | Per-queue minimum guarantees | Static |

The split is the single most consequential policy on a RoCE switch. Get it wrong and *any* downstream tuning fails: WRED acts on a pool size you didn't expect, PFC headroom is undersized for the link speed, and the dynamic pool starves the lossless pool under incast.

### What to do

**Pick a vendor-blessed AI buffer profile.** Do not invent a buffer allocation from scratch. Spectrum-4 ships `roce_ai` profiles; Tomahawk-5 ships a RoCE profile via Broadcom's SDK; Jericho-3 AI has one for AI fabrics. The vendor has tested the pool ratios across workloads; use theirs.

On SONiC:

```bash
# Show current buffer profile
sudo show platform summary
sudo show buffer configuration

# Apply the vendor AI/RoCE profile (platform-specific; example for Spectrum-4)
sudo config load /usr/share/sonic/device/x86_64-nvidia_sn5600-r0/buffers.json.j2
```

On Cumulus (NVLink Cumulus Linux):

```bash
# View the active traffic profile
nv show platform buffers

# Apply the AI (RoCE) profile
nv set qos traffic-pool roce-pool buffers
nv config apply
```

On Arista EOS:

```
switch(config)# platform trident mmu queue profile roce-ai
```

### What to verify

After applying, confirm:

- **Lossless PG dedicated size ≥ 50 KB per port per priority** (per NVIDIA guidance for 400 Gb/s). Spectrum-4 will typically set this to 100–150 KB.
- **Headroom per port is auto-sized** from LLDP cable-length detection. For a 5 m DAC on a 400 Gb/s link, ~20 KB. For a 100 m OM4 fibre at 400 Gb/s, ~75 KB.
- **The dynamic shared pool is not starved.** Rule of thumb: the dedicated-lossless-plus-headroom budget should not exceed ~30% of the total packet buffer.

On ConnectX / Spectrum, `mlxlink` and `mlnx_qos` on the server, and `nv show qos` on the switch, expose all the above.

### The anti-pattern

> "I'll size the lossless pool to use the whole buffer — surely more is better."

No. A lossless pool large enough to hold a substantial burst defeats ECN's purpose: queue depths grow enormous before WRED has a reason to mark. The PFC-rare, ECN-hot goldilocks zone requires a *smallish* lossless pool: deep enough that PFC doesn't fire on normal transients, shallow enough that WRED thresholds land at queue depths that cause meaningful latency. 150–500 KB per PG is the typical range at 400 Gb/s.

## Step 2 — PFC headroom and pause thresholds

### Headroom math, revisited

Chapter 2 of `mod-104` gave the headroom formula. The engineering form, specialised for an AI fabric:

```
headroom_bytes ≥  2 × link_prop_time × link_rate + MTU + response_delay × link_rate
```

For a 400 Gb/s port on a 10 m DAC:

- `2 × 10 m / (2 × 10^8 m/s) × 400 Gb/s` ≈ `2 × 50 ns × 400 Gb/s` = **5 kB** (in-flight bytes)
- `MTU` = **9 kB** (the jumbo frame on the wire)
- `response delay × link rate` ≈ `1 μs × 400 Gb/s` = **50 kB** (switch ASIC pipeline)
- **Total: ~64 kB per port per priority.** Modern switches round up to 128 kB.

For a 100 m OM4 multimode fibre at 400 Gb/s:

- `2 × 100 m / (2 × 10^8 m/s) × 400 Gb/s` ≈ `2 × 500 ns × 400 Gb/s` = **50 kB**
- MTU + response = ~59 kB
- **Total: ~110 kB per port per priority.** Spectrum-4 auto-provisions this if LLDP discovers the cable length; verify.

### XOFF / XON thresholds

The lossless pool has three watermarks:

| Watermark | Meaning | Typical value |
|---|---|---|
| `XOFF` | Above this, emit PFC pause to peer | 70% of dedicated pool |
| `XON` | Below this, emit PFC resume (quanta=0) | 50% of dedicated pool |
| `Full` | Drops begin if reached | 100% of pool + headroom |

The gap between `XON` and `XOFF` is **hysteresis** — it prevents PFC from toggling back and forth as the queue oscillates near one threshold. Modern switches set hysteresis automatically; the knob to verify is that `XOFF < 100% × (dedicated + headroom) − in-flight bytes` so that PFC asserts *before* the buffer overflows.

### What to do

Verify (don't invent):

```bash
# Spectrum / Cumulus
nv show qos traffic-pool roce-pool

# SONiC (asic equivalent)
sudo show priority-group pfcwd

# ConnectX NIC side
mlnx_qos -i enp1s0f0 --pfc 0,0,0,1,0,0,0,0
```

The anti-pattern: manually raising `XOFF` to delay PFC. This expands the time to overflow but also expands the end-to-end latency — the whole queue has to drain before XON. Leave the vendor defaults; tune the *WRED curve* to keep queue depth below `XOFF` in steady state.

## Step 3 — The ECN WRED curve

This is the step people reach for first and that is the wrong order. If Steps 1 and 2 are not correct, the WRED numbers below are tuned to the wrong buffer.

### The three parameters

For each lossless priority (typically priority 3 for RoCE data), the switch takes three numbers:

| Parameter | Switch terminology | Role |
|---|---|---|
| `Kmin` | `min_threshold` (SONiC), `ecn-min` (Cumulus), `wred profile min` (EOS, NX-OS) | Queue depth below which marking probability = 0 |
| `Kmax` | `max_threshold`, `ecn-max`, `wred profile max` | Queue depth at which marking probability = `Pmax` |
| `Pmax` | `max_prob`, `ecn-probability`, `wred profile prob` | Mark probability at `Kmax`, linearly interpolated below |

Between `Kmin` and `Kmax`, the mark probability `p` as a function of queue depth `q`:

```
p(q) = (q − Kmin) / (Kmax − Kmin) × Pmax,     for Kmin ≤ q ≤ Kmax
```

Above `Kmax`, behaviour is NOS-defined. For RoCE, the correct behaviour is **mark 100%, never drop** (PFC will take over first).

### Starting-point values

The starting values from Zhu et al. (SIGCOMM 2015) and the ones Microsoft Azure runs, scaled for link speed, buffer architecture, and MTU:

| Link speed | `Kmin` | `Kmax` | `Pmax` |
|---|---|---|---|
| 25 Gb/s | 10 KB | 125 KB | 5 % |
| 100 Gb/s | 40 KB | 400 KB | 5 % |
| 400 Gb/s | 150 KB | 1.5 MB | 5 % |
| 800 Gb/s | 300 KB | 3 MB | 5 % |

**Read these as starting points, not gospel.** The scaling heuristic is "proportional to link speed × target queueing delay," with a target queueing delay of 30–50 μs — the window in which the DCQCN rate controller can react before PFC kicks in.

### The three tuning regimes

Once your fabric is under load (NCCL `all_reduce_perf` with many QPs, a scale of at least 32 GPUs), read the counters:

| Regime | What you see | Fix |
|---|---|---|
| **PFC-hot** | `pfc_tx` nonzero steady-state; low `wred_marked`; collective busbw well below line rate | `Kmin` too high — WRED is not marking early enough. **Lower `Kmin`** by 25% at a time. |
| **ECN-hot, no PFC** | `wred_marked` ~5–20% of packets; `pfc_tx` ~zero; busbw ≥ 90% of line rate | **Correct.** Do not touch. |
| **Under-marked** | `wred_marked` very low; `pfc_tx` zero; busbw at line rate but tail latency high | Likely not actually congested. Increase scale or message size first. Only consider tightening `Kmin` if you need tighter latency. |

The goal is the middle row. The dial-twisting direction is nearly always **tighten `Kmin`** when PFC fires too often; **do not** reach for raising buffers or PFC thresholds.

### Why `Pmax` = 5%

Low `Pmax` + wide `Kmin..Kmax` band = gentle linear mark-rate ramp. Senders see a gradually increasing CNP rate and slow down smoothly. High `Pmax` + narrow band = step function — many senders see simultaneous high mark rates and synchronously reduce, causing throughput oscillation.

Microsoft's deployment experience (Guo et al., SIGCOMM 2016) is the reason 5% stuck: higher values produced visible fairness problems at scale.

### What about Spectrum-X in-fabric CC?

Spectrum-X's in-fabric CC (`mod-104` Chapter 4) offloads much of the WRED-plus-CNP loop into switch hardware. On a Spectrum-X deployment, the per-TC WRED knobs still exist but are driven by the in-fabric CC's internal control law rather than by a manually set curve. The engineering move is: **enable in-fabric CC where supported, fall back to classical DCQCN tuning on non-Spectrum-X segments** (storage leaf, management leaf, legacy pods).

## Step 4 — NIC-side DCQCN parameters

### The ConnectX firmware knobs

ConnectX-6 / -7 / -8 NICs expose DCQCN parameters under:

```
/sys/class/net/<iface>/ecn/roce_rp/                    ← Reaction Point (sender)
/sys/class/net/<iface>/ecn/roce_np/                    ← Notification Point (receiver)
```

The parameters, with their defaults as shipped on recent MLNX_OFED / DOCA builds:

**Reaction Point (sender side):**

| Knob | Role | Default |
|---|---|---|
| `clamp_tgt_rate` | Cap target rate at NIC line rate | 1 (on) |
| `clamp_tgt_rate_after_time_inc` | Cap after increase timer | 1 (on) |
| `rpg_time_reset` | Timer for additive rate increase (μs) | 300 |
| `rpg_byte_reset` | Byte threshold for recovery check | 150 KB |
| `rpg_threshold` | Number of RAI cycles before hyper-AI kicks in | 5 |
| `rpg_max_rate` | Line-rate cap | NIC rate |
| `rpg_ai_rate` | Additive increase rate, `Rai` (Mb/s) | 5 |
| `rpg_hai_rate` | Hyper-AI rate, `Rhai` (Mb/s) | 50 |
| `rpg_gd` | Gain on α update (log2); larger = slower adaptation | 11 (α-weight = 1/2048) |
| `rpg_min_dec_fac` | Min reduction factor per CNP (1/128 units) | 50 (~0.39) |
| `rpg_min_rate` | Floor rate per QP (Mb/s) | 1 |

**Notification Point (receiver side):**

| Knob | Role | Default |
|---|---|---|
| `min_time_between_cnps` | Rate-limit CNPs per QP (μs) | 4 |
| `cnp_dscp` | DSCP of emitted CNPs | 48 |
| `cnp_802p_prio` | 802.1p priority of emitted CNPs | 6 or 7 |

### The one rule

**Do not change these knobs without evidence.** They are globally tuned by NVIDIA across a broad deployment surface. The defaults are nearly always correct. The ways in which tuning helps are narrow:

- **Shorter-RTT fabrics (smaller pods, less hops):** lower `rpg_time_reset` from 300 → 150 μs to let rate recovery happen faster. Only if you measure CNP arrival RTT and know it is well below 300 μs.
- **Larger-RTT or inter-pod fabrics (super-spine, cross-DC):** raise `rpg_time_reset` to 500 μs; prevents false recovery before CNPs arrive.
- **Tenants with very different burst profiles:** per-QP CNP rate limit (`min_time_between_cnps`) could be lowered (more CNPs per QP, faster response) at the cost of more reverse-channel traffic.

If you have a conviction to tune these, run an A/B on a controlled slice of the fabric with the baseline workload (NCCL `all_reduce_perf` sweep + a realistic training run) for at least 48 hours each arm. Commit the deltas with recorded evidence.

### Enable (or disable) DCQCN per priority

DCQCN itself is an on/off switch per priority:

```bash
# Enable on priority 3 (RoCE data)
echo 1 > /sys/class/net/enp1s0f0/ecn/roce_rp/enable/3
echo 1 > /sys/class/net/enp1s0f0/ecn/roce_np/enable/3

# Confirm
mlnx_qos -i enp1s0f0 | grep -A4 "ECN:"
```

A diagnostic trick: on a staging cluster, **disable** DCQCN on priority 3 (`echo 0`) and observe. Your busbw will tank on anything incast-shaped and PFC will fire continuously. This is the baseline for understanding what DCQCN is giving you.

## Step 5 — PFC watchdog

### What it is

A switch-side feature that monitors PFC XOFF duration per port per priority. If priority `P` on port `X` has been paused by its peer for longer than a configurable threshold, the switch *locally* flushes queued packets on `(X, P)` and disables PFC on that port until the pause clears. This is the mechanism that bounds the blast radius of a PFC storm.

Every production AI RoCE fabric has watchdog enabled. Not enabling it is incident-grade negligence.

### Thresholds

The one knob: **how long before the watchdog fires?**

- **Too short** (e.g., 10 ms) and legitimate congestion transients trip the watchdog, flushing valid traffic.
- **Too long** (e.g., 1 s) and a storm has already propagated across the fabric before the local containment kicks in.
- **Sweet spot:** 100–200 ms. Longer than any legitimate congestion event, shorter than a storm can complete a fabric traversal at BGP convergence timescales.

The recovery timer (how long watchdog stays "latched" before re-enabling PFC on the port) is similar: 100–500 ms is common.

### Configuration

SONiC:

```bash
sudo config pfcwd start --action drop ports Ethernet0,Ethernet4,... 200 400 300
# arguments: detection_time=200ms restoration_time=400ms polling_interval=300ms
```

Cumulus:

```
nv set interface swp1 qos pfc-watchdog detection-time 200
nv set interface swp1 qos pfc-watchdog restoration-time 400
```

Arista EOS:

```
switch(config)# priority-flow-control watch-dog
switch(config)# priority-flow-control watch-dog interval 0.2
switch(config)# priority-flow-control watch-dog recovery-interval 0.4
```

### The alerting pair

Two monitors must exist:

1. **`pfc_watchdog_storm_detected`** per port per priority — if this ticks, a page. Zero legitimate reason for this event in a healthy fabric.
2. **`pfc_tx` rate sustained nonzero > 1 s** — an alert. PFC *should* fire in bursts, not continuously. A sustained rate means the WRED curve (Step 3) is undersized or an upstream slow-drain exists.

`mod-109` is the full observability chapter; this chapter's point is that **the counters associated with each tuned knob are themselves part of the recipe.** Tuning without the counter dashboard is tuning blind.

## The documented tuning rationale

A production DCQCN configuration deserves, and in a code review will be asked to produce, a **tuning rationale document** — a page that captures:

1. **Platform baseline.** Switch SKU + NOS version, NIC firmware revision, link speed, MTU.
2. **Buffer profile.** Which vendor profile, dedicated / shared / headroom sizes, link-speed-dependent headroom allocations.
3. **PFC configuration.** Which priority(s) are lossless, XOFF/XON thresholds, watchdog on with (detection, restoration) times, pause-quanta defaults.
4. **ECN WRED curve.** Per TC: `Kmin`, `Kmax`, `Pmax`, 100%-mark-above-max behaviour.
5. **DCQCN NIC parameters.** All firmware defaults preserved, with explicit list of any deviation and the A/B evidence for each.
6. **CNP class.** Priority and DSCP, strict-priority ETS treatment, rate limit per QP.
7. **Monitoring.** Full counter list, alert thresholds, dashboard links.
8. **Validation evidence.** NCCL-tests `all_reduce_perf` across target scale: busbw measured, CNP rate measured, PFC rate measured, tail latency measured. Pre-change and post-change if applicable.

Having that document makes the config auditable. Not having it means the next on-call rotation is tuning by lore.

## A worked example: 1024-GPU H100 pod on Spectrum-4 + ConnectX-7

**Platform.** 32 DGX H100 servers (256 GPUs per SU × 4 SU = 1024 GPUs), DGX H100 ConnectX-7 NDR 400 Gb/s, Spectrum-4 SN5600 (64× 800 Gb/s or 128× 400 Gb/s) leaves + Quantum-2 or Spectrum-4 spines, 9000 B MTU, DAC in-rack + OM4 100 m inter-rack.

**Buffer profile.** `roce-ai` on Spectrum-4 (vendor-blessed). Dedicated lossless pool: ~150 KB per PG. Headroom: auto-sized per cable length (DAC ~20 KB, OM4 ~80 KB).

**PFC.**
- Enabled on priority 3 only (RoCE data). Priority 0 (default), priority 7 (CNP + control) left lossy.
- XOFF: 70% of (dedicated + headroom). XON: 50%. (Vendor defaults; verify.)
- Watchdog: detection 200 ms, restoration 400 ms. Alerts on `pfc_watchdog_storm_detected` and sustained `pfc_tx`.

**ECN WRED.**
- Priority 3: `Kmin` = 150 KB, `Kmax` = 1.5 MB, `Pmax` = 5%. Mark 100% above `Kmax`, never drop.
- Priority 0: no ECN (lossy best-effort).
- Priority 7: no ECN (CNP's own class).

**DCQCN at the NIC.**
- All firmware defaults preserved (`rpg_time_reset` = 300 μs, `rpg_ai_rate` = 5, `rpg_hai_rate` = 50, `rpg_byte_reset` = 150 KB, `rpg_gd` = 11, `min_time_between_cnps` = 4 μs).
- CNP class: priority 7, DSCP 48, strict-priority ETS at every hop.

**Validation.**
- NCCL `all_reduce_perf` at 64, 128, 256, 512, 1024 ranks, message sizes 1 MB → 1 GB. Target: busbw within 85% of 400 Gb/s per GPU at the largest message size.
- CNP rate: aim for 0.1–1% of total RoCE packets generating a CNP under load (ECN is active, not saturated).
- PFC rate: should be <0.1% of time any port spends in PFC_tx under `all_reduce_perf` at target scale. If higher, revisit Step 3.
- `pfc_watchdog_storm_detected` = 0 over a 72-hour burn-in. Any nonzero result stops the certification.

### What the document notes as *deviations*

In this example, **zero firmware deviations**. Switch-side WRED values are the published Microsoft reference scaled to 400 Gb/s. Watchdog thresholds are conservative. Any future deviation requires named evidence in the same document (which arm, which measurement, which baseline).

**This is the discipline.** Not "I tuned it until it worked" but "I preserved vendor defaults; all deviations are itemised with supporting measurements."

## Common anti-patterns

1. **Tune WRED before verifying the buffer profile.** The WRED numbers are relative to the buffer size; if the pool changes, your tuning changes meaning. Always Step 1 first.
2. **Raise XOFF to "delay PFC."** This is treating the symptom. PFC firing means the WRED curve is wrong (or incast is genuinely overwhelming a buffer, in which case AQM can't fully protect you — but 99% of the time it's the WRED curve).
3. **Change ConnectX DCQCN firmware knobs because "we have a theory."** Theories need A/B evidence on a representative workload. The defaults were tuned across millions of hours of production.
4. **Disable PFC watchdog "because it's firing."** If watchdog is firing in production, something is *actually broken* — a slow-draining host, a routing loop, a DSCP misclassification. Find it, don't suppress the alarm.
5. **No per-priority counter dashboard.** If you cannot read `pfc_tx`, `wred_marked`, `rx_prio3_discards`, `pfc_watchdog_storm_detected`, and `cnp_rx_per_qp` at 1-second granularity, you are not tuning DCQCN; you are hoping.
6. **One WRED curve for the whole fabric.** Different link speeds in the same fabric (spine 800 Gb/s, leaf 400 Gb/s) should have different `Kmin`/`Kmax` proportional to link speed. A single curve starves the slower links or under-marks the faster ones.
7. **Not documenting the rationale.** The config without the doc is lore. Six months later nobody can explain why `Kmin = 150 KB` and the next rotation lowers it on a hunch.

## What belongs here vs. elsewhere

- **This chapter:** the DCQCN tuning recipe at production quality — buffer, PFC, WRED, NIC params, watchdog, and the rationale document.
- **Chapter 3:** adaptive routing + packet spraying — orthogonal to DCQCN; both can be on.
- **Chapter 4:** multi-class ETS + mapping — where TC3 (RoCE), TC7 (CNP) get their strict-priority treatment at the switch.
- **`mod-104` Chapter 2:** the first-principles DCB / PFC / ECN mechanics.
- **`mod-104` Chapter 4:** Spectrum-X in-fabric CC that supersedes classical DCQCN on compatible silicon.
- **`mod-109`:** the full SLI catalogue with the counters this chapter alerts on.
- **`mod-112`:** burn-in and qualification using the validation protocol above.

## Summary

- **Tune in order:** buffer profile → PFC headroom → ECN WRED curve → NIC-side DCQCN parameters → PFC watchdog. Changing the order gives wrong answers.
- **Start from the vendor buffer profile.** Do not invent buffer allocations. The RoCE / AI profile has been validated across workloads.
- **PFC headroom is physics.** Allocated per port speed and cable length; auto-sized if LLDP is on. Verify, do not raise.
- **The ECN WRED curve** has three numbers: `Kmin`, `Kmax`, `Pmax`. Start from the Microsoft reference scaled to link speed (150 KB / 1.5 MB / 5% at 400 Gb/s). Tune by **lowering `Kmin`** if PFC fires; never by raising buffers.
- **Three regimes:** PFC-hot (lower `Kmin`), ECN-hot no-PFC (correct), under-marked (increase load first). ECN-hot no-PFC is the goldilocks zone.
- **NIC-side DCQCN parameters are defaults-preserved.** Change only with A/B evidence on the baseline workload.
- **PFC watchdog on every port, every build.** Detection 100–200 ms, restoration 400–500 ms. Alert on storm events and sustained PFC.
- **Document the rationale.** Platform, buffer profile, PFC config, WRED curve, DCQCN NIC params, CNP class, monitoring, validation evidence. Without the doc, the config is lore.
- **Validate at target scale with NCCL `all_reduce_perf`.** Measure busbw, CNP rate, PFC rate, tail latency. Burn-in 72 hours before signoff.
