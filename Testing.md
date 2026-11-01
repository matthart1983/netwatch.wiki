# Testing

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Testing.md). Development-only behavior is labeled unreleased.

Follow [CONTRIBUTING](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CONTRIBUTING.md) for formatting, Clippy and ordinary Rust tests. CI configuration is the authority for the platform matrix and required jobs.

[Workflows](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/.github/workflows) separate normal CI, platform checks, fault/health labs, sandbox acceptance, external GeoIP checks, fuzzing and flood/soak runs. Some tests use namespaces, privileges, sockets or live services; do not assume every test is offline or unprivileged.

Test counts are not a coverage guarantee. [Capabilities](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md), [attribution](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/attribution.md) and [performance](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PERFORMANCE.md) distinguish measured results from pending acceptance.

Run `python3 scripts/wiki.py --check` for maintained documentation links and wiki sources. See [wiki maintenance](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki-maintenance.md).

## Testing

Unit tests live inline (`#[cfg(test)] mod tests`); integration and acceptance tests
live under `tests/`. Some suites require namespaces, privileges or live endpoints.
Use the relevant workflow to reproduce those conditions rather than assuming
every test is offline. Before opening a PR:

```bash
cargo test                   # all tests
cargo fmt --check            # formatting
cargo clippy --all-targets   # lints
```

If you add a new tab, add it to the `tab_at_column` tests in `ui/widgets.rs` (update the count assertion and add a reachability test).

If you add a setting, update the `build_rows_count` and `full_roundtrip` tests.

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CONTRIBUTING.md#testing)._


## Running them

```sh
scripts/scale-bench.sh                       # quiet machine; raises the open-file limit
python3 -I tests/soak/flood_soak.py          # about 75 minutes, no root needed
gh workflow run flood-soak.yml --ref <branch>
```

[tests/soak/README.md](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/tests/soak/README.md) describes every scenario and gate.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PERFORMANCE.md#running-them)._


## Reproducible verification

```sh
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
cargo build --examples
unshare --user --map-root-user --net python3 tests/diagnose/fault_lab.py
python3 tests/diagnose/health_lab.py --quick
cargo run --example diagnose_live_check -- /tmp/netwatch-live-new
cargo run --example diagnose_active_live -- /tmp/netwatch-active-new
cargo run --example diagnose_soak -- /tmp/netwatch-soak-new 600
```

Use new scratch directories for live examples. The fault lab requires Linux,
unprivileged user/network namespaces, `ip`, `nsenter`, `tc`, `ethtool` and `ping`.
It changes routes, packet-drop filters and the ephemeral range **only inside its
throwaway namespace**. It also exercises a socket-denying seccomp policy in the isolated probe process.
It exercises working and broken IPv6, expected responses,
redirects, HTTP errors/timeouts, actual dropped-large packets, lower working MTU,
ICMP filtering, endpoint failure, real TCP handshake counters and port pressure.
Integration tests verify distinct samples, missing-data safety, recovery,
recurrence, endpoint scope, old recordings, and full/redacted replay.

The health lab needs `cargo build --example diagnose_lab` first, and a mount
namespace as well: it remounts sysfs, mounts a `resolv.conf` naming 192.0.2.2
in place of the host's, and gives a peer namespace 1.1.1.1, **only inside its throwaway
namespaces**. It then runs `diagnose_lab`, the real `App::tick` once a second,
which refuses to start unless its home, cache, config and state directories are
inside the temp home the lab created. `--smoke` runs 60 seconds healthy and
asserts that the gateway, DNS and internet probes measured the lab's addresses
and that nothing opened.

`--quick` runs the smoke and each scenario in its own namespaces, all at once,
in about six minutes, and writes every open and close time to
`health-lab.json`; `--artifacts DIR` keeps each run's JSON lines and the
episodes it recorded. A scenario stages one fault — a slow, dead or lossy
resolver, total loss or ICMP delay toward the gateway, delay beyond it, or a
healthy 1 ms link — and asserts which rules open within how long, which are
listed under which, which close once it clears, and which must never appear.
A scenario that expects nothing to open also fails if a rule it forbids lost
its input during the fault, since a rule without input cannot open.
The scenarios are rows of data in `health_lab.py`, each window at least twice
what today's rules should take, so a change to a rule's timing changes a row.
`--long` runs the negatives too slow for every change, such as 20 minutes of
1% resolver loss that must never open `dns.failing`. CI runs `--quick` on every
push to `main` and on pull requests that touch Diagnose, the health prober or
the lab, as a `ci.yml` job, so the release guard holds a tag until it passes;
`--long` runs once a week. The faults are netem qdiscs, so `tc` needs
`sch_netem`, `sch_prio` and `cls_u32` available.

The workstation soak records actual observed seconds, stalls, worker count,
resident memory and state size. Its duration is a bounded stability check, not a
long-term false-alert-rate estimate. No ML model is trained by these changes.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#reproducible-verification)._
