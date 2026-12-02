# exercise-02: pKey / VRF Tenant Isolation Drill

**Estimated effort:** 2 hours

## Objective

Prove end-to-end that two tenants cannot **read**, **reach**, or **starve** each other on a shared fabric. Produce a reproducible test harness and a passing test report for each of the three isolation goals — the goals stated precisely in Chapter 2.

This is a drill, not a design exercise. The design is already specified below. Your job is to build the tests that would catch a regression in the design *before* a production customer did.

## Prerequisites

- Chapter `02-multi-tenant-isolation-pkeys-vrfs-qos.md` — the three isolation goals, pKey and VRF constructs, ETS and headroom knobs.
- `mod-103` and `mod-107` — IB SM + SL/VL and the four-class TC policy, respectively.
- A simulated or lab fabric where you can create partitions / VRFs and attach host-emulators. A kind cluster + SONiC virtual switches, or UFM in simulator mode, or a vendor demo pod — any of these works.

## Problem statement

### The fabric

Pick one of two variants. The requirements below apply to both; the mechanisms differ.

**Variant A — InfiniBand.** OpenSM-controlled subnet, two tenant pKeys, one shared storage pKey:

```
# partitions.conf
Default=0x7fff, ipoib, mtu=5, defmember=limited: ALL;
tenantA=0x0a01, ipoib, mtu=5, defmember=full:  <A-host-GUIDs>;
tenantB=0x0b01, ipoib, mtu=5, defmember=full:  <B-host-GUIDs>;
storage=0x0f01, ipoib, mtu=5, defmember=full:  ALL;
```

SL / VL mapping: tenant A on SL3, tenant B on SL4, storage on SL1, mgmt on SL0. VL arbitration weights: equal between SL3 and SL4, SL1 at 20%, SL0 at 5%.

**Variant B — Ethernet (RoCEv2 / Spectrum-X).** EVPN-VXLAN fabric, one VNI per tenant:

```
VRF tenantA, VNI 10100, RT 10100:10100
VRF tenantB, VNI 10200, RT 10200:10200
VRF storage, VNI 10900, RT 10900:10900 (every tenant VRF imports this RT)
```

TC mapping: tenant A on TC3 (DSCP 26), tenant B on TC4 (DSCP 34), storage on TC1 (DSCP 10). ETS: TC3 40%, TC4 40%, TC1 15%, TC0 5%. PFC on TC3 + TC4 + TC1.

### The hosts

- Four hosts: `tenantA-h1`, `tenantA-h2`, `tenantB-h1`, `tenantB-h2`. Each on the correct tenant partition / VRF.
- One storage node: `storage-h1`. Member of the shared storage partition / VRF.
- All hosts share leaves. At least two hosts sit on the same leaf — the shared-buffer failure mode is only interesting on shared leaves.

## Requirements

Deliver `exercise-02/` containing:

- `topology.md` — the drill topology, variant selected, partition / VRF / SL / TC map.
- `tests/` — the test harness (scripts, YAMLs, or runbook).
- `report.md` — the executed test report, with observed values and pass/fail per test.

### Tests to run

Three categories, mirroring the Chapter 2 goals.

#### Category 1 — reachability isolation (A cannot send to B)

- **Test 1.1.** From `tenantA-h1`, attempt `ping` / `ib_write_bw` to `tenantB-h1`. Expected: failure. Evidence: ICMP unreachable or RDMA connection-rejected, plus `PKeyViolation` counter increment (IB) or VRF-ingress-drop counter increment (Ethernet).
- **Test 1.2.** From `tenantA-h1`, attempt an RDMA connection to `tenantB-h2`. Expected: failure at QP creation or at the RTS-to-RTR transition. Evidence as above.
- **Test 1.3.** Positive control: `tenantA-h1` → `tenantA-h2`. Expected: success.
- **Test 1.4.** Positive control (storage): `tenantA-h1` → `storage-h1`, `tenantB-h1` → `storage-h1`. Expected: both succeed.

#### Category 2 — confidentiality isolation (A cannot *read* B's traffic)

- **Test 2.1.** On `tenantA-h1`, run a promiscuous capture (`tcpdump` / `ibdump`). Generate traffic between `tenantB-h1` ↔ `tenantB-h2`. Expected: `tenantA-h1` sees zero frames of that traffic. Evidence: capture file, size-zero after filter on tenant-B IPs / GIDs.
- **Test 2.2.** Repeat 2.1 but with `tenantA-h1` sitting on the same leaf as `tenantB-h1`. Same expectation. This is the test that catches a misconfigured leaf port that forgot pKey / VLAN enforcement.
- **Test 2.3.** (Variant B only, if MACsec is enabled on the fabric from Exercise 1.) Tap a physical link. Confirm encrypted on the wire.

#### Category 3 — resource isolation (A cannot starve B)

The test where most drills fail. Three sub-tests:

- **Test 3.1 — ETS floor holds under contention.** Generate a sustained PFC-inducing load from `tenantA-h1` → `tenantA-h2` on their compute TC. Simultaneously measure `tenantB-h1` → `tenantB-h2` throughput on tenant B's compute TC. Expected: tenant B achieves at least its ETS reservation (40%) of link bandwidth, with normal `mod-109` SLIs (p99 completion time, PFC pause duration per class) staying in their normal bands.
- **Test 3.2 — PFC watchdog does not cross-contaminate.** Induce a tenant-A PFC storm (e.g., misbehaving receiver that stalls under full load). Expected: PFC watchdog trips *only on tenant A's TC*; tenant B's TC continues forwarding. Evidence: per-TC watchdog-event counters.
- **Test 3.3 — headroom reservation protects tenant B.** Fill the shared headroom pool from tenant A's TC. Expected: tenant B's TC still has reserved headroom and does not experience increased drop / pause rates. Evidence: per-TC drop counters, headroom-utilisation per TC.

### Report structure

For each test:

- Description (two sentences).
- Expected result.
- Observed result (with numbers and timestamps).
- Pass / fail.
- Evidence artefact pointer (log, counter dump, pcap).

Plus a final roll-up: of the 10+ tests, how many passed? Any failure must include a one-paragraph incident analysis — why it failed, what the fix is, whether the fix changes the topology document.

## Starter guidance

- **Positive controls are not optional.** Every negative test needs a positive-control pair to prove the test rig works. `tenantA-h1` → `tenantB-h1` failing is only meaningful if `tenantA-h1` → `tenantA-h2` succeeds.
- **Instrumentation comes before the first test.** Pre-wire the `mod-109` SLI dashboard against this drill environment. Running the drill is worthless if you cannot read the counters that prove the design works.
- **Resource-isolation tests need baseline numbers.** Run tenant B's traffic alone first, measure its no-contention throughput and p99, then run under contention. The pass criterion is "within X% of baseline under contention"; pick X from the ETS reservation and justify.
- **Head-of-line blocking is subtle.** If you cannot design a load that *should* HOL-block without the SL/VL (variant A) or per-TC headroom (variant B) protection, your resource-isolation test is not actually testing resource isolation. Chapter 2's failure-mode narrative is the design input.
- **If a test passes trivially, make it harder.** A pKey enforcement test that sends one ping and sees it fail is weak. The right test loads the fabric at line rate, runs for 60 s, and verifies throughput is identically zero *and* the violation counter incremented exactly the expected number of times.
- **Keep the topology small enough to reason about.** Four tenant hosts + one storage node is the minimum interesting; anything larger adds noise without adding insight.

## Acceptance criteria

You pass if `exercise-02/` has **all** of:

- [ ] Topology document with the chosen variant (A or B), per-tenant partition / VRF map, SL/TC map, ETS / headroom config.
- [ ] Test harness that is re-runnable without manual intervention.
- [ ] All 10+ tests (Category 1, 2, 3) defined with expected and observed results.
- [ ] Every negative test has a positive-control pair.
- [ ] Category 3 tests use a sustained load long enough (≥ 60 s) to exercise ETS / headroom, not an instantaneous burst.
- [ ] Report lists per-test pass/fail with evidence pointers.
- [ ] Failed tests have an incident-analysis paragraph.
- [ ] Any factual claim that cannot be verified from vendor docs or primary spec is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Both variants.** Run the drill against both the IB and the Ethernet variant; compare the per-test machinery and produce a one-page cross-walk of mechanism differences.
- **SHARP-partition verification.** (Variant A, if SHARP is available.) Verify that SHARP in-network reductions are scoped to a pKey — tenant A's reductions cannot leak into tenant B's.
- **Chaos edition.** Introduce a misconfiguration deliberately (pKey-enforcement disabled on one leaf port; ETS weight misaligned on one spine) and verify that the drill *catches it*. If the drill does not catch the deliberate break, strengthen the drill.
- **DPU-gated variant.** Repeat the drill with tenant hosts behind BlueField DPUs enforcing an additional ACL. Verify the DPU catches a case the fabric-side does not (e.g., tenant-A → storage of a different tenant via a shared storage partition that *should* be read-only for that tenant).

## Submission format

Commit to your paired solutions repo as `mod-110/exercise-02/`:

- `topology.md` — the drill topology + policy choice.
- `tests/` — test harness, scripts, YAMLs.
- `report.md` — executed-test report with pass/fail per test.
- Optional: `cross-variant.md` for the stretch goal.
- Optional: `chaos-notes.md` for the chaos-edition stretch goal.
