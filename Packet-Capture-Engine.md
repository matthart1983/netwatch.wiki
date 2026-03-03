# Packet Capture Engine

## Lifecycle

1. User presses `c` on the Packets tab → `PacketCollector::start_capture(interface, bpf_filter)`
2. Opens pcap device: promiscuous mode, 1MB buffer, 1ms read timeout
3. Optionally applies BPF filter string
4. Spawns capture thread that loops on `cap.next_packet()`
5. Each packet is decoded through the full protocol stack
6. Decoded `CapturedPacket` is sent via `mpsc::Sender` to the collector
7. Collector stores in `Arc<RwLock<Vec<CapturedPacket>>>` (max 5000)
8. User presses `c` again → sets `AtomicBool` stop flag, capture thread exits

## Protocol Decoding Pipeline

```
Raw frame → Ethernet (or raw IP) →
  ├─ ARP → parse_arp()
  ├─ IPv4 → parse_ipv4_header()
  │   ├─ TCP → parse_tcp(), tcp_flags()
  │   │   ├─ DNS (port 53) → parse_dns()
  │   │   ├─ TLS (port 443) → parse_tls()
  │   │   ├─ HTTP (port 80) → parse_http()
  │   │   └─ Payload text extraction
  │   ├─ UDP → parse_udp()
  │   │   ├─ DNS (port 53) → parse_dns()
  │   │   ├─ DHCP (port 67/68) → parse_dhcp()
  │   │   ├─ NTP (port 123) → parse_ntp()
  │   │   ├─ mDNS (port 5353) → parse_dns()
  │   │   └─ Other
  │   └─ ICMP → icmp_type_name()
  └─ IPv6 → parse_ipv6_header()
      ├─ TCP/UDP → (same as IPv4)
      └─ ICMPv6 → icmpv6_type_name()
```

## Protocol Decode Functions

| Function | Protocol | Key Outputs |
|----------|----------|-------------|
| `parse_arp(data, details)` | ARP | "Who has X? Tell Y" / "X is at MAC" |
| `parse_dns(data, protocol)` | DNS | Query/Response, domain, record type, response code |
| `parse_tls(data, details)` | TLS | Handshake type, version, SNI hostname |
| `parse_http(data, protocol)` | HTTP | Request line or response status |
| `parse_dhcp(data, details)` | DHCP | Message type from options |
| `parse_ntp(data, details)` | NTP | Version and mode |
| `icmp_type_name(type, code)` | ICMP | Human-readable type/code string |
| `icmpv6_type_name(type)` | ICMPv6 | Human-readable type string |
| `tcp_flags(flags)` | TCP | Comma-separated flag names |
| `port_label(port)` | — | Well-known service name |
| `format_mac(bytes)` | Ethernet | Colon-separated MAC address |

## Decoded Protocols

- **DNS** — Transaction ID, flags, query/response, domain name, record type (A/AAAA/CNAME/MX/NS/SOA/SRV/TXT/PTR), response code
- **TLS** — Content type, handshake type (Client Hello/Server Hello), TLS version, SNI hostname
- **HTTP** — Request line (method + path) and response status line
- **ICMP** — 15+ type/code combinations with human-readable names
- **ICMPv6** — Echo, Neighbor Solicitation/Advertisement, Router Solicitation/Advertisement
- **ARP** — Request/Reply with MAC formatting
- **DHCP** — Message type (Discover/Offer/Request/ACK/NAK/Release/Inform)
- **NTP** — Version and mode (Client/Server/Broadcast/Symmetric)

## PCAP Export

`export_pcap()` writes a standard pcap file:
- **Global header:** Magic number `0xa1b2c3d4`, version 2.4, max packet length 65535, link type Ethernet
- **Per-packet:** Timestamp (sec + usec), captured length, original length, raw bytes
- Respects optional display filter — only matching packets are exported
