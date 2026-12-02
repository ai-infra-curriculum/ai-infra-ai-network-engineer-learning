# exercise-02: PFC and ECN Configuration Drill

**Estimated effort:** 3 hours

## Objective

Stand up an RoCE-tuned leaf (or simulated leaf) with **PFC + ETS + ECN + WRED + PFC watchdog** correctly configured, apply a controlled load, observe the counter behaviour, and then **deliberately break** one part of the configuration to see the counters shift. Produce a short config package + verification report that is complete enough for a colleague to reproduce.

This is the hands-on companion to Chapter 2. Do it on real hardware if you have access; otherwise simulate (SONiC-vs, Cumulus VX, Arista cEOS-lab, Cisco Nexus 9000v, or Juniper vQFX all work).

## Prerequisites

- Chapters 2 and 3 of this module.
- A sim or hardware leaf running one of the five module NOSes (your pick).
- Two Linux hosts (physical or VM) with virtual ConnectX / `mlx5` drivers or real NICs, both with `mlnx_qos`, `perftest`, `ethtool` installed. If you lack NICs, run RoCE in software with Soft-RoCE (`modprobe rdma_rxe`; very limited but exercises the config path).

## Problem statement

Build **one leaf** with the following policy, from scratch:

- **MTU** 9216 B on all transit interfaces.
- **DSCP→TC mapping** per Chapter 2's table: 26 → TC3, 48 → TC7, everything else → TC0.
- **PFC** enabled on priority 3 only.
- **ETS** DWRR 85% on TC3, strict priority on TC7, remaining 15% to TC0.
- **WRED** on TC3 with Chapter 2's starting values (min 150 KB, max 1.5 MB, max_prob 5%), ECN marking enabled.
- **PFC watchdog** with detection 200 ms, restoration 200 ms, action drop.
- **One trusted uplink** (or simulated spine link) with the same policy.

Then run a workload that **loads the fabric** — a `perftest` session with multiple parallel QPs is the baseline; `nccl-tests all_reduce_perf` is ideal if available — and record the counter behaviour.

Finally, **break one thing** (pick a specific mis-configuration) and observe the diff. Candidates:

- Disable PFC on priority 3. Observe: `rx_prio3_discards` or equivalent ticks; retransmits begin.
- Set DSCP→TC mapping to 0→TC3 instead of 26→TC3. Observe: RoCE traffic falls back to TC0 while the switch still PFC-enables TC3 on a pretext.
- Disable the PFC watchdog. Observe: if you can simulate a pause-forever scenario (e.g., kill the receiver NCCL process mid-collective), the sender path hangs instead of recovering.

## Requirements

Deliver one document (`drill-report.md`) plus a `config/` directory, structured as:

### `config/` — the known-good configuration

- `<nos>-leaf-config.{cfg,json,yaml}` — the full configuration as a single file. Named per your NOS. SONiC → `config_db.json`; Cumulus → NVUE YAML (output of `nv config show`); EOS/NX-OS → CLI text; Junos → `show configuration | display set` output.
- A short `README.md` in `config/` explaining how to apply the config and verify.

### `drill-report.md` — the report

~1500 words, structured as:

1. **Topology and setup.** NOS and version, hosts, NIC generation, the test workload.
2. **Known-good counter baseline.** A table with the ten counters you will watch, their expected values at idle and under load. Counters must include at minimum: `pfc_rx` / `pfc_tx` per priority, `wred_marked` or equivalent, `rx_prio3_discards` or equivalent, `pfc_watchdog_storm_detected`, and two RoCE NIC-side counters (`np_cnp_sent`, `rp_cnp_handled` or firmware equivalents).
3. **Verification runs.** For each of two test loads (baseline, loaded), paste the counter deltas from a 60-second measurement window. Annotate the deltas: "this is the ECN loop doing its job" vs. "this indicates PFC is firing, tune WRED harder."
4. **Break-and-observe.** Document the mis-configuration you injected, the counter diff from the known-good baseline, and the operational symptom (e.g., NCCL log entry or perftest tail-latency spike). Explain *why* the counters moved.
5. **Rollback / fix.** The one-command roll-back. Confirm counters return to baseline.
6. **Lessons.** 2–3 sentences: what was non-obvious?

## Starter guidance

- **Pick your NOS deliberately.** SONiC and Cumulus are the fastest to simulate; EOS and NX-OS have better CLI docs if you have bare-metal lab access.
- **Apply the vendor-blessed buffer profile for your platform** (Chapter 3). Do not derive from scratch. Overlay the WRED and PFC watchdog config on top.
- **The hardest NOS-specific bug is the DSCP→priority mapping on the NIC side.** `mlnx_qos --trust dscp` + `mlnx_qos --dscp2prio set,26,3`. Verify with `mlnx_qos -i <iface>` that the mapping is set before you start the workload.
- **Keep a terminal open on `watch -n 1 'ethtool -S <iface> | grep -E "prio3|cnp"'` on both hosts and on `watch -n 1 'show pfc counters' (or NOS equivalent)` on the leaf.** You'll watch the counters change in real time.
- **For the break-and-observe step, pick something easy to roll back.** Disabling PFC on priority 3 is a one-command flip. Changing the DSCP mapping is similar. Don't pick something that leaves the fabric in a half-broken state.

## Acceptance criteria

You pass this exercise if your package meets **all** of:

- [ ] `config/` contains the complete, applicable configuration — not a patch set, not a diff. Someone else can reproduce your setup from these files.
- [ ] `drill-report.md` names the specific NOS and version, NIC generation, and test workload.
- [ ] At least **ten** counters are listed in the baseline table with expected behaviour under load.
- [ ] Under load, `wred_marked` (or NOS-equivalent) is nonzero and `rx_prio3_discards` is zero — i.e., ECN is doing its job and PFC did not need to.
- [ ] The injected mis-configuration produces a **predictable** counter shift (not "something changed") and the report explains the causal chain.
- [ ] A rollback was performed and counters returned to baseline.
- [ ] No handwaving — every "expected" is anchored to Chapter 2 or vendor docs.

## Stretch goals

- **Simulate the PFC storm.** Deliberately slow-drain the receiver (e.g., `nice -20` the NCCL worker, or stop it mid-collective). Confirm the PFC watchdog fires at the 200 ms mark and that `pfc_watchdog_storm_detected` ticks. This is the drill for the exercise-05 Meta lesson.
- **Second-NOS comparison.** After completing the primary drill, replicate the known-good config on a second NOS (e.g., Cumulus if you started on SONiC). Compare how long it takes and which counters have different names.
- **Retune WRED for your workload.** Use `all_reduce_perf` as the measurement. Starting from Chapter 2's numbers, find a WRED (`min`, `max`, `max_prob`) that gives lowest tail latency for your specific load. Document the sweep.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-02/`:

- `config/` — the configuration.
- `drill-report.md` — the report.
- `counters/` — raw tool output (`ethtool -S`, `show pfc counters`) from each measurement window.
- `sources.md` — NOS version, driver version, any docs cited.
