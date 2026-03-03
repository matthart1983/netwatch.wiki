# Display Filters

## Syntax

Display filters are applied to the in-memory packet list (capture continues unfiltered).

| Filter Type | Syntax | Example |
|------------|--------|---------|
| Protocol | bare word | `tcp`, `dns`, `icmp`, `arp`, `tls` |
| IP address | dotted quad | `192.168.1.42` |
| Directional IP | `ip.src ==` / `ip.dst ==` | `ip.src == 10.0.0.1` |
| Port | `port N` | `port 443` |
| Stream index | `stream N` | `stream 7` |
| Text search | `contains "text"` | `contains "hello"` |
| Negation | `!` or `not` | `!dns`, `not arp` |
| Logical AND | `and` | `tcp and port 443` |
| Logical OR | `or` | `dns or icmp` |
| Bare word search | any other word | `google` (shorthand for `contains "google"`) |

## BPF Capture Filters

Separate from display filters. BPF expressions are applied at the libpcap level before packets reach NetWatch:
- Set while capture is stopped (`b` key)
- Applied via `pcap::Capture::filter()`
- Use standard BPF syntax (`tcp port 80`, `host 10.0.0.1`, etc.)
