# Platform Support

## Feature Matrix

| Feature | Linux | macOS | Windows |
|---------|-------|-------|---------|
| Interface stats | `/sys/class/net` | `netstat -ib` | PowerShell / `netstat -e` |
| Interface info | `/sys/class/net` + `ip addr` | `ifconfig` | `ipconfig /all` + `netsh` |
| Connections | `ss -tunap` | `lsof -i -n -P` | `netstat -ano` + `tasklist` |
| Gateway discovery | `ip route` | `netstat -rn` | `route print` |
| DNS discovery | `/etc/resolv.conf` | `/etc/resolv.conf` + `scutil --dns` | `ipconfig /all` |
| Hostname | `gethostname()` | `gethostname()` | `COMPUTERNAME` env |
| Health probes | `ping -c 3 -W 1` | `ping -c 3 -t 1` | `ping -n 3 -w 1000` |
| Packet capture | libpcap | libpcap (BPF) | Npcap |
| Traceroute | `traceroute -n` | `traceroute -n` | `tracert -d` |
| MTU | `/sys/class/net/*/mtu` | `ifconfig` | `netsh interface ipv4 show subinterfaces` |

## Windows-Specific Handling

- **Npcap SDK:** `build.rs` auto-downloads from npcap.com if not found
- **Device name mapping:** `resolve_device_name()` maps friendly names (e.g., "Ethernet") to `\Device\NPF_{GUID}` paths using `pcap::Device::list()`
- **MTU:** Parsed from `netsh interface ipv4 show subinterfaces` into a HashMap
