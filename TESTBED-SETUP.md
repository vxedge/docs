# Testbed setup

Target: the full vxedge virtual vehicle, control plane, vxgateway, virtual ECUs, AD workloads,
running flawlessly on a single machine. Requirements are tiered by phase so you only
install what the work in front of you needs. `vxedge doctor --tier N` (delivered
2026-07-13) verifies tiers 0–3 automatically with actionable fix hints; `--json` for CI.

## Tier 0: control-plane development (works today)

| Requirement | Version / value | Check |
|---|---|---|
| OS | Ubuntu 24.04 LTS or newer (any modern systemd Linux works) | `lsb_release -a` |
| Kernel | ≥ 6.8 (each results summary records the kernel it ran on) | `uname -r` |
| CPU / RAM / disk | 4 cores, 8 GB, 20 GB free | — |
| Rust | 1.99.1 (pinned by `rust-toolchain.toml`; rustup auto-installs) | `rustc --version` |
| protoc | ≥ 3.21 (36.x current upstream, as of 2026-10) | `protoc --version` |
| buf (optional) | ≥ 1.71 | `buf --version` |
| iproute2 | ≥ 6.1 (`ip`, `bridge`, `tc`) | `ip -V` |

## Tier 1: H1 experiments: gateway + probes (phase 1)

Everything in Tier 0, plus:

| Requirement | Notes |
|---|---|
| CAP_NET_ADMIN | **Two mechanisms now, not one**, corrected 2026-08-05 after a live `exp-010` `--repro` run failed against the 2026-07-17 guidance below. The 2026-08-04 rtnetlink port moved bridge/veth/VLAN/address/route creation, WireGuard device creation, and the fiveg host-attachment path off the `ip`/`bridge` shell-out and into `vxedged`'s own in-process syscalls, for exactly that portion, `sudo setcap cap_net_admin,cap_sys_admin+ep <path-to-vxedged>` now **does** work (`cap_sys_admin` is for `setns(2)` into a named network namespace) (no child process involved, so the fork+exec propagation problem below doesn't apply), and needs re-running after every rebuild since a fresh binary carries no capability. `tc`, `nft`, `wg` (key/peer config), and `ovs-vsctl` are **still** shell-outs, unchanged, and still need the NOPASSWD-sudo config below (e.g. `<user> ALL=(root) NOPASSWD: /usr/sbin/ip, /usr/sbin/bridge, /usr/sbin/tc, /usr/sbin/nft, /usr/bin/wg, /usr/bin/ovs-vsctl`), a cached interactive sudo credential (`sudo -v`, kept alive) works just as well as NOPASSWD for these, and is what every current campaign runner actually uses. Do not run `vxedged` itself as root either way, phase 2's fiveg driver needs `podman` to keep running as the deploying user's own identity (see Tier 2). *Original 2026-07-17 finding, still true for the shell-out half*: capabilities don't propagate across `fork`+`exec` to separate child processes, which is why `setcap` alone was insufficient before the rtnetlink port and still doesn't cover `tc`/`nft`/`wg`/`ovs-vsctl` today |
| iproute2 + nftables | present on most Linux distributions |
| CPU isolation (recommended) | pin gateway + probe cores: `isolcpus`/`cpuset`, record in results metadata |
| Kernel flavour caveat | generic (non-PREEMPT_RT) is fine for first numbers; **must** be recorded as a determinism caveat (§12). PREEMPT_RT (Ubuntu Pro real-time kernel) is the upgrade path |

No OVS and no WireGuard needed for H1, the gateway uses the kernel bridge.

## Tier 2: real workloads: zones, 5G, CARLA (phase 2)

Everything above, plus:

| Requirement | Version / value | Notes |
|---|---|---|
| CPU / RAM / disk | 12+ cores, 64 GB, 250 GB free (NVMe) | CARLA + Autoware + zones concurrently |
| KVM + QEMU | qemu-system-x86 ≥ 8.x | `kvm-ok`; user in `kvm`/`libvirt` groups. `qemu-microvm` zone/vehicle nodes need **no sudo entry**, confirmed live 2026-08-06: `vxedged` launches `qemu-system-x86_64` unescalated (kvm-group access to `/dev/kvm` plus `TUNSETOWNER` on the tap it attaches to, set at tap-creation time, is everything it needs). Do not add a NOPASSWD sudoers entry for `qemu-system-x86_64`, it buys nothing this backend needs and grants root code execution the daemon doesn't require |
| Cloud Hypervisor | v55.0 | Only for `backend: cloud-hypervisor`. Requires Linux kernel 6.8 or newer. Static release binary on `PATH` as `cloud-hypervisor`; `/dev/kvm` access through the `kvm` group; no sudo entry. |
| `vxcapsule` | same version as `vxedged` | Only for `backend: wasm-capsule`. Ships in the release archive; keep it beside `vxedged`. Runs unprivileged. Creating a node's namespace uses the `ip` sudo entry. |
| libvirt | ≥ 10.x | `virsh version`; daemon enabled |
| Open vSwitch (optional variant) | `apt install openvswitch-switch` | alternative gateway data plane; **do not** hand-create bridges, vxedge owns its bridge lifecycle |
| WireGuard tools | `apt install wireguard-tools` | telemetry/OTA transport links |
| `taprio` (TSN gate schedule, optional) | the `sch_taprio` kernel module: in stock distribution kernels, loaded on first use; `sudo modprobe sch_taprio` loads it now | only experiments with `network.shaping` (vxedge 0.28.0 or later) need it. `Plan` and `up` refuse such an experiment on a kernel without it, and `vxedge doctor --tier 2` reports it. Running a gate schedule also loads `cls_flower` and `act_skbedit` |
| gPTP time sync (optional) | passwordless `sudo nsenter`, as the 5G pods need, and rootless Podman | only experiments with `network.time_sync` (vxedge 0.30.0 or later) need it. `Plan` and `up` refuse such an experiment on a host without it |
| `qemu-system-aarch64`, `qemu-system-arm` (optional) | from the distribution's QEMU packages | only for aarch64 bundles under `backend: qemu-microvm` and for `backend: qemu-mcu`, both TCG and never timed |
| NVIDIA GPU | RTX-class, ≥ 12 GB VRAM; driver ≥ 550; CUDA per DeepStream/TensorRT matrix | CARLA server + inference share it |
| Container runtime | **Podman** (preferred; Docker-compatible OCI) + NVIDIA Container Toolkit | digest-pinned images only; hybrid policy: ARCHITECTURE §15 |
| Podman API socket + `passt` | rootless **user** socket: `systemctl --user enable --now podman.socket`, then `loginctl enable-linger $USER`; `apt install passt` | `vxedged` drives the 5G pods over this socket (`$XDG_RUNTIME_DIR/podman/podman.sock`), not the `podman` CLI, so enable it as the user who runs `vxedged`, never as root: another identity has another image store, and `vxedged` refuses root's socket outright. Linger keeps the socket alive after your login session ends (an SSH logout otherwise stops it). Check with `curl -s --unix-socket $XDG_RUNTIME_DIR/podman/podman.sock http://d/version`. Each pod's network namespace is a `pasta` one, as `podman pod create` gives it, so `passt` must be installed. `vxedged` starts without the socket and connects on first 5G use. Upgrading from a `vxedged` that used the `podman` CLI: remove its pods once, `podman pod rm -f vx5g vx5g-ran $(podman pod ps -q --filter name=vx5g-ran-ue-)`; `up` and `down` refuse to run over them and print that command |
| Open5GS + UERANSIM | **containerized: published images pinned by digest**, pulled on first 5G use: `ghcr.io/vxedge/parts/gw/5gc/os/open5gs:0.1.0` (Open5GS 2.8.0), `ghcr.io/vxedge/parts/gw/ran/os/ueransim:0.1.0` (UERANSIM v3.2.7 with the vxprobe release) and `mongo:7` (MongoDB 7.0.45). No local image build | S-NSSAI slicing (H2). Host needs only `modprobe sctp`. Host PPA install is legacy, disable its services (`systemctl disable --now 'open5gs-*'`), purge once the pod path is proven. Extend the Tier 1 sudoers entry to also cover `nsenter` (fiveg's CN/RAN transit link + bridge attachment join a pod's netns by PID), same NOPASSWD-for-the-deploying-user model, no wider than that |

## Tier 3: full vehicle + HMI (phase 3)

Adds: Kuksa databroker container, CARLA assets (~20 GB), AAOS emulator images, Qt ≥ 6.8
(QML HMI), Node 20+ (web dashboard build). RAM comfortably 96 GB for the six-zone
vehicle manifest with AAOS and RTOS guests concurrently.

## Tier M: modeling workstation (optional, any phase; track M)

Authoring-time only, none of this runs during a measured experiment, so it has **zero
effect on results** and no host-resource requirements beyond an editor.

| Requirement | Version / value | Notes |
|---|---|---|
| SysIDE (parse/type gate) | **0.9.1** (`syside-languageserver.zip`, sha256 `1c3da428…`) | headless via `vxmodels/scripts/validate-sysml.mjs` (LSP driver; SysIDE has no one-shot CLI); VS Code extension of the same version for authoring |
| SysML v2 standard library | **SysML-v2-Release 2026-09.1** `sysml.library` (tarball sha256 `00efd27e…`) | required for stdlib imports (`ScalarValues::*` …) to resolve |
| Node | ≥ 20 | runs the language server + driver |
| OMG pilot implementation (optional) | 2026-05 (Jupyter kernel) | semantic reference / visualization; not in the CI gate |
| `vxmodel` renderer | Rust (Tier 0 toolchain) | builds with the same toolchain once the crate lands (M2) |
| Validation loop | — | model gate above, then `vxmodel render` output must pass `vxedge manifest validate --json` (Tier 0 binaries) |

## Rules

- Versions above are the **verified** set; bumps go through this file in the same PR.
- One machine is the design target through phase 3; multi-host (`vxedged --controller`,
  VXLAN inter-host) is optional scale-out, not a requirement.
- Anything the testbed needs that this file doesn't list is a bug in this file.


## Campaign execution profiles (vxedge 0.37.0)

The daemon operator selects one policy per daemon with
`VXEDGE_EXECUTION_PROFILE`. The CLI's `campaign start --profile` still selects
the experiment's sweep and measurement windows. The daemon does not move
processes or change existing CPU reservations.

| Policy | Requirements | If a trial fails |
|---|---|---|
| `development` (default) | Shared host allowed | Record the error and continue |
| `controlled` | Dedicated non-root cgroup v2 partition, exclusive effective CPU set and readable CPU pressure | Stop and leave subsequent trials pending |
| `scientific` | Controlled checks plus an isolated partition, all SMT siblings and a locked package | Stop and leave subsequent trials pending |

For a guarded campaign, put the daemon under an existing partition. The
effective and exclusive CPU lists must agree. A container or VM launched by
another service may have a different parent cgroup. Verify its placement
before testing. For S-NSSAI the daemon checks that running core, RAN and UE
group members belong to the partition after provisioning. A failed check
still runs teardown. Declared container dependencies, functional checks and
S-NSSAI require a successful Podman inventory read before each trial.
The inventory deadline is five seconds. Normal image pulls and provisioning
keep their own timeouts.

Review `execution_profile` and each trial's `execution_samples` in
`campaign.json`. The samples bracket a successful trial and report CPU
lists, partition type, pressure text and the initial inventory latency when
applicable. Use the pressure counter difference over the sampled interval.
It includes setup and teardown. These observations cannot establish
continuous isolation, IRQ placement or absence of unrelated work inside
the partition. A failed preflight may have no samples. A missing trial
or missing pair of samples prevents a guarded verdict.
