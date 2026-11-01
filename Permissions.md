# Capture permissions

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Permissions.md). Development-only behavior is labeled unreleased.

Start with `netwatch doctor`, then use `netwatch doctor --check-capture` if you want the bounded capture-open check. DNS queries and many interface/connection observations do not inherently need root.

On Linux, follow the [restricted group and file-capability recipe](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#running-without-sudo-linux). Apply ownership and execute restrictions before capabilities, log in again after changing group membership, and repeat the recipe after upgrades. Do not grant capture capabilities to a world-executable binary.

The [systemd service](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/packaging/README.md) grants capabilities to its service user; its binary needs no file capabilities. Do not apply the file-capability recipe indiscriminately to that deployment.

macOS/FreeBSD require administrator-managed BPF access; do not make every `/dev/bpf*` device globally readable. Windows requires Npcap and its configured access policy. See [platform permissions](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#permissions). Root access does not establish complete attribution or sandbox containment.

## Permissions

Start with `netwatch doctor`; use `netwatch doctor --check-capture` for the optional
bounded capture-open check. Missing measurements do not all require root.

| Feature | Access and limits |
| --- | --- |
| Interface stats, configuration and connection observations | Generally available without elevation; visibility and ownership confidence vary by OS. |
| DNS health | UDP queries do not inherently require root. |
| ICMP health | Depends on OS ping permissions/capabilities; TCP fallback is available in relevant checks. |
| Capture | Requires access to libpcap/BPF or Npcap and the selected interface. |
| eBPF hints | Linux build/kernel/permissions must allow loading; hints do not by themselves verify ownership. |

Prefer the restricted Linux recipe below or the service unit. Running as root
reduces containment; see the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md). A successful static
check does not prove live capture or complete diagnostic coverage.

On macOS and FreeBSD, BPF device access depends on the host's installation and
administrator policy. Use an administrator-managed capture access arrangement;
do not make every `/dev/bpf*` device globally readable. On Windows, install Npcap
and follow its configured capture access policy. See [doctor](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/doctor.md) for
missing-library and access results, and [platform limits](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md).

### Running without sudo (Linux)

Packet capture and eBPF process attribution need elevated capabilities, but you don't have to
run the whole TUI as root. Prefer a root-owned binary executable only by an
authorized group. Create the group if needed and add your account, then log in
again for membership to take effect. Apply capabilities last, after ownership:

```bash
sudo groupadd -f netwatch
sudo usermod -aG netwatch "$USER"
# The first netwatch on PATH outside /usr/local/bin, where this recipe puts
# its copy, so a re-run after an upgrade finds the new binary. A symlink, such
# as a Nix profile's, is followed to its file.
bin=$(echo "$PATH" | tr : '\n' | grep -vx '/usr/local/bin/*' | while read -r dir; do
  [ -x "$dir/netwatch" ] && echo "$dir/netwatch" && break
done)
bin=$(readlink -f "${bin:-/usr/local/bin/netwatch}")
# A package's /usr/bin/netwatch is changed in place, so an upgrade resets it.
# Anything else is copied to a root-owned path first: a binary you own could
# otherwise be made executable by everyone, and a Nix store file is shared.
case $bin in
  /usr/bin/netwatch | /usr/local/bin/netwatch) ;;
  *)
    sudo install -o root -g netwatch -m 0750 "$bin" /usr/local/bin/netwatch
    bin=/usr/local/bin/netwatch
    ;;
esac
sudo chown root:netwatch "$bin"
sudo chmod 0750 "$bin"
sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' "$bin"
echo "After logging in again, run $bin"
```

> **Re-run after every install.** `setcap` attaches to a specific binary on disk. A package
> upgrade replaces `/usr/bin/netwatch` with a root-owned, world-executable file without
> capabilities, so capture fails until the recipe runs again. `cargo install netwatch-tui`,
> the Release tarballs, Homebrew and Nix replace only their own file: the copy in
> `/usr/local/bin` keeps the old version and its capabilities until the recipe copies the
> new binary over it. The recipe skips `/usr/local/bin` when it looks for netwatch, so the
> re-run finds the new binary wherever `/usr/local/bin` sits in `PATH`. If you see `pcap
> open failed: socket: Operation not permitted` or `BPF load failed: PermissionDenied` in
> `~/.cache/netwatch/netwatch.log.*` after an upgrade, the binary needs the root ownership,
> group execution restriction and `setcap` re-applied. Never grant capture capabilities to
> a world-executable copy.

When capture is refused, netwatch prints a shorter form of this for a binary it can change in
place, such as a package's. A binary on a read-only store stops
it at `chown` before anything is granted, and needs the recipe above. `netwatch doctor
--check-capture` prints it with each command on its own row. The Dashboard and Packets headers
draw it whole, or, when the terminal has too few rows or columns, point to doctor and to this
section instead:

```bash
b=$(readlink -f "$(which netwatch)") && sudo groupadd -f netwatch && sudo usermod -aG netwatch "$USER" && sudo chown root:netwatch "$b" && sudo chmod 0750 "$b" && sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' "$b" && echo 'Log in again to join the group: netwatch cannot start until you do'
```

As it says, log in again before the next `netwatch`. `usermod` does not change a session already
running, so until then the group restriction keeps this session out too: `netwatch` gets
permission denied, and pasting the line again stops at `which`, which no longer finds it.

The [systemd unit](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/packaging/systemd/netwatch.service) needs none of this: it grants the
capabilities to its own service user.

| Capability | What it unlocks |
|------------|-----------------|
| `cap_net_raw` | Opening packet capture on a live interface (libpcap) |
| `cap_bpf` | Loading the kernel-level process-attribution kprobe (kernel ≥ 5.10) |
| `cap_perfmon` | Reading the BPF ring buffer the kprobe writes to |

Without capture access, interface/configuration views and available connection
observations still work. Linux verifies procfs socket ownership where possible;
eBPF supplies corroborative evidence. macOS, Windows and FreeBSD observations are
unverified. Backend availability is not an ownership or coverage guarantee; see
[attribution evidence](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/attribution.md).

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#permissions)._
