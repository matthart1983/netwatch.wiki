# Permissions

NetWatch operates in two privilege levels:

| Feature | Without `sudo` | With `sudo` |
|---------|---------------|-------------|
| Interface stats & rates | ✅ | ✅ |
| Active connections | ✅ | ✅ |
| Network configuration | ✅ | ✅ |
| GeoIP & WHOIS | ✅ | ✅ |
| AI insights | ✅ (if Ollama running) | ✅ |
| Health probes (ICMP) | ❌ Shows "N/A" | ✅ |
| Packet capture | ❌ "Permission denied" | ✅ |
| Traceroute | ❌ May fail | ✅ |

The application degrades gracefully — restricted features display clear messages rather than crashing.

## macOS BPF Access

Packet capture requires `/dev/bpf*` access:
1. `sudo netwatch` (recommended)
2. `sudo chmod 644 /dev/bpf*` (persistent until reboot, allows any user to capture)
