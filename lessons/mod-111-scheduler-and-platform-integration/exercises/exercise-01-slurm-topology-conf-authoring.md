# exercise-01: Slurm Topology Conf Authoring

**Estimated effort:** 2 hours

## Objective

Produce a reproducible `topology.conf` for a specified leaf-spine AI cluster, generated from a discovery source (`ibnetdiscover` or NetQ LLDP) and validated against the fabric with `ibtracert` or an LLDP spot-check. Also author the regeneration tooling and the post-allocation hook that will catch drift between `topology.conf` and the live fabric.

This is the exercise that produces the single most load-bearing scheduler input for the rest of the module: every subsequent Slurm placement decision reads this file.

## Prerequisites

- Chapter `01-topology-aware-slurm.md` — plugin, file shape, `--switches`, PMIx bootstrap.
- `mod-106-topology-and-rail-engineering` — the rail / leaf / spine naming convention this file encodes.
- Access to **one** of:
  - A real IB subnet where you can run `ibnetdiscover` and `ibtracert`.
  - A real Ethernet fabric where you can query LLDP (`lldpcli`, `netq`, or vendor equivalent).
  - A simulator: an `ibnetdiscover` output file + an `ibtracert` captured session, both committed into the repo, for a representative 2-leaf / 1-spine topology. At least one simulated option is fine for this exercise; the tooling is the deliverable.
- Slurm 23.11 or newer (either installed or inspected via docs if you're working against a simulator).

## Problem statement

### The target cluster

Pick one of the two variants below. Both are fictitious reference clusters; the tooling you produce should generalise.

**Variant A — InfiniBand, 2 rails, 32 hosts.** Each host is a DGX-H100 with 4 HCAs; two rails wired in this exercise. One leaf per rail per rack, two racks. One spine per rail.

```
Rack 1: dgx-001..dgx-016    Rack 2: dgx-017..dgx-032
Leaves (rail 0): leaf-rail0-r1, leaf-rail0-r2
Leaves (rail 1): leaf-rail1-r1, leaf-rail1-r2
Spines:          spine-rail0-01, spine-rail1-01
```

**Variant B — RoCE / Spectrum-X, 2 rails, 32 hosts.** Same physical shape; discovery is LLDP via NetQ.

### Deliverables

Commit to `exercise-01/` in your paired solutions repo:

- `topology-gen.py` (or equivalent) — the discovery-to-`topology.conf` converter.
- `discovery/` — a captured discovery snapshot (`ibnetdiscover-<date>.txt` or `netq-lldp-<date>.json`) used as input.
- `topology.conf` — the generated file, ready to drop into `/etc/slurm/`.
- `README.md` — how to run the generator, how to validate the output, how to deploy.
- `validate.sh` — the post-allocation hook script (see below).

## Requirements

### 1. Discovery → `topology.conf` generator

- Reads a committed discovery snapshot from `discovery/`.
- Emits `SwitchName=` / `Switches=` / `Nodes=` records matching the Chapter 1 schema.
- Collapses contiguous host ranges into `dgx-[NNN-MMM]` hostlist form.
- Writes a `# Generated from <source> on <date> by <commit-sha>` header; the file must be identifiably generated and not hand-edited.
- Is idempotent — running the generator twice with the same input produces byte-identical output.

### 2. Cross-check against ground truth

Pick two host pairs that should route via different spine switches. For each pair, run `ibtracert <src-lid> <dst-lid>` (variant A) or `netq trace <src> <dst>` (variant B) and record the observed path. Compare the actual path to the one implied by your generated `topology.conf`. Discrepancies must be *resolved before the file ships* — document the resolution.

### 3. Deployment-ready file

The output `topology.conf` must:

- Parse cleanly with `slurmctld -T` (test-mode syntax check) or equivalent syntax validation.
- Have at least one explicit root switch per rail.
- Leave no host unreferenced; every node in your inventory appears under exactly one leaf per rail.
- Mark the "DO NOT HAND-EDIT" discipline in the header and a pointer to the generator.

### 4. The validate.sh post-allocation hook

A script that a Slurm `PrologSlurmctld` (or epilog, or a per-job wrapper) could call after `sbatch` to verify the placement:

- Takes `$SLURM_JOB_NODELIST` as input.
- Computes the LCA of those nodes from `topology.conf`.
- Independently computes the LCA from `ibtracert` / LLDP.
- Writes a one-line entry to a log with pass / fail + the expected and observed LCA.

For this exercise the hook can be a shell script or Python; no need to actually wire it into slurmctld — demonstrate it running against one real allocation (or a synthesised nodelist against the simulated discovery).

### 5. One `--switches` demo

Submit (or simulate) three job submissions against the generated topology:

- `--nodes=16 --switches=1` — must fit under one leaf.
- `--nodes=16 --switches=2@00:05:00` — must fit under ≤ 2 leaves, wait up to 5 min.
- `--nodes=32 --switches=4@00:10:00` — must fit under ≤ 4 leaves, wait up to 10 min.

For each, show `scontrol show job <jobid>` output (or the simulator's equivalent) demonstrating that the scheduler's chosen node list satisfies the constraint.

## Starter guidance

- **Treat the generator as production code.** It will be re-run on every fabric change; the correctness of your `topology.conf` across six months depends on it being deterministic and reviewed.
- **The Chapter 1 schema is complete but terse.** Open `topology.conf(5)` and `topology.html` on the SchedMD site side-by-side with Chapter 1; some edge cases (hierarchical switch groups, empty `Switches=` lists) are documented there, not here.
- **`ibnetdiscover` output is noisy.** Besides leaf / spine, you will see HCA entries, switch management ports, and loopback links. Filter aggressively; unit-test the filter.
- **Hostlist expression correctness.** `dgx-[001-016,018-032]` is a legal expansion when dgx-017 is missing; your generator should produce it rather than one record per host. Slurm's `scontrol show hostnames` is a good cross-check.
- **Variant B LLDP discovery is per-leaf, not fabric-wide.** You need to join LLDP output from every switch or ingest from NetQ's fabric API. Account for the different data shape vs. `ibnetdiscover`.
- **Keep the generator stateless.** The input is exactly one discovery snapshot; the output is exactly one `topology.conf`. Avoid caching, incremental updates, "smart" merges with previous output — they produce bugs you cannot reproduce.
- **A simulated `ibnetdiscover` output is easy to generate by hand**: six switches, thirty-two hosts, deterministic GUIDs. Put it in `discovery/ibnetdiscover-sim.txt` and keep the simulator-vs-real paths identical in your generator.

## Acceptance criteria

You pass if `exercise-01/` contains:

- [ ] `topology-gen.py` (or equivalent): idempotent, reads from `discovery/`, writes `topology.conf`.
- [ ] A committed discovery snapshot in `discovery/` that produced the included `topology.conf`.
- [ ] `topology.conf` that:
  - [ ] Has a header pointing to the generator + commit.
  - [ ] Parses without syntax error.
  - [ ] Declares at least one root per rail.
  - [ ] Covers every host in the inventory.
- [ ] A cross-check record (one file or section) comparing two host-pair predictions against `ibtracert` / LLDP ground truth.
- [ ] `validate.sh`: computes expected vs observed LCA for a real (or simulated) nodelist; writes pass/fail log.
- [ ] A one-page `README.md` documenting the regeneration workflow (on fabric change: re-capture discovery, run generator, diff, review, deploy).
- [ ] Three `--switches` demo submissions with `scontrol show job` output demonstrating the constraint was honoured.
- [ ] Any factual claim that cannot be verified against the SchedMD docs or primary spec is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Three-level tree.** Extend the generator to produce super-spine records for a cluster with a two-tier spine layer. Validate against a simulated discovery snapshot.
- **topology/block plugin.** Re-emit the same topology against the `topology/block` plugin instead of `topology/tree`. Document the shape difference and which workload class each favours.
- **Diff-and-review bot.** Wrap the generator in CI: on every change to `discovery/`, re-generate, open a PR against `topology.conf` with a diff. Fail the CI if the diff removes a host without an accompanying note in the PR description.
- **Rail-aware generator.** On a 4-rail fabric, emit one tree per rail *and* a joined view that exposes rail affinity to the scheduler. Compare placement quality (p99 collective latency) between the two representations using Chapter 1's validation loop.

## Submission format

Commit to your paired solutions repo as `mod-111/exercise-01/`:

- `topology-gen.py` — the generator (or equivalent).
- `discovery/` — the snapshot(s).
- `topology.conf` — the generated file.
- `validate.sh` — the post-allocation validation hook.
- `README.md` — regeneration workflow + acceptance-criteria walkthrough.
- Optional: `stretch/` for any stretch goal.
