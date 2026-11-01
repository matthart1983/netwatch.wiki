# Getting started

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Getting-Started.md). Development-only behavior is labeled unreleased.

1. Choose your platform's install method in the [README](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/README.md) or [packaging guide](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PACKAGING.md).
2. Run `netwatch --version` and `netwatch doctor`. Inspect missing capabilities before changing privileges.
3. Run `netwatch`; use [[Permissions]] if you need live capture. Ordinary interface/configuration observations can work without capture.
4. Use `?` for help, `9` for Diagnose or `4` for Packets in the full view. See [[Tab System]].

Read [[Configuration and Privacy]] before capturing sensitive traffic or enabling AI/remote export. This wiki describes the release in its header; development documentation labels unreleased improvements.

## Install and verify

Choose one installation method for your machine; these are alternatives, not a sequence:

```sh
brew install netwatch                  # Homebrew
scoop install netwatch                 # Windows; Npcap is separate
conda install -c conda-forge netwatch   # Linux/macOS
cargo install netwatch-tui             # build with Rust/native prerequisites
```

Package channels can lag a release. Check the installed version instead of assuming
it matches this wiki. For a standalone asset, download the correct OS/architecture
from the release page and follow the checksum/provenance instructions.

```sh
netwatch --version
netwatch doctor
netwatch doctor --json
```

Doctor runs without starting normal collectors. A missing capture capability need
not prevent interface statistics or connection observations. Resolve only the
capability required for the task; the permissions instructions below explain how.

## Capture a controlled request

1. Start `netwatch` and open Packets (`4`) in the full view.
2. Select the interface carrying the request (`i` cycles capture interfaces).
3. Start capture with `c`, then make a request from another terminal or application.
4. Press `/` and filter with `tcp and port 443` for HTTPS transport, or `app:tls`
   for packets with decoded TLS metadata. The latter can miss unsupported or
   incomplete handshakes.
5. Select a packet and press `s` for its retained stream. This does not automatically
   decrypt HTTPS; see [[TLS Decryption]] for keylog prerequisites.
6. Stop capture with `c`. Use `w` to preview an export; inspect its contents and
   destination before confirming it.

`p` pauses UI-driven updates, not all background activity. `x` filters expert
findings; **`X` clears the retained capture**. Do not clear a capture you still need.

## Choose a view

```sh
netwatch --lite          # compact terminal, at least 80×24
netwatch --view dense    # at least 130×44
netwatch                # full tabbed view
```

The `V` key cycles views. Full-view digit navigation does not describe every
interaction in lite/dense or an overlay; `?` shows the relevant help.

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


## GeoIP databases

`netwatch geoip update` downloads DB-IP's free Country and ASN databases, which fill the GeoIP
column and the organisation names. `--city` adds the City database, and later runs keep it up to
date. That is a 60 MB download, and a session holds its 127 MB in memory, against 8 MB for Country.

```
$ netwatch geoip update
updated /home/you/.cache/netwatch/geoip/dbip-country-lite.mmdb (DBIP-Country-Lite, built 2026-10-01)
updated /home/you/.cache/netwatch/geoip/dbip-asn-lite.mmdb (DBIP-ASN-Lite (compat=GeoLite2-ASN), built 2026-10-01)
IP geolocation by DB-IP (https://db-ip.com), CC BY 4.0
restart netwatch to load it
```

A file the server has nothing newer for is reported as `already current`. The command exits 0 when
every file is up to date and 1 otherwise, and a file it could not replace stays as it was. It runs
only when you run it. Nothing refreshes the files on its own, and `netwatch doctor` reports
`geoip_db` as `degraded` (`db_stale`) once a loaded database is over 60 days old.

An empty `geoip_db` or `geoip_asn_db` uses these files, City ahead of Country, and a path in the
config wins. Run the command as the user who runs netwatch: the files live in that user's cache
directory and only that user can read them. It refuses a cache directory whose path is not valid
UTF-8, because netwatch could not load a database saved there.

The command name, `--city` and the exit codes are stable. The data source and the file location may
change between releases, so a script should ask `netwatch doctor --json` what loaded rather than
look for a file name. On Linux the download is read on a worker thread that cannot open TCP
connections from Linux 6.7 on; see the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md).

IP geolocation by DB-IP (https://db-ip.com), CC BY 4.0. Settings and `netwatch doctor` show that
line whenever a loaded database says it is DB-IP's, wherever the file came from.

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#geoip-databases)._
