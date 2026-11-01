# Deep packet inspection

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Deep-Packet-Inspection.md). Development-only behavior is labeled unreleased.

NetWatch parses application metadata where the captured bytes and protocol implementation allow it. Classifiers, lower-layer parsers, decryption and HTTP/3 decoding are different capabilities; adding their names together produces a misleading protocol count.

The [protocol table](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#protocol-decoders) is the maintained support list. DNS-over-TCP is not classified; DoT/DoH surface at the TLS layer. Encrypted application data needs supported session secrets; ECH can hide the real destination name.

See [[Stream Reassembly]], [[TLS Decryption]], [[JA4 Fingerprinting]] and [[Display Filters]]. Partial capture can mean partial metadata, not proof that the protocol or destination is absent.

## Protocol decoders

| Layer | Decoded |
|-------|---------|
| **TLS** | Version, SNI, ALPN, **ECH** flag, **JA4** fingerprint |
| **QUIC** | Initial detection, SNI from reassembled CRYPTO frames, ECH, **JA4Q**, HTTP/3 |
| **HTTP** | Method, host, path, status code |
| **DNS / mDNS / LLMNR** | Query name, record type, response code, reverse-DNS cache (UDP only — DNS-over-TCP isn't classified; DoT/DoH surface at the TLS layer) |
| **SSH** | Client/server banner + version |
| **Others** | MQTT, SNMP, BitTorrent, FTP, NetBIOS, SSDP, STUN, NTP, DHCP, ICMP, ARP |

Cleartext L7 classifiers (in `src/dpi/`): TLS, QUIC, HTTP, DNS, SSH, MQTT, SNMP, BitTorrent,
FTP, NetBIOS, SSDP, STUN, NTP, DHCP, LLMNR — 15 in total. HTTP/3 decoding over decrypted QUIC is
a reassembly/decode utility, not a separate classifier; ICMP/ARP are handled at the parse layer.
Classifiers run over **per-flow stream tracking** (byte accumulation + TCP sequence-anomaly
detection — not full out-of-order resequencing; cross-segment TLS records aren't reassembled),
with handshake timing, a hex/text payload viewer, packet bookmarks, BPF capture filters, and
[PCAPNG and PCAP export](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#capture-export).

**Unreleased, after v0.39.0:** contiguous TCP segments can supply a split TLS
ClientHello record. Gaps, out-of-order segments and ClientHello messages split
across TLS records remain unsupported. v0.39.0 users must not assume this fix
is present; see the [changelog](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CHANGELOG.md).

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#protocol-decoders)._


## TLS 1.3 / 1.2 decryption

NetWatch can decrypt TLS 1.3 **and TLS 1.2** application data (plus QUIC 1-RTT) when a
**cooperating client** exports its session secrets — the same `SSLKEYLOGFILE` mechanism
Wireshark uses. Use it to debug traffic you are authorized to inspect. Decryption
requires usable secrets and a supported, sufficiently complete capture; the origin
of the traffic alone does not determine whether it can be decrypted.

```bash
# 1. Point netwatch at a keylog file: set `tls_keylog_path` in your config
#    (see Configuration). Empty by default — nothing is decrypted until you set it.

# 2. Create a private directory and keylog file (keep this shell open):
keylog_dir=$(mktemp -d)
chmod 700 "$keylog_dir"
(umask 077; touch "$keylog_dir/keys.log")
# Set tls_keylog_path to this exact file, then restart netwatch and start capture.
# Launch a client whose TLS backend supports SSLKEYLOGFILE with the SAME path:
SSLKEYLOGFILE="$keylog_dir/keys.log" curl https://example.com
# When finished, stop the client and netwatch before deleting the keylog:
# rm -r -- "$keylog_dir"

# 3. In the Packets tab, decrypted records render inline. Filter with:
#    decrypted:true
```

Supported cipher suites — **TLS 1.3:** `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`,
`TLS_CHACHA20_POLY1305_SHA256`. **TLS 1.2** (AEAD only, via `CLIENT_RANDOM` keylog lines):
the AES-128/256-GCM and ChaCha20-Poly1305 ECDHE suites; legacy CBC (mac-then-encrypt) suites
are out of scope. NetWatch decrypts application data after the handshake completes, and handles
TLS 1.3 KeyUpdate / post-handshake re-keying. A keylog miss never breaks capture — the record
just stays opaque.

> The ClientHello must be captured **live** — a connection whose handshake predates capture
> is permanently undecryptable. Start capture first, then make the request.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#tls-13--12-decryption)._
