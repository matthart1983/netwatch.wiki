# Architecture

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Architecture.md). Development-only behavior is labeled unreleased.

The TUI coordinates collectors and UI state; daemon mode runs collectors without rendering. Capture and other workers can continue independently of UI-driven updates.

Read the [architecture guide](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/ARCHITECTURE.md), [runtime lifecycle](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/runtime-lifecycle.md) and [recovery store](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/recovery-store.md). Sessions can persist baselines, uptime and recovery evidence as well as preferences and exports. They are not wholly ephemeral.

[[Sandbox]] describes the security boundary; [[Configuration and Privacy]] covers outbound behavior.
