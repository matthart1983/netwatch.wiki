# Display filters

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Display-Filters.md). Development-only behavior is labeled unreleased.

Use `/` on Packets to filter retained packets. Capture continues independently. Examples include `tcp and port 443`, `app:tls`, `sni:example.com` and `decrypted:true`.

See the [filter grammar and examples](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#display-filters) for operators, metadata matching and supported syntax. A missing metadata match may reflect an incomplete or unsupported decode.

BPF capture filters are separate: they limit packets before NetWatch processes them. Set them using the capture controls described in the [Packets key reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#packets).

## Work from a question to a filter

| Question | Display filter | Interpretation |
| --- | --- | --- |
| Which retained TCP packets use HTTPS's usual port? | `tcp and port 443` | Transport/port selection; not proof that the payload is HTTPS. |
| What names were visible in TLS? | `app:tls` then `sni:example.com` | Depends on a captured, supported ClientHello; ECH can hide the real name. |
| What belongs to one retained conversation? | `stream 7` | Uses the selected capture's stream index, not a persistent global ID. |
| What came from this host? | `ip.src == 10.0.0.1` | Source direction only; use the appropriate observed address. |
| Which records were decrypted? | `decrypted:true` | Successful supported decryption, not every encrypted packet. |

Start broad, confirm the traffic is retained, then add one condition at a time.
An empty result can mean the filter is too narrow, metadata was unavailable,
the ring evicted the packets, or the interface never saw them.

## Display filtering versus capture filtering

A display filter narrows the retained packet list; removing it can reveal other
packets that are still retained. A BPF capture filter discards nonmatching traffic
before NetWatch processes it. Removing that filter cannot recover packets never
captured. For example, BPF `tcp port 443` excludes ordinary UDP DNS and QUIC,
which can remove the evidence needed to explain an HTTPS problem.

Use the `b` capture control to configure BPF, with capture stopped. In particular,
NetWatch's `sni:` and `ja4:` display operators are not BPF syntax.

## Display filters

Wireshark-style filter syntax in the Packets tab (`/`):

```
tcp                        # Protocol
192.168.1.42               # IP address (src or dst)
ip.addr == 2001:db8::1     # The same; IPv6 in any spelling
ip.src == 10.0.0.1         # Directional
port 443                   # Port
stream 7                   # Stream index
contains "hello"           # Text search
app:tls                    # L7 protocol
sni:example.com            # TLS/QUIC server name
host:api.github.com        # HTTP host / resolved name
ja4:t13d1516h2_...         # JA4 fingerprint
ech:true                   # Encrypted ClientHello present
decrypted:true             # Only TLS-decrypted records
tcp and port 443           # Combinators (and / or)
!dns                       # Negation
google                     # Bare word → contains "google"
```

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#display-filters)._


## Packets
| Key | Action |
|-----|--------|
| `c` | Start/stop capture |
| `R` | Arm / disarm flight recorder |
| `F` | Freeze incident window |
| `E` | Preview and export the incident bundle |
| `i` | Cycle capture interface |
| `b` | Set BPF capture filter |
| `/` | Display filter |
| `s` | Stream view |
| `w` | Preview and export the shown packets as PCAPNG or PCAP |
| `x` | Toggle expert findings filter |
| `X` | Clear retained packets and bookmarks |
| `m` | Bookmark packet |
| `n`/`N` | Next/prev bookmark |
| `f` | Auto-follow |
| `W` | Whois lookup for selected packet IPs |

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#packets)._
