# Stream tracking and reassembly

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Stream-Reassembly.md). Development-only behavior is labeled unreleased.

Stream tracking groups bidirectional flows and retains payloads for inspection. It does not guarantee complete TCP reconstruction or recovery from capture gaps. Press `s` on a packet for the stream view; use the [key reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#stream-view).

Retention has per-stream limits, a stream-count limit and a global stream budget: one eighth of detected host memory, capped at 256 MiB (the cap is used when memory is unknown). The packet ring has a separate 32 MiB byte budget. These are not total process RSS limits. See [PERFORMANCE](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PERFORMANCE.md) and the [tracker](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/collectors/packets/mod.rs).

v0.39.0 does not include the subsequent split-TCP-ClientHello fix. That development improvement still does not handle out-of-order segments or a ClientHello split across TLS records. See [release distinctions](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#deep-packet-inspection).

## Inspect one conversation

Select a packet, press `s`, and use the direction controls to separate client and
server data. Text view is convenient for readable payloads; hex view preserves
bytes that cannot be rendered as text. A stream is bidirectional and depends on
the captured endpoints, protocol and the tracker's capture/generation context.

Do not concatenate the displayed text and assume it is the complete application
message. Capturing only one direction, missing a segment or evicting retained
payload can all leave a partial conversation. TCP sequence-anomaly tracking is
not full out-of-order reconstruction. UDP grouping is not a reliability guarantee.

## Retention and capture completeness

The per-stream limits (10,000 retained segments and 2 MiB payload) are only part
of the memory policy. Stream-count and global byte budgets can evict older flows.
The packet ring and stream buffers have different budgets, so their visible
history need not cover exactly the same interval.

For incident evidence, export while the relevant packets are still retained and
read the export preview's omission/limitation information. A stopped capture does
not reconstruct lost history. Start a new connection after capture begins when
investigating a handshake-dependent feature.

## Memory ceiling

netwatch stays under **512 MiB of resident memory** in a soak with default budgets and the flight recorder disarmed, with or without the Country and ASN GeoIP databases. The soak fails if either the driver or the daemon passes it.

| Peak (VmHWM), MiB | Reference machine | GitHub runner |
| --- | ---: | ---: |
| Six views drawing, flood running | 393.6 | 387.4 |
| `netwatch daemon`, flood running | 410.4 | 398.9 |

The ceiling doesn't cover an armed flight recorder or a City database (127 MiB). The largest parts are the stream tracker, whose budget is an eighth of the host's memory up to 256 MiB, and the packet ring, at 32 MiB. Both soaks held to those budgets on every sample.

Cycle 2 peaked 15.5 MiB above cycle 1 on the reference machine and 15.9 MiB above it on the runner. That is inside the 16 MiB the soak allows, but only just, and these runs can't tell a slow leak from run-to-run variation. Five-minute smokes have gone the other way (cycle 2 peaked 11 MiB lower on a runner). A longer soak would settle it.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PERFORMANCE.md#memory-ceiling)._


## Stream View
| Key | Action |
|-----|--------|
| `→` `←` | Filter A→B / B→A |
| `a` | Both directions |
| `h` | Toggle hex/text |
| `Esc` | Close |

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#stream-view)._
