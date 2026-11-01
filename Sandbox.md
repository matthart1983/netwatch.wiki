# Sandbox and security limits

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Sandbox.md). Development-only behavior is labeled unreleased.

Linux applies per-thread filesystem, capability and selected network policies. Available enforcement depends on kernel, architecture, mode and worker role. macOS, Windows and FreeBSD have no NetWatch sandbox backend.

Threads share memory and open descriptors. An already-open capture descriptor retains capture/injection authority; dropping capabilities does not revoke it. Main/network workers have different authority from parser/capture workers, and the SDK reader retains load capabilities. Running as root has limited containment.

This is defense in depth, not isolation against arbitrary native code or a guarantee that a compromised process cannot reach secrets. Strict mode requires its specified policy entries; it does not mean no network access for the process.

Read the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md), [capability matrix](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md) and [[Doctor]] for exact limits and observed enforcement. The threat model owns the policy inventory; this page does not duplicate it.

## Landlock sandbox (Linux)

See the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md) for boundaries, outbound traffic and
remaining gaps. Root operation works, but containment is limited.

Linux worker entry points apply a prepared Landlock filesystem policy before
processing input. Capture opens/configures its device first and marks itself ready
after policy entry. Main applies policy after resource startup. Rules pin opened
filesystem objects, so later pathname replacement cannot widen an existing grant.

```bash
netwatch                     # best-effort; reports unavailable protection
netwatch --sandbox-strict     # reject unverified required startup entries
netwatch --no-sandbox         # explicitly disable Netwatch policy
```

- **Capabilities:** removals are verified in the effective, permitted, inheritable
  and ambient sets. Parser and capture threads drop `CAP_NET_RAW` in every mode. A
  best-effort TUI keeps it on main and the network workers to reopen capture (`c`,
  `i`, `Shift+R`); the daemon, `diagnose run`, `diagnose coverage` and strict drop it
  on every thread once capture has opened. Effective retained capabilities are
  recorded. This is not a claim that every elevated capability is removed.
- **Writable paths:** owned private config/cache/state directories, dedicated
  `netwatch/exports` and `netwatch/scratch` cache subdirectories, and `/dev/null`.
  There is no whole-CWD, shared `/tmp` or `/run/user` write grant. Directories are
  prepared before restrictions; broad roots and symlink directory targets fail
  preparation. Exports normally land in `~/.cache/netwatch/exports` on Linux.
- **Inputs:** GeoIP files in use and the configured keylog file receive exact read grants; system
  executable/library and resolver paths remain readable. Missing or replaced
  keylog/database files require restarting Netwatch. Rotation does not expand the
  policy to a parent directory.
- **SDK source:** eBPF loads inside the filesystem policy. Its SDK reader
  inherits that policy but retains load capabilities until it has its own entry hook.
- **Strict mode:** preflight/required worker entry failures stop startup with a
  nonzero exit. After the main thread drops raw-socket authority, capture restart
  may fail; it never retries unsandboxed. macOS/Windows have no backend and reject
  strict startup. Best-effort reports degradation on those platforms.
- **Network:** policy is per thread, and only on Linux.

  | Threads | TCP bind and connect | socket(2) |
  | --- | --- | --- |
  | Main and the network workers (reverse DNS, WHOIS, GeoIP, health, traceroute, Insights, remote, Diagnose probes, blocking pool) | Allowed | Allowed |
  | Other parser workers (connections, tcp-info, traffic, process CPU, eBPF, terminal, logging, export) | Denied from Linux 6.7 | Allowed: `ss`, `ip` and `iw` need netlink, and the others have not been audited for the filter |
  | Capture, keylog, metrics listener and client | Denied from Linux 6.7 | EPERM |

  `netwatch doctor --json` reports the kernel's ABI and what a parser thread enforces
  on it. What each thread of a running session got, its `network_policy` included, is
  in that session's log, and Settings has the totals; `doctor` shows `protections`
  empty and `tasks_holding_net_raw` null
  ([where each value can be read](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/doctor.md#where-each-value-can-be-read)). A kernel
  below Linux 6.7 runs best-effort without
  the deny and refuses `--sandbox-strict`. A denied thread still has other routes:
  UDP, ICMP and netlink on threads with socket(2), any descriptor opened earlier, and
  the rest of the [threat model's list](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#what-containment-does-not-cover).
  Settings reports policy-entry results, not an independent proof that the entire
  process is exploit-proof.
- **Root:** Settings and `doctor` say `running as root: containment limited`.

Linux denial tests exercise actual lookup/Insights/keylog workers and keylog restart.
Privileged capture/restart and macOS/Windows runtime validation remain release checks.
Some detached workers still lack bounded shutdown; see the
[runtime inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md) and [capability matrix](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md).

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#landlock-sandbox-linux)._


## What containment does not cover

1. Threads share memory and open descriptors. A per-thread Landlock domain is not
   a process boundary ([worker](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/worker.rs#L1)).
2. ProcBroker stays outside Landlock to scan procfs. Wave 1 limits its capabilities
   to ptrace and DAC read/search; it is still privileged
   ([broker policy](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L160)).
3. The SDK reader inherits the eBPF worker's layers but keeps its creation-time
   load capabilities; it has no separate entry hook
   ([eBPF startup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/ebpf/conn_tracker.rs#L130)).
4. Landlock denies only connect(2) and bind(2) on TCP sockets, only on parser and
   capture threads, and only from Linux 6.7. The no-socket filter stops capture,
   keylog and the metrics threads opening any new socket through socket(2) or a new
   io_uring. Every
   other parser thread can still open UDP, ICMP, SCTP and netlink sockets, and
   MPTCP, which falls back to TCP: on Linux 7.1 an MPTCP socket on a parser thread
   connected to a plain TCP listener. So can any thread through a descriptor
   opened earlier, the filtered ones included, because threads share descriptors
   (item 1); a test holds a UDP socket opened before the filter to that
   ([filter tests](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/seccomp.rs#L1)). On a thread with socket(2) open,
   two TCP calls get past the deny. A TCP Fast Open send (`sendto` or
   `sendmsg` with `MSG_FASTOPEN`) opens a connection and delivers its data
   without connect(2), and listen(2) on an unbound socket takes an ephemeral port
   on every address without bind(2). Both work from a parser thread on Linux 7.1,
   and a test fails if that changes
   ([gap tests](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L1122)). Accepting on a listener bound
   before entry is not mediated either, which is how the metrics threads serve.
   Main, the network workers and the proc broker have no network restriction,
   and a parser running injected code can reach them through shared memory
   (item 1) or use a socket another thread holds. The deny raises the cost of
   exfiltration after code execution; it does not prevent it
   ([layer](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L501)).
5. Unix sockets and signals are scoped on parser and capture threads only, and
   only where the kernel has the feature: abstract sockets from Linux 6.12,
   signals from 6.12 on a kernel that reports the erratum 2 fix, pathname sockets
   from 7.1. Below 7.1 a parser thread can connect to the D-Bus system bus, and
   as root it could ask systemd to start a command outside the sandbox. Main and
   the network workers are not scoped on any kernel: the resolver, the clipboard
   helpers and D-Bus clients need those sockets
   ([layer](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L501)).
6. There is no syscall allow-list. The one seccomp filter denies socket(2),
   socketcall(2) and io_uring_setup(2) on four workers and allows everything else.
   io_uring_setup is on the list because `IORING_OP_SOCKET` makes a socket with no
   socket(2) call for a filter to see: on Linux 7.1, under a filter without that
   row, a thread set up a ring, got a socket and sent a UDP datagram from it. With
   the row a ring cannot be set up, and that same attempt stops at EPERM. The other
   io_uring syscalls stay allowed, so a ring opened before the filter would still
   work, like any other inherited descriptor (item 4): on Linux 7.1 a ring opened
   first still made a socket under the filter, and a test holds the filter to that.
   None exists to inherit. `src` opens no ring, and in the locked crates the only
   code that could is switched off (tokio's needs `tokio_unstable`, rustix's a
   feature nothing enables). libpcap 1.10.6, libnl, libibverbs and glibc on the
   Linux 7.1 host do not contain the name. Real daemon and TUI sessions there, under
   a filter from before exec that kills the process on any io_uring syscall, ran and
   exited cleanly with no ring among their descriptors. That run could not load eBPF,
   which needs real root. accept4(2) and socketpair(2) are allowed too. Main, the
   network workers and the other parser threads have no filter at all, so they can
   set up a ring, and a thread under the filter can reach them through shared memory
   (item 1). On an architecture without a syscall table the filter is skipped
   ([filter](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/seccomp.rs#L1)).
7. Root retains filesystem, scheduling and other capabilities. The new deny-list
   reduces authority but does not promise root containment, and `doctor` and Settings
   say `running as root: containment limited`. Previous wording that
   a compromised parser cannot read SSH keys was too broad: shared descriptors,
   other threads and privileged interfaces must also be considered
   ([retained capabilities](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L45)).
8. Parser and capture threads drop CAP_NET_RAW in best-effort and strict mode.
   A best-effort TUI keeps it on main and the network workers, because `c`,
   `i` and `Shift+R` reopen capture on a new thread started from main; a parser
   running injected code can still reach main's (item 1). The daemon,
   `diagnose run`, `diagnose coverage` and strict sessions drop it on every
   thread once capture has opened, so capture cannot reopen there, and the
   startup audit checks that no thread holds it. In those sessions the `ping`
   that health falls back to, and the one Diagnose's PMTU probe runs, can hold
   no more than the worker that starts it, so on a host whose `ping_group_range`
   excludes the user both fail and health falls back to TCP. With the sandbox
   on, no thread keeps CAP_NET_ADMIN; disabled mode drops neither capability
   from main or the workers. Dropping CAP_NET_RAW stops a thread opening raw or
   packet sockets and setting `IP_TRANSPARENT` or `SO_MARK`, and its
   subprocesses inheriting it through the Ambient set; it does not revoke the
   capture descriptor (below)
   ([parser list](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L135),
   [after-open list](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L143),
   [strict list](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L124)).
9. Every confined thread but capture can write the configuration, so a
   compromised parser can persist a setting such as `sandbox = "off"` for the
   next start. The capture thread has no write grant
   ([write grants](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L427),
   [capture layer](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/linux.rs#L487)).
10. Subcommands returning before worker installation are outside this policy,
    including file-oriented operations ([dispatch](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/main.rs#L20)). Static
    doctor is one, and opens the GeoIP databases it reports on unconfined.
11. `netwatch geoip update` installs the policy, downloads on main, which stays
    unconfined and keeps any capability the process started with, and undoes the
    gzip, reads and writes each database on a `geoip-update` parser thread. TLS
    and HTTP framing are handled on main by rustls and ureq. A body marked with a
    content coding, which ureq would decompress on main, is refused unread. A
    session reads each database on main before main enters its policy, then looks
    addresses up on the threads that ask, so a hostile file that passed validation
    still reaches them ([update](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/geoip_update.rs#L1)).
12. macOS, Windows and FreeBSD have no NetWatch filesystem sandbox backend
    ([platform dispatch](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/mod.rs#L1)).
13. Strict means required policy entry succeeds, the parser TCP deny and on a
    supported architecture the no-socket filter included; it does not imply no network for main and the network workers, no privileged
    reader, or a separate parser process
    ([worker startup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/sandbox/worker.rs#L1)).
14. File capabilities on a world-executable binary let every local account invoke
    capture. Restrict execution to the intended group as in the setup recipe, which
    the capture-error hint and the package install messages also give. A package
    prints the commands and never runs them, so nothing stops an administrator
    granting a world-executable binary by hand.

Capture drops CAP_NET_RAW on entry, and in sessions that never reopen every
other thread drops it too, but that does not revoke the AF_PACKET descriptor
capture opened before. Such a descriptor retains layer-2 capture/injection
authority in its network namespace. With every capability dropped, a libpcap
descriptor opened on one interface still sent a frame out of another and, once
rebound, read another interface's traffic (Linux 7.1, libpcap 1.10.6). Every
thread shares it (item 1), so no capability drop takes capture authority away
from a compromised parser. Capture opens before policy entry; a dumpcap-style
separate capture process is needed for a stronger boundary. The drops and the
audit are measured as root in a user and network namespace with a veth pair, by
[the sandbox lab](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/tests/capture_authority.rs) on real sessions and
[an audit of the real daemon](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/scripts/capture-authority-audit.sh). A user
namespace is not real root. In particular the `/proc/kcore` check is against the
initial namespace's capabilities, so it stays a manual `sudo` acceptance step, and
this document does not claim an independent root capture acceptance test was
performed. See [capture startup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/collectors/packets/mod.rs#L1).

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#what-containment-does-not-cover)._
