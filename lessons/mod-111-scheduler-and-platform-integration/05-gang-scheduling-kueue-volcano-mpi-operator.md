# Gang Scheduling on Kubernetes — Kueue, Volcano, Kubeflow MPI Operator

Default Kubernetes scheduling is **one pod at a time**. The scheduler loops through pending pods, and for each one picks a node that fits. For a 512-GPU training job expressed as 64 pods of 8 GPUs each, the default scheduler happily admits the first 50 pods, runs out of GPUs, leaves the last 14 pending, and lets the 50 running pods burn GPU-hours waiting on their siblings to join. This is the "partial gang" failure that kills Kubernetes AI tenancy if nothing is done about it.

**Gang scheduling** is the primitive the AI workload needs: either *all N pods* of a job are admitted together, or *none* are. This chapter is about three ways to get it on Kubernetes:

- **Kueue** — the Kubernetes SIG-Scheduling-blessed queueing layer; admission control + fair-share; delegates actual scheduling to the default scheduler, enabling gang semantics via `Workload` objects.
- **Volcano** — a batch scheduler that replaces the default scheduler for workloads it owns; richer policy (gang, SLA, DRF, topology-aware); heavier integration.
- **Kubeflow MPI Operator** — a workload-controller that exposes `MPIJob` as a Kubernetes resource and runs mpirun against it, composable with Kueue or Volcano as the scheduler.

The three are *layers*, not alternatives. Production AI on Kubernetes typically runs **Kueue (admission) + MPI Operator (workload shape) + default scheduler or Volcano (placement)**, with topology affinity from Chapter 3 doing the fabric-aware part.

Primary references:

- Kueue — [kueue.sigs.k8s.io](https://kueue.sigs.k8s.io/) and [github.com/kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue).
- Volcano — [volcano.sh](https://volcano.sh/) and [github.com/volcano-sh/volcano](https://github.com/volcano-sh/volcano).
- Kubeflow MPI Operator — [github.com/kubeflow/mpi-operator](https://github.com/kubeflow/mpi-operator).
- Kubeflow Training Operator (v1) — [github.com/kubeflow/training-operator](https://github.com/kubeflow/training-operator).
- Kubernetes Scheduling Framework — [kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/).
- Kubernetes PodGroup proposal (coscheduling plugin) — [github.com/kubernetes-sigs/scheduler-plugins](https://github.com/kubernetes-sigs/scheduler-plugins) (`coscheduling` plugin).
- Open MPI user guide — [docs.open-mpi.org](https://docs.open-mpi.org/).

## The gang-scheduling primitive

Three properties a scheduler needs for gang semantics:

1. **Group identity.** All pods of job J carry a label / annotation identifying them as members of the same gang.
2. **All-or-nothing admission.** The scheduler admits all members or none. If "all" cannot fit, the whole group waits.
3. **Gang preemption.** Preempting one member must either preempt the whole gang or be refused — never leave orphans.

The default scheduler has none of these natively. The three mechanisms below fill the gap at different layers.

## Layer 1 — Kueue (admission + quota + priority + fair-share)

Kueue is a **queue / admission** controller. It does not schedule pods itself; it holds Jobs in a queue until it decides they can be admitted, at which point it lets the default scheduler place them. The gang guarantee comes from its unit of admission being a **Workload** — a wrapping CR representing one Job (or one MPIJob / PyTorchJob / RayJob) as a unit.

Core objects:

- **`ResourceFlavor`** — a named shape of resource (e.g., "H100-8way-leaf-rail0", "A100-8way-leaf-rail1"). Describes the resources that make up one unit of capacity.
- **`ClusterQueue`** — a shared pool of resources; names allowed flavors and quotas; fair-share across tenants.
- **`LocalQueue`** — a per-namespace handle onto one ClusterQueue.
- **`Workload`** — automatically created by Kueue from each managed Job; held or admitted.

A representative setup:

```yaml
apiVersion: kueue.x-k8s.io/v1beta1
kind: ResourceFlavor
metadata:
  name: h100-rail0
spec:
  nodeLabels:
    nvidia.com/gpu.product: "H100-SXM5-80GB"
    topology.network.ai/rail: "0"
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: tenant-a-training
spec:
  namespaceSelector:
    matchLabels:
      tenant: a
  resourceGroups:
    - coveredResources: ["nvidia.com/gpu", "cpu", "memory"]
      flavors:
        - name: h100-rail0
          resources:
            - name: nvidia.com/gpu
              nominalQuota: 256
            - name: cpu
              nominalQuota: 512
            - name: memory
              nominalQuota: 2Ti
  preemption:
    reclaimWithinCohort: Any
    withinClusterQueue: LowerPriority
```

A Job submitted into the namespace labelled `tenant: a` enters this ClusterQueue, Kueue creates a Workload, admits it when 256 GPUs are available under the `h100-rail0` flavor, and lets the default scheduler proceed.

Why Kueue is usually the starting layer:

- **Plays nicely with the default scheduler.** Keep using `kube-scheduler` (or whichever scheduler you use for non-batch); Kueue is additive.
- **First-class gang.** The Workload is admitted atomically.
- **Fair-share and preemption across tenants** via ClusterQueue cohorts.
- **Natively understands JobSet, MPIJob, PyTorchJob, RayJob, and raw Job.** Admission is at the parent resource, not at individual pods.

Kueue's constraint: it is an *admission* layer, not a placement layer. It hands off to the default scheduler; topology-aware placement (same leaf, same rail) is still soft-prefer at the kube-scheduler level. For hard placement constraints, combine with Volcano or rely on PodGroup-level affinity + topology-spread as in Chapter 3.

## Layer 2 — Volcano (batch scheduler with gang, DRF, topology awareness)

Volcano replaces `kube-scheduler` for workloads it owns. Its unit is a **PodGroup**: a set of pods marked as members of one gang, with a `minMember` threshold specifying the gang-size.

A pod with `scheduling.volcano.sh/group-name: my-job` in its annotations, plus a sibling PodGroup object:

```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: PodGroup
metadata:
  name: my-job
  namespace: tenant-a-workload
spec:
  minMember: 64        # all 64 pods must admit, or the gang waits
  queue: tenant-a-batch
  minResources:
    nvidia.com/gpu: 512
    cpu: 1024
    memory: 4Ti
```

The Volcano scheduler evaluates admission at the PodGroup level. If 64 pods cannot all be placed, Volcano does not place any of them. When one is preempted, the whole gang is re-evaluated.

Volcano extras that Kueue does not have natively:

- **DRF (Dominant Resource Fairness)** across gangs.
- **SLA-based reordering** inside a queue.
- **Topology-aware action plugins** that can honour per-rail / per-leaf affinity as a scheduler-side constraint (`numa-aware`, `topology-aware`). These compose with the labels from Chapter 3.
- **Gang preemption** — a low-priority gang can be preempted whole to make room for a higher-priority one.

When to use Volcano instead of Kueue:

| Situation | Choose |
|---|---|
| Pure admission + quota + fair-share, retain default scheduler | Kueue |
| Topology-aware *placement* (same leaf for all gang members) as a hard constraint | Volcano or Kueue + topology plugin |
| Mixed-tenant cluster needing DRF across tenants | Volcano |
| Already standardised on default scheduler for all workloads | Kueue |
| Want MPIJob / PyTorchJob with gang semantics with minimum disruption | Kueue + Kubeflow operators |

The two can coexist — Kueue manages ClusterQueues, admits Workloads, then delegates placement to Volcano by setting the pod template's `schedulerName` to Volcano. This is the shape several production AI fleets converge on; Kueue decides *whether*, Volcano decides *where*. Version-pairing still matters — Kueue's Workload integrations and Volcano's PodGroup semantics are both evolving — so track compatibility against the current Kueue and Volcano release notes before committing to a specific pair.

## Layer 3 — Kubeflow MPI Operator (workload shape)

The gang-schedulers above care about pod groups. The MPI job itself — "run `mpirun -np 512 python train.py` across 64 pods" — is a workload concern, and the Kubeflow MPI Operator is the standard controller for it.

`MPIJob` CR (abridged for Open MPI):

```yaml
apiVersion: kubeflow.org/v2beta1
kind: MPIJob
metadata:
  name: train-512gpu
  namespace: tenant-a-workload
  labels:
    kueue.x-k8s.io/queue-name: tenant-a-training
spec:
  slotsPerWorker: 8
  runPolicy:
    cleanPodPolicy: Running
  mpiReplicaSpecs:
    Launcher:
      replicas: 1
      template:
        spec:
          containers:
            - name: mpi-launcher
              image: nvcr.io/nvidia/pytorch:24.07-py3
              command: ["mpirun"]
              args: ["-np", "512", "--bind-to", "none", "python", "/workspace/train.py"]
    Worker:
      replicas: 64
      template:
        metadata:
          annotations:
            k8s.v1.cni.cncf.io/networks: rail0-sriov-net
        spec:
          containers:
            - name: mpi-worker
              image: nvcr.io/nvidia/pytorch:24.07-py3
              resources:
                limits:
                  nvidia.com/gpu: 8
                  nvidia.com/rail0_tenantA: 1
```

What the operator does:

- Creates 1 **Launcher** pod and N **Worker** pods.
- Builds an **`mpiexec` hostfile** listing all workers; mounts it into the Launcher.
- Sets up SSH keys (or sshd on each worker, keyed to the launcher) so `mpirun` can `ssh` into workers to spawn processes. Alternatively uses a PMIx-based launch if configured.
- Waits for all workers to be Ready, then runs the Launcher's command.
- Cleans up workers when the Launcher exits.

Three things it does *not* do on its own:

- **Gang scheduling.** It creates the pods; the scheduler decides whether to admit them as a group. Hence the composition with Kueue (via the `kueue.x-k8s.io/queue-name` label above) or Volcano (via a PodGroup created by the operator's scheduler-plugin integration).
- **Topology-aware placement.** That is the scheduler's job; the operator passes any `podSpec.affinity` through unchanged.
- **PMIx bootstrap by default.** The baseline mpirun-via-ssh launch is pre-PMIx. For PMIx use `PMIX_*` environment or configure Open MPI `btl` / `oob` accordingly. Chapter 6 covers the env plumbing; the point here is that MPI Operator is launcher-agnostic by design.

### Composition — the shape that ships

A production MPI-on-Kubernetes job looks like:

1. `MPIJob` CR — defines the workload.
2. Kueue label on the MPIJob — routes it to a ClusterQueue with the tenant's quota.
3. Kueue creates a Workload; waits for 512 GPUs under `h100-rail0` to free up.
4. On admission, the MPI Operator creates the Launcher + 64 Workers.
5. Volcano (or default scheduler with PodGroup coscheduling plugin) places the worker pods; honours topology affinity for rail / leaf locality.
6. Workers come up, SR-IOV VFs attach, OFED / NCCL / UCX initialise, PMIx or SSH bootstraps mpirun.
7. Training runs.
8. Launcher exits; MPI Operator deletes workers; Kueue releases the Workload quota.

Each layer owns exactly one thing. If the shape above feels like Slurm with extra YAML — it is. The design goals are the same; the implementation surface is larger because Kubernetes' cultural default is composition over monolith.

## Topology awareness at the gang-scheduling layer

Chapter 3 established rail / leaf / spine labels on nodes. For gang scheduling to honour them:

**With Kueue** — Kueue itself does not place pods; topology placement is kube-scheduler's job. Encode locality as pod-level affinity in the `MPIJob` worker template:

```yaml
spec:
  mpiReplicaSpecs:
    Worker:
      template:
        spec:
          affinity:
            podAffinity:
              preferredDuringSchedulingIgnoredDuringExecution:
                - weight: 100
                  podAffinityTerm:
                    labelSelector:
                      matchLabels:
                        training.ai/job: train-512gpu
                    topologyKey: topology.network.ai/leaf
```

This is "soft prefer same leaf." For a stronger constraint use `requiredDuringSchedulingIgnoredDuringExecution` — but at 64 workers with 8 GPUs each, "all on one leaf" is usually geometrically impossible, and `preferred` with topology spread is the realistic ask.

**With Volcano** — the `topology-aware` plugin uses the same labels and composes with the PodGroup's `minMember`. Volcano places the whole gang respecting topology; if it cannot fit a gang on one leaf, it widens the search within a limit set by the plugin config.

**With the coscheduling plugin for kube-scheduler** — a scheduler-plugins variant that adds PodGroup awareness to kube-scheduler itself, via the SIG-Scheduling `scheduler-plugins` project. Less featureful than Volcano but lighter-weight.

Rule of thumb: start with Kueue + default scheduler + affinity preferences; graduate to Volcano when the placement regressions from "scheduler picked the wrong leaf" show up in the collective-tail SLI (`mod-109`).

## Priority classes and preemption

The default Kubernetes `PriorityClass` applies: high-priority pods preempt low-priority ones. For gang-scheduled workloads this becomes "high-priority *gang* preempts low-priority *gang*" — a property both Kueue and Volcano preserve, so the preemption event affects the whole group atomically.

Typical priorities on an AI cluster:

- **1000000** — cluster-critical pods (monitoring, operators). Never preempted.
- **100000** — production training. High priority, limited quota.
- **10000** — scheduled training jobs. Standard tier.
- **1000** — interactive / experimental.
- **100** — opportunistic / spot.

Combine with Kueue's `cohort` + `reclaimWithinCohort: Any` to allow a high-priority tenant to reclaim resources borrowed by a low-priority one.

## The MPI launcher-to-fabric connection

Gang scheduling gets the pods placed; it does *not* decide which NCCL / UCX environment variables they end up with. The `MPIJob` worker pod template is responsible for:

- Attaching the fabric NIC via Multus annotation.
- Requesting the SR-IOV VF via the resource (`nvidia.com/rail0_tenantA`).
- Setting env — `NCCL_SOCKET_IFNAME`, `NCCL_IB_HCA`, `UCX_NET_DEVICES`, `NCCL_TOPO_FILE`. Chapter 6.

Omit any of the above and the pods come up, mpirun launches, the first collective fires, and NCCL falls back to TCP — producing correct results at 1/10 the expected throughput. Gang scheduling only solves the admission problem; the launcher chain solves the performance problem.

## Common failure modes

- **Kueue admits, pods pend forever.** Kueue's view of available GPUs is out of sync with the scheduler's. Check that `ResourceFlavor` node labels actually select the nodes you think they do.
- **Volcano gang does not preempt.** PodGroup `priorityClassName` not set, or priority is lower than running gangs. Set it explicitly.
- **MPIJob workers never go Ready.** SSH between worker and launcher fails (check image SSH keys) or the VF cannot attach (check SR-IOV pool capacity).
- **Partial gang running under default scheduler without gang integration.** The MPIJob was admitted raw without Kueue or a PodGroup. Partial gang = idle GPUs. Always wrap in Kueue or PodGroup.
- **Topology pref honoured but tail latency still bad.** Affinity was `preferred`, scheduler picked a cross-leaf placement under contention. Promote to `required` for the critical gangs, or tighten `minMember` for Volcano to force tighter packing.
- **Priority class missing from gang schedule.** Pod has priority 0 by default; a new high-priority gang does not preempt anything because the running gang has no priority to be below. Make priority class setting mandatory via admission webhook or Kyverno policy.

## Summary

- Default Kubernetes scheduling is per-pod; AI workloads need **gang scheduling** — all-or-nothing admission for N pods of one job.
- **Kueue** is the admission + quota + fair-share layer; delegates placement to the default scheduler; first-class understanding of MPIJob / PyTorchJob / JobSet; typical starting point.
- **Volcano** is the heavier replacement scheduler; adds DRF, SLA-based reordering, topology-aware placement as scheduler-side constraints; combine with Kueue for admission + placement separation.
- **Kubeflow MPI Operator** is the workload shape: `MPIJob` creates one Launcher + N Workers, runs mpirun across them, cleans up at the end. It is launcher-agnostic and composes with Kueue / Volcano for gang semantics.
- Topology affinity (`podAffinity` / `topologySpreadConstraints` on rail / leaf labels from Chapter 3) is the hook for fabric-aware placement; `preferred` is the realistic default, `required` for the critical gangs.
- A production MPI-on-Kubernetes job = MPIJob + Kueue admission label + Volcano / kube-scheduler + topology affinity + SR-IOV secondary network + NCCL / UCX env plumbing (Chapter 6).
- Gang scheduling solves admission; it does not solve performance. Env-plumbing failures (NCCL on TCP, wrong GID index, wrong rail) still ruin a well-gang-scheduled job.
