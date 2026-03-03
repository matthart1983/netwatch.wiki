# NetWatch Wiki

> **Real-time network diagnostics in your terminal — like htop for your network.**

Welcome to the NetWatch wiki! This documentation covers the full architecture, module reference, and usage guide for [NetWatch](https://github.com/matthart1983/netwatch) v0.3.6.

---

## Pages

| Page | Description |
|------|-------------|
| [[Project Overview]] | Goals, non-goals, and repository info |
| [[Architecture]] | Three-layer design, key decisions, data flow |
| [[Module Reference]] | Detailed docs for all 24 source files |
| [[Tab System]] | The 8 UI tabs and how they work |
| [[Packet Capture Engine]] | libpcap integration, protocol decoding pipeline |
| [[Stream Reassembly]] | TCP/UDP stream tracking and Follow Stream |
| [[Display Filters]] | Wireshark-style display and BPF capture filters |
| [[Expert Info and Coloring]] | Severity classification and visual indicators |
| [[Network Intelligence]] | GeoIP, WHOIS/RDAP, and reverse DNS |
| [[Traceroute]] | Built-in hop-by-hop traceroute system |
| [[AI Insights]] | Ollama integration for AI-powered analysis |
| [[Platform Support]] | Linux, macOS, and Windows feature matrix |
| [[Build System]] | Cargo, build.rs, and Nix flake |
| [[Dependencies]] | Crate and system dependencies |
| [[Keyboard Controls]] | Complete keybinding reference |
| [[Permissions]] | Privilege model and graceful degradation |
| [[Testing]] | Unit test coverage and running tests |
| [[Codebase Statistics]] | Lines of code, file sizes, metrics |
| [[Troubleshooting]] | Common problems and solutions |

---

## Quick Start

```bash
# Install from crates.io
cargo install netwatch-tui

# Or build from source
git clone https://github.com/matthart1983/netwatch.git
cd netwatch
cargo build --release

# Run (basic mode)
netwatch

# Run (full mode — packet capture + health probes)
sudo netwatch
```

---

*NetWatch v0.3.6 • [GitHub](https://github.com/matthart1983/netwatch) • MIT License*
