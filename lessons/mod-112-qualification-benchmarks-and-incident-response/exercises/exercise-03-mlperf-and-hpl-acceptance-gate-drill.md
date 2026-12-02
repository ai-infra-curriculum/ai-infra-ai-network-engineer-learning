# exercise-03: MLPerf and HPL Acceptance Gate Drill

**Estimated effort:** 2 hours

## Objective

Run (or simulate) an HPL / HPL-MxP / HPCG triple plus a short MLPerf Training first-epoch run on a captured dataset, author the acceptance gate script that weighs end-to-end efficiency against the vendor-spec envelope, and render a pass / pass_conditional / fail / fail_handback verdict. The gate must be runnable offline against a results tarball; the verdict must be defensible against a reviewer who disagrees with the first judgement.

This exercise is where Exercise 1's thresholds, Exercise 2's results schema, and Chapter 6's gate design converge.

## Prerequisites

- Chapter `05-end-to-end-burn-in-mlperf-hpl-hpcg-osu.md` — what each Tier-4 benchmark measures and the acceptance envelope.
- Chapter `06-acceptance-gate-thresholds-and-handback.md` — the gate design, thresholds structure, hand-back packet format.
- Exercise 1 completed; thresholds file exists.
- Exercise 2 completed; results schema established.
- Access to **one** of:
  - A real lab cluster where you can run NGC HPL / HPL-MxP / HPCG containers and a short MLPerf first-epoch training run.
  - A synthesised dataset — committed `results.yaml` file(s) with realistic HPL, HPL-MxP, HPCG, MLPerf numbers (with and without specific failure injections).
  - The paired solutions repo may provide a synthetic trace under `mod-112/exercise-03/traces/` once available.

## Problem statement

### The gate

Build `cluster-gate.py` (or equivalent) that:

- Reads `results.yaml` from Exercise 2's output.
- Reads `thresholds-<platform>.yaml` from Exercise 1's output.
- Reads link-level counter deltas (from Exercise 2's counter collector).
- For each tier and each test, emits a `pass` / `fail` / `fail_handback` / `fail_investigate` verdict with the cited threshold that drove the decision.
- Composes the per-tier verdicts into an overall pod verdict.
- On any `fail_handback`, emits a filled-in hand-back packet using the Exercise 1 template.
- Writes a sign-off packet skeleton for the reviewer to counter-sign.

### The drill — three scenarios

The exercise is a *drill*: apply the gate to three scenarios of increasing complexity. For each, produce the gate output and the hand-back packet if applicable.

#### Scenario 1 — Clean pod

A results tarball from a nominal pod: HPL efficiency 82%, HPL-MxP within 5% of vendor claim, HPCG nominal, MLPerf first-epoch within 3% of reference, zero `#wrong`, clean counter deltas.

Expected verdict: `pass`. Sign-off packet filled in.

#### Scenario 2 — One failing host

HPL efficiency at 80% (acceptable). HPL-MxP within 8% (acceptable). HPCG nominal. MLPerf first-epoch within 5% (acceptable). But Tier 3 straggler-ID flagged `dgx-317` at 1.7× fleet median; isolation re-run confirmed. Tier 2 shows `dgx-317` at line rate under-by 15% at rail 0.

Expected verdict: `pass_conditional` (pod accepted excluding `dgx-317`) or `fail_handback` (pod requires `dgx-317` returned to vendor before accepting). Either decision is defensible — the gate's job is to make the decision explicit and name the host.

#### Scenario 3 — Correctness failure

Tier 1 and Tier 2 pass. Tier 3 `nccl-tests all_reduce_perf` at 64-node 8 GB message shows `#wrong = 3`. Three mismatched elements. All other tests are nominally clean.

Expected verdict: `fail` — correctness failures are stop-ship regardless of other metrics. The gate must escalate immediately; the hand-back packet names the implicated hosts (from the per-rank timing) and routes to Chapter 9's SDC triage.

### Deliverables

Commit to `mod-112/exercise-03/` in your paired solutions repo:

- `gate/cluster-gate.py` — the gate implementation.
- `gate/README.md` — how to run; how to extend.
- `gate/tests/` — unit tests on the three scenarios (synthesised results tarballs committed).
- `drill-output/scenario-01-clean/` — gate output + sign-off packet.
- `drill-output/scenario-02-one-host-handback/` — gate output + hand-back packet.
- `drill-output/scenario-03-correctness-failure/` — gate output + escalation packet.
- `drill-output/README.md` — a short reflection on where the gate made decisions you would have made differently.

## Requirements

### 1. Gate implementation

The gate is a function:

```
gate(results.yaml, thresholds.yaml, counters.yaml) -> {
    verdict: pass | pass_conditional | fail | fail_handback,
    per_tier_verdicts: { tier1: ..., tier2: ..., tier3: ..., tier4: ... },
    failing_hosts: [...],
    correctness_errors: [...],
    straggler_candidates: [...],
    hand_back_packet: str | None,
    sign_off_packet: str,
    cited_thresholds: [...]   # each cited threshold that drove a decision
}
```

The gate must:

- **Be deterministic.** Same inputs → same output. No system clock dependencies except in the generated packet timestamps.
- **Be offline-runnable.** No network access required. Everything comes from the tarball.
- **Cite its decisions.** Every verdict line in the output references the specific threshold (by name + version + source citation) that drove the call.
- **Handle missing data.** If a required test is not in the results file, the gate fails with an explicit message naming the missing test — not with a Python exception.

### 2. Composite verdict logic

Per Chapter 6:

```
if any correctness_error in results:
    return fail
if any hard_threshold_failure in results:
    return fail_handback
if any soft_threshold_failure in results:
    return fail_investigate
if soak_drift exceeds threshold:
    return fail_investigate
return pass
```

Plus `pass_conditional` when hosts can be excluded and the pod accepted at reduced inventory.

### 3. Tier 4 handling

Tier 4 benchmarks have specific threshold shapes:

- **HPL efficiency** — a percentage; threshold is `min_efficiency_pct`.
- **HPL-MxP** — compare to vendor claim; threshold is `min_fraction_of_vendor_claim`.
- **HPCG** — a GFLOPS number; threshold is `min_gflops_per_gpu`.
- **MLPerf first-epoch** — compare to reference; threshold is `max_first_epoch_ratio`.

Each needs the thresholds file to supply the vendor claim or reference number alongside the threshold itself; otherwise the gate cannot evaluate.

### 4. Hand-back packet rendering

On `fail_handback`, the gate fills in the Exercise 1 template:

- Pod ID, burn-in protocol version.
- Failing hosts, with per-host evidence (tier, signal, counter deltas, straggler-ID output).
- Specific remediation recommendation.
- Reference to the raw results location (S3 URL or path).
- Timestamps and sign-off fields (filled-in sections for the reviewer).

### 5. Sign-off packet rendering

On `pass` or `pass_conditional`, the gate renders the sign-off packet:

- Overall verdict, per-tier verdicts.
- Links to raw results and reports.
- Thresholds-file version.
- Soak drift summary.
- Known deviations (hosts excluded in conditional pass).
- Signature placeholders (unfilled).

### 6. Three drill scenarios

Each scenario commits:

- `input/results.yaml` — the Exercise 2 schema with planted data.
- `input/counters.yaml` — matched counter deltas.
- `output/verdict.yaml` — the gate's verdict.
- `output/packet.md` — the hand-back or sign-off packet.
- `README.md` — what the scenario tests and the expected verdict.

## Starter guidance

- **Build the gate's decision tree before writing code.** A diagram — hard vs soft vs drift, correctness vs performance — avoids a tangled implementation.
- **Thresholds live in the YAML, not in the gate.** The gate is a generic reader; adding a new threshold means editing YAML, not editing code. If you find yourself hard-coding a number, promote it to the thresholds file.
- **Unit-test on synthesised tarballs.** Scenario 1, 2, 3 are deliberately designed to exercise the decision tree's branches. Add more scenarios as regressions catch them.
- **Cite the threshold in the output.** `"verdict: fail_handback, threshold: tier2.perftest.ib_write_bw.min_gbps = 350 (vendor-spec-nd-h100.pdf v1.3 p12)"` is defensible; `"verdict: fail_handback"` is not.
- **Composite handling of multi-tier failures.** A pod can fail at Tier 2 (one host) and Tier 4 (MLPerf) simultaneously. The gate must handle both; the hand-back packet names all failing hosts; the verdict is the strictest among the composite.
- **`pass_conditional` is a real outcome.** Not every failure is stop-ship; some pods ship with specific hosts excluded. The gate must offer this verdict with the exclusion list.
- **Reflection in `drill-output/README.md`.** The gate will make calls you would not have made if you were reading the raw results. That is the point. The reflection captures where the thresholds file needs tightening or where the gate logic needs refining.
- **Synthesising scenario inputs.** Write a small helper that generates a `results.yaml` for each scenario from a short specification. Keeps the three scenarios maintainable as the schemas evolve.

## Acceptance criteria

You pass if `mod-112/exercise-03/` contains:

- [ ] `gate/cluster-gate.py`: implements the gate function; reads results, thresholds, counters; emits verdict with cited thresholds.
- [ ] Deterministic behaviour (same inputs → same output).
- [ ] Offline-runnable (no network access needed).
- [ ] Composite verdict logic (fail → fail_handback → fail_investigate → pass_conditional → pass priority).
- [ ] Hand-back packet rendering using Exercise 1 template.
- [ ] Sign-off packet rendering using Exercise 1 template.
- [ ] `drill-output/scenario-01-clean/`: pass verdict + sign-off packet.
- [ ] `drill-output/scenario-02-one-host-handback/`: pass_conditional or fail_handback with named host + hand-back packet.
- [ ] `drill-output/scenario-03-correctness-failure/`: fail verdict + escalation packet; references Chapter 9 playbook.
- [ ] `gate/tests/`: automated tests reproducing the three scenarios' expected verdicts.
- [ ] `drill-output/README.md`: reflection on gate behaviour and threshold-file gaps.
- [ ] Factual claims not verifiable against primary sources are marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Baseline-drift verdict.** Extend the gate to read `baselines/` — prior pod results — and emit a `soft_fail_regression` verdict when a result is below the prior-pod 10th percentile even though it passes the hard threshold.
- **Diff mode.** Given two results tarballs, emit a diff — "pod B is 2% slower than pod A on Tier 3 at 128 nodes." Useful for pod-to-pod comparison at acceptance.
- **CI integration.** Package the gate as a container; add a GitHub Action or GitLab CI step that runs the gate on every merge to the burn-in protocol repo and fails the build on regression.
- **Dashboard.** Render the verdicts into a small HTML dashboard with filters by pod, by tier, by failing host.
- **Fourth scenario.** Add a "soak drift" scenario where short-sweep is clean but 12-hour soak shows 6% busbw loss on one rail. Confirms the gate handles the drift threshold path.
- **MLPerf round switcher.** Support running the same gate against results from two different MLPerf rounds; the gate picks the correct reference numbers and emits a `cross-round-regression` warning if the pod regressed relative to the previous round at the same scale.

## Submission format

Commit to your paired solutions repo as `mod-112/exercise-03/`:

- `gate/cluster-gate.py`
- `gate/README.md`
- `gate/tests/`
- `drill-output/scenario-01-clean/`
- `drill-output/scenario-02-one-host-handback/`
- `drill-output/scenario-03-correctness-failure/`
- `drill-output/README.md`
- Optional `stretch/` for the stretch goals.
