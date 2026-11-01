# Module reference

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Module-Reference.md). Development-only behavior is labeled unreleased.

Use the [source tree](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src) and [architecture guide](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/ARCHITECTURE.md) for current modules.

- `src/app.rs`: application state and input dispatch.
- `src/collectors/`: measurements, capture and enrichment.
- `src/dpi/`: protocol parsing and decryption.
- `src/diagnose/`: diagnostic evidence, rules and experiments.
- `src/platform/`, `src/sandbox/`, `src/ebpf/`: platform interfaces and policy boundaries.
- `src/ui/`: rendering; `src/config.rs`: configuration.

See [[Build System]] and [[Testing]]. Copied struct definitions and line counts are not maintained here.
