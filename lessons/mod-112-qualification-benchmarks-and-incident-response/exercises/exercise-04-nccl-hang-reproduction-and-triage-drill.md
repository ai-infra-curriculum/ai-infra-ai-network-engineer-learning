# exercise-04: NCCL Hang Reproduction and Triage Drill

**Estimated effort:** 2 hours

## Objective

Execute the end-to-end NCCL hang triage protocol from Chapter 7 against a captured (or synthesised) hang scenario: walk the seven steps, pin the stuck collective and rank pair, read the counter signatures, decide between fabric / software / GPU root cause, and produce the vendor-engagement artefact. The exercise is the operational drill that converts Chapter 7 from a protocol into muscle memory.

This is the incident-response counterpart to the burn-in exercises. The clock matters; the evidence chain more.

## Prerequisites

- Chapter `07-nccl-hang-triage-end-to-end.md` — the seven-step protocol.
- Chapter `09-silent-data-corruption-and-link-level-errors.md` — the GPU-side (DCGM XID) signal track for the "GPU hang" branch.
- Chapter `10-joint-postmortem-with-sre-and-feedback-loop.md` — the artefact format for the vendor-engagement + post-mortem contribution.
- Chapter 6 of `mod-109` — the cross-layer correlation protocol this triage integrates.
- Access to **one** of:
  - A real captured hang from your production environment (sanitised).
  - A synthesised dataset — your committed trace tarball with NCCL debug logs, Flight Recorder dumps, HCA counter deltas, switch-side counter snapshots, and `dmesg` tails.
  - The provided synthetic trace in the solutions repo at `mod-112/exercise-04/traces/` once available.

## Problem statement

You are the on-call AI network engineer. At `02:47 UTC`, your SRE peer pages you:

> *"Job `train-llama-70b-r4` (comm `train-llama70b-world`) has reported no step progress for 11 minutes. 2,048 ranks across 256 hosts. IB fabric. PyTorch distributed watchdog is set to 30 min; we have 19 minutes before the job dies. Can you drive the fabric investigation?"*

Available in a shared Grafana / Prometheus / S3 (real or synthesised):

- All SLIs from `mod-109`'s catalogue, Prometheus-backed, with common labels.
- NCCL per-rank timing (NCCL profiler plugin or `NCCL_DEBUG=INFO` log tails).
- Rank-to-host-to-NIC map from the scheduler.
- Rail map from `mod-106`.
- The correlation dashboard from `mod-109` Chapter 6.
- `TORCH_NCCL_DUMP_ON_TIMEOUT` is enabled; if a watchdog fires, Flight Recorder dumps will arrive in a known S3 prefix.
- Switch telemetry via UFM / NetQ / gNMI.
- SSH access to the affected hosts (for `py-spy`, `dmesg`, sysfs counter reads).

Walk the Chapter 7 steps, document each, and produce a root-cause verdict. If the Flight Recorder watchdog has not yet fired by the time you reach step 1, decide whether to wait for it or to proceed with log-mining.

## Requirements

Deliver `exercise-04/hang-walk.md` with the structure below.

### Section 1 — Context block

- Incident identifier, pager time, your name + role.
- Job + comm identifier, affected scale, fabric type.
- Scheduler state, process state across the allocation (step 0 of Chapter 7).
- Tool access confirmed (dashboards, SSH, S3).

### Section 2 — The walk, step by step

For each of the seven steps (Chapter 7 steps 1–7):

- **Step title and goal.**
- **Command / query run** — exact `kubectl`, `scontrol`, `pdsh`, `py-spy`, `mpirun`, `ibtracert`, `mlxlink`, PromQL. Copy the command verbatim.
- **Evidence observed** — the output excerpt (rank IDs, counter deltas, log snippets). Use screenshots or ASCII-art as needed.
- **Conclusion at this step** — what it told you; what is ruled out; what remains.

All seven steps. If a step short-circuits (e.g., Step 2 `py-spy` already reveals a data-loader hang and the fabric is exonerated), state so explicitly and record which subsequent steps you ran as confirmation.

### Section 3 — Root-cause verdict

One paragraph. "Rank X on host Y GPU Z. Fabric / software / GPU root cause: ... Evidence: ... Remediation applied: ..."

### Section 4 — Remediation and verification

- The action taken (or recommended).
- The reproduction via `nccl-tests` that confirms the remediation.
- The real training-stack verification — did the next few steps complete?
- Which counter series or trace snapshots you archived for the post-mortem.

### Section 5 — Vendor-engagement artefact (if applicable)

If the verdict is fabric or GPU root cause with a hardware implication, produce the vendor-engagement packet:

```
Opened:               2026-12-02T03:12:00Z
Pod:                  pod-east-07
Burn-in protocol:     2026-11-01
Affected host(s):     dgx-022 (ID + inventory)
Fault class:          NCCL hang w/ IB PortRcvRemotePhysicalErrors spike
Evidence bundle:      s3://incidents/INC-2026-12-02-0147/

Signal summary:
  - Flight Recorder: 8 ranks on dgx-022 last_allreduce_op=42, no complete_time
  - NCCL debug log: ring 00 stuck at step 1024 send 23->24
  - IB counter deltas on dgx-022 mlx5_3 port 1:
    port_rcv_remote_physical_errors: delta 1247 in 11-min window
    symbol_error_counter: delta 15,432 in 11-min window
    fec_uncorrectable_phy_blocks: delta 3 in 11-min window
  - Matched switch-side counters on leaf-rail0-r20 Ethernet17: fec_uncorrectable_blocks delta 3

Specific ask:
  RMA HCA mlx5_3 on dgx-022. Also inspect cable to leaf-rail0-r20 port Ethernet17
  (same FEC uncorrectable count on both ends suggests the link is physically marginal).

Fabric lead:          <name>
SRE lead:             <name>
```

### Section 6 — Retrospective

- **What the protocol got right.** Which step gave you the key datum? Which was fastest?
- **What the protocol missed.** Was there a signal you reached for that was not in Chapter 7? Add it to the backlog.
- **Which tooling broke.** Did Flight Recorder dump? Did `py-spy` work on every rank? Did a specific counter query time out? Capture every tooling gap.
- **One burn-in gate proposal.** If the hang's root cause had a counter signature that *could* have been caught at acceptance, propose the burn-in gate to add in Exercise 7.
- **Time budget retro.** Where did the clock go? Which step took longer than it should have? If you had the full 30 minutes, did you have margin or were you cutting it close?

### Section 7 — Handoff to training team

A short block (5–10 lines) for the training team:

- Time hang started, time resolved.
- Specific root cause (one line).
- Specific remediation (one line).
- Checkpoint to resume from.
- What has changed in the pod's state (hosts drained, config applied).
- Ticket number for follow-up.

## Starter guidance

- **Chapter 7's walk is the template.** Your walk can look structurally identical — same seven steps, different data.
- **Step 0 matters.** The scheduler-state / process-state / dmesg snapshot before touching anything else is the lowest-cost, highest-value capture. Do it reflexively.
- **The Flight Recorder is a tool, not an assumption.** Check that it is actually enabled on the job. If it is not, you cannot wait for it; Step 2's `py-spy` and Step 4's log-mining are your fallback.
- **Reproduce with `nccl-tests` as soon as possible.** A hang that reproduces outside the training stack is a hang the vendor cannot dismiss. If reproduction fails, that failure is itself a datum (the hang depended on the training stack's specific comm pattern).
- **Read counters from both ends.** A clean HCA side with a dirty switch side (or vice versa) tells a different story than clean / clean or dirty / dirty.
- **Snapshot evidence as you go.** Every PromQL query, every counter read, every log tail — snapshot URLs or committed excerpts. "I remember the counter was X" is not evidence.
- **Clock budget.** You have 30 minutes until the training job's watchdog fires. The walk is designed to produce a verdict in less. If you find yourself heading into minute 20 without a verdict, consider: is the triage stuck, or is the hang itself unusual?
- **Verdict is specific.** "Fabric problem" is not specific. "HCA `mlx5_3` on `dgx-022` port 1: FEC uncorrectable blocks, matched on leaf-rail0-r20 port Ethernet17" is specific.
- **"Not fabric" is a valid verdict.** If the evidence points at a data loader or at a GPU-kernel hang, hand off cleanly and document what you ruled out. Chapter 10's post-mortem template includes the exoneration case.

## Acceptance criteria

You pass if `exercise-04/hang-walk.md` has:

- [ ] Section 1 with context + tool-access confirmation.
- [ ] Section 2 covering all seven Chapter 7 steps, each with command / evidence / conclusion.
- [ ] Section 3: a root-cause verdict specific to a device, port, or configuration.
- [ ] Section 4: remediation applied + reproduction evidence + real-workload verification.
- [ ] Section 5 (if hardware root cause): vendor-engagement packet with device attribution, counter evidence from both ends, specific ask.
- [ ] Section 6 retrospective with the five retrospective answers (protocol hits, gaps, tooling, gate proposal, time retro).
- [ ] Section 7: handoff block for the training team.
- [ ] Every command run is included verbatim.
- [ ] Every counter claim is backed by snapshot or committed file.
- [ ] Any claim not verifiable against the primary source is marked `<!-- needs-research: ... -->`.
- [ ] Total length 1,500–3,500 words. Snapshots and tables do not count.

## Stretch goals

- **Second incident of a different class.** Chapter 7's reference walk is one fabric scenario. Run a second walk through a *different* class — a data-loader stall that looks like a hang but is actually a storage incident, or a CUDA kernel hang (XID 31) that looks like a fabric issue. Document both.
- **Dashboard automation.** Convert the manual walk into a Grafana dashboard variable / drill-down so the next on-call rotation can click, not type. Commit the dashboard JSON.
- **Flight Recorder analysis tool.** Write a small tool that reads a directory of Flight Recorder dumps and emits (ranks with pending collectives, matched rank pairs). Chapter 7's step 1 then becomes one command.
- **Gate proposal.** If the retrospective identifies a counter signature that *should* have been caught at acceptance, pre-write the gate addition for Exercise 7's post-mortem artefact.
- **Time-boxed drill.** Run the drill under a real 30-minute timer. Capture the actual time budget per step. Reflect on where the biggest wins would come from — tooling, playbook, or signal.

## Submission format

Commit to your paired solutions repo as `mod-112/exercise-04/`:

- `hang-walk.md` — the deliverable.
- `snapshots/` — any Grafana screenshots, counter exports, log excerpts you cite.
- `queries.md` — consolidated list of every command / PromQL / query used.
- `vendor-packet.md` — the vendor-engagement packet (if applicable).
- `handoff.md` — the training-team handoff block.
- Optional: `traces/generate.py` and `traces/data.tar.gz` if you synthesised the scenario.
- Optional: `dashboard.json`, `flight-recorder-analyzer/` for stretch goals.
