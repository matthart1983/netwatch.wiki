# Expert Info and Coloring

## Severity Classification

`classify_expert()` in `packets.rs` assigns severity based on protocol and flags:

| Condition | Severity | Color |
|-----------|----------|-------|
| TCP RST flag | Error | Red |
| DNS NXDOMAIN / SERVFAIL / Refused | Error | Red |
| ICMP Unreachable / Time Exceeded | Warn | Yellow |
| DNS Format Error | Warn | Yellow |
| TCP Zero Window | Warn | Yellow |
| HTTP 4xx/5xx responses | Warn | Yellow |
| TCP FIN flag | Note | Blue |
| DNS Response | Note | Blue |
| TLS Server Hello | Note | Blue |
| TCP SYN (initiating) | Chat | Gray |
| DNS Query | Chat | Gray |
| TLS Client Hello | Chat | Gray |
| ARP | Chat | Gray |

## Visual Indicators

- Packet list rows are color-coded by severity
- Expert dot prefix in the Info column
- Protocol name is colored by type (DNS=yellow, TLS=magenta, HTTP=green, etc.)
