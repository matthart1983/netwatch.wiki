# Build System

## Cargo.toml

```toml
[package]
name = "netwatch-tui"
version = "0.24.0"
edition = "2021"
```

Dual target: library (`src/lib.rs`) + binary (`src/main.rs`).

## build.rs

Windows-only build script that:
1. Checks `LIBPCAP_LIBDIR` env var
2. Checks `NPCAP_SDK` env var
3. Searches common install paths (`C:\Npcap SDK\Lib\x64`, etc.)
4. Auto-downloads Npcap SDK from `npcap.com` via PowerShell
5. Extracts zip and sets `rustc-link-search`

## Nix Flake

`flake.nix` provides a reproducible development environment:
- Inputs: nixpkgs-unstable, flake-utils
- Package: `callPackage ./package.nix {}` (uses `rustPlatform.buildRustPackage`)
- Dev shell: cargo, rustc, rust-analyzer, clippy, rustfmt
- Build inputs: pkg-config, libpcap
