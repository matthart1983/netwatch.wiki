# Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| `Permission denied` on capture | Missing root privileges | Run with `sudo` |
| `BIOCPROMISC: operation not supported` | Interface doesn't support promisc | Automatic fallback — no action needed |
| Health shows `N/A` | ICMP requires root | Run with `sudo` |
| No connections listed | `lsof`/`ss`/`netstat` access restricted | Check permissions |
| Binary not found | Not built | `cargo build --release`, check `./target/release/netwatch` |
| Blank screen | Terminal too small or no 256-color support | Ensure ≥80×24 terminal with color support |
| GeoIP not loading | No internet or rate limited | Results appear after short delay; check connectivity |
| WHOIS not loading | No internet or rate limited | Same as GeoIP |
| AI shows "Ollama unavailable" | Ollama not running | `ollama serve` then `ollama pull llama3.2` |
| AI analysis slow | Local model inference | Depends on hardware; try smaller model |
| Windows: wrong interface | Friendly name not mapped | Set interface manually or check Npcap install |
| Traceroute fails | `traceroute`/`tracert` not found or no privileges | Install traceroute package; run with sudo |
