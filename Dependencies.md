# Dependencies

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Dependencies.md). Development-only behavior is labeled unreleased.

Read [Cargo.toml](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/Cargo.toml) for declared dependencies/features and minimum Rust version, and [Cargo.lock](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/Cargo.lock) for resolved versions. This page deliberately does not copy version numbers.

libpcap/BPF and Npcap provide native capture; ratatui/crossterm provide the terminal UI. Protocol parsing, decryption and optional kernel integration have their own dependencies and target constraints.

See [build.rs](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/build.rs), [[Build System]] and the [security policy](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/SECURITY.md). Rust memory safety does not remove native-library or unsafe-FFI risk.
