# Project Overview

**NetWatch** is a cross-platform terminal UI (TUI) application for real-time network monitoring and diagnostics. It is published to crates.io as `netwatch-tui` (v0.3.6) and built entirely in Rust using `ratatui` + `crossterm` for rendering, `tokio` for async, and `libpcap` for packet capture.

## Goals

- Real-time visibility into network traffic and bandwidth per interface
- Active connection enumeration with process attribution (PID + name)
- Network configuration discovery (gateway, DNS, hostname)
- Health probing (ICMP ping to gateway/DNS)
- Wireshark-style packet capture with deep protocol inspection
- AI-powered network analysis via local Ollama
- Lightweight, keyboard-driven, cross-platform (Linux, macOS, Windows)

## Non-Goals

- Remote host monitoring or agent-based collection
- Historical data storage or alerting
- Full protocol dissector plugin system

## Repository

- **GitHub:** https://github.com/matthart1983/netwatch
- **Crate:** https://crates.io/crates/netwatch-tui
- **License:** MIT
- **Author:** Matt Hartley
