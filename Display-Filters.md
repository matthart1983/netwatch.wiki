# Display Filters

## Syntax

Display filters are applied to the in-memory packet list in the Packets tab (`/`);
capture continues unfiltered.

| Filter Type | Syntax | Example |
|------------|--------|---------|
| Protocol | bare word | `tcp`, `dns`, `icmp`, `arp`, `tls` |
| IP address | dotted quad | `192.168.1.42` |
| Directional IP | `ip.src ==` / `ip.dst ==` | `ip.src == 10.0.0.1` |
| Port | `port N` | `port 443` |
| Stream index | `stream N` | `stream 7` |
| Text search | `contains "text"` | `contains "hello"` |
| L7 protocol | `app:<proto>` | `app:tls`, `app:quic`, `app:ssh` |
| TLS/QUIC server name | `sni:<name>` | `sni:example.com` |
| HTTP host / resolved name | `host:<name>` | `host:api.github.com` |
| JA4 fingerprint | `ja4:<fp>` | `ja4:t13d1516h2_...` |
| Encrypted ClientHello | `ech:<bool>` | `ech:true` |
| TLS-decrypted records | `decrypted:<bool>` | `decrypted:true` |
| Negation | `!` or `not` | `!dns`, `not arp` |
| Logical AND | `and` | `tcp and port 443` |
| Logical OR | `or` | `dns or icmp` |
| Bare word search | any other word | `google` (shorthand for `contains "google"`) |

The metadata filters (`app:`, `sni:`, `host:`, `ja4:`, `ech:`, `decrypted:`) match
against values extracted by [[Deep Packet Inspection]].

## BPF Capture Filters

Separate from display filters. BPF expressions are applied at the libpcap level
before packets reach NetWatch:
- Set while capture is stopped (`b` key)
- Applied via `pcap::Capture::filter()`
- Use standard BPF syntax (`tcp port 80`, `host 10.0.0.1`, etc.)
