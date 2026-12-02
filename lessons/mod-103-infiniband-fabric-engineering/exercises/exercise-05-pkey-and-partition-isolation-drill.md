# exercise-05: pKey and Partition Isolation Drill

**Estimated effort:** 2 hours

## Objective

Design and execute a **tenant isolation drill** on an InfiniBand fabric — define the partitions, push them via the SM, prove reachability inside a tenant, prove *non*-reachability across tenants, and document the configuration + audit trail.

The deliverable is a report that another engineer could use to onboard a new tenant onto the fabric: the configuration diff, the verification commands, and the specific evidence of isolation.

## Prerequisites

- Chapter `05-pkey-and-service-level-isolation.md`.
- Chapter `03-subnet-manager-opensm-ufm.md` (for the SM reload mechanics).
- Access to an IB fabric with an SM you can modify (lab, test pod, or `ibsim`-simulated).
- Three IB hosts (or three ports on two hosts), to model three tenants.
- `perftest`, `smpquery`, `ibdiagnet`.

## Problem statement

Your organisation has one existing single-tenant IB fabric that will soon need to host three tenants simultaneously:

- **Tenant A** — production training, on nodes N1-N2.
- **Tenant B** — research, on nodes N3-N4.
- **Tenant C** — inference workloads sharing a storage backend with Tenant A.

Design the partition scheme, implement it, prove it works, prove it isolates.

## Requirements

Deliver `isolation-drill.md` plus the artefacts below.

### 1. The partition design

A one-section design document that states:

- The pKey value you chose for each tenant (plus the SHARP service pKey and the storage shared pKey).
- Why those values (e.g., keep outside 0xFFFF / 0x7FFF defaults; group by convention; audit via directory).
- Full-vs-limited membership for each GUID/tenant combination.
- Any SL-to-VL mapping decisions (compute vs. storage SL/VL separation).
- The rationale for Tenant A / Tenant C sharing the Storage pKey as full members while Tenant B is excluded.

### 2. The configuration diff

Produce the `partitions.conf` diff that implements the design. If you are on UFM, produce the equivalent policy API call set or the UI steps.

Annotate each entry:

- The pKey value.
- The flags (`ipoib`, `rate`, `mtu`, `defmember`).
- The GUIDs that are full vs. limited members.

### 3. Push and verify

Push the config (`kill -HUP $(pidof opensm)` or UFM API) and record:

- `sminfo` showing the SM is still master post-push.
- `smpquery pkeys` for each of the five test ports (N1-N4).
- `cat /sys/class/infiniband/mlx5_0/ports/1/pkeys/*` on each host confirming the correct pKey table.
- `ibdiagnet --pc_mode pkey_check` output.

### 4. Positive test — within-tenant reachability

For each tenant, pick two nodes in the tenant and run `ib_write_bw` with the correct pKey. Record the full command and the output. Each must succeed at line rate.

### 5. Negative test — cross-tenant isolation

Run `ib_write_bw` in *every* cross-tenant pair:

- N1 (tenant A) → N3 (tenant B) — must fail.
- N1 (tenant A) → N4 (tenant B) — must fail.
- N3 (tenant B) → N4 (tenant C's shared storage) — must fail.
- N2 (tenant A) → shared storage host — must succeed.
- etc.

For each, record the command and the *exact error signature* — the point of the drill is to have evidence of isolation.

### 6. Switch-side drop verification

Confirm the switch is actually dropping the cross-tenant packets (not the HCA silently refusing to send):

- Pre-run: `perfquery -x <switch_lid> <port>` to snapshot counters.
- Trigger a cross-tenant attempt.
- Post-run: `perfquery -x <switch_lid> <port>` and show `PortRcvDiscards` ticked.

If the HCA is refusing to send, `PortXmit*` on the source will not increase; in the correct `part_enforce both` configuration, the HCA will refuse (first line of defence) *and* the switch-side counter stays flat for that attempt but would tick if the HCA were compromised. Document both expected cases.

### 7. Audit trail

Produce a `tenants.yaml` (or JSON) directory entry that captures:

- Tenant name, pKey value, GUID list, SL assignment, SHARP enabled yes/no.
- Timestamp of provisioning.
- Change-request / ticket reference (fake, if simulating).

The intent is to practice the operational hygiene — pKey-to-tenant mapping lives in your SOR, not in your head.

## Starter guidance

- Begin by drawing the partition table on paper before touching any configs. Mistakes here are not catastrophic (SM reload is recoverable) but can cause transient outages for *other* tenants on a shared fabric; think twice.
- Pick pKey values that are not already in use. `smpquery pkeys` on an existing port tells you what's there.
- When pushing to OpenSM, `kill -HUP` re-reads without restart. If you restart `opensm`, every port briefly transitions through INIT during the first sweep.
- For the negative test, `ib_write_bw` typically fails with a path-record query error when pKey is wrong — the Communication Manager can't find a route because the pKey membership prevents it. Note the specific error.
- Take care with the storage pKey: Tenant A and Tenant C being full members while Tenant B is excluded is the common "shared storage" pattern. Validate by having Tenant B try to reach storage.
- If using `ibsim`, you can model the whole thing without touching production — recommended for the first pass.

## Acceptance criteria

You pass if your drill report has **all** of:

- [ ] Partition design covers all pKeys needed (tenant pKeys, SHARP service pKey, storage pKey, default pKey retention or removal).
- [ ] The `partitions.conf` diff (or UFM API calls) implements the design precisely.
- [ ] Post-push verification shows the correct pKey table on every host (output captured).
- [ ] Every positive test succeeded at line rate — captured command + output.
- [ ] Every negative test failed with a specific documented error signature — no cross-tenant traffic succeeded.
- [ ] `PortRcvDiscards` counter evidence captured for at least one cross-tenant drop.
- [ ] The directory entry (`tenants.yaml`) is a realistic, structured record that a colleague could use.
- [ ] A reader can follow your report end-to-end and reproduce the drill without seeing your fabric.

## Stretch goals

- **SHARP tree isolation verification.** With Tenant A and Tenant B both SHARP-enabled on their own pKeys, confirm from UFM / `sharp_am` logs that each tenant has its own tree and that the trees do not overlap at the switch level.
- **SL / VL separation verification.** Beyond pKey, show that Tenant A's bulk compute SL and the Storage SL are on different VLs. Measure congestion isolation by generating a storage-SL microburst while monitoring the compute SL's bandwidth; show no interference.
- **Partition reload race.** Measure the *latency* of a `kill -HUP` partition reload — the time from HUP sent to pKey table updated on every port. Capture this for your runbook.
- **Audit-log export.** Add a section that exports the state suitable for an external audit tool — every partition membership as a structured record. Think like SOC 2.
- **Multi-SM consistency.** With primary + standby SM both configured, kill the primary during the push and confirm the standby's partitions table is also correct after promotion. The point: both SMs must converge on the same partition state.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-05/`:

- `isolation-drill.md` — the writeup.
- `partitions.conf` — the final config (or UFM policy export).
- `verification/` — `sminfo`, `smpquery`, `ibdiagnet`, and `/sys/class/.../pkeys/*` outputs.
- `positive/`, `negative/` — per-test perftest outputs.
- `counters/` — per-port `perfquery` snapshots pre/post.
- `tenants.yaml` — the directory entry.
- `sources.md` — any cited documentation.
