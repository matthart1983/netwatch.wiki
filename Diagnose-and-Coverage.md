# Diagnose and coverage

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Diagnose-and-Coverage.md). Development-only behavior is labeled unreleased.

Open Diagnose with `9` in the full view. Findings use measurements, baselines and rule evidence; optional AI commentary is separate.

A rule can be unmeasured, learning or stale. No findings does not prove health. [Rule coverage](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/diagnostic-coverage.md) distinguishes contracted and beta rules; default CLI outcomes do not treat every beta rule as authoritative.

Use the [Diagnose guide](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md) for bounded CLI runs, coverage, explicit experiments, episodes and sharing. Experiments send traffic and can include an upload test; read [[Configuration and Privacy]] before starting them.

## Developer targets

Add targets to netwatch's `config.toml`; reload with **r** in TUI coverage or restart:

```toml
diagnose_record_episodes = true

[[diagnose_targets]]
name = "staging api"
host = "api.staging.example.internal"
port = 443
path = "/healthz"
expect_status = 200
interval_secs = 60
```

`tls` defaults to true on port 443. For a plain TCP service, set `http = false`
and set `tls = false` if appropriate. Without `expect_status`, HTTP 4xx and 5xx
responses are errors; an explicit expected status takes precedence.

The desktop's **targets** control shows DNS, TCP, TLS and HTTP stages, timings,
and context. A missing or stale result says it is waiting for a fresh probe.
Probes use the host's network and direct connections. Process proxy environment,
GNOME proxy mode, VPN interfaces and container bridges are context; the probe
is not run inside another application's environment or a container. GNOME PAC
mode does not establish that a particular target needs a proxy.

TLS uses bundled public WebPKI trust roots, not an application's private trust
store. Local NTP clock error comes from synchronised `chronyc -n tracking` when
available; absent context stays unmeasured. An HTTP Date header does not provide
clock-skew evidence. See the [chrony tracking documentation](https://chrony-project.org/doc/4.8/chronyc.html#tracking).

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#developer-targets)._


## One bounded diagnosis

```sh
netwatch diagnose run --budget 30s
netwatch diagnose run --target api --budget 2m --format json
```

Runs for the budget, then reports what it found and exits. Exit statuses are
part of the interface:

| Exit | Meaning |
| --- | --- |
| 0 | completed, no issue — the rules that could be evaluated did not fire |
| 1 | completed, at least one open issue |
| 2 | incomplete — no usable observation arrived inside the budget |
| 3 | bad arguments, or the session could not start |

An issue from a beta rule (one whose contract is not yet reviewed; see
[diagnostic-coverage.md](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/diagnostic-coverage.md#not-yet-contracted)) is reported, tagged
`beta`, but sets exit 1 only with `--include-beta`.

Exit 0 and exit 2 are deliberately different. A run that gathered nothing has
established nothing, and a script that treats silence as health will report a
dead link as a healthy one. Without `--target`, a measured gateway, a measured
resolver or a completed target probe counts as evidence. A gateway probe that
could send nothing, because ICMP is blocked and the gateway answers no TCP port,
does not. With `--target`, only that target's own probes count: another target
completing says nothing about this one.

Only an issue sets exit 1. An observation, such as a symmetric NAT or a route
change that added 20 ms or less, is reported but says nothing is wrong, so a
host whose only finding is an observation exits 0. Text output lists
observations under their own heading, after the issues.

With `--target`, the run reports the findings about that target, the findings
that explain one of them, such as a gateway failure that hides the target's
own, and the host, interface and resolver issues that could lie on the
target's route. An issue that names an interface or resolver the target's
lookup did not use is left out, and so is a resolver issue when the target is
an address. A target on a loopback address keeps only an issue that hides one
of its own findings. Nothing lies on a target's route until a probe of it
arrives, so a target that is disabled, or not probed inside the budget, exits
with status 2 whatever else is open. A failure of the service itself, such as
a refused port, an HTTP 503 or a name that does not exist, is reported as a
medium issue and exits 1. The Diagnose tab lists it as an info observation
marked "service, not network", because the network is not at fault; the run
was asked whether the target works.

Budgets accept `30s`, `2m` or a bare number of seconds, between 5s and 10m.
JSON output carries the ruleset size, the sampling window, the coverage object
and the findings, so a support engineer can see what was evaluated rather than
inferring it from an empty list. It is `"schema": 2`: `issues` holds issues
only, `observations` holds the rest, and each finding carries a `kind` of
`issue` or `observation`. Each check carries a `state` of `passed`, `failed`
or `not_run`, and a `why_not` when it did not run. Schema 1 listed
observations under `issues` and wrote `passed` (`true`, `false` or `null`) on
each check; recordings that carry `passed` still load.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#one-bounded-diagnosis)._


## Diagnose coverage in terminal Netwatch

Press **9**, then **c** to inspect every check. Use **↑/↓** to select a row.
The detail shows its input source, source completion age, reason and next action.
Press **t** on a path, target, NAT or local-bufferbloat row to request a measurement.
Paths trace `1.1.1.1`; run twice for a comparison. Target rows use
`[[diagnose_targets]]` from config.toml. STUN uses Google and Cloudflare.
The manual load test uploads up to 25 MB to `speed.cloudflare.com` and can slow
other traffic. It requires no open incident. Its result expires after 30 minutes.

For a bounded live audit:

```sh
cargo run --release -- diagnose coverage
cargo run --release -- diagnose coverage --json --seconds 30 > coverage.json
```

The command samples for 10 seconds by default (1–30 seconds allowed), reads
existing network baselines without updating them, and reports incomplete or
still-running inputs honestly. It does not reproduce a previous TUI session.
The JSON is a local audit containing interface and configuration/error details;
use the incident redaction/export workflow when sharing incident recordings.

Ready, learning, not configured, no subjects, not applicable, awaiting test,
permission denied, collector failed, stale and not implemented are separate
states. A successful TCP dump with no established connections is **no subjects**.
TCP scope is this network namespace. Retransmission checks need a full minute
of counter observations; lifetime totals and absent fields are not a rate.

Linux Wi-Fi signal collection falls back to `iw dev <interface> link` when the
legacy `/proc/net/wireless` reading is absent. The fallback has a 500 ms deadline.
Wireless saturation remains unsupported: PHY bitrate does not measure usable
capacity. Invalid or duplicate target configurations are explained in coverage;
changed target configurations cannot reuse old probe results.

All 30 catalogued rules now have implementations. Ready inputs still depend on
capabilities, configuration and completed measurements; implemented does not mean
every check applies to this network.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#diagnose-coverage-in-terminal-netwatch)._


## History and sharing

**Incident history** lists the latest 100 saved incidents, including their
issue timelines, evidence, tests, actions, verification and labels. An active
incident appears after the recorder finishes it, including its post-roll.
Reopen history to refresh the list. Saved incidents can be labelled after the
original engine session has ended.

**Export incidents…** previews the last seven days of saved recordings. It
shows included episodes, replaced/removed field counts and skipped files before
**Save pseudonymised bundle** writes the file. No upload occurs. The existing
report export is a separate local report containing local detail.

Episode exports replace addresses and target identities with keyed tokens,
hash routing domains and remove free-text notes, diagnostic details, remediation
text, process names and artifact paths. Local recordings retain their original
detail. Bundles are written atomically with owner-only file permissions on Unix.
The per-install key stays on the device; exports are pseudonymised, not anonymous.

CLI equivalents:

```sh
netwatch diagnose episodes
netwatch diagnose replay /path/to/episode.json.gz
netwatch diagnose export --since 7d --dry-run
netwatch diagnose export --since 7d --out /path/to/bundle.json.gz
```

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#history-and-sharing)._
