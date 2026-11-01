# Doctor

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Doctor.md). Development-only behavior is labeled unreleased.

`netwatch doctor` reports setup without starting normal collectors. `netwatch doctor --json` provides versioned structured output. Static configuration and library availability are not live health verdicts.

`netwatch doctor --check-capture` opts into a bounded capture-open check; `--interface NAME` selects the interface for that check. Its result describes the isolated check, not every future session or complete packet visibility.

See the [doctor guide](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/doctor.md) for reason codes, platform behavior and the distinction between static, checked and session-observed capabilities. Continue with [[Troubleshooting]] or [[Permissions]].
