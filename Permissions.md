# Permissions

NetWatch operates in two privilege levels and degrades gracefully — restricted
features display clear messages rather than crashing.

| Feature | Without elevation | With elevation |
|---------|-------------------|----------------|
| Interface stats & rates | ✅ | ✅ |
| Active connections | ✅ | ✅ |
| Network configuration | ✅ | ✅ |
| GeoIP & WHOIS | ✅ | ✅ |
| AI insights | ✅ (if Ollama running) | ✅ |
| Health probes (ICMP) | ❌ Shows "N/A" | ✅ |
| Packet capture | ❌ "Permission denied" | ✅ |
| eBPF process attribution | ❌ falls back to polling | ✅ |

## Linux — `setcap` instead of running as root

You don't need to run the whole TUI as root. Grant the binary three capabilities
once and run as your normal user:

```bash
sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' "$(which netwatch)"
netwatch
```

| Capability | Unlocks |
|------------|---------|
| `cap_net_raw` | Packet capture on a live interface (libpcap) |
| `cap_bpf` | Loading the process-attribution kprobe (kernel ≥ 5.10) |
| `cap_perfmon` | Reading the BPF ring buffer |

> **Re-run after every install/upgrade.** `setcap` attaches to a specific binary
> on disk; `cargo install` and Release tarballs overwrite the file, so the
> capabilities don't carry over.

After setup the [[Sandbox]] drops these capabilities so no *new* sockets or BPF
programs can be acquired. See [[eBPF Process Attribution]].

## macOS BPF Access

Packet capture requires `/dev/bpf*` access:
1. `sudo netwatch` (recommended)
2. `sudo chmod 644 /dev/bpf*` (persistent until reboot, allows any user to capture)
