# Sandbox (Linux)

NetWatch parses untrusted bytes off the wire. To contain a hypothetical
memory-safety bug in that parsing, it sandboxes itself with **Landlock** once
setup is complete. After pcap, PKTAP, and the eBPF kprobe are initialized,
NetWatch hands back its elevated capabilities and locks into a kernel-enforced
filesystem allow-list.

```bash
netwatch                     # best-effort sandbox (default)
netwatch --sandbox-strict    # refuse to start if Landlock can't enforce
netwatch --no-sandbox        # escape hatch for debugging
```

## What gets restricted

- **Capabilities dropped post-init:** `CAP_NET_RAW`, `CAP_BPF`, `CAP_PERFMON`,
  `CAP_SYS_ADMIN`. The existing pcap fd and kprobe stay live; the process just
  can't acquire *new* raw sockets or load *new* BPF programs.
- **Filesystem read allow-list** (kernel-enforced, independent of DAC): system
  dirs (`/proc`, `/sys`, `/usr`, `/bin`, `/sbin`, `/lib`, `/lib64`) plus a
  deliberately **enumerated** set of `/etc/*` files for NSS/TLS/time
  (`resolv.conf`, `hosts`, `services`, `nsswitch.conf`, `passwd`, `group`,
  `os-release`, `ssl`, `pki`, `ca-certificates`, `ld.so.*`, …), plus
  `~/.config/netwatch/` and configured GeoIP DB dirs. Because the `/etc` list is
  enumerated rather than allow-all, even a sudo'd NetWatch can't read
  `/etc/shadow` or `/etc/sudoers`. Everything else returns `EACCES` — other
  users' homes, `/root`, browser profiles, SSH keys.
- **Filesystem write allow-list:** `~/.cache/netwatch/` (logs + Flight Recorder
  bundles), the startup working directory (PCAP exports), `/tmp`,
  `/run/user/<uid>`, `/dev/null`. The export directory is captured at startup —
  change it via Settings without restarting and exports will fail.

## Verify at runtime

The Settings overlay (`,`) shows the live enforcement state, e.g.
`best-effort: Landlock ABI Vx, 3 caps dropped` — so you can confirm the sandbox
actually applied, not just that the binary advertises it.

## What is *not* restricted, and why

Network restriction (TCP bind/connect blocking) is intentionally off — it would
silently break the ip-api.com GeoIP fallback, `--remote` streaming, and inline
WHOIS. The threat the sandbox defends against (exploitable parsing of hostile
capture traffic) is well served by filesystem + capability restrictions alone.

macOS and Windows sandboxing is not on the roadmap: the threat model is
production-capture-specific, and that audience is overwhelmingly Linux.
