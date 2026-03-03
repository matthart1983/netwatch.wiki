# Testing

## Test Coverage

The codebase includes **127+ unit tests** across collector modules:

| Module | Test Count | Key Tests |
|--------|-----------|-----------|
| `collectors/packets.rs` | 30+ | MAC formatting, IPv6 formatting, TCP flags, port labels, ICMP types, expert classification, PCAP timestamps, DNS name parsing, ARP parsing |
| `collectors/connections.rs` | 10 | Timeline tracking, connection state changes, eviction, deduplication |
| `collectors/health.rs` | 12 | Ping output parsing (Linux/macOS/Windows formats), RTT extraction, edge cases |
| `collectors/insights.rs` | 8 | Snapshot building, protocol counting, top talkers, DNS query extraction, expert error/warning collection, prompt generation |
| `collectors/traceroute.rs` | 2 | Traceroute output parsing, partial star handling |
| `collectors/geo.rs` | 14 | Private IP detection (RFC1918, loopback, link-local, ULA, multicast, IPv6) |

## Running Tests

```bash
cargo test
```

Tests do not require network access or elevated privileges — they test parsing and data transformation logic using crafted input data.
