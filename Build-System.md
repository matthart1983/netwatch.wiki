# Build system

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Build-System.md). Development-only behavior is labeled unreleased.

Use [CONTRIBUTING](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/CONTRIBUTING.md) for build commands and [PACKAGING](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/PACKAGING.md) for release channels. Build as your normal user; configure runtime capture access separately.

[Cargo.toml](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/Cargo.toml) owns the Rust minimum version and features, [Cargo.lock](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/Cargo.lock) pins dependencies, and [build.rs](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/build.rs) owns native build setup. Linux needs libpcap development files. Windows builds need the Npcap SDK; runtime capture separately needs Npcap installed. Windows-host SDK discovery/download and target-specific linker/manifest behavior are distinct.

See [[Dependencies]], [[Permissions]] and [[Testing]].
