# exercise-04: Digital-Twin Validation With NVIDIA Air and Containerlab

**Estimated effort:** 3 hours

## Objective

Build a **working digital twin** of a small (1-SU to 2-SU) rail-optimised fat-tree, run the standard validation suite, and *catch three deliberately-injected mistakes*. End state — you can hand a pod design to the data-centre team with a passing digital-twin test report attached, and you know viscerally what it feels like when the twin flags a real cabling bug.

## Prerequisites

- Chapter `05-digital-twin-validation.md`.
- Exercise 02 completed (you have a `topology.yaml` or equivalent to work with).
- A Linux host with Docker installed (for Containerlab) **or** a free [NVIDIA Air](https://air.nvidia.com/) account (for the hosted option).
- Familiarity with FRR or Cumulus Linux CLI at a basic level.
- Optional: UFM / OpenSM access or an SX-Simulator setup for the IB stretch goal.

## Problem statement

You've drawn a rail-optimised fat-tree (Exercise 02). Procurement is ready to place the switch order. Before they do, you must validate the design in a digital twin and attach a passing test report to the design-review packet.

The required workflow:

1. **Deploy the topology** in NVIDIA Air (preferred for a reference Spectrum-X / Cumulus pod) or Containerlab (preferred for an open-source lab or CI/CD integration). Pick one; justify the choice in your submission.
2. **Generate per-device configs** from the topology description (small Python / Jinja2 script is fine). At minimum: per-switch FRR BGP config, interface config, and MTU. All leaves and spines come up with a basic underlay routing session.
3. **Run the five-item validation suite** from Chapter 5:
    - Reachability (every "server" pings every other "server").
    - Routing-table correctness (BGP peerings up; ECMP next-hops present).
    - Rail-alignment check (LLDP neighbour of each server-port is a leaf in the correct rail-set).
    - ECMP distribution (generate synthetic cross-rail traffic; verify spines are approximately balanced).
    - Fault injection (take a leaf down; verify re-convergence; verify no partition).
4. **Inject three deliberate mistakes** and demonstrate the suite catches each. Example mistakes:
    - A cable moved from the rail-correct leaf to a different rail's leaf.
    - A BGP AS number miscopied on one spine.
    - An MTU mismatch on one link (leaf side 9000, spine side 1500).
5. **Produce a test report** showing initial pass, each injected failure flagged by the suite, and final pass after remediation.

Keep the scale small — one or two SU (~8–16 leaves, 1–2 spines per rail, 32–64 "servers") is enough to exercise all the mechanics without exceeding Air's or Containerlab's free-tier scale.

## Requirements

Deliver `digital-twin-report.md` containing:

1. **Tool selection and justification.** Why Air or why Containerlab, in 100 words.

2. **The topology deployed.** Reference your Exercise 02 `topology.yaml` or produce a smaller equivalent for the exercise's 1–2 SU scope. Show the per-device config template.

3. **The validation-suite scripts.** Source-controlled. For each of the five suite items, a script that runs it against the twin and produces a pass/fail report line.

4. **Initial test pass output.** All five items green.

5. **Three mistake-injection experiments.** For each:
    - What you did (e.g., "re-cabled server 17's port 3 to leaf-r5-01 instead of leaf-r3-01").
    - What the suite reported ("rail-alignment check failed for cable `cab-137`, expected `leaf-r3-01`, saw `leaf-r5-01`").
    - What you did to remediate.
    - Re-run output showing the restored pass.

6. **Four observations** on the experience: (a) which test item took longest to implement and why; (b) which mistake would have been caught naturally at bring-up anyway and which would have gone undetected; (c) which test felt redundant; (d) what you would add to the suite in the next iteration.

## Starter guidance

- **Topology scale**. Don't try to boot a 128-server Containerlab topology on a 32 GB laptop. One SU (32 servers × 8 NICs + 8 leaves + 8 spines ≈ 48 devices + 32 server-equivalents) is the practical cap on modest hardware. Air is more forgiving but still has a finite per-topology limit.
- **Server "stand-ins"**. For Containerlab, use `linux/alpine` containers with LLDP enabled to represent GPU servers. They don't do NCCL, but they do carry MAC/IP and participate in LLDP and ICMP — sufficient for the validation suite.
- **Routing choice**. Underlay BGP (eBGP leaf-spine, as in Cumulus / SONiC reference architectures) is the simplest option. OSPF is also fine. No overlay is required for this exercise (Chapter 6 of `mod-104` covers EVPN-VXLAN).
- **Rail-alignment check**. Reduces to: for each server, read LLDP neighbour on each NIC; assert that NIC `X`'s neighbour is in the set `leaf-r{X}-*`. A simple Python script walking `lldpctl` JSON output.
- **Fault injection in Containerlab**. `containerlab exec` or `docker exec` into a node and bring an interface down with `ip link set swpN down`. Watch BGP re-converge; re-run reachability.
- **Fault injection in Air**. Air's UI supports simulating link failures; see the Air user guide.
- **Config generation**. For each leaf, generate a config with its BGP AS, its interface list, MTU 9216. A Jinja2 template with a 10-line context is sufficient.
- **Avoid**: writing the entire validation suite as a single monolithic script. Keep each item independently runnable so you can report pass/fail granularly.

## Acceptance criteria

You pass if your `digital-twin-report.md` has **all** of:

- [ ] Tool choice stated and justified.
- [ ] Topology description showing at least 1 SU of a rail-optimised fat-tree.
- [ ] Per-device config generation script committed.
- [ ] Five validation-suite scripts, independently runnable.
- [ ] Initial all-green run output.
- [ ] Three mistake-injection experiments, each with before-state, mistake, suite output, remediation, after-state.
- [ ] Four observations on the experience.
- [ ] A screenshot or terminal output showing the running simulator (visual proof that the twin is real).

## Stretch goals

- **Automate end-to-end.** A single `make validate` target that deploys, runs the suite, and tears down. Suitable for CI/CD integration. Add a GitHub Actions workflow (or equivalent) that runs the suite on every PR.
- **IB digital twin.** If you have access to SX-Simulator or NVIDIA's IB simulation tools, re-do the exercise on an InfiniBand fabric. Note how the validation suite shape differs — subnet-manager topology discovery replaces BGP peering, LFT verification replaces ECMP distribution, SHARP tree construction becomes a new check.
- **Expected-state vs. observed-state diff.** Extend the rail-alignment check to generate a full expected-LLDP-topology from the `topology.yaml` and diff against the simulator's observed LLDP. Any delta is a mis-cable.
- **Day-1 integration.** Describe (in text) how you would run the same suite against the real hardware on day 1 of deployment. Which tools? NetQ? UFM? What's the diff script?
- **Scale test.** Stretch Containerlab to 2 SU or 4 SU if your host hardware supports it. Report where resource limits bite.

## Submission format

Commit to your paired solutions repo as `mod-106/exercise-04/`:

- `digital-twin-report.md` — the deliverable.
- `topology/` — the topology files (reused or adapted from Exercise 02).
- `configs/` — generated per-device configs.
- `suite/` — the five validation scripts.
- `runs/` — output logs from the initial pass, each mistake experiment, and final re-pass.
- `README.md` — how to reproduce the experiment start-to-finish.
