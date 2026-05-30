# Codebase Statistics

Approximate, as of v0.24.0. Run the commands yourself for exact current numbers —
NetWatch ships fast and these drift.

| Metric | Value |
|--------|-------|
| **Total Rust LOC** | ~34,000 |
| **Source files** | ~70 `.rs` |
| **Largest file** | `collectors/packets/mod.rs` (~3,700 lines) |
| **L7 protocol decoders** | 17 (see [[Deep Packet Inspection]]) |
| **Tabs** | 9 (see [[Tab System]]) |
| **Unit tests** | ~470 |
| **Supported platforms** | macOS, Linux (see [[Platform Support]]) |

## Largest modules

| File | Layer |
|------|-------|
| `collectors/packets/mod.rs` | Data — capture + decode |
| `app.rs` | Core — state, dispatch |
| `ui/connections.rs` | UI |
| `ui/packets.rs` | UI |
| `ui/dashboard.rs` | UI |

## Reproduce

```bash
find src -name '*.rs' | xargs wc -l | tail -1     # total LOC
find src -name '*.rs' | wc -l                      # file count
grep -rc '#\[test\]\|#\[tokio::test\]' src | awk -F: '{s+=$2} END{print s}'
```
