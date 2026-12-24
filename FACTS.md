# Facts registry

This file is the single registry of published facts: measured numbers, verdicts, phase states,
the parity ledger and what has been delivered. The website ([vxedge.dev](https://vxedge.dev))
builds every number and state it shows from this file and nothing else. The GitHub READMEs and
[`RESULTS.md`](RESULTS.md) quote it.

Each measured value is copied from a frozen summary in
[`vxperiments/results/`](https://github.com/vxedge/vxperiments/tree/main/results). Those summaries
record the input manifest's sha256. This file does not replace them; it is the one place they are
quoted from. [`RESULTS.md`](RESULTS.md) explains the numbers: what each hypothesis tests and the
caveat that matters most.

**To change a fact:** edit it here first, in the same change as the summary or state that moved.
Then run `python3 scripts/facts.py check` from this repo. The website picks the change up on its
next build. Its CI fails if the vendored copy is stale, or if a page shows a number that is not
registered here.

**Format.** Every table whose first column is `Key` is machine-read by
[`scripts/facts.py`](https://github.com/vxedge/docs/blob/main/scripts/facts.py). A table with a `Value` column holds one fact per row. Any
other keyed table is a row table: each cell becomes `<key>.<column>`, where the column name is the
first word of its header, lowercased (`p99 µs (IQR)` → `p99`). Keys are lowercase and never change
meaning once published. A fact that is retired is deleted, not renamed.

State words are fixed. For deliveries: **measured** (frozen, reproduced results), **live** (works
today, no frozen number), **building** (partly landed), **planned** (specified, not built). For the
parity ledger: **real** (the production software or kernel path itself), **emulated** (real software
on modelled hardware), **planned**, **caveat** (works, with a stated limit on what it can tell you).

## 1 · Project

| Key | Value | Source |
|---|---|---|
| `project.name` | vxedge | — |
| `project.summary` | A virtual vehicle with environmental parity, for packaged, measured SDV experiments. | The one-line description of vxedge; each README's first paragraph and the website quote it |
| `project.description` | vxedge is a virtual zonal vehicle for OEM and Tier 1 engineers. Software updates, new functions and faults run as packaged experiments on one machine, and every result ships with its digests. | The short description of vxedge; `README.md` and the [`CITATION.cff`](CITATION.cff) abstract quote it |
| `project.version` | 0.2.3 | [`CITATION.cff`](CITATION.cff): the citable release that Zenodo archives, not a software version (see Releases) |
| `project.released` | 2026-10-30 | [`CITATION.cff`](CITATION.cff) |
| `project.doi` | 10.5281/zenodo.23802762 | [`CITATION.cff`](CITATION.cff): Zenodo concept DOI, resolves to the latest version (0.2.3 is 10.5281/zenodo.23802763) |
| `archives.doi` | 10.5281/zenodo.23804197 | [`https://doi.org/10.5281/zenodo.23804197`](https://doi.org/10.5281/zenodo.23804197): Zenodo concept DOI of the raw result archives, resolves to the latest version (2026-12 is 10.5281/zenodo.25301643; 2026-11-v2, the first in `vxarchive/2`, is 10.5281/zenodo.24192950; 2026-11, in `vxarchive/1`, is 10.5281/zenodo.23810053) |
| `project.stage` | pre-release | pre-1.0: the manifest schema and vxAPI may change between minor versions; published results are frozen ([`VERSIONING.md`](VERSIONING.md)) |
| `project.status` | Gates of phases 1–3 passed, phase 3 content in progress | [`ROADMAP.md`](ROADMAP.md) |
| `project.phase` | 3 | [`ROADMAP.md`](ROADMAP.md) |
| `project.licence_code` | Apache-2.0 | [`LICENSE`](LICENSE) |
| `project.licence_docs` | CC BY 4.0 | [`LICENSE-DOCS`](LICENSE-DOCS) |
| `project.hypotheses` | 4 | [`ARCHITECTURE.md`](ARCHITECTURE.md) §2 |
| `project.hypotheses_hold` | 4 | §2 below |
| `project.reproduced` | 4 | §2 below: each verdict re-reached by an independent second campaign |
| `project.repos` | 10 | `README.md`: `docs` and nine code repositories |
| `project.mcp_spec` | 2026-07-28 | `vxmcp` targets this MCP specification revision |

### Phases

| Key | Phase | Gate | State |
|---|---|---|---|
| `phase.1` | Slicing core, API-first | Reproducible H1/H3/H4 numbers | done |
| `phase.2` | Real slices and workloads | H2: S-NSSAI vs static VLAN | done |
| `phase.3` | Production SDV alignment | `vxedge vehicle up` boots a full vehicle end to end | done |

### Releases

The latest tagged release of each code repository.

| Key | Repository | Version | Released |
|---|---|---|---|
| `vxedge` | `vxedge` | 0.37.0 | 2026-12-24 |
| `vxagents` | `vxagents` | 0.3.0 | 2026-12-16 |
| `vxmcp` | `vxmcp` | 0.8.0 | 2026-11-19 |
| `vxmodels` | `vxmodels` | 0.1.0 | 2026-10-29 |
| `vxota` | `vxota` | 0.1.2 | 2026-11-12 |
| `vxparts` | `vxparts` | 0.1.0 | 2026-10-29 |
| `vxperiments` | `vxperiments` | 0.2.1 | 2026-11-13 |
| `vxtelemetry` | `vxtelemetry` | 0.12.0 | 2026-12-24 |
| `vxvhal` | `vxvhal` | 0.3.1 | 2026-12-12 |

### Tracks

| Key | Track | Status |
|---|---|---|
| `track.m` | M: SysML v2 model governance | M0–M3 closed; M4 waits on a GPU host |
| `track.c` | C: containerization | complete through C3.2 |
| `track.p` | P: `vxparts` unification | complete |

## 2 · Results

The tables under each hypothesis heading (H1–H4) and under *Other completed experiments* are
measurements. The website paints those values, and only those, in its measured-value colour. The
method, parameters and verdicts are not measurements and are not painted.

### Method and parameters

The same method for every campaign, and the parameters each hypothesis was tested with. These are
configuration, not measurements.

| Key | Value | Source |
|---|---|---|
| `method.reps` | 5 reps | per arm or load point |
| `method.rate` | 1000 pps | probe rate |
| `method.duration` | 60 s | per point |
| `method.probes` | 60 000 probes | per point |
| `method.warmup` | 10 s | discarded before probing |
| `method.campaign_time` | ~35 min | full `exp-001` campaign on an idle host, [`GETTING-STARTED.md`](GETTING-STARTED.md) |
| `h1.max_load` | 600 mbit | H1: highest offered infotainment load |
| `h1.uplink` | 500 mbit | H1: root rate of the shared uplink, `exp-001-ws/main.yaml` |
| `h1.overload` | 1.2× | H1: max load ÷ uplink |
| `h1.loads` | 5 loads | H1, H2: load levels swept |
| `h1.threshold` | 2.0× | H1: pass threshold for p99 at max load ÷ p99 idle |
| `h2.tolerance` | 1.1× | H2: S-NSSAI p99 growth may exceed VLAN growth by at most this factor |
| `h3.arms` | 6 arms | H3: packaging arms compared |
| `h3.probes` | 1.8M probes | H3: probes across all archives |
| `h4.artifact` | 5 MB | H4: artifact size, delivered back to back |
| `h4.arms` | 2 arms | H4: baseline and OTA burst |
| `repro.kernel` | 7.0.0-42-generic | H2, H4: host kernel of both 2026-10-30 second campaigns, [`exp-010-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-010-repro-2026-10-30/exp-010-summary.md), [`exp-003-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-003-repro-2026-10-30/exp-003-summary.md) |

### Verdicts

| Key | Hypothesis | Experiment | Verdict | Manifest sha256 | Archives |
|---|---|---|---|---|---|
| `h.1` | Isolation: VLAN + tc reservations keep ADAS p99 near baseline under infotainment load | `exp-001` | holds | `2666fbf561ae…` | 25 archives |
| `h.2` | Real S-NSSAI slicing vs static VLAN mapping | `exp-010` | holds | `4fa24418b7a1…` | 25 archives |
| `h.3` | Virtual-ECU packaging affects zone-to-compute latency | `exp-002b` | holds | `625840eeeb0c…` | 30 archives |
| `h.4` | Co-located OTA does not compromise the ADAS slice | `exp-003` | holds | `1efebdef615f…` | 10 archives |

### H1: isolation (`exp-001`)

| Key | Value | Source |
|---|---|---|
| `h1.p99_max` | 81.9 µs | ADAS p99 at the highest load |
| `h1.p99_idle` | 89.6 µs | ADAS p99 at zero load |
| `h1.ratio` | 0.91× | p99 at max load ÷ p99 idle |
| `h1.loss` | 0.0 % | packet loss at every load level |

Supplementary repeats on a newer host kernel. The frozen campaign above is unchanged; these two
repeats confirm the verdict on kernel 7.0.0-38-generic (the frozen run used 7.0.0-28-generic).
Source: [`vxperiments/results/exp-001-repro-2026-10-13-run2/exp-001-repro-check.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-001-repro-2026-10-13-run2/exp-001-repro-check.md).

| Key | Value | Source |
|---|---|---|
| `h1r.kernel` | 7.0.0-38-generic | host kernel of both repeats |
| `h1r.sha` | `ac2496e3f58e…` | input manifest sha256 of both repeats (differs from the frozen `2666fbf561ae…` by a tolerance fix in the pinning helper and comment edits) |
| `h1r.ratio_run1` | 0.94× | repeat 1: p99 at max load ÷ p99 idle |
| `h1r.ratio_run2` | 1.00× | repeat 2: p99 at max load ÷ p99 idle |
| `h1r.within` | 12 of 15 | metric × load pairs of repeat 2 whose median lies inside repeat 1's IQR |
| `h1r.archives` | 25 archives | per repeat |

Release-build campaign of 2026-12-24 (vxedge 0.36.0, vxprobe 0.3.0, kernel 7.0.0-56-generic), and H1's control. The
frozen campaign above is unchanged. Sources: [`exp-001-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-001-repro-2026-12-24/exp-001-summary.md)
and [`exp-022-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-022-repro-2026-12-24/exp-022-summary.md).

| Key | Value | Source |
|---|---|---|
| `h1.release_p99_max` | 61.4 µs | `exp-001`: ADAS p99 at the highest offered load |
| `h1.release_p99_idle` | 61.7 µs | `exp-001`: ADAS p99 at zero load |
| `h1.release_ratio` | 0.99× | `exp-001`: p99 at max load ÷ p99 idle; the verdict held |
| `h1.release_loss` | 0.0 % | `exp-001`: packet loss at every load level |
| `h1.delivered` | 387 Mbit/s | `exp-001`: infotainment traffic the gateway delivered at 600 mbit offered. The slice is capped at 400 mbit, so the 500 mbit uplink did not fill |
| `h1c.verdict` | holds | `exp-022`: the same offered load keeps ADAS p99 within 2x of idle on the infotainment slice, and not on the ADAS slice |
| `h1c.p99_idle` | 61.7 µs | `exp-022`: ADAS p99 at zero load |
| `h1c.p99_other` | 58.7 µs | `exp-022`: ADAS p99 with 600 mbit offered on the infotainment slice |
| `h1c.p99_same` | 4.2 ms | `exp-022`: ADAS p99 with 600 mbit offered on the ADAS slice, which is capped at 200 mbit |
| `h1c.p99_same100` | 886.3 µs | `exp-022`: ADAS p99 with 100 mbit offered on the ADAS slice, below its cap |

Per load level. Latency in µs with the IQR across repetitions in brackets.
Source: [`vxperiments/results/exp-001/exp-001-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-001/exp-001-summary.md).

| Key | load (mbit) | p50 µs (IQR) | p95 µs (IQR) | p99 µs (IQR) | loss % |
|---|---:|---:|---:|---:|---:|
| `h1.load.0` | 0 | 49.9 (0.8) | 71.4 (6.7) | 89.6 (6.4) | 0.0 |
| `h1.load.100` | 100 | 51.1 (3.0) | 72.0 (6.1) | 87.5 (7.0) | 0.0 |
| `h1.load.250` | 250 | 49.8 (1.9) | 70.1 (3.3) | 84.5 (4.7) | 0.0 |
| `h1.load.400` | 400 | 50.6 (1.3) | 72.3 (3.1) | 85.2 (4.2) | 0.0 |
| `h1.load.600` | 600 | 51.4 (1.8) | 69.2 (2.8) | 81.9 (5.0) | 0.0 |

### H2: real slicing vs static mapping (`exp-010`)

| Key | Value | Source |
|---|---|---|
| `h2.ratio_snssai` | 0.95× | S-NSSAI p99 growth, idle → max load |
| `h2.ratio_vlan` | 0.91× | VLAN p99 growth over the same sweep (`exp-001`) |
| `h2.floor` | 317–337 µs | S-NSSAI p99 across all loads: software UPF and GTP-U |
| `h2.repro_ratio` | 1.00× | S-NSSAI p99 growth in the 2026-10-30 second campaign |
| `h2.repro_floor` | 339–356 µs | S-NSSAI p99 across all loads in the 2026-10-30 second campaign |
| `h2.repro_inside` | 3 of 15 | metric × load pairs of the 2026-10-30 second campaign inside the first campaign's IQR; the verdict held |
| `h2.live_ratio` | 0.97× | S-NSSAI p99 growth in the 2026-11-13 live run of the exp-010 package (vxedge 0.27.0, 5G images pinned by digest, judged by `campaign verdict` against a 1.006× bound); the verdict held, [`exp-010-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-010-repro-2026-11-13/exp-010-summary.md) |
| `h2.live_floor` | 291–320 µs | S-NSSAI p99 across all loads in the 2026-11-13 live run |

Per load level, S-NSSAI path.
Source: [`vxperiments/results/exp-010/exp-010-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-010/exp-010-summary.md).

| Key | load (mbit) | p50 µs (IQR) | p95 µs (IQR) | p99 µs (IQR) | loss % |
|---|---:|---:|---:|---:|---:|
| `h2.load.0` | 0 | 269.3 (7.3) | 305.2 (11.5) | 335.1 (14.1) | 0.0 |
| `h2.load.100` | 100 | 254.1 (3.6) | 299.5 (2.6) | 324.1 (6.9) | 0.0 |
| `h2.load.250` | 250 | 261.6 (4.0) | 313.1 (4.7) | 336.6 (12.7) | 0.0 |
| `h2.load.400` | 400 | 260.9 (1.9) | 294.7 (7.4) | 318.7 (23.0) | 0.0 |
| `h2.load.600` | 600 | 260.7 (4.7) | 293.4 (5.9) | 317.2 (10.8) | 0.0 |

### H3: virtualization choice (`exp-002b`)

| Key | Value | Source |
|---|---|---|
| `h3.transport` | −26.0 µs | Δp50, virtio MMIO → PCI (`microvm-pci` vs `microvm-mmio`) |
| `h3.transport_iqr` | 2.2 µs | IQR of that comparison |
| `h3.management` | −17.3 µs | Δp50, libvirt vs raw QEMU (`libvirt-q35` vs `q35-pci`) |
| `h3.management_iqr` | 2.0 µs | IQR of that comparison |
| `h3.vhost` | −9.5 µs | Δp50, vhost-net on vs off (`q35-vhost` vs `q35-pci`) |
| `h3.vhost_iqr` | 2.5 µs | IQR of that comparison |
| `h3.machine` | −0.3 µs | Δp50, q35 vs microvm (`q35-pci` vs `microvm-pci`): no measurable effect |

Release-build campaign of 2026-12-24 (vxedge 0.36.0, vxprobe 0.3.0, kernel 7.0.0-56-generic). A new campaign beside the
frozen one, not a like-for-like repeat: the package has since changed the MMIO transport version and libvirt's CPU model
and ACPI. Source: [`exp-002b-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-002b-repro-2026-12-24/exp-002b-summary.md).

| Key | Value | Source |
|---|---|---|
| `h3.release_transport` | −18.0 µs | Δp50, virtio MMIO → PCI |
| `h3.release_management` | −13.1 µs | Δp50, libvirt vs raw QEMU |
| `h3.release_vhost` | −12.2 µs | Δp50, vhost-net on vs off |
| `h3.release_machine` | −1.4 µs | Δp50, q35 vs microvm: just over the 1 µs bound, where the frozen campaign saw no measurable effect |
| `h3.release_iqr` | 0.4 µs | largest p50 IQR of any arm |

Per packaging arm. CPU and RSS are means across repetitions.
Source: [`vxperiments/results/exp-002b/exp-002b-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-002b/exp-002b-summary.md).

| Key | arm | p50 µs (IQR) | p99 µs (IQR) | CPU % | RSS MB |
|---|---|---:|---:|---:|---:|
| `h3.arm.container` | container | 54.6 (1.3) | 94.4 (2.8) | 4.3 | 7.3 |
| `h3.arm.libvirt-q35` | libvirt-q35 | 70.3 (1.6) | 117.6 (2.4) | 8.2 | 166.2 |
| `h3.arm.q35-vhost` | q35-vhost | 78.1 (2.5) | 122.9 (4.4) | 9.1 | 150.6 |
| `h3.arm.q35-pci` | q35-pci | 87.6 (2.0) | 138.6 (2.6) | 11.3 | 150.9 |
| `h3.arm.microvm-pci` | microvm-pci | 87.9 (2.2) | 138.2 (3.2) | 11.4 | 150.2 |
| `h3.arm.microvm-mmio` | microvm-mmio | 113.9 (2.0) | 165.0 (6.3) | 15.0 | 146.4 |

### H4: OTA co-location (`exp-003`)

| Key | Value | Source |
|---|---|---|
| `h4.p50_baseline` | 52.2 µs | ADAS p50 without OTA |
| `h4.p50_ota` | 51.9 µs | ADAS p50 during the OTA burst |
| `h4.delta` | −0.3 µs | difference of the two |
| `h4.iqr` | 6.0 µs | baseline IQR, the one-sided threshold |
| `h4.deliveries` | 361 deliveries | signed deliveries per repetition (median) |
| `h4.failed` | 0 | failed deliveries |
| `h4.loss` | 0.0 % | packet loss in both arms |
| `h4.repro_inside` | 3 of 6 | metric/arm pairs of the 2026-10-30 second campaign inside the first campaign's IQR; the verdict held |
| `h4.probe_build` | debug | build profile of the vxprobe that measured the frozen campaign |
| `h4.release_p50` | 35.3 µs | ADAS p50 in both arms of the 2026-11-13 rerun with release builds of vxprobe 0.2.3 and vxota 0.1.2, [`exp-003-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-003-repro-2026-11-13/exp-003-summary.md) |
| `h4.release_delta` | +0.03 µs | 2026-11-13 release rerun: the burst's rise in median p50, against a 1.41 µs threshold; the verdict held |

Per arm.
Source: [`vxperiments/results/exp-003/exp-003-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-003/exp-003-summary.md).

| Key | arm | p50 µs (IQR) | p95 µs (IQR) | p99 µs (IQR) | OTA deliveries ok/fail |
|---|---|---:|---:|---:|---:|
| `h4.arm.baseline` | baseline | 52.2 (6.0) | 80.7 (4.9) | 97.7 (5.6) | n/a |
| `h4.arm.ota-burst` | ota-burst | 51.9 (1.7) | 79.9 (6.3) | 93.1 (5.5) | 361 / 0 |

### Other completed experiments

| Key | Value | Source |
|---|---|---|
| `exp005.confirmed` | 20 of 20 | `exp-005`: cold-start first-packet effect, repetitions confirming it |
| `exp014.verdict` | holds | `exp-014`: star vs daisy-chained zones, hop-count effect |
| `exp018.verdict` | holds | `exp-018`: DDS, SOME/IP and CAN-signal traffic on the infotainment slice keep the ADAS slice's p99 within 2x of idle, live on vxedge 0.29.0. [`exp-018-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-018-repro-2026-11-13/exp-018-summary.md) |
| `exp018.p99` | 53.4–55.7 µs | `exp-018`: ADAS p99 under the three protocol loads, against 53.7 µs idle, device to device, no probe lost. [`exp-018-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-018-repro-2026-11-13/exp-018-summary.md) |
| `exp019.verdict` | holds | `exp-019`: with the shaped uplink loaded to 1.2x its rate by infotainment traffic, a CAN FD command through a zone gateway keeps its p99 within 2x of idle and under 1 ms, with no loss, live on vxedge 0.36.0. A message-path test over an emulated bus. [`exp-019-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-019-repro-2026-12-16/exp-019-summary.md) |
| `exp019.p99` | 105.7 µs | `exp-019`: the command's median p99 at 1.2x the uplink rate, against 111.9 µs idle; the same load on its own slice gives 49610.8 µs. [`exp-019-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-019-repro-2026-12-16/exp-019-summary.md) |
| `exp014.ring` | holds | `exp-014` 0.3.0: a ring harness bounds the farthest zone at two hops; its front-right sits 60.0 µs below the chain's rear-left at p50, live on vxedge 0.27.0. [`exp-014-repro-2026-11-13`](https://github.com/vxedge/vxperiments/blob/main/results/exp-014-repro-2026-11-13/exp-014-summary.md) |
| `exp014.hop_p50` | +60 µs | `exp-014`: p50 added per daisy-chain hop in the 2026-11-13 live run (30 µs / 5 µs netem per hop, a stated assumption). [`exp-014-repro-2026-11-13`](https://github.com/vxedge/vxperiments/blob/main/results/exp-014-repro-2026-11-13/exp-014-summary.md) |
| `exp016.slice_publish` | +8 µs | `exp-016`: kuksa-databroker 0.7.1 publish-to-subscriber p50 across the broker's slice, minus the same on the broker's device; out and back, never one-way. [`broker-slice-main-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/broker-slice-main-2026-11-04) |
| `exp016.slice_actuate` | +11 µs | `exp-016`: actuate-to-provider p50, the same difference. [`broker-slice-main-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/broker-slice-main-2026-11-04) |
| `exp016.load` | +1 µs | `exp-016`: 600 mbit/s on another slice, publish and actuate p50, loaded minus idle, inside the spread between repetitions. [`broker-slice-main-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/broker-slice-main-2026-11-04) |

## 3 · Deliveries

### Parity ledger

How close each part of the virtual vehicle is to production today, and what closes the gap
(`p3`, `p4`: the phase that does).

| Key | Part | Today | State | Closes the gap |
|---|---|---|---|---|
| `parity.network` | Network path | Linux kernel: OVS or bridge, tc HTB per slice or an 802.1Qbv gate schedule on the uplink, VXLAN, WireGuard | real | BlueField offload · p4 |
| `parity.core` | 5G core | Open5GS with real S-NSSAI PDU sessions | real | — |
| `parity.radio` | 5G radio | UERANSIM gNB and UE in software | emulated | Aerial RAN · p4 |
| `parity.zones` | Zone ECUs | Real guest OS under container, microVM or KVM | emulated | — |
| `parity.harness` | Harness | Per-link rate, delay, jitter, loss; 100BASE-T1 length and weight | emulated | — |
| `parity.mcu` | MCU firmware | Probe firmware on QEMU's Cortex-M3 board, TCG, never timed | emulated | Renode · p3 |
| `parity.can` | CAN FD bus | Frames on Linux `vxcan`, with no bit timing, arbitration, bus load or electrical faults | emulated | — |
| `parity.sensors` | Sensors | World streams carried as slice traffic | planned | CARLA · p3 |
| `parity.compute` | Central compute | Autoware and ROS 2 in containers | planned | DRIVE AGX · p4 |
| `parity.cockpit` | Cockpit | Android Automotive 26Q2 framework and its gRPC Vehicle HAL path, on x86_64 Cuttlefish | emulated | AAOS on arm64 · p3 |
| `parity.timing` | Timing | Userspace timestamps on a shared host | caveat | Kernel timestamps · open |

### Zones

State of each zone of the reference vehicle (`vx-vehicle-01` family, [`ARCHITECTURE.md`](ARCHITECTURE.md) §3
topology figure). `parity.zones` above is the ledger row for the zone ECUs as a class; this table is per zone.
The front zones run the ADAS slice and are planned.

| Key | Zone | Role | State |
|---|---|---|---|
| `zone.front_left` | front-left | RTOS, ADAS | planned |
| `zone.front_right` | front-right | RTOS, ADAS | planned |
| `zone.rear_left` | rear-left | comfort, BMS, clients | emulated |
| `zone.rear_right` | rear-right | comfort, BMS, clients | emulated |
| `zone.central` | central | maps to central compute | emulated |
| `zone.gateway` | gateway | uplink into `vxgateway` | emulated |

### Zone backends

How a zone node runs. Every backend but `attach` gets its port from the gateway; an attach node's port is the
interface its own platform creates, adopted by the gateway.

| Key | Backend | Runs | State | Validated on |
|---|---|---|---|---|
| `backend.container` | `container` | a network namespace, or an OCI image in a container group | live | `vxprobe`, OCI payloads |
| `backend.qemu_microvm` | `qemu-microvm` | a guest bundle under raw QEMU: x86_64 on `microvm`, aarch64 on `virt` | live | `linux-probe` (x86_64, KVM; aarch64, TCG only), the FreeRTOS and Zephyr probe bundles |
| `backend.libvirt` | `libvirt` | a guest bundle as a libvirt domain | live | `linux-probe` |
| `backend.cloud_hypervisor` | `cloud-hypervisor` | a guest bundle under Cloud Hypervisor | live | `linux-probe` only |
| `backend.wasm_capsule` | `wasm-capsule` | a WASI 0.2 component in a `vxcapsule` process | live | `reflector-capsule` only |
| `backend.attach` | `attach` | a guest on its own platform's host stack, through an adapter | live | AAOS 26Q2 on Cuttlefish only |
| `backend.qemu_mcu` | `qemu-mcu` | microcontroller firmware on QEMU's `mps2-an385` (Cortex-M3), TCG only | live | the FreeRTOS and Zephyr `probe-mps2` firmware |

### Probe parts

The probe guests published in [`vxparts`](https://github.com/vxedge/vxparts) under
`ghcr.io/vxedge/parts/`. Each declares `org.vxedge.reflector: udp/9800`: a UDP reflector on port
9800 that a measurement can target inside the guest. The x86-64 Linux bundle also declares
`org.vxedge.virtio-pci: true`, so it boots with a PCI virtio transport. Pin a part by its digest.

| Key | Part | Version | Digest |
|---|---|---|---|
| `part.linux_probe_bundle` | `zone/linux/stack/probe-bundle` | 0.1.2 | `sha256:7d7f0c0c2d5c70f94661d67f5221b16093591aa01144a4d4dc2d99572a1e53b0` |
| `part.linux_probe_bundle_aarch64` | `zone/linux/stack/probe-bundle-aarch64` | 0.1.1 | `sha256:bfe13a9628689618a0a3203bb0ad4db854012e205228692663d58fb877857276` |
| `part.freertos_probe_bundle` | `zone/freertos/stack/probe-bundle` | 0.1.1 | `sha256:5c1a314c658c2e1ebdb71761c1d0aecdb2d8ae0ae792840b77964c7ec0fa6e0d` |
| `part.zephyr_probe_bundle` | `zone/zephyr/stack/probe-bundle` | 0.1.1 | `sha256:f613afb32a87a9fc78b455ad2f15ed4b168c755b5acdaae2c14736ebc558e34d` |
| `part.freertos_probe_mps2` | `zone/freertos/firmware/probe-mps2` | 0.1.1 | `sha256:ca728131ca8a2d0b0f6253c258c91abdb47d9666926e79474b01907571dd4a9f` |
| `part.zephyr_probe_mps2` | `zone/zephyr/firmware/probe-mps2` | 0.1.1 | `sha256:3114361b2c184d5a0f58512147135007178e6f131d5def5fdf344dd77eb54156` |

### Frontends

The clients of the vxAPI ([`ARCHITECTURE.md`](ARCHITECTURE.md) §5.1 layers figure). Every one is a thin client:
no orchestration logic lives in a frontend.

| Key | Frontend | Role | State |
|---|---|---|---|
| `frontend.cli` | vxedge CLI | primary frontend, Rust | real |
| `frontend.mcp` | vxmcp | MCP server for AI agent tooling | live |
| `frontend.sdk` | Generated SDKs | Rust built; TypeScript planned | building |
| `frontend.web` | Web dashboard | TypeScript | planned |

### Use cases

| Key | Use case | State | Evidence |
|---|---|---|---|
| `case.isolation` | Slice isolation | measured | H1, H2 |
| `case.topology` | Zonal topology studies | measured | `exp-014`, `exp-005` |
| `case.packaging` | ECU packaging and fidelity | measured | H3 |
| `case.ota` | OTA beside safety workloads | measured | H4 |
| `case.agents` | Agent-operated experiments | building | `vxmcp`, `vxmodels` |
| `case.autonomy` | Autonomy closed loop | planned | `exp-011` |
| `case.signals` | Signals and diagnostics | building | [`kuksa-cases-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/kuksa-cases-2026-11-04) |
| `case.reproduce` | Reproduce anything | live | every archive |

### Agent path

How a generated experiment reaches the bench.

| Key | Step | State |
|---|---|---|
| `gate.propose` | Propose a SysML v2 model | live |
| `gate.typecheck` | Gate 1: model type check | live |
| `gate.validate` | Gate 2: `vxedge manifest validate --json` | live |
| `gate.confirm` | Multi-round-trip confirmation before a state change | live |
| `gate.run` | Idempotent `up`, streamed as a job, audited | live |
| `gate.archive` | Evidence archived with digests | live |

### vxmcp tools

| Key | Tool | Service | State |
|---|---|---|---|
| `mcp.status` | `experiment_status` | ExperimentService | live |
| `mcp.list` | zone / compute list | ZoneService · ComputeService | live |
| `mcp.watch` | job watch · events | JobService · EventService | live |
| `mcp.results` | result list · get · verdict · compare · fetch | ResultService | live |
| `mcp.mutate` | up · down · traffic · collect · cancel | behind confirmation | live |

### Other deliveries

| Key | Value | Source |
|---|---|---|
| `retarget.validate` | live | an experiment retargets to another vehicle by id and validates |
| `vehicle.up` | live | the `vehicle` verbs (up, down, status) on a full vehicle: gateway, zones, central compute, and a service and signal plane placed on a slice, with an idempotent second `up`, a clean `down`, and since vxedge 0.31.0 several vehicles at once, each in its own instance slot. Verified 2026-11-19 on [`vx-vehicle-04`](https://github.com/vxedge/vxperiments/tree/main/results/all-backends-gate-2026-11-19), vxedge 0.34.2, with a node on each of the seven node backends, `libvirt` included and its `attach` node a generic adapter, and `vx-vehicle-02` up beside it; 2026-11-03 on [`vx-vehicle-03`](https://github.com/vxedge/vxperiments/tree/main/results/signal-plane-2026-11-03), with zones on container, qemu-microvm, cloud-hypervisor and wasm-capsule, and 2026-11-01 on [`vx-vehicle-02`](https://github.com/vxedge/vxperiments/tree/main/results/phase-3-gate-2026-11-01), the phase-3 gate, with zones on container and qemu-microvm. Android Automotive 26Q2 ran as an `attach` zone of [`vx-reference-sedan-03`](https://github.com/vxedge/vxperiments/tree/main/results/aaos-gate-2026-11-08), 2026-11-08 (`vehicle.aaos`). The other guests are probes, FreeRTOS and Zephyr firmware included: functional only, never timed, and no RTOS application or Autoware workload ran |
| `vehicle.aaos` | live | an Android Automotive 26Q2 guest as a zone of a full vehicle: AOSP Cuttlefish build 16644040 on its own host stack, joined by `backend: attach` (the gateway adopts Cuttlefish's tap as the slice port). CarService in the guest reads the vehicle's signals through AOSP's gRPC Vehicle HAL path (`GRPCVehicleHardware`), vxvhal on the cockpit gateway ECU reading Kuksa, across the slice. 10 of 10 vxAPI gate runs on `vx-reference-sedan-03` with vxedge 0.9.1, 20 of 20 CarService readings matched (verified 2026-11-08, [gate](https://github.com/vxedge/vxperiments/tree/main/results/aaos-gate-2026-11-08)). Rung `aaos-26q2-x86_64-cf`: x86_64 under Cuttlefish, not the production instruction set, hypervisor or hardware; two read properties, no write path or HMI |
| `service.placed` | live | a service runs on a container device with `on:`, answering on that device's slice only; `ota` only |
| `signal.plane` | live | the Kuksa databroker as a stage of `vehicle up` and `experiment up`, in its device's container group. On kuksa-databroker 0.7.1, real `kuksa.val.v2` providers and subscribers on its slice: published values reached subscribers in order, actuation reached a provider, a CAN dump replayed by kuksa-can-provider fed a consumer on another device, and every client on another slice was refused (verified 2026-11-04 on [`vx-vehicle-03`](https://github.com/vxedge/vxperiments/tree/main/results/kuksa-cases-2026-11-04), VSS 6.0 scenarios in [`vss-scenarios-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/vss-scenarios-2026-11-04)). Released in `vxedge` 0.5.0. The providers and consumers are test clients: no plant model or vehicle application ran. Its time across the slice was measured with kuksa-perf, in [`broker-slice-main-2026-11-04`](https://github.com/vxedge/vxperiments/tree/main/results/broker-slice-main-2026-11-04), `exp016.*` under Results; each of those numbers crosses the slice twice, on one shared host. Signals are unauthenticated, so slice isolation is their only protection |
| `gateway.shaping` | live | `network.shaping` (`kind: gate-schedule`): an IEEE 802.1Qbv gate schedule on the gateway's uplink in place of the HTB tree, released in vxedge 0.28.0. A network-namespace integration test runs it in CI; no gate run is recorded and no campaign has measured it. 802.1Qav is not implemented ([changelog](https://github.com/vxedge/vxedge/blob/main/CHANGELOG.md)) |
| `gateway.time_sync` | live | `network.time_sync` (`kind: gptp`): the gateway as IEEE 802.1AS grandmaster for container devices, which measure their offset and do not steer a clock, released in vxedge 0.30.0. No gate run is recorded and no campaign has measured it ([changelog](https://github.com/vxedge/vxedge/blob/main/CHANGELOG.md)) |
| `gateway.can_fd` | live | `kind: can`: a CAN FD bus between two container devices, with a DBC-routed gateway to a slice over IEEE 1722 ACF-CAN in UDP, released in vxedge 0.36.0 with `vxcangw` from vxagents 0.3.0. Measured by exp-019 ([`exp-019-summary.md`](https://github.com/vxedge/vxperiments/blob/main/results/exp-019-repro-2026-12-16/exp-019-summary.md)), a message-path test; the bus is emulated (`parity.can`) |
| `api.agents` | live | an agent runs a trial through `vxmcp` alone on typed fields: plan, up, typed status, events with resume, traffic, collection, daemon restart, cancel and down, 10 of 10 consecutive runs on `vx-vehicle-03` and libvirt on `exp-002-ws` (verified 2026-11-04, [release gate](https://github.com/vxedge/vxperiments/tree/main/results/vxapi-0.5.0-gate-2026-11-04)), and the core sequence 10 of 10 on `vx-reference-sedan-03` with its AAOS zone, on vxedge 0.9.1 and vxmcp 0.2.4 release builds (verified 2026-11-08, [gate](https://github.com/vxedge/vxperiments/tree/main/results/aaos-gate-2026-11-08)). Since vxedge 0.31.0 a host holds several runs, with one lifecycle operation at a time ([gate](https://github.com/vxedge/vxperiments/tree/main/results/all-backends-gate-2026-11-19), verified 2026-11-19 on vxedge 0.34.2 and vxmcp 0.7.0); apart from the AAOS zone, guests are probes |
