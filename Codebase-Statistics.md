# Codebase measurements

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Codebase-Statistics.md). Development-only behavior is labeled unreleased.

The old v0.24.0 counts are retired. Counts vary by revision, generated code and test discovery method and do not establish quality or supported behavior.

For a checkout, `git ls-files '*.rs'` lists tracked Rust files. Use Cargo's test discovery for the relevant package, features and target rather than counting `#[test]` strings.

See [[Testing]], [[Module Reference]] and [[Platform Support]] for maintained guidance.

## Record the revision first

```sh
git rev-parse HEAD
git status --short
git ls-files '*.rs'
```

A dirty checkout can differ from the recorded commit. Include the package, target
and feature selection with test/build measurements. For discovered tests:

```sh
cargo test --locked -- --list
```

This builds test targets and may download dependencies; it is not a lightweight
source-text count. It lists tests for the selected build configuration and does
not prove that ignored, privileged or live-service tests were executed.

## Measure the property you need

| Question | Useful evidence | Misleading substitute |
| --- | --- | --- |
| Is this platform usable? | Platform CI and explicit runtime acceptance. | Number of conditional-compilation branches. |
| Does capture keep up? | Offered/decoded rates, drops, hardware and workload. | Source-file count. |
| Is a parser covered? | Supported and malformed-input fixtures, fuzzing results and known gaps. | Total test count. |
| How much memory is retained? | Buffer budgets and measured RSS under a stated workload. | Lines of Rust. |

The performance page contains reproducible workload commands and measured scope.
Source size is useful for navigation and maintenance planning; it is not an
adoption, correctness or security metric.

## Memory ceiling

netwatch stays under **512 MiB of resident memory** in a soak with default budgets and the flight recorder disarmed, with or without the Country and ASN GeoIP databases. The soak fails if either the driver or the daemon passes it.

| Peak (VmHWM), MiB | Reference machine | GitHub runner |
| --- | ---: | ---: |
| Six views drawing, flood running | 393.6 | 387.4 |
| `netwatch daemon`, flood running | 410.4 | 398.9 |

The ceiling doesn't cover an armed flight recorder or a City database (127 MiB). The largest parts are the stream tracker, whose budget is an eighth of the host's memory up to 256 MiB, and the packet ring, at 32 MiB. Both soaks held to those budgets on every sample.

Cycle 2 peaked 15.5 MiB above cycle 1 on the reference machine and 15.9 MiB above it on the runner. That is inside the 16 MiB the soak allows, but only just, and these runs can't tell a slow leak from run-to-run variation. Five-minute smokes have gone the other way (cycle 2 peaked 11 MiB lower on a runner). A longer soak would settle it.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PERFORMANCE.md#memory-ceiling)._
