# Deep Packet Inspection

NetWatch decodes 17 application-layer protocols from live capture — real parsing,
not port-based guesses. Decoders live in `src/dpi/` and run over the reassembled
L7 payload of each flow.

## Protocol decoders

| Protocol | What's extracted |
|----------|------------------|
| **TLS** | Version, SNI, ALPN, ECH presence, JA4 fingerprint (from ClientHello) |
| **QUIC** | Initial-packet detection, SNI from reassembled CRYPTO frames, ECH, JA4Q |
| **HTTP** | Method, host, path, response status |
| **DNS** | Query name, record type (A/AAAA/CNAME/MX/NS/SOA/SRV/TXT/PTR), response code |
| **mDNS** | DNS-format multicast service discovery (UDP 5353) |
| **LLMNR** | Link-local name resolution (UDP 5355; wire-identical to DNS) |
| **SSH** | Client/server identification banner + version |
| **MQTT** | Control packet type; client ID on CONNECT |
| **SNMP** | Version, community string when readable |
| **BitTorrent** | Peer handshake, info hash |
| **FTP** | Control-channel commands |
| **NetBIOS** | Name/datagram/session service type |
| **SSDP** | M-SEARCH / NOTIFY, service type |
| **STUN** | Binding request/response |
| **NTP** | Version/mode |
| **DHCP** | Message type (Discover/Offer/Request/ACK/…) |
| **ICMP / ICMPv6 / ARP** | Human-readable type/code, who-has/is-at |

## Where it surfaces

- **Packets tab** — per-packet protocol label and layer-by-layer detail pane.
- **Display filters** — filter by L7 protocol and extracted metadata:
  `app:tls`, `sni:example.com`, `host:api.github.com`, `ja4:<fp>`, `ech:true`,
  `decrypted:true`. See [[Display Filters]].

## Related deep dives

- [[TLS Decryption]] — reading decrypted TLS 1.3 application data
- [[JA4 Fingerprinting]] — client fingerprints for TLS and QUIC
- [[Stream Reassembly]] — how flows are reassembled before decoding
- [[Packet Capture Engine]] — the capture → decode pipeline
