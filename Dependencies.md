# Dependencies

## Runtime Crates

| Crate | Version | Purpose |
|-------|---------|---------|
| `ratatui` | 0.27 | Terminal UI framework |
| `crossterm` | 0.27 | Cross-platform terminal backend |
| `tokio` | 1 (full) | Async runtime (main loop, channels) |
| `pcap` | 2 | libpcap bindings for packet capture |
| `anyhow` | 1 | Error handling |
| `chrono` | 0.4 | Timestamps |
| `ureq` | 2 | HTTP client (GeoIP, WHOIS, Ollama) |
| `serde_json` | 1 | JSON parsing |
| `nix` | 0.29 (Unix only) | Unix syscalls (hostname, net, ioctl) |

## System Dependencies

- **Rust** 1.70+ toolchain
- **libpcap-dev** (Linux) / Xcode CLI tools (macOS) / Npcap (Windows)
- **Ollama** (optional, for AI insights): `ollama serve` + `ollama pull llama3.2`
