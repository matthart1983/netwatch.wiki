# Packet Capture Engine

## Lifecycle

1. User presses `c` on the Packets tab → capture starts on the selected interface.
2. Opens the pcap device (promiscuous mode, buffered, short read timeout).
3. Optionally applies a BPF capture filter (see [[Display Filters]]).
4. A dedicated capture thread loops on `next_packet()`.
5. Each packet is decoded through the protocol stack and fed into stream tracking.
6. Decoded packets are stored in a bounded in-memory buffer for the UI.
7. Pressing `c` again signals the thread to stop; capture ends.

## Decode pipeline

```
Raw frame → Ethernet (or raw IP)
  ├─ ARP
  ├─ IPv4 / IPv6
  │   ├─ TCP ──┐
  │   ├─ UDP ──┤→ stream reassembly → L7 classification (src/dpi/)
  │   └─ ICMP/ICMPv6
  │
  └─ L7 decoders: TLS · QUIC · HTTP · DNS · mDNS · LLMNR · SSH · MQTT ·
                  SNMP · BitTorrent · FTP · NetBIOS · SSDP · STUN · NTP · DHCP
                       ↓
        SNI / ALPN / ECH · JA4 / JA4Q · HTTP host+path · DNS qname ·
        TLS 1.3 decryption (SSLKEYLOGFILE) · handshake timing · expert info
```

L7 classification runs over reassembled flow payloads, so multi-packet handshakes
(e.g. QUIC CRYPTO frames) are decoded correctly. See [[Deep Packet Inspection]],
[[Stream Reassembly]], [[TLS Decryption]], and [[JA4 Fingerprinting]].

## What each packet carries

Protocol label, src/dst IP:port, timestamp, TCP flags/sequence, stream index,
extracted L7 metadata, expert-info severity, and (for cooperating TLS 1.3 flows)
decrypted application data.

## PCAP Export

`w` writes a standard pcap file (Ethernet link type, microsecond timestamps, raw
bytes). When a display filter is active, only matching packets are exported. The
Flight Recorder writes the same format into incident bundles as `packets.pcap`.
