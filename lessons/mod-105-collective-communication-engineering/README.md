# mod-105-collective-communication-engineering: Collective Communication Engineering (NCCL / RCCL / MSCCL / SHARP)

**Estimated effort:** 18 hours

NCCL is the box that turns a fabric into a training cluster. Chapters 1–3 establish the vocabulary (collective primitives, the object model, algorithm family, env-var tuning); chapter 4 is the hang-triage decision tree; chapter 5 maps the alternative-stack landscape (RCCL, oneCCL, MSCCL, UCX, libfabric); chapter 6 explains MPI coexistence and the launcher story; chapter 7 is the nccl-tests sweep discipline; chapter 8 writes the explicit boundary with the training-pipeline-engineer peer at the AI-infra organisational level.

## Learning objectives

- Read the NCCL algorithm family — ring, tree, double-binary-tree, NVLSharp, PAT (parallel aggregation trees) — and reason about which algorithm NCCL will pick at a given topology and message size, and why
- Tune NCCL at production quality — NCCL_ALGO, NCCL_PROTO, NCCL_IB_HCA, NCCL_IB_GID_INDEX, NCCL_SOCKET_IFNAME, NCCL_TOPO_FILE, NCCL_DEBUG=INFO, NCCL_P2P_LEVEL — and document the tuning rationale so it survives operator turnover
- Diagnose an NCCL hang end-to-end — nccl-tests for reproduction, NCCL debug logs for stall location, Nsight Systems for per-kernel view, perftest / IB counters for the fabric-side evidence, and the triage decision tree between fabric, software, and GPU root-cause
- Compare to RCCL on AMD, oneCCL on Intel GPU, MSCCL / MSCCL++ (programmable collective algorithms on top of NCCL), and UCX / libfabric transports; know when a programmable collective (MSCCL XML) is the right fix
- Integrate with MPI (Open MPI, MPICH, MVAPICH2) — the launcher story (mpirun, srun --mpi=pmix), OMPI BTL / MTL / PML stack, pmix / pmi2 bootstrap, how NCCL and MPI coexist in the same job
- Author nccl-tests benchmark sweeps — allreduce, allgather, reduce-scatter, broadcast, sendrecv — across message sizes and GPU counts; file the result against the theoretical algo bandwidth and spot the first divergence
- Cite the boundary to `training-pipeline-engineer` (peer, level 30) — that peer owns the training-stack side of a collective regression; this module owns the fabric-side

## Chapters

1. [Collective Primitives and the NCCL Model](01-collective-primitives-and-nccl-model.md) — collectives, communicator/rank/channel/transport object model, protocols (Simple/LL/LL128), the data path Python → wire.
2. [The NCCL Algorithm Family — Ring, Tree, NVLS, PAT](02-nccl-algorithm-family.md) — Ring vs. double-binary-tree vs. NVLS / NVLSTree vs. PAT; the cost model; the algorithm × collective matrix; how to read the "Using:" log line.
3. [Tuning NCCL at Production Quality](03-nccl-tuning-env-vars.md) — tiered env-var cookbook; discipline that survives operator turnover; worked example baseline; anti-patterns to remove on sight.
4. [Diagnosing an NCCL Hang End-to-End](04-diagnosing-a-nccl-hang.md) — four-bucket taxonomy (fabric / mismatch / unreachable / deadlock); decision tree; fabric-side evidence; clean-certificate handoff pattern; common traps.
5. [Alternatives — RCCL, oneCCL, MSCCL / MSCCL++, UCX, libfabric](05-rccl-oneccl-msccl-ucx-libfabric.md) — the landscape beyond NCCL; when programmable collectives are the right fix; transport-framework inter-op.
6. [MPI and NCCL Coexistence](06-mpi-and-nccl-coexistence.md) — Open MPI / MPICH / MVAPICH2; `mpirun` vs. `srun --mpi=pmix` vs. `torchrun`; PMIx; env-var propagation; HCA/GID alignment between MPI and NCCL.
7. [nccl-tests Sweeps and Spotting Divergence](07-nccl-tests-sweep-and-divergence.md) — algbw vs. busbw; theoretical ceilings; baseline discipline; five divergence patterns; what the sweep cannot tell you.
8. [Boundary with `training-pipeline-engineer`](08-boundary-with-training-pipeline-engineer.md) — who owns what; three concrete incident shapes; clean certificate; joint-ownership grey zones; the collaboration pattern.

## Structure

- `01-…md` … `08-…md`: lecture chapters (above).
- `exercises/`: six exercise prompts, keyed to chapters.
- `labs/`: long-form hands-on labs (future autonomous cycle).
- `quizzes/`: knowledge checks (future autonomous cycle).
- `resources.md`: external references (standards, vendor docs, source).

## Exercises

1. [NCCL Algorithm Selection Reasoning](exercises/exercise-01-nccl-algorithm-selection-reasoning.md) — predict algorithm picks for three workload scenarios; validate against a real run or a published trace.
2. [NCCL Env-Var Tuning Cookbook](exercises/exercise-02-nccl-env-var-tuning-cookbook.md) — audit and refactor an inherited config; produce base + overlays + change procedure.
3. [NCCL Hang End-to-End Diagnosis Drill](exercises/exercise-03-nccl-hang-end-to-end-diagnosis-drill.md) — walk the decision tree on a real or simulated hang; produce a clean-certificate handoff.
4. [RCCL / oneCCL / MSCCL / UCX / libfabric Compare](exercises/exercise-04-rccl-oneccl-msccl-ucx-libfabric-compare.md) — three-stakeholder comparison brief; MSCCL-right vs. MSCCL-wrong case studies.
5. [MPI and NCCL Coexistence Drill](exercises/exercise-05-mpi-and-nccl-coexistence-drill.md) — launch via `mpirun`, `srun --mpi=pmix`, `torchrun`; three induced failures; recommendation table.
6. [nccl-tests Sweep and Divergence Spotter](exercises/exercise-06-nccl-tests-sweep-and-divergence-spotter.md) — full baseline sweep; efficiency grid; three identified divergences; versioned artefact + handoff page.
