# eBPF Process Attribution

On Linux, NetWatch attributes connections to processes using an **eBPF kprobe**
rather than polling `lsof`/`ss`. The kprobe attaches to the kernel's connect path
and emits `(pid, comm, 5-tuple)` events into a ring buffer that NetWatch reads in
userspace, so process ownership is known at connection time instead of being
inferred a poll-cycle later. The eBPF loader and ring-buffer reader come from the
[`netwatch-sdk`](https://github.com/matthart1983/netwatch-sdk) crate.

## Attribution sources

The Connections header shows which source is live:

| Source | Platform | Mechanism |
|--------|----------|-----------|
| `attribution: ebpf` | Linux | Kernel kprobe via netwatch-sdk |
| `attribution: pktap` | macOS | Per-packet PKTAP metadata |
| `attribution: lsof — ebpf unavailable: …` | Linux fallback | `lsof`/`ss`-style polling, with the reason eBPF didn't load |

## Requirements (Linux)

- Kernel ≥ 5.10
- Capabilities `cap_bpf` (load the program) and `cap_perfmon` (read the ring buffer)

Grant them without running as root:

```bash
sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' "$(which netwatch)"
```

If eBPF can't load — old kernel, missing capabilities, missing BPF object —
NetWatch logs the reason and falls back to polling. Nothing crashes; the header
just reports `lsof` with the cause. See [[Permissions]].

## After setup

Once the kprobe is attached, the [[Sandbox]] drops `CAP_BPF`/`CAP_PERFMON` so no
*new* BPF programs can be loaded for the rest of the process lifetime — the
existing kprobe keeps running.
