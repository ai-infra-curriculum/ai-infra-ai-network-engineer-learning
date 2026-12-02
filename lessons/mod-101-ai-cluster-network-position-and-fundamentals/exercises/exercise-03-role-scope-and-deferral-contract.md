# exercise-03: Role Scope and Deferral Contract

**Estimated effort:** 2 hours

## Objective

Write down your **one-page deferral contract**: what this role owns, what each level-35 peer owns, what level 20 and level 40+ cover, and how a specific real incident is routed across those boundaries. The output is a document you would hand a new peer, a hiring manager, or a sceptical director in your first week on the job.

The point of this exercise is not "list the modules in the track". The point is to internalise the **ownership boundary with each peer** sharply enough that you would not accidentally over-reach (owning the SLO contract) or under-deliver (handing off NCCL tuning to the inference peer).

## Prerequisites

- Chapter `03-role-position-and-deferral-contract.md` of this module.
- The role's [`CURRICULUM.md`](../../../CURRICULUM.md) and [`PREREQUISITES.md`](../../../PREREQUISITES.md) are useful anchors.
- No hands-on tools required.

## Problem statement

You are the new AI Network Engineer on a 2048-GPU internal training cluster at a medium-sized company. The cluster runs a mix of pre-training, fine-tuning, and multi-node inference for internal product teams. The surrounding team structure is:

- **Peer** `ai-infra-inference-engineer` — owns vLLM + TensorRT-LLM deployments for the inference workloads.
- **Peer** `ai-infra-performance` — owns CUDA kernel and Triton work; reports NCCL bottlenecks when they see them.
- **Peer** `ai-infra-sre` — on-call commander, owns the SLO contract.
- **Peer** `ai-infra-security` — owns adversarial-ML defence posture; runs an ATLAS-crosswalk program.
- **Down** `ai-infra-engineer` team — classical DC networking; owns BGP/EVPN, the management pod, cloud networking primitives for the hybrid parts of the estate.
- **Consumer** `training-pipeline-engineer` — owns `torch.distributed`, DDP/FSDP, dataloaders, checkpoint/restart.
- **Up** `ai-infra-architect` — owns multi-year roadmap at team-of-teams scope.

Your director asks for your "ownership one-pager" by the end of your first week.

## Requirements

Produce **one page** (letter or A4, ≤ 700 words) with four sections.

### Section 1 — "I own" (120–180 words)

Bulleted list. For each of the 13 modules (`mod-101`..`mod-113`) in this track, one short bullet: "I own X". No more than ~12 words per bullet. Example cadence:

- `mod-103` — the InfiniBand fabric itself: IBTA verbs, subnet manager, SHARP, HCAs.

### Section 2 — "I defer to" (160–220 words)

Four sub-sections, one per level-35 peer. Each sub-section has:

- A one-sentence boundary statement ("I own X; they own Y; we jointly own Z").
- Two examples of **artefacts you hand them** (e.g. fabric-SLI definitions to SRE, NCCL env-var cookbook to the inference peer).
- Two examples of **artefacts they hand you** (e.g. inference KV-transfer collective pattern from the inference peer, SLO contract from SRE).

### Section 3 — "I expect from level 20" and "I escalate to level 40+" (100–140 words)

- Down: a short paragraph stating what you assume from `ai-infra-engineer` as a prerequisite, and why you do not re-teach it.
- Up: a short paragraph stating the three kinds of question you escalate to `ai-infra-architect` (multi-region, multi-year, multi-team).

### Section 4 — The worked-example route (180–260 words)

Pick **one** of the following incidents and walk it through the contract. For each step, name the owner (not the human — the role) and the handoff artefact (dashboard, trace, ticket, runbook):

Option (a). *A training job stalls on a 512-GPU allreduce at step 150K, after 72 hours of healthy running. First symptom is a NCCL timeout in the training job log.*

Option (b). *An internal product team's multi-node inference deployment reports p99 latency regression; the inference engineer suspects the KV-transfer path.*

Option (c). *An auditor asks for evidence that tenants on the shared GPU pod cannot see each other's compute traffic. You get the ticket.*

Option (d). *A planned cluster expansion adds 1024 Blackwell GPUs next quarter; the architect asks for your position on fabric generation (IB-XDR vs next-gen Spectrum-X vs early UET).*

Give enough detail in the walkthrough that a reader could tell **who on-call owns which step** and **where the handoff artefact lives**.

## Starter guidance

- Section 1 should map 1:1 to the module list. Do not drop any of the 13 modules.
- Section 2's boundary sentences should mirror the wording in Chapter 3's "deferral contract" section — the point is to have the exact sentences ready for use in a design review.
- Pick the worked example you are **weakest on**. The point of Section 4 is to find the corner of the contract where you are fuzzy.
- Do **not** write a job description. This is a peer-facing contract, not a title-definition.
- Keep it one page. Resist the urge to expand into a handbook; a one-pager you actually hand to a peer beats a handbook that lives in a wiki nobody reads.

## Acceptance criteria

- [ ] One page, ≤ 700 words.
- [ ] Section 1 names all 13 modules (`mod-101`..`mod-113`).
- [ ] Section 2 covers all four level-35 peers (inference, performance, SRE, security), each with four artefact examples (two out, two in).
- [ ] Section 3 covers both down (level 20) and up (level 40+).
- [ ] Section 4 names the owner and the handoff artefact at each step of the chosen incident.
- [ ] The document is written so a peer could read it in 90 seconds and understand what to send you and what not to send you.

## Stretch goals

- **Write the four peer-facing cover emails** — one to each level-35 peer — introducing yourself and attaching the sections relevant to them.
- **Produce the "anti-contract"** — the list of five things you have seen peers assume this role owns that it does not, with a one-line redirection for each. This is directly usable in your first design review.
- **Extend the worked example** with a 30-day post-mortem outline — jointly authored with SRE — including what fabric-SLIs would have detected the incident earlier (feed-forward to `mod-109`).

## Submission format

Commit to `mod-101/exercise-03/` in the paired solutions repo:

- `deferral-contract.md` — the one-pager.
- (Stretch) `peer-emails/{inference,performance,sre,security}.md`.
- (Stretch) `anti-contract.md`, `post-mortem-outline.md`.
