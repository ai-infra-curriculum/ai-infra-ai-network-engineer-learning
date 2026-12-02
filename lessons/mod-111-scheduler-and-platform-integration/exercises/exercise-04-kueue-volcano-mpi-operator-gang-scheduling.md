# exercise-04: Kueue / Volcano / MPI Operator Gang Scheduling

**Estimated effort:** 3 hours

## Objective

Compose Kueue (admission), the Kubeflow MPI Operator (workload shape), and either the default scheduler + PodGroup plugin or Volcano (placement) into a working multi-tenant gang-scheduling stack on your Kubernetes cluster. Prove gang semantics with a deliberate contention test — no partial-gang running under any circumstance — and verify that topology affinity places the gang members on the right rail / leaf labels from exercise-03.

This exercise is where the module's abstractions snap together: the SR-IOV pools from exercise-03 are consumed by Kueue flavors; the MPIJob from the Kubeflow Operator carries topology affinity; the scheduler honours it.

## Prerequisites

- Chapter `05-gang-scheduling-kueue-volcano-mpi-operator.md`.
- Chapters 3 and 4 — the operator / SR-IOV plumbing this exercise consumes.
- Exercise-03 complete — you have at least one SR-IOV pool, topology labels on nodes, and two test pods proving VF attach + RDMA.
- Kubernetes ≥ 1.27 (for recent Kueue APIs); 1.29+ preferred.
- An MPI-capable image with Open MPI (preferred) or MPICH + PMIx, matching the cluster PMIx version.

## Problem statement

### Scenario

Two tenants share a cluster:

- **Tenant A** — internal research; ClusterQueue `tenant-a-training`; nominal quota 32 GPUs on the `h100-rail0-rail1` flavor.
- **Tenant B** — internal production; ClusterQueue `tenant-b-training`; nominal quota 24 GPUs on the same flavor.

The cluster has 56 GPUs total (7 workers × 8 GPUs; or whatever matches your lab). Both tenants should get their quota under contention; a high-priority gang in either tenant must preempt lower-priority ones cleanly.

### Deliverables

Commit to `exercise-04/` in your paired solutions repo:

- `admission/` — `ResourceFlavor` + `ClusterQueue` + `LocalQueue` + `PriorityClass` manifests for Kueue.
- `scheduler/` — Volcano install manifests *or* `scheduler-plugins` config with the coscheduling plugin (whichever path you chose).
- `operator/` — Kubeflow MPI Operator install manifests.
- `jobs/` — three test `MPIJob` manifests covering the contention scenario below.
- `test-results.md` — recorded admission timeline, pod placements, and gang-semantic evidence.
- `preemption-test.md` — the preemption drill result.
- `topology-affinity.md` — the affinity configuration and the proof it steered placement.

## Requirements

### 1. Deploy the stack

- **Kueue** — install from the upstream manifests; wait for the controller to reconcile.
- **Kubeflow MPI Operator** — install from the `kubeflow/mpi-operator` repo; verify `MPIJob` CRD is registered.
- **Scheduler choice** — install Volcano *or* the `scheduler-plugins` chart with the coscheduling plugin. Record the choice + reason.
- Confirm all controllers are healthy via `kubectl get pods` in each namespace.

### 2. Admission layer

Submit:

- At least two `ResourceFlavor`s, one for each rail (e.g., `h100-rail0`, `h100-rail1`), each with a node label selector matching your exercise-03 labels.
- `ClusterQueue tenant-a-training`, `ClusterQueue tenant-b-training`, both in a shared `cohort` so cross-tenant borrowing is possible.
- `LocalQueue` in each tenant namespace.
- `PriorityClass`es: `prod-training` (high), `scheduled-training` (medium), `interactive` (low).

### 3. Three MPIJob manifests

Create three `MPIJob` manifests under `jobs/`, each targeting the tenant namespaces, requesting the SR-IOV pool from exercise-03 as a secondary network, and running the two-rank-per-node NCCL hello-world (or a multi-rank variant):

- `jobs/01-tenant-a-24gpu-prod.yaml` — tenant A, priority `prod-training`, 3 workers × 8 GPUs = 24 GPUs.
- `jobs/02-tenant-b-24gpu-prod.yaml` — tenant B, priority `prod-training`, 3 workers × 8 GPUs = 24 GPUs.
- `jobs/03-tenant-a-16gpu-interactive.yaml` — tenant A, priority `interactive`, 2 workers × 8 GPUs = 16 GPUs.

Each `MPIJob` must:

- Carry the `kueue.x-k8s.io/queue-name` label pointing at the tenant's LocalQueue.
- Carry the `k8s.v1.cni.cncf.io/networks` annotation requesting the SR-IOV secondary network from exercise-03.
- Request the SR-IOV resource (`nvidia.com/rail0_tenantA: 1` or the equivalent for tenant B).
- Set the `priorityClassName`.
- Carry topology affinity preferring same-leaf placement (on `topology.network.ai/leaf-rail0`).
- Carry the environment variables from Chapter 6 as pod env.

### 4. Gang-semantics proof

Submit the three jobs in sequence:

1. **t=0** — submit job 01 (tenant A prod, 24 GPUs). Expect: admitted immediately; all 3 workers Running.
2. **t=30s** — submit job 02 (tenant B prod, 24 GPUs). Expect: admitted (24 + 24 = 48 ≤ 56); all 3 workers Running.
3. **t=60s** — submit job 03 (tenant A interactive, 16 GPUs). Expect: *held* by Kueue (24 + 24 + 16 = 64 > 56); no workers created.

Capture, in `test-results.md`:

- `kubectl get workloads -A` showing the admission state over time.
- `kubectl get pods -A -l mpi-job-name=<name>` showing worker count per job.
- Timestamps for each state transition.
- A clear statement: "At no point did any job have partial workers running while waiting for the rest" — backed by the captured timelines.

### 5. Preemption drill

- Wait until the state above is stable.
- Delete job 01.
- Immediately submit `jobs/04-tenant-a-32gpu-prod.yaml` — tenant A prod, 32 GPUs (4 workers × 8).

Expected: job 04 is admitted into tenant A's slot (job 01's 24 GPUs free + 8 GPUs of borrow from tenant A's cohort). Job 02 continues running untouched. Job 03 — the interactive one — may or may not be admitted depending on whether 32 + 24 ≤ 56 + any borrow. Record what actually happened and whether it matches your admission-policy reasoning.

Then test *preemption*:

- With job 02 and job 04 running, submit `jobs/05-tenant-b-32gpu-prod.yaml` — tenant B prod, 32 GPUs, higher priority than job 02.
- Expected: job 02 is preempted *in whole* (not partially), tenant B's 32-GPU job admitted in its place.

Capture the pod lifecycle events and note the atomicity: all job 02 workers terminated together, no leftover singletons.

### 6. Topology affinity verification

For job 01 (or any successfully admitted job), capture:

- `kubectl get pods -o wide -l mpi-job-name=<name>` showing worker node placements.
- The `topology.network.ai/leaf-rail0` label value for each placed node.
- A statement: "N workers landed on M leaves" — with M as small as feasible given the gang size and leaf-per-leaf GPU count.

Deliberately submit an identical job without the topology affinity annotation; compare placements. Include the comparison in `topology-affinity.md`.

### 7. Debugging artefact — admission lag

Measure, for jobs 01–03:

- Submit time (user-facing).
- Admission time (Kueue's `workload.status.admission` timestamp).
- First-worker-Ready time.
- Last-worker-Ready time.
- First-collective-success time (from job logs).

Record in a small table. Identify the largest single contributor to end-to-end lag. This is the SLI the `ai-infra-ml-platform` peer will ask about (Chapter 7).

## Starter guidance

- **Kueue versioning is fast-moving.** Pin the chart version in your manifests and record it in `test-results.md`. API shifts between minor versions are common.
- **The PodGroup / Workload linkage happens via controller-added labels.** If Kueue cannot see your `MPIJob`, the first debug step is to check the Kueue controller logs for "unsupported workload kind" — Kueue has to be built with the MPIJob integration enabled, or configured via `integrations:`.
- **Volcano and Kueue can co-exist but they are not Siamese.** If you choose Volcano, set it as the scheduler on your MPIJob worker pods via `schedulerName: volcano`; if you choose scheduler-plugins, add the PodGroup annotation. Mixing both for one job is a route to debugging grief.
- **Preemption respects `priorityClassName` only.** A job without a priority class defaults to 0 and is never preempted by anything — including a higher-priority gang. Make the priority class a required field in your submission template.
- **Topology affinity on gang-scheduled jobs needs care.** With `requiredDuringSchedulingIgnoredDuringExecution` and a 32-GPU gang, you can accidentally make placement infeasible. Start with `preferred`; escalate per-job if the SLI demands it.
- **The gang-semantics proof depends on cluster occupancy you control.** If other workloads can land on your test nodes mid-drill, the admissions timeline becomes non-deterministic. Dedicate the test nodes (cordon or taint) for the duration.
- **Keep NCCL hello-world as the workload, not a 2-hour training run.** You are testing scheduling, not performance. The workload should complete in seconds so you can cycle the drill cheaply.

## Acceptance criteria

You pass if `exercise-04/` contains:

- [ ] Working Kueue + MPI Operator + Volcano / scheduler-plugins install, with evidence (`kubectl get ...`).
- [ ] `ResourceFlavor` + `ClusterQueue` + `LocalQueue` manifests under `admission/`.
- [ ] Three `PriorityClass`es.
- [ ] Five `MPIJob` manifests under `jobs/` (three for the main scenario + two for preemption).
- [ ] `test-results.md` showing the three-job timeline, with a clear statement that gang semantics held (no partial-gang Running state).
- [ ] `preemption-test.md` showing the preemption drill and that preemption was atomic.
- [ ] `topology-affinity.md` showing the placement comparison with vs. without affinity.
- [ ] Admission-lag table with the four timestamps per job and an identified biggest-contributor.
- [ ] Any factual claim the upstream docs do not confirm is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Fair-share under oversubscription.** Both tenants submit one job per minute for 10 minutes; each job requests 16 GPUs. Compare the throughput (jobs completed per tenant) with and without Kueue's `preemption.reclaimWithinCohort: Any`. Document which tenant gets "fairly starved" when oversubscription persists.
- **Volcano DRF.** Configure Volcano with DRF plugin; repeat the scenario above. Compare behaviour with Kueue's fair-share.
- **Mixed Slurm + Kubernetes tenancy.** Simulate (or actually run) a Slurm job on half the cluster and a Kueue-admitted MPIJob on the other half. Prove no overlap; document the hard isolation boundary used (dedicated nodes? per-rail allocation?).
- **Admission-webhook validation.** Write a Kyverno or admission-webhook policy that *rejects* `MPIJob`s without a `priorityClassName` or without the topology-affinity preference. Validate with one allowed and one rejected submission.

## Submission format

Commit to your paired solutions repo as `mod-111/exercise-04/`:

- `admission/` — Kueue manifests.
- `scheduler/` — Volcano or scheduler-plugins manifests.
- `operator/` — MPI Operator install.
- `jobs/` — MPIJob manifests.
- `test-results.md`
- `preemption-test.md`
- `topology-affinity.md`
- Optional: `stretch/`.
