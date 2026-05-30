# NetWatch Wiki

> **Network forensics that fits in your terminal.** Wireshark's depth, `htop`'s speed, pure Rust, zero config.

Documentation for [NetWatch](https://github.com/matthart1983/netwatch) **v0.24.0**.

NetWatch is a real-time network diagnostics TUI: a live dashboard, deep packet
inspection with TLS 1.3 decryption and JA4 fingerprinting, kernel-level process
attribution, built-in threat detection, and a Flight Recorder — in one zero-config
binary. This wiki covers the user-facing deep dives and current architecture.
For contributor-facing architecture/maintenance notes, see
[`WIKI.md`](https://github.com/matthart1983/netwatch/blob/main/WIKI.md) in the repo.

---

## Pages

### Forensics & DPI
| Page | Description |
|------|-------------|
| [[Deep Packet Inspection]] | The 17 L7 protocol decoders and what each extracts |
| [[TLS Decryption]] | Decrypting TLS 1.3 via `SSLKEYLOGFILE` |
| [[JA4 Fingerprinting]] | JA4 / JA4Q client fingerprints and threat hunting |
| [[Packet Capture Engine]] | libpcap integration and the decode pipeline |
| [[Stream Reassembly]] | TCP/UDP stream tracking and Follow Stream |
| [[Display Filters]] | Wireshark-style display and BPF capture filters |
| [[Network Intelligence]] | Threat detection + GeoIP/WHOIS/reverse-DNS enrichment |

### System & platform
| Page | Description |
|------|-------------|
| [[eBPF Process Attribution]] | Kernel kprobe attribution and graceful fallback |
| [[Sandbox]] | The Landlock filesystem + capability sandbox (Linux) |
| [[Platform Support]] | macOS + Linux feature matrix |
| [[Permissions]] | Privilege model, `setcap`, graceful degradation |
| [[Traceroute]] | Built-in hop-by-hop traceroute |
| [[AI Insights]] | Opt-in Ollama integration for AI-powered analysis |

### Reference
| Page | Description |
|------|-------------|
| [[Project Overview]] | Goals, non-goals, repository info |
| [[Architecture]] | Layered design, collectors, data flow |
| [[Module Reference]] | Source-tree map |
| [[Tab System]] | The 9 UI tabs |
| [[Keyboard Controls]] | Complete keybinding reference |
| [[Build System]] | Cargo, build.rs, Nix flake |
| [[Dependencies]] | Crate and system dependencies |
| [[Testing]] | Test coverage and running tests |
| [[Troubleshooting]] | Common problems and solutions |

---

## Quick Start

```bash
# Install from crates.io
cargo install netwatch-tui

# Run — full mode (capture + health probes) needs elevated privileges
sudo netwatch

# Linux: grant capabilities once, then run as your normal user
sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' "$(which netwatch)"
netwatch
```

---

*NetWatch v0.24.0 • [GitHub](https://github.com/matthart1983/netwatch) • MIT License*
