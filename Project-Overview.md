# Project Overview

**NetWatch** is a terminal UI (TUI) for real-time network diagnostics and forensics.
It is published to crates.io as `netwatch-tui` (**v0.24.0**) and built entirely in
Rust — `ratatui` + `crossterm` for rendering, `tokio` for async, libpcap for
capture, and [`netwatch-sdk`](https://github.com/matthart1983/netwatch-sdk) for the
Linux eBPF path.

## Goals

- Real-time visibility into traffic and bandwidth per interface
- Active connection enumeration with kernel-level process attribution
- Deep packet inspection: 17 L7 decoders, TLS 1.3 decryption, JA4 fingerprinting
- Built-in threat detection (port scan, beaconing, DNS tunneling)
- Flight Recorder: rolling capture + portable incident bundles
- Health probing, topology + traceroute, GeoIP/WHOIS enrichment
- Self-sandboxing on Linux (Landlock) for safe capture on production hosts
- Optional AI analysis via local/cloud Ollama
- Lightweight, keyboard-driven, zero-config

## Non-Goals

- Remote/agent-based fleet monitoring (that's [NetWatch Cloud](https://www.netwatchlabs.com), a separate project)
- Long-term historical data storage
- A full protocol-dissector plugin system

## Platforms

Supported: **macOS** and **Linux**. See [[Platform Support]].

## Repository

- **GitHub:** https://github.com/matthart1983/netwatch
- **Crate:** https://crates.io/crates/netwatch-tui
- **License:** MIT
- **Author:** Matt Hartley
