# AI Infrastructure · AI Network Engineer — Learning Repository

<!-- aicg:site-banner -->
> 🎓 Part of the free, open-source **AI Career Curriculum** ecosystem — [Infrastructure](https://github.com/ai-infra-curriculum) · [ML Engineering](https://github.com/ml-engineering-curriculum) · [AI Engineering](https://github.com/ai-engineering-curriculum) · [Governance](https://github.com/ai-governance-curriculum) · [Startup](https://github.com/ai-startup-curriculum) · [Workforce](https://github.com/ai-workforce-curriculum).
<!-- /aicg:site-banner -->

A networking-specialist role explicitly for AI/GPU clusters has emerged as its own hiring category, distinct from generic AI infrastructure engineers. This track (level 35, AI Infrastructure family) owns the GPU-cluster interconnect: NVLink / NVSwitch intra-node fabric, InfiniBand and RoCEv2 inter-node fabric, the Ultra Ethernet Consortium (UEC) direction, collective-communication engineering (NCCL / RCCL / MSCCL / SHARP), RDMA / lossless-Ethernet tuning (ECN, PFC, DCQCN), rail-optimised topology design, GPUDirect RDMA / Storage, parallel-filesystem fabric contracts, fabric observability and security, scheduler integration (Slurm, Kubernetes), qualification and burn-in, and AI-specific network incident response.

> **Status**: scaffolded by `aicg org bootstrap-role` on 2026-12-02. Role packet ([`.aicg/job-requirements.json`](.aicg/job-requirements.json), [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json)), role docs ([`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md), [`CURRICULUM.md`](CURRICULUM.md), [`PREREQUISITES.md`](PREREQUISITES.md), [`VERSIONS.md`](VERSIONS.md)) are in place. 13 modules (179h) + 3 projects (120h) = 299h planned. Lesson content and solution reference implementations are not authored yet. Live-posting evidence deferred — WebSearch / WebFetch were permission-gated in the bootstrap session. Run `aicg org research` and `aicg org daily` to drive the autonomous fill-in loop.

## Layout

```
ai-infra-ai-network-engineer-learning/
├── lessons/mod-XXX-*/        modules with lectures, exercises, labs, quizzes
├── projects/project-XXX-*/   multi-module capstones
├── CURRICULUM.md             role-level coverage map
├── PREREQUISITES.md          assumed entry skills
├── VERSIONS.md               release history
└── README.md                 this file
```

## Paired Solutions Repo

[`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) carries the reference implementations.

---

<!-- aicg:maintained-by -->
Maintained by [VeriSwarm.ai](https://veriswarm.ai)
