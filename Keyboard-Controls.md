# Keyboard controls

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Keyboard-Controls.md). Development-only behavior is labeled unreleased.

The [context-aware key reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#keyboard-controls) is the maintained keybinding list. Press `?` for help in the current view.

In the full view, `1`–`9` and `0` select tabs, `,` opens Settings and `V` changes view. On Packets, `c` starts/stops capture, `/` sets a display filter and `s` opens the selected stream.

`p` pauses UI-driven updates; it is not a guarantee that capture, background workers or outbound traffic stop. Use capture controls to stop capture, and quit the process to end the session. Modal and tab-specific actions take precedence over global shortcuts.

## Keyboard controls

| Key | Action |
|-----|--------|
| `1`–`9`, `0` | Switch tabs (`9` Diagnose, `0` Egress) |
| `P` | Promote observed egress baseline → `egress-policy.toml` |
| `↑` `↓` | Navigate |
| `p` | Pause / resume UI-driven updates; independent capture/workers can continue |
| `r` | Force refresh |
| `R` | Arm / reset flight recorder |
| `F` | Freeze current incident window |
| `E` | Preview and export the incident bundle |
| `/` | Filter (Packets) |
| `c` | Start/stop capture (Packets) |
| `s` | Sort / stream view |
| `w` | Preview and export the shown packets as PCAPNG or PCAP |
| `T` | Traceroute |
| `W` | Whois lookup |
| `t` | Cycle theme |
| `V` | Cycle view: full → lite → dense (dense needs 130×44, then grows to fit) |
| `L` | Switch to the Lite view |
| `,` | Settings |
| `?` | Help |
| `q` | Quit (asks first with `confirm_quit = true`). On an overlay, `q` closes it |
| `Ctrl+C` | Quit at once |

<details>
<summary><strong>Full keybinding reference (per tab)</strong></summary>

### Connections
| Key | Action |
|-----|--------|
| `s` | Cycle sort column |
| `Enter` | Jump to Packets with connection filter |
| `T` | Traceroute to remote IP |
| `W` | Whois lookup |
| `e` | Export connections to JSON + CSV |
| `g` | Toggle GeoIP column |

### Packets
| Key | Action |
|-----|--------|
| `c` | Start/stop capture |
| `R` | Arm / disarm flight recorder |
| `F` | Freeze incident window |
| `E` | Preview and export the incident bundle |
| `i` | Cycle capture interface |
| `b` | Set BPF capture filter |
| `/` | Display filter |
| `s` | Stream view |
| `w` | Preview and export the shown packets as PCAPNG or PCAP |
| `x` | Toggle expert findings filter |
| `X` | Clear retained packets and bookmarks |
| `m` | Bookmark packet |
| `n`/`N` | Next/prev bookmark |
| `f` | Auto-follow |
| `W` | Whois lookup for selected packet IPs |

### Stream View
| Key | Action |
|-----|--------|
| `→` `←` | Filter A→B / B→A |
| `a` | Both directions |
| `h` | Toggle hex/text |
| `Esc` | Close |

### Topology
| Key | Action |
|-----|--------|
| `T` | Traceroute to selected host |
| `Enter` | Jump to Connections for host |
| `Esc` | Close traceroute overlay |

### Timeline
| Key | Action |
|-----|--------|
| `t` | Cycle time window (1m–1h) |
| `Enter` | Jump to Connections |

### Processes
| Key | Action |
|-----|--------|
| `↑` `↓` | Navigate |
| `e` | Export connections to JSON + CSV |

### Egress
| Key | Action |
|-----|--------|
| `↑` `↓` | Select / scroll profiles |
| `Enter` | Promote selected process (merges; status line shows the diff) |
| `P` | Promote all → `egress-policy.toml` |
| `e` | Export attributed egress records → `~/netwatch_egress_<ts>.ndjson` |

### Dense view
| Key | Action |
|-----|--------|
| `↑` `↓` / `k` `j` | Select connection (the detail panel follows the selection) |
| `Home` / `End` | First / last connection |
| `p` / `Space` | Pause / resume |
| `V` | Cycle view |
| `Esc` | Back to the full view |
| `,` | Settings |
| `?` | Help |
| `q` | Quit |

### Settings
| Key | Action |
|-----|--------|
| `↑` `↓` | Navigate settings |
| `Enter` | Edit selected setting |
| `←` `→` | Cycle the selected setting (theme, view, graph style, sandbox…) |
| `S` | Save config |
| `Esc` / `q` | Close |

</details>

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#keyboard-controls)._
