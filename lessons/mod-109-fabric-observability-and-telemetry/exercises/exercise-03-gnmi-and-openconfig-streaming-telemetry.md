# exercise-03: gNMI and OpenConfig Streaming Telemetry

**Estimated effort:** 2 hours

## Objective

Stand up a **vendor-neutral streaming-telemetry path** from a switch (real or soft) using `gnmic` against OpenConfig YANG models, land the stream in Prometheus with the common-label schema, and walk at least ten SLI-relevant counters end-to-end. End state: a reusable `gnmic` configuration that drops into the fleet with only target substitution.

This exercise is specifically the *open* side of the pipeline — gNMI + OpenConfig + Prometheus — as the vendor-neutral complement to the UFM / NetQ platform-native path from `exercise-02`.

## Prerequisites

- Chapter `04-vendor-neutral-streams-gnmi-openconfig-prometheus.md`.
- Access to one of:
  - A real production or lab switch with gNMI enabled (Arista EOS, Cisco NX-OS 9.3+, Juniper Junos 19.1+, NVIDIA Cumulus Linux 5.x, SONiC with gNMI gateway).
  - **Lab substitute**: `openconfig/gnmi-target` Docker image — a gNMI target that serves synthetic OpenConfig data. This is sufficient for the exercise.
  - **Another substitute**: `arista/ceos-lab` (containerised Arista EOS) with gNMI enabled.
- `gnmic` installed (`go install github.com/openconfig/gnmic@latest` or the project's release binary).

## Problem statement

Your fleet is heterogeneous — some leaves run Cumulus, some run SONiC, and a procurement conversation about adding Arista as a third vendor is live. The NetQ pipeline from `exercise-02` only covers the NVIDIA-silicon segment. To avoid a per-vendor pipeline sprawl, you want a vendor-neutral path based on gNMI + OpenConfig to cover the Ethernet SLIs across all three vendors with one agent.

The deliverable is a **production-ready `gnmic` config** that any vendor's switch can plug into with target substitution, plus proof that the catalogue SLIs land in Prometheus.

## Requirements

### Section 1 — The `gnmic.yaml` config

Commit `exercise-03/gnmic.yaml` that:

1. Defines at least two targets (your lab switch plus one placeholder for a second vendor).
2. Subscribes to at least these OpenConfig paths:
   - `/interfaces/interface/state/counters/in-discards`
   - `/interfaces/interface/state/counters/out-discards`
   - `/interfaces/interface/state/counters/in-errors`
   - `/interfaces/interface/ethernet/state/counters/in-crc-errors`
   - `/interfaces/interface/state/oper-status`
   - `/interfaces/interface/state/last-change`
   - `/components/component[type=TRANSCEIVER]/state/temperature/instant`
   - `/qos/interfaces/interface/output/queues/queue/state/transmit-pkts`
   - `/qos/interfaces/interface/output/queues/queue/state/dropped-pkts`
   - *One* vendor-augment path for per-priority PFC pause duration (document which vendor's augment you picked — Arista's `arista:pause-duration-ns` or the Cumulus / SONiC equivalent).
3. Streams at `sample` mode with `sample-interval: 1s` for the hot counters (CRC, discards, pause) and `on-change` for state fields (`oper-status`).
4. Enables the Prometheus output plugin on `:9804`.
5. Uses TLS and username / password or mTLS authentication to the targets. **No `--skip-verify` in the committed config** (you may toggle during setup, but the final committed version must use proper trust).

### Section 2 — Prometheus wiring

Commit `exercise-03/prometheus-gnmic.yaml` — the Prometheus scrape job and `metric_relabel_configs` that:

1. Scrapes `gnmic:9804` at a reasonable interval (10 s or less).
2. Rewrites series to the common-label schema: `pod`, `rail`, `switch`, `switch_role`, `port`, `priority`.
3. Prefixes series names with `fabric_` where appropriate so the join with `exercise-02`'s UFM / NetQ series works.
4. Sets `honor_labels` correctly (gNMI data carries `source`, `target`, `path` labels from `gnmic` that need to be mapped).

### Section 3 — SLI validation

Commit `exercise-03/validation.md` that walks:

1. The **10 counter paths** chosen, the OpenConfig model file they come from, and their vendor-augment status (standard vs augment-only).
2. The **Prometheus series names** each counter appears as, after relabelling.
3. For each of these three catalogue SLIs, the PromQL that computes it from the new series:
   - SLI 1.1 — link flap count.
   - SLI 1.3 — CRC error rate per 10⁹ frames.
   - SLI 2.1 — PFC pause duration per class.
4. The **sample cadence** actually observed in Prometheus vs the `sample-interval` you configured. If they differ, explain (common cause: `gnmic` buffering, Prometheus `scrape_interval` dominating).

### Section 4 — Label and TLS hygiene

Document in `validation.md`:

- The **TLS trust model** you used: shared CA, per-switch certificate, or vendor-provided cert.
- The **label-leak test**: run `count by (__name__) ({__name__=~"gnmic_.*"})` and confirm no series has a label whose value is "unknown" or "NaN" (both are common signs of a relabel gap).
- **Cardinality**: estimate the series count added by this one target and project to a 128-leaf fabric. If it exceeds a defensible budget (e.g., > 500k active series per pod from this source alone), flag what you would drop.

## Starter guidance

- **Find an OpenConfig model browser.** [github.com/openconfig/public](https://github.com/openconfig/public) is the authoritative repo; the `release/models/interfaces/openconfig-interfaces.yang` tree has the counter paths. Pin to a specific release tag in your docs.
- **`gnmic capabilities --format json`** against your target tells you which models and augments the target actually speaks. Run it first; otherwise your subscription silently drops to a subset.
- **Augment paths are vendor-specific.** The Arista augment is in `eos-net-infra` / `arista-exp-*` modules; the NVIDIA augment is published in Cumulus docs. Document which release of which augment module you targeted.
- **For `last-change`, subscribe `on_change` with a `heartbeat_interval` of 60 s.** Otherwise a port in a stable state produces no updates and your flap SLI goes stale.
- **TLS setup is deceptively hard.** For a lab target that uses a self-signed cert, generate a CA cert and sign the target's cert from it; distribute the CA cert to `gnmic` via `tls-ca`. Avoid `--skip-verify` in the final config.
- **Watch for `openconfig-qos` elements that are schema-defined but not implemented.** Many vendors expose only a subset; subscribing to an unimplemented path logs a warning but produces no data. Verify via `gnmic get` before putting the path in `subscribe`.

## Acceptance criteria

You pass if `exercise-03/` has **all** of:

- [ ] `gnmic.yaml` subscribing to at least 10 OpenConfig paths, correct sample / on-change modes, TLS enabled, no `skip-verify` in the committed config.
- [ ] `prometheus-gnmic.yaml` scraping and relabelling to the common-label schema.
- [ ] `validation.md` listing the 10 counter paths, their Prometheus series names, and PromQL for three catalogue SLIs.
- [ ] Observed sample cadence documented and reconciled with configured cadence.
- [ ] TLS trust model documented.
- [ ] Label-leak test run and result documented.
- [ ] Cardinality estimate with scale-to-128-leaf projection.
- [ ] Setup is reproducible from the committed configs plus a one-paragraph README describing the target substrate used (real / ceos-lab / gnmi-target image).

## Stretch goals

- **Second vendor validation.** Add an Arista or Cisco target alongside the first and verify the same `gnmic` config produces the same series names (with different `switch` labels). This is the vendor-neutrality claim's proof.
- **gRPC compression.** Enable gNMI protobuf compression in the subscription options; measure the bandwidth delta.
- **Dial-in vs dial-out.** Document the one-paragraph difference between gNMI client-initiated subscription (what this exercise uses) and the "dial-out" model where the switch initiates a gNMI session to a collector. Note which vendors support each.
- **OpenConfig deviation check.** Run `pyang --lint` against the vendor's exposed models and your reference models from `openconfig/public`. Document any deviations your target advertised.
- **Rule into Alertmanager.** For one SLI, write a Prometheus alert rule with a sensible burn and route it to Alertmanager. Validate end-to-end with a counter stub.

## Submission format

Commit to your paired solutions repo as `mod-109/exercise-03/`:

- `gnmic.yaml`
- `prometheus-gnmic.yaml`
- `validation.md`
- `README.md` — reproduction steps, substrate used, versions of `gnmic` / OpenConfig / target.
- `certs/README.md` — explanation of the TLS trust model (not the actual certificates).
