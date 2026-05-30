# Platform Support

NetWatch's maintained, user-facing support promise is **macOS and Linux**. There is
platform-specific code in the tree for Windows, but it is not a supported target and
is not part of release testing.

## Feature Matrix

| Feature | Linux | macOS |
|---------|-------|-------|
| Interface stats | `/sys/class/net/*/statistics` | `netstat -ib` |
| Interface info | `/sys/class/net` + `ip addr` | `ifconfig` |
| Connections | `/proc/net/tcp` + eBPF kprobe | `lsof` + PKTAP |
| Process attribution | eBPF kprobe (fallback: `lsof`/`ss`) | PKTAP per-packet |
| Gateway discovery | `ip route` | `netstat -rn` |
| DNS discovery | `/etc/resolv.conf` | `/etc/resolv.conf` + `scutil --dns` |
| Health probes | native DGRAM ICMP | native DGRAM ICMP |
| Packet capture | libpcap | libpcap (BPF) |
| Traceroute | native UDP+TTL (`IP_RECVERR`) | native UDP+TTL |
| Sandbox | Landlock | — (not on roadmap) |

## Linux specifics

- **eBPF process attribution** via a kprobe (kernel ≥ 5.10) — see
  [[eBPF Process Attribution]]. Falls back to polling when unavailable.
- **Landlock sandbox** drops capabilities + enforces a filesystem allow-list after
  setup — see [[Sandbox]].
- **`setcap`** grants capture + eBPF without running as root — see [[Permissions]].

## macOS specifics

- **PKTAP** provides per-packet process attribution.
- Packet capture needs `/dev/bpf*` access (`sudo`, or `chmod` the device).

## Why not Windows / sandbox parity

The sandbox threat model is production-capture-specific, and that audience is
overwhelmingly Linux. Chasing Windows/Seatbelt parity would buy feature-matrix
symmetry without buying users meaningful security.
