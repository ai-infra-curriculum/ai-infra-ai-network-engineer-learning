# Topology-Aware Slurm — `topology.conf`, Job Steps, PMIx Bootstrap

A training job asks for 512 GPUs on a 4,096-GPU fabric. The scheduler has 60 valid placements that satisfy "512 free GPUs" but only a handful that satisfy "512 GPUs whose leaves share one or two spines so the AllReduce does not cross every rail." If the scheduler does not know the fabric, it will give you the first match; the job will run; the collective tail will be miserable; and `mod-109`'s correlation protocol will walk you back to an avoidable placement.

Slurm's answer is the *topology plugin*. Point it at a tree description of the fabric and it uses that tree in two concrete ways: to rank candidate placements under `select/cons_tres`, and to honour `--switches` constraints on job steps. This chapter is about authoring that tree from a real discovery source, wiring the launcher under it, and validating that the placement Slurm chose matches the fabric you drew.

Primary references:

- SchedMD, *Slurm Topology Guide* — [slurm.schedmd.com/topology.html](https://slurm.schedmd.com/topology.html).
- SchedMD, `topology.conf(5)` — [slurm.schedmd.com/topology.conf.html](https://slurm.schedmd.com/topology.conf.html).
- SchedMD, `slurm.conf(5)` — [slurm.schedmd.com/slurm.conf.html](https://slurm.schedmd.com/slurm.conf.html).
- SchedMD, *MPI and UPC Users Guide* (PMIx / PMI-2 integration) — [slurm.schedmd.com/mpi_guide.html](https://slurm.schedmd.com/mpi_guide.html).
- OpenPMIx, *PMIx Standard v4.x* — [pmix.github.io/standard](https://pmix.github.io/standard/).
- `linux-rdma/ibnetdiscover`, `ibtracert` — [linux-rdma.org/man/ibnetdiscover.8](https://linux-rdma.org/man/ibnetdiscover.8) (and the sibling `ibtracert(8)`). <!-- needs-research: verify current man-page URL at authoring time. -->
- NVIDIA UFM REST API (fabric tree export) — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- NVIDIA Cumulus NetQ CLI / API — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/).

## What the topology plugin actually does

`slurm.conf` selects the plugin:

```
TopologyPlugin=topology/tree
```

The `topology/tree` plugin reads `topology.conf` and builds an internal switch tree. Two behaviours flow from it:

1. **Best-fit selection under `select/cons_tres`**. When a job requests N nodes and does not pin them, the controller walks the tree and prefers the set of nodes rooted at the lowest common ancestor (LCA). "Lowest" means the fewest switch hops between every pair of allocated nodes.
2. **`--switches` constraint on job steps and allocations**. A job can say "I need my nodes rooted under ≤ 1 switch, or wait up to 10 minutes for one": `--switches=1@10:00`. The controller respects it: if the required leaf-count cannot be satisfied immediately, the job either waits or (if `maxtime` elapses) proceeds with a wider placement.

`topology/tree` also understands non-leaf detail: a node declared under a leaf whose parent is a spine gives the scheduler a two-level view. Three-level trees (leaf, spine, super-spine) are supported.

Alternate plugin: `topology/block` is the newer block-based replacement that models rail-affinity more naturally; see [slurm.schedmd.com/topology.html](https://slurm.schedmd.com/topology.html) for the current status. This chapter uses `topology/tree` because it is the deployed default on the majority of production AI clusters as of authoring. <!-- needs-research: confirm plugin maturity and default recommendation in the current Slurm release at authoring time. -->

## Where the tree comes from — discovery, not hand-edit

The failure mode is obvious: a human types a 4,096-port tree by hand, swaps one leaf in a hardware rotation, forgets to update `topology.conf`, and six months later the scheduler is rooting jobs under a switch that no longer exists. The only robust source of `topology.conf` is a fabric discovery export that you re-run on every change window.

### InfiniBand path — `ibnetdiscover` or UFM

`ibnetdiscover` walks the subnet via Subnet Management Packets (SMPs) and prints the physical topology: every HCA, every switch, every link between them. The output is machine-readable (one record per node, with LID, GUID, port-to-port adjacency), and is the canonical source for `topology.conf` on an IB cluster.

```
# ibnetdiscover > /etc/slurm/discovery/ibnetdiscover-$(date +%F).txt
# ibnetdiscover -p   # port-only, useful for cabling validation
```

A thin converter script then maps `ibnetdiscover` output to the `SwitchName` / `Switches` / `Nodes` form Slurm expects. Several open implementations exist; the one you keep will embed cluster-specific naming conventions (leaf-rail-N, spine-N, super-spine-N).

UFM is the vendor-managed alternative: the UFM REST API exposes a full fabric tree (`/resources/switches`, `/resources/ports`, `/resources/links`) that your converter can hit directly. Use UFM when you also want port-admin-state and partition membership in the same pass — `ibnetdiscover` is strictly physical.

### Ethernet / RoCE path — NetQ (or BGP-EVPN introspection)

On Spectrum-X / Cumulus fabrics there is no SMP analogue, but NetQ keeps a real-time LLDP-based graph of the fabric. `netq show lldp` and the NetQ REST API expose the leaf-spine topology; this is the equivalent discovery source. On non-NVIDIA Ethernet fabrics, LLDP + EVPN VTEP inventory from the BGP RIB is the stand-in.

Either way: the rule is the same. `topology.conf` is a *generated* file, re-generated whenever LLDP or ibnetdiscover reports a topology change, with the previous version version-controlled.

### Cross-check — `ibtracert` on IB

Before shipping a regenerated `topology.conf`, cross-check that a predicted path matches the one the fabric actually uses:

```
# ibtracert <src-lid> <dst-lid>
```

`ibtracert` prints the LID-by-LID path. For a pair of HCAs the tool and the regenerated tree should agree: "src HCA port 1 on leaf-rail3-07, out port 25 to spine-rail3-01, in port 12 to leaf-rail3-11, out port 1 to dst HCA." If the tracert path and the generated tree disagree, the generator is wrong and you catch it before Slurm acts on it.

## `topology.conf` — the authoring shape

Minimal valid file for a two-level leaf-spine fabric (abridged):

```
# /etc/slurm/topology.conf — generated from ibnetdiscover-2026-11-30.txt
# DO NOT HAND-EDIT. Source: discovery/ibnetdiscover-2026-11-30.txt
# Generator: tools/topology-gen.py, commit <sha>

SwitchName=leaf-rail0-01 Nodes=dgx-[001-016]
SwitchName=leaf-rail0-02 Nodes=dgx-[017-032]
SwitchName=leaf-rail1-01 Nodes=dgx-[001-016]     # same hosts, different rail HCA
SwitchName=leaf-rail1-02 Nodes=dgx-[017-032]

SwitchName=spine-rail0-01 Switches=leaf-rail0-[01-16]
SwitchName=spine-rail0-02 Switches=leaf-rail0-[01-16]
SwitchName=spine-rail1-01 Switches=leaf-rail1-[01-16]
SwitchName=spine-rail1-02 Switches=leaf-rail1-[01-16]

SwitchName=root-rail0 Switches=spine-rail0-[01-02]
SwitchName=root-rail1 Switches=spine-rail1-[01-02]
```

Points of discipline:

- **Nodes appear multiple times.** A DGX host with one HCA per rail is attached to one leaf per rail. Slurm models each HCA attachment as a distinct leaf for that host; `Nodes=` is a many-to-one relation on both sides.
- **Switch names are hostname-like.** Keep them matching the fabric's actual switch hostnames so the names in `topology.conf`, in `ibnetdiscover` output, and in operator logs all line up.
- **Hostlist expansion.** `Nodes=dgx-[001-016]` is the Slurm hostlist expression. Tooling that generates the file must emit this form, not one-line-per-host, both for readability and for file-size on 4k-GPU-scale clusters.
- **Root nodes.** `topology/tree` does not require you to explicitly declare the super-spine as the "root" — whatever switch has no parent is treated as a tree root. Declaring an explicit root per rail makes multi-rail intent obvious to a reviewer.
- **One file per cluster, generated from one discovery snapshot.** Mixing hand-edits and discovery output is the main cause of "the scheduler is placing wrong" tickets.

Validate the file with `scontrol show topology`:

```
# scontrol show topology
SwitchName=leaf-rail0-01 Nodes=dgx-[001-016] Level=1
SwitchName=spine-rail0-01 Switches=leaf-rail0-[01-16] Level=2
...
```

If the output does not match the file, the controller has not reloaded. `scontrol reconfigure` is the normal path; a full controller restart is the fallback.

## Using the topology — the `--switches` job-step constraint

`--switches=count[@max_time]` tells the scheduler: root this allocation under a sub-tree with at most `count` switches at the leaf level; wait up to `max_time` for such a placement to open up; if the wait elapses, proceed with the narrowest placement that would have been available.

```
sbatch --nodes=16 --ntasks-per-node=8 --switches=1@00:10:00 train.slurm
```

Reading: 16 nodes × 8 tasks (one per GPU), rooted under at most one leaf switch, wait up to 10 minutes. If 16 nodes do not share a single leaf in 10 minutes, Slurm picks the best fit across two leaves.

Three practical shapes:

| Shape | What it says | When to use |
|---|---|---|
| `--switches=1` | Must fit under one leaf. Hard. | Interactive diagnostics; latency-sensitive two-node tests. |
| `--switches=1@HH:MM:SS` | Prefer one leaf; wait up to the deadline; then fall back. | Production training jobs that can tolerate a short wait in exchange for better placement. |
| `--switches=<k>@HH:MM:SS` | Must fit under ≤ k leaves. | Mid-size jobs where "same spine" is the real constraint; k is the leaves-per-spine. |

Relevant companion settings in `slurm.conf`:

```
TopologyPlugin=topology/tree
TopologyParam=SwitchAsNodeRank
SelectType=select/cons_tres
SelectTypeParameters=CR_Core_Memory
```

- `SwitchAsNodeRank` orders nodes within a switch when ranking candidates, which matters for the "tightest-first" fill under `cons_tres`.
- `select/cons_tres` is the modern consumable-tres selector; `select/cons_res` is the predecessor.
- The default `TreeWidth` is also relevant — on very large clusters the srun / slurmd fan-out tree affects launch latency, not placement; see `slurm.conf(5)`.

## Launching under Slurm — `srun`, PMIx, pyxis

Once the topology is in place, three launch patterns matter.

### 1. `srun` with the PMIx bootstrap

MPI processes need a bootstrap: a key-value store that ranks use to exchange endpoint info (IPs, ports, QP numbers, UCX worker addresses) before user code runs. Slurm provides this via **PMIx** (preferred) or **PMI-2** (legacy), both compiled in via `--with-pmix=` at Slurm build time.

Typical configuration in `slurm.conf`:

```
MpiDefault=pmix
MpiParams=ports=12000-12999
```

Then `srun` propagates the PMIx server endpoint to each task:

```
srun --mpi=pmix --ntasks-per-node=8 --nodes=16 ./training
```

Under the hood: `slurmstepd` on each node hosts a PMIx server; each task joins via `PMIX_SERVER_URI` and uses the key-value put / get / fence to bootstrap. Open MPI and recent MPICH link against the PMIx client library and detect it automatically.

PMI-2 remains the fallback for older MPI builds:

```
srun --mpi=pmi2 ...
```

Choose PMIx unless a specific MPI runtime constrains you to PMI-2. PMIx is richer (publishing, group operations, fabric-aware notifications) and is what NVIDIA's HPC-X stack is built around.

### 2. `--network=...` and the Slurm switch-plugin surface

On IB Slurm has an optional `switch/hpe-slingshot` / vendor plugin for job-step reservation of network resources; `--network=` is the generic flag it exposes. For most IB / RoCE clusters running stock Mellanox / NVIDIA NICs you do not need a switch plugin — PMIx provides the bootstrap and NCCL / UCX picks up devices from the host side. Keep `--network=` out of the baseline `sbatch` script unless a vendor plugin is explicitly configured.

### 3. pyxis + enroot for container-wrapped training

The container-launch path has its own chapter (02-pyxis-enroot). The key point here: pyxis integrates with `srun` via `--container-image=`, `--container-name=`, etc.; the PMIx bootstrap carries unchanged into the container; and the topology placement happens before the container is unpacked. Containers do not change the Slurm placement decision.

## Validating the placement — the loop

A placement that looks right in `squeue -o %i,%N` is not verified until you check that the allocated nodes actually sit under the switches `topology.conf` claims. The validation loop:

1. **Allocation.** Submit the job; capture the node list (`$SLURM_JOB_NODELIST`).
2. **Expected tree walk.** From `topology.conf`, compute the LCA of the node list — the lowest switch whose subtree contains all nodes.
3. **Observed tree walk.** From `ibnetdiscover` (IB) or LLDP (Ethernet), walk from each host's HCA port up to its leaf, then compute the actual LCA. On IB, `ibtracert <src> <dst>` between a representative pair of nodes gives you the path directly.
4. **Compare.** The expected and observed LCAs must match. If they do not, either `topology.conf` is stale (regenerate from current discovery) or the tree-generator script has a bug.

Automate this as a post-allocation hook so every production job logs the LCA walk — the artefact is cheap and catches a class of silent-regression topology bugs.

## Common failure modes

- **Stale `topology.conf`.** Fabric changed; the file did not. Jobs appear to run but placement is subtly wrong. Fix: tie `topology.conf` regeneration to the fabric change management process, not to a human.
- **Hostlist mismatch.** `topology.conf` names a host that no longer exists (or the reverse). `scontrol show topology` surfaces this; a controller reconfigure fails loudly.
- **PMIx version skew.** The PMIx library Slurm linked against and the one your MPI runtime expects disagree. Symptom: `srun --mpi=pmix` returns immediately with a cryptic `PMIX_ERR_NOT_FOUND`. Fix: align `pmix` versions in the build; Open MPI's `ompi_info` lists its PMIx version; `srun --mpi=list` lists Slurm's.
- **`--switches` without `maxtime`.** `--switches=1` with no timeout can keep a job queued indefinitely if the required single-switch block never opens. In production, always pair with an `@HH:MM:SS` deadline.
- **Multi-rail collapsed into one tree.** Representing a four-rail fabric as one tree (instead of one tree per rail or a joined tree that captures rail affinity) hides the "same rail, different leaf" distinction `mod-106` built the topology around. The tree generator must preserve rail identity.

Chapter 2 picks up with the container-launch surface — pyxis and enroot — that most of these `srun` invocations wrap.

## Summary

- `topology/tree` + `topology.conf` gives Slurm a hop-aware view of the fabric used for best-fit placement and `--switches` constraints.
- `topology.conf` is a *generated* artefact, built from `ibnetdiscover` (IB) or NetQ / LLDP (Ethernet) and regenerated on every fabric change; never hand-edited.
- `ibtracert` is the per-pair cross-check that confirms the generated tree matches reality before you ship it.
- `--switches=k@HH:MM:SS` is the primary user-facing lever: prefer a tight placement, wait up to a deadline, fall back to a wider one.
- PMIx is the preferred MPI bootstrap under Slurm (`MpiDefault=pmix`, `srun --mpi=pmix`); PMI-2 remains the legacy fallback. Version-skew between Slurm's PMIx and the MPI stack is a top launch failure.
- A placement is not "verified" until the allocated-node LCA from `topology.conf` and the observed LCA from `ibtracert` / LLDP agree. Make that check a post-allocation hook.
