# Stream Reassembly

TCP/UDP stream tracking enables "Follow TCP Stream" functionality similar to Wireshark.

## Stream Identification

A stream is identified by a canonical 4-tuple: `(protocol, addr_a, addr_b)` where `addr_a ≤ addr_b` (lexicographic ordering ensures bidirectional matching).

## Data Model

```rust
StreamKey { protocol: Tcp|Udp, addr_a: (ip, port), addr_b: (ip, port) }
StreamSegment { packet_id, timestamp, direction: AtoB|BtoA, payload: Vec<u8> }
Stream { index, key, segments, total_bytes_a_to_b, total_bytes_b_to_a,
         packet_count, initiator, total_payload_bytes, handshake }
```

## StreamTracker

- `HashMap<StreamKey, u32>` — Maps 4-tuples to stream indices
- `Vec<Stream>` — All tracked streams, indexed by stream index
- `next_index: u32` — Auto-incrementing counter

**Memory bounds:**
- Max `MAX_STREAM_SEGMENTS` (10,000) segments per stream
- Max `MAX_STREAM_BYTES` (2 MB) payload per stream
- Oldest segments dropped when exceeded

## TCP Handshake Timing

The `TcpHandshake` struct records nanosecond timestamps for SYN, SYN-ACK, and ACK packets:
- `syn_to_syn_ack_ms()` — Network latency
- `syn_ack_to_ack_ms()` — Client processing time
- `total_ms()` — Total handshake duration

## Stream View UI

Press `s` on a selected packet to open the stream view overlay:
- **Text mode:** UTF-8 payload with direction arrows (`→` / `←`), non-printable bytes shown as `·`
- **Hex mode:** Side-by-side hex dump + ASCII
- **Direction filter:** Show both / A→B only / B→A only
- **Navigation:** Scroll with ↑↓, toggle hex with `h`, close with Esc
