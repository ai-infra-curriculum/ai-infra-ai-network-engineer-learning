# exercise-03: NCCL Hang End-to-End Diagnosis Drill

**Estimated effort:** 3 hours

## Objective

Walk the full Chapter 4 decision tree on a real or simulated NCCL hang. Produce a triage runbook entry and a "clean certificate" packet suitable for handing off to the training-pipeline-engineer peer.

Stressed-at-3am outcome: when a hang alarm fires, you execute the decision tree in minutes, classify into one of four buckets with evidence, and hand off with a credible certificate instead of a shrug.

## Prerequisites

- Chapter `04-diagnosing-a-nccl-hang.md`.
- Chapter `08-boundary-with-training-pipeline-engineer.md` for the handoff shape.
- A cluster you can run nccl-tests against (preferred) **or** three published NCCL-hang transcripts from the [NCCL GitHub issue tracker](https://github.com/NVIDIA/nccl/issues) or similar sources.
- Access to `perfquery`, `ibstat`, `mlxlink`, `nvidia-smi`, Nsight Systems (or `nsys`).

## Problem statement

Choose **two** of the following scenarios (or substitute real incidents from your environment) and complete a full diagnosis dossier for each.

### Scenario options

**A. Live drill — self-induced fabric fault.**
On a test cluster, disable a single HCA port (`sudo mlxport ... admin down`) or remove a single DAC cable while a long-running `nccl-tests all_reduce_perf` is in progress. Observe the hang. Diagnose from the beginning as if you were paged, without foreknowledge of what you broke. Then restore the port.

**B. Live drill — misconfigured bootstrap.**
Set `NCCL_SOCKET_IFNAME=docker0` (or any interface that cannot reach other nodes) and launch a multi-node nccl-tests. Observe the hang at `ncclCommInitRank`. Diagnose end-to-end.

**C. Live drill — SHARP fallback.**
On a cluster with SHARP enabled, revoke the SHARP pKey from one host's HCA (`cat /sys/class/infiniband/mlx5_0/ports/1/pkeys/*`) or stop `sharp_am` on UFM. Observe NCCL falling back from NVLS to Ring. Diagnose the fallback as if it were a mystery regression.

**D. Trace drill — ibv_post_send failure.**
From published incidents or your own history, pick a NCCL hang where the log contains an `ibv_post_send error` or `IBV_WC_RETRY_EXC_ERR`. Reconstruct the diagnosis path.

**E. Trace drill — framework-side deadlock.**
From published incidents, pick a case where NCCL watchdog timeouts fire with no fabric errors (different ranks waiting on different collective seqnums). Reconstruct the diagnosis that *rules out* fabric and hands off to the training-pipeline peer.

## Requirements

For each chosen scenario, deliver a dossier `scenario-X-dossier.md` with:

### 1. Raw artefacts

- The hang signature (`NCCL WARN` or watchdog timeout or silent stall). Timestamp.
- `dmesg | tail -200` from each participating host, captured within 2 minutes of the symptom.
- `nvidia-smi` on each host.
- `ibstat` on each host.
- `perfquery -x` snapshots on each participating port.
- `NCCL_DEBUG=INFO` log (or an excerpt pointing to the first anomaly).
- Nsight timeline (`.nsys-rep` or a screenshot / exported CSV) if you captured one.

### 2. Decision-tree walk

Narrate your walk of the Chapter 4 decision tree. For each branch:

- The question asked (e.g., "is there a `NCCL WARN` in the log?").
- The evidence used to answer it (point to a specific line in a specific artefact).
- The answer and the next branch.

End with a single sentence: "Root cause: bucket A/B/C/D, specifically …"

### 3. Fix / mitigation

What you did (or would do) to resolve. For live drills, document the reversal (bring the cable back, fix the env var, re-enable SHARP). For trace drills, document what the actual reporter (NCCL issue thread, your past ticket) did.

### 4. Preventive control

What alert, pre-flight check, or documentation update would catch this one level earlier next time. One concrete action per scenario.

### 5. Clean certificate (if applicable)

For scenarios that resolve to bucket D (framework-side), produce the clean certificate from Chapter 8:

- nccl-tests sweep showing isolated collective BW matches baseline.
- NCCL log confirming the algorithm pick.
- ibstat / perfquery snapshots showing clean fabric.
- nvidia-smi on every host showing normal GPU state.
- UFM / switch snapshot showing no port events.

For bucket A/B/C scenarios, state explicitly: "no clean certificate — fabric-side ownership retained."

## Starter guidance

- **Capture state before you start fixing.** `dmesg`, `nvidia-smi`, `ibstat`, `perfquery -x` must be run *during* the hang, not after. A `tmux` session with the commands pre-typed on each relevant host, so you hit Enter fast when the alarm fires, is a professional habit.
- For scenario A (cable pull / port down), expect `IBV_WC_RETRY_EXC_ERR` in the NCCL log within ~5 seconds of the drop. The NCCL log entry will name an HCA and a destination rank; cross-reference against your topology to figure out which cable you actually pulled.
- For scenario B (bootstrap), the hang is at `ncclCommInitRank` and the NCCL log has few lines — you have very little to work with. The diagnosis is "nothing after bootstrap" + `netstat` showing no established connections on the data-plane VLAN. Resolution: fix `NCCL_SOCKET_IFNAME`.
- For scenario C (SHARP fallback), the NCCL log will say `Fell back to Ring from NVLS` or similar; `sharp_am` logs on the UFM host will log the denial.
- For scenario D/E (trace), narrate the diagnosis as if you were the on-call engineer; you have the published artefacts but have to reason from them.
- Resist the temptation to jump to "it's probably X." Walk the tree. The practice pays back the first time the actual cause is not what you expected.

## Acceptance criteria

You pass if, for *each* chosen scenario, you have **all** of:

- [ ] Raw artefacts (dmesg, nvidia-smi, ibstat, perfquery, NCCL log) collected during the hang window.
- [ ] Decision-tree walk with branch-by-branch citations.
- [ ] A single-sentence root-cause classification into A/B/C/D.
- [ ] A fix or mitigation statement.
- [ ] A preventive control proposal.
- [ ] Clean certificate for any bucket-D scenario, or an explicit "no certificate, ownership retained" statement for other buckets.
- [ ] Each artefact cited in the walk must be in the dossier (not just referenced by name).

## Stretch goals

- **Full runbook.** Convert your diagnosis walks into a single `runbook-nccl-hang.md` that an on-call engineer can follow at 3am. The runbook should include the decision-tree diagram, the "collect-state-first" commands, the clean-certificate template, and links to further reading. 2-3 pages.
- **Alert design.** For each scenario, design an alert (Prometheus / Grafana / UFM) that would catch the problem before a user notices. Include the metric, threshold, and reason-text template.
- **Nsight deep-dive.** On a live drill, actually capture an Nsight timeline during the hang. Annotate the exported timeline with: which rank is stuck in which kernel, on which channel, on which transport. Include a screenshot or exported SVG.
- **Chaos-engineering stretch.** Design (do not execute without approval) five synthetic chaos drills that would exercise different branches of the decision tree: network partition, single-GPU wedge, PFC storm (on RoCE), SHARP tree eviction mid-step, GPU ECC error. For each, the symptom NCCL would present and the expected bucket classification.
- **Multi-rank correlation.** For scenario A, capture the hang from all 128 ranks in a cluster run. Show that 127 ranks saw "silence" (waiting on the collective to complete) while 1 rank saw "`IBV_WC_RETRY_EXC_ERR`" — the "reporting rank" vs. "silent majority" distinction from Chapter 4's trap list.

## Submission format

Commit to `mod-105/exercise-03/`:

- `scenario-{A|B|C|D|E}-dossier.md` — one per scenario (two scenarios minimum).
- `artefacts/scenario-X/` — raw dmesg / nvidia-smi / ibstat / perfquery / NCCL-log captures.
- `nsys-reports/` — if Nsight was captured.
- `runbook-nccl-hang.md` (stretch).
- `references.md` — cited NCCL issues / blog posts / spec chapters.
