# Testing

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Testing.md). Development-only behavior is labeled unreleased.

Follow [CONTRIBUTING](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/CONTRIBUTING.md) for formatting, Clippy and ordinary Rust tests. CI configuration is the authority for the platform matrix and required jobs.

[Workflows](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/.github/workflows) separate normal CI, platform checks, fault/health labs, sandbox acceptance, external GeoIP checks, fuzzing and flood/soak runs. Some tests use namespaces, privileges, sockets or live services; do not assume every test is offline or unprivileged.

Test counts are not a coverage guarantee. [Capabilities](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/CAPABILITIES.md), [attribution](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/attribution.md) and [performance](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/PERFORMANCE.md) distinguish measured results from pending acceptance.

Run `python3 scripts/wiki.py --check` for maintained documentation links and wiki sources. See [wiki maintenance](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki-maintenance.md).
