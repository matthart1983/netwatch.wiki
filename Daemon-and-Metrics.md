# Daemon and metrics

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Daemon-and-Metrics.md). Development-only behavior is labeled unreleased.

`netwatch daemon` runs collectors without the TUI. Remote ingestion is optional; see the [service setup](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/packaging/README.md) and [command reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#command-line).

Prefer the documented environment-variable API key to a command-line argument visible in process listings. HTTPS is required unless explicitly bypassed; bypassing it sends the key and snapshots in cleartext.

Use the [Prometheus guide](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/observability-export.md) for listener configuration, exposed metrics and scrape setup. Restrict listener exposure to the intended monitoring environment. See [runtime lifecycle](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/runtime-lifecycle.md) for shutdown/durable queue behavior and [[Configuration and Privacy]] for disclosure.
