# Capture permissions

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Permissions.md). Development-only behavior is labeled unreleased.

Start with `netwatch doctor`, then use `netwatch doctor --check-capture` if you want the bounded capture-open check. DNS queries and many interface/connection observations do not inherently need root.

On Linux, follow the [restricted group and file-capability recipe](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#running-without-sudo-linux). Apply ownership and execute restrictions before capabilities, log in again after changing group membership, and repeat the recipe after upgrades. Do not grant capture capabilities to a world-executable binary.

The [systemd service](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/packaging/README.md) grants capabilities to its service user; its binary needs no file capabilities. Do not apply the file-capability recipe indiscriminately to that deployment.

macOS/FreeBSD require administrator-managed BPF access; do not make every `/dev/bpf*` device globally readable. Windows requires Npcap and its configured access policy. See [platform permissions](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#permissions). Root access does not establish complete attribution or sandbox containment.
