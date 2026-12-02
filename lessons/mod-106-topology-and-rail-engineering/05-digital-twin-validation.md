# Digital-Twin Validation — NVIDIA Air, Containerlab, Mellanox SX-Simulator

A cabling mistake found in simulation costs minutes. The same mistake found after the optics are installed costs a day, a data-hall trip, and the rack team's weekend. A **digital twin** — a virtual replica of the fabric running the same firmware images, the same routing protocols, and the same configuration — is how you catch mistakes before the optics arrive. This chapter walks you through the three tools that matter in AI networking: **NVIDIA Air** (Ethernet / Spectrum / Cumulus Linux), **Containerlab** (FRR, SONiC, Cumulus, vendor containerised NOSes), and **Mellanox SX-Simulator** / NVIDIA's InfiniBand simulation tools.

Scope: this chapter teaches you *when* each tool fits and *what the workflow looks like*. It does not reproduce every CLI command — the vendor docs are authoritative and move. The workflow is what survives.

Primary references:

- NVIDIA Air (community simulation platform) — [air.nvidia.com](https://air.nvidia.com/) and the user guide at [docs.nvidia.com/networking-ethernet-software/knowledge-base/NVIDIA-Air](https://docs.nvidia.com/networking-ethernet-software/knowledge-base/NVIDIA-Air/).
- Containerlab — [containerlab.dev](https://containerlab.dev/). Open-source network emulation.
- FRRouting — [frrouting.org](https://frrouting.org/). The routing suite used in Cumulus and SONiC.
- SONiC — [sonicfoundation.dev](https://sonicfoundation.dev/) and the [sonic-net GitHub organisation](https://github.com/sonic-net).
- NVIDIA Cumulus Linux docs — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/).
- NVIDIA UFM / OpenSM — [docs.nvidia.com/networking/display/mlnxofedv24010331](https://docs.nvidia.com/networking/display/mlnxofedv24010331) and the UFM product docs on docs.nvidia.com.
- Mellanox *SX-Simulator* and NVIDIA *InfiniBand Simulator* — vendor-specific, available under NVIDIA support agreements. Referenced in internal docs for subnet-manager validation.
- NVIDIA *NetQ* — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/) — the in-fabric telemetry that validates the real deployment matches the simulated one.

## Why simulate at all

The impulse "we'll figure it out when the hardware arrives" is expensive at AI-cluster scale. Three failure classes that a digital twin catches cheap:

1. **Cabling errors.** Rail `X` cable on server 17 landed on a rail-`Y` leaf. Chapter 2's rail-optimised design silently degrades to rail-blind. NCCL performance regresses; the fault is invisible until you know to look for it.
2. **Addressing / routing errors.** EVPN-VXLAN VNI collision across pods; BGP AS numbering wrong; OSPF area mis-assigned; IPv6 link-local collision from a mis-generated MAC. Routing partitions light up after the first real load.
3. **Firmware / NOS version mismatch.** The leaf and spine are running different Cumulus / SONiC releases with subtly different ECMP hashing. Workload performance is bimodal and nobody understands why.

Each class is a day of downtime at best. The simulator catches all three before cable 1 is pulled.

The second reason to simulate is **training** — you can give a new engineer a digital-twin cluster, let them break it, fix it, and reset. Production hardware is not a learning environment.

## Three tools for three jobs

The ecosystem has consolidated around three families. Pick the right one for the job:

| Tool | Best for | Scale limit | Cost / licensing |
|---|---|---|---|
| **NVIDIA Air** | Cumulus Linux / Spectrum-based Ethernet fabrics; multi-site test demos; collaboration | ~100s of devices per topology; fast enough for a pod-scale lab | Free for registered users; NVIDIA-hosted |
| **Containerlab** | Open-source FRR / SONiC / Cumulus (containerised); on-prem or CI/CD-integrated; programmable workflows | Limited by host RAM and container limits (typically ~100–200 nodes on a well-equipped lab server) | Open source; self-hosted |
| **Mellanox SX-Simulator / NVIDIA IB sim** | InfiniBand fabric with real OpenSM / UFM behaviour | Pod-scale (specific limits are in the vendor docs) | NVIDIA support agreement |

**NVIDIA Air** is the fastest path for Ethernet / Spectrum-X design review. Upload a topology YAML, click deploy, get a hosted virtual fabric with real Cumulus Linux VMs that behave like real switches. Good for sharing with vendors or across teams.

**Containerlab** is the right tool when you want the simulator to live in CI/CD — every proposed config change spins up a topology, applies the change, runs a test suite, tears down. It is the automation-friendly choice.

**SX-Simulator / IB simulator** is the only option for InfiniBand because IB's subnet-manager-driven topology discovery and routing is not reproduced in general-purpose Ethernet simulators. If your fabric is Quantum-2 / Quantum-X800 / NDR / XDR, you need this family.

Most AI shops end up with both an Ethernet and an IB tool. A rail-optimised fat-tree pre-deploy uses the IB simulator for the subnet / routing checks and Containerlab for the storage / management plane.

## The standard pre-deploy validation workflow

A workflow that ships the pod with high confidence looks like this, independent of which tool executes each step.

### Step 1 — Author the topology machine-readably

Your source of truth is a topology description — YAML, JSON, or a vendor-specific format. It names:

- Every switch (hostname, role, position, firmware).
- Every port (name, speed, link to other side).
- Every end-host (role: GPU server / storage node / management node).
- Every cable (two endpoints, type: DAC / AOC / DR4 / etc.).

In NVIDIA Air this is an Air topology YAML. In Containerlab this is a `topology.clab.yaml`. In SX-Simulator it is a `topology.txt` in the Mellanox fabric-description format. **One source of truth, machine-readable, version-controlled.** The physical cable tags, the vendor port-maps, and the simulator all consume the same file.

### Step 2 — Generate configurations from the topology

A code-generator renders per-switch config from the topology. For a Cumulus Linux leaf, this emits `/etc/network/interfaces` snippets, FRR `frr.conf`, and `/etc/cumulus/*.conf`. For SONiC it emits `config_db.json`. For InfiniBand it emits OpenSM policy files. This is typically a small Python / Jinja2 pipeline — see Chapter 1 of any *Network as Code* book for the pattern.

The generator is **deterministic**: same topology → same configs. If a human needs to override, they override in the generator's input, not in the output. Hand-edits to the per-switch config are lost at the next regeneration.

### Step 3 — Deploy to simulator

Push the generated configs into the simulator. For Air: upload topology + per-device startup configs. For Containerlab: `containerlab deploy -t topology.clab.yaml`. For SX-Simulator: launch the OpenSM process pointing at the simulated fabric.

### Step 4 — Run the validation suite

A set of tests you run on every topology revision. Standard suite for an AI fat-tree:

1. **Reachability**. Ping every host from every other host (v4 and v6). On an IB fabric, `ibhosts` / `ibnetdiscover` lists every endpoint.
2. **Routing tables**. BGP peers up on every leaf-spine pair; ECMP next-hops populated correctly; OSPF areas joined. On IB: subnet manager master elected; subnet discovered; MFTs (multicast forwarding tables) populated.
3. **Rail alignment check**. For each GPU NIC, verify the leaf it is connected to is in the rail-correct leaf set. This is the single highest-value check — Chapter 2's rail boundary materialised as a test.
4. **ECMP distribution**. Synthetic traffic from one side of the bisection to the other; verify no spine is 10× hotter than another. Catches ECMP hash polarisation (`mod-107`).
5. **Fault injection**. Take a leaf down; verify routing re-converges; verify no partition. Take a spine down; same. Take a super-spine link down; verify fallback paths engage.
6. **Config diff against the previous known-good**. Did any unexpected config land?

The suite is scripted and runs end-to-end in under an hour on a pod-scale topology. Ten minutes for a two-tier pod.

### Step 5 — Attach suite results to the pre-deploy review packet

Design-review approval is gated on a passing suite. "Here are the passing test logs from the digital twin for this topology revision, dated `2026-12-02`" is the artefact.

### Step 6 — Ship to the floor with a cabling diagram generated from the same source

The cable-list the installers use is also generated from the topology. One file to rule them all.

### Step 7 — Validate the real deployment against the simulated expectation

On day 1 with real hardware, run the equivalent of the test suite against the real fabric and diff against the simulation. Any delta is a cabling mistake or a firmware-version issue. NetQ (Cumulus / NVIDIA) and UFM (IB) are the tools that make this diff automatic.

## NVIDIA Air — specifics

Air is NVIDIA's hosted multi-tenant simulation platform. You create an account, upload a topology (or clone a reference template), and Air provisions virtualised Cumulus Linux VMs behind a web console.

**Strengths.**

- **Zero infrastructure on your side.** No server to buy, no storage to allocate.
- **Shareable.** Give a colleague or a vendor a link to your topology; they get the same cluster.
- **Reference topologies.** Air ships ready-made rail-optimised fat-tree templates sized from one-SU to multi-SU. Use them as starting points.
- **Correct NOS behaviour.** The VMs are the same Cumulus Linux images as the real switches, running FRR / Netlink / sysfs. BGP timer tweaks behave the same as on bare metal.

**Limits.**

- **Not InfiniBand.** Air is an Ethernet / Cumulus platform. IB fabric simulation lives elsewhere.
- **Finite scale.** A topology with hundreds of VMs is the cap; a 4096-GPU reference SuperPOD is at or past the limit of a single Air topology.
- **Hosted means dependency.** Your test fabric lives on NVIDIA infrastructure. If you need an airgap lab, use Containerlab.

Air is the recommended starting point when "we need to show the sales engineer what the pod looks like after the config change" or "we need a classroom lab for 5 new hires."

## Containerlab — specifics

Containerlab runs network images as Docker containers on a single Linux host, wiring them together with virtual Ethernet links. It supports FRR, SONiC, Cumulus, Juniper cRPD, Cisco cEOS (where licensable), and a long tail of other vendor images.

**Strengths.**

- **Automation-friendly.** A `topology.clab.yaml` + a script that calls `containerlab deploy` is the full lab. Fits into CI/CD, pre-merge, nightly.
- **Rich node types.** Mix a real-ish FRR routing stack with Linux end-hosts simulating GPU servers; add `iperf3` generators; add Grafana / Prometheus monitoring in the same topology.
- **Self-hosted.** Runs on any Linux box with enough RAM and CPUs; no cloud dependency.

**Limits.**

- **Scale is RAM-bound.** Big labs need big hosts. 200 nodes on 128 GB RAM is realistic; 1000 nodes needs engineering.
- **Not every vendor's NOS is Docker-packaged.** Some switches require licensed images; some have no containerised build at all.
- **Virtual datapath is software.** Throughput numbers from Containerlab are not real-hardware numbers; use it for control-plane validation, not performance measurement.

Containerlab is the recommended tool when "every topology change lands in git and triggers a validation run on push."

### Containerlab for rail-optimised validation

A minimal Containerlab topology for a one-SU H100 rail-optimised fat-tree, in pseudo-form:

```yaml
name: ai-pod-1su
topology:
  nodes:
    # 8 rail-X leaves
    leaf-r0: { kind: cumulus_cvx, image: cumulus/cumulus-linux:<version> }
    leaf-r1: { kind: cumulus_cvx, image: cumulus/cumulus-linux:<version> }
    # ... six more leaves ...
    # 8 rail-X spines (1 per rail at SU scale)
    spine-r0: { kind: cumulus_cvx, image: cumulus/cumulus-linux:<version> }
    # ... seven more spines ...
    # 32 "servers" with 8 NICs each
    srv-01: { kind: linux, image: alpine }
    # ... 31 more servers ...
  links:
    # Server 1 nic0 → leaf-r0 port 1
    - endpoints: ["srv-01:eth0", "leaf-r0:swp1"]
    - endpoints: ["srv-01:eth1", "leaf-r1:swp1"]
    # ... etc; generated from the rail-optimised wiring rule
    # Each leaf uplinks to its rail's spine(s)
    - endpoints: ["leaf-r0:swp33", "spine-r0:swp1"]
    # ... etc
```

Real topologies are generated by a Python script that iterates the wiring rule; nobody writes 500+ link lines by hand.

Once deployed, FRR comes up with BGP peering; a test script pings between every server pair; a rail-alignment checker reads `lldpctl` on every server and asserts `swp1↔leaf-r0`, `swp2↔leaf-r1`, etc.

## Mellanox SX-Simulator and InfiniBand digital twin

InfiniBand's subnet manager (OpenSM / UFM — `mod-103`) is a different beast from Ethernet routing. The subnet manager:

- Discovers the physical topology via SMI (subnet management interface) packets.
- Assigns LIDs (local IDs) to every port.
- Computes routes per LID into every switch's linear forwarding table (LFT).
- Tracks state changes and re-routes as needed.

Simulating this requires the real OpenSM / UFM process talking to a simulated fabric that answers SMI queries truthfully. NVIDIA / Mellanox have offered **SX-Simulator** (and newer successors) for exactly this: a Linux-hostable binary that emulates a Mellanox IB fabric at the SMA protocol level, lets OpenSM run against it, and reports on the discovered topology, computed routes, and policy outcomes.

**What SX-Simulator validates** (sampled; exact feature set is in the vendor docs):

- **Topology discovery**. Does OpenSM see the fabric you drew?
- **Subnet routing**. Do LFTs populate correctly? Any port reach any other port?
- **Multicast routing**. For SHARP's aggregation trees (`mod-103` Chapter 4), the multicast trees land on the right ports?
- **Policy**. Partition keys (P_Keys), service levels (SLs), and QoS maps apply as intended?
- **Failure response**. Simulate a link flap; does the subnet converge?

For a Quantum-2 or Quantum-X800 fat-tree build, running the real OpenSM against the IB simulator is the equivalent of running FRR against Containerlab. The output is a routing-and-policy certification of the design.

### How IB simulation differs from Ethernet simulation

- IB is **subnet-manager-driven**, not distributed-protocol-driven. The output of the simulator is the SM's view of the fabric, not individual switch config files.
- IB's **routing algorithm** is itself a design choice (UpDown, fat-tree-aware, DFSSSP, adaptive). The simulator exercises the chosen algorithm.
- **LID space** is a resource. 48k LIDs per subnet (standard) is hard-coded; the simulator catches LID-exhaustion on large multi-pod designs.
- **SHARP tree construction** is also SM-driven. The simulator verifies SHARP's aggregation trees land where NCCL expects them.

If your fabric is IB, you need the IB simulator. There is no credible substitute.

## Integration with observability — NetQ and UFM

The last step of the workflow ("validate real deployment against simulation") depends on getting the same telemetry from both. Two tools make this easy:

- **NVIDIA NetQ** for Ethernet / Cumulus. Agents on every switch stream LLDP, routing, counter, and event data to a central store. You can query "show me every link where the LLDP neighbour does not match the topology description" — a one-shot cabling checker.
- **NVIDIA UFM** for InfiniBand. The same role — subnet-wide state, counter streaming, event correlation. Includes SHARP management and detailed link-health analytics.

The workflow's power-user move: feed the topology description (same file as Step 1) into NetQ / UFM as the "expected state," and the tool flags every real-world deviation. "Four cables in the wrong leaf, two links at degraded speed, one spine on a stale firmware version" — all surfaced automatically on day 1 of deployment.

`mod-109` (fabric observability and telemetry) is the full treatment of these tools.

## Common digital-twin anti-patterns

1. **Simulator drift from reality**. The simulator is running NOS version 5.3; the real hardware is on 5.5. Features differ. Pin the version in the topology YAML and align procurement.
2. **Config written by hand on the simulator and copy-pasted to reality.** The config generator is the authority; hand-edits do not survive the next regeneration. Make the generator deterministic and the only path.
3. **Testing happy-path only**. The suite must include fault injection. Skipping fault injection means you test only the things that would have worked anyway.
4. **Treating the simulator as a sandbox**. The simulator is a production artefact — the test suite blocks design-review approval, not an optional check.
5. **Not running the suite before hardware arrives**. The whole point is to be done before the optics are in the rack. Schedule it.
6. **Simulating the control plane but not the data plane sanity**. For AI, the data plane is more than "packets reach the destination" — it is "the bandwidth across a bisection matches the design." That data-plane claim comes from on-hardware nccl-tests after deployment (`mod-105` + `mod-112`); the simulator only certifies the control plane.

## When the digital twin is not enough

Two classes of problem the digital twin cannot catch:

1. **Optical margin issues**. A 100 m DR4 run passing at 1.5 dB margin on paper but at 0.5 dB in reality because the duct bend-radius is too tight. `mod-109` + `mlxlink` is where you find these.
2. **GPU / NIC firmware interactions**. A specific CX-7 firmware + specific GPU kernel + specific NCCL version combination that mis-handles PFC pause frames. `mod-112` qualification lives in reality, on real GPUs.

The digital twin does the control-plane and topology correctness. The physical bring-up does the optics / firmware / silicon. Both are required.

## Summary

- **Digital twin** = virtual replica of the fabric running the real firmware images, consuming the same topology description. Catches cabling, addressing, routing, and firmware-mismatch mistakes before hardware is in the rack.
- **Three tool families.** **NVIDIA Air** (Ethernet / Cumulus, hosted, fast for demos). **Containerlab** (open-source, self-hosted, CI/CD-friendly, broad NOS support). **Mellanox SX-Simulator / NVIDIA IB sim** (the only option for InfiniBand because of OpenSM / UFM semantics).
- **The workflow.** One topology description → generated per-device configs → deploy to simulator → run validation suite → attach results to design review → ship cable diagram from the same source → validate real deployment against expectation on day 1.
- **The validation suite.** Reachability, routing tables, rail alignment, ECMP distribution, fault injection, config diff. Scripted; under an hour on a pod.
- **IB simulation** is a different domain — the subnet manager is the system under test. The simulator certifies the SM's routing and policy decisions.
- **Observability integration.** NetQ (Ethernet) and UFM (IB) consume the same topology description as "expected state" and flag real-world deviations — automatic cabling verifier on day 1.
- **Six anti-patterns.** Version drift, hand-edits, happy-path-only testing, treating-as-sandbox, delaying-until-after-hardware, confusing-control-plane-with-data-plane.
- The twin certifies control-plane correctness; `mod-112` qualification certifies the data plane.
