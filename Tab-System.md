# Tabs and views

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Tab-System.md). Development-only behavior is labeled unreleased.

In the full view: `1` Dashboard, `2` Connections, `3` Interfaces, `4` Packets, `5` Stats, `6` Topology, `7` Timeline, `8` Processes, `9` Diagnose, `0` Egress.

Insights is optional commentary within Diagnose, not a separate tab. The legacy `default_tab = "insights"` value aliases Diagnose.

Use `V` to cycle full/lite/dense or select `--view` at startup. Dense requires at least 130×44; lite is intended for smaller terminals. Keys can have different meanings in tabs, views and overlays; see [[Keyboard Controls]] and the [reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#keyboard-controls).

## Tabs

NetWatch currently exposes these runtime tabs:

| Key | Tab |
| --- | --- |
| `1` | Dashboard |
| `2` | Connections |
| `3` | Interfaces |
| `4` | Packets |
| `5` | Stats |
| `6` | Topology |
| `7` | Timeline |
| `8` | Processes |
| `9` | Diagnose (optional AI commentary below findings) |
| `0` | Egress (destination baselines and policy drift) |

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md#tabs)._


## Appearance

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `theme` | `"dark"` | `dark` `terminal` `ocean` `solarized` `dracula` `nord` `sky` `paper` | Color theme. `terminal` is also accepted as `system` or `ansi`. See [Themes](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#themes). |
| `view` | `"full"` | `full` `lite` `dense` | Which view starts. `--view` overrides it for one run; an unknown name falls back to `full`. |
| `default_tab` | `"dashboard"` | `dashboard` `connections` `interfaces` `packets` `stats` `topology` `timeline` `processes` `diagnose` `egress` `insights` | `insights` is a legacy alias for Diagnose. Tab shown on launch in the full view. |
| `graph_style` | `"dots"` | `dots` `bars` | Chart rendering for every sparkline in the app. `dots` is the braille area plot: two samples per cell column and four times the vertical resolution, so a sparkline carries twice the history in the same width. `bars` is solid blocks, for terminals whose font has no braille coverage — there the area plot renders as empty boxes. |
| `graph_fade` | `true` | `true` `false` | The magnitude gradient: every cell is coloured by how high it sits — dim at the baseline, the series colour in the middle, lightened at the peak. It is what makes a filled area read as depth rather than as a block. Under the `terminal` theme it steps from each series colour to its bright palette variant instead of blending, so no colour is invented. |
| `groups_start_collapsed` | `true` | `true` `false` | Whether the grouped tables (Connections, Egress) open folded. Folded answers "what is on this machine" in one glance; `false` is closer to the old flat tables. |
| `confirm_quit` | `false` | `true` `false` | Ask "Quit netwatch?" before `q` quits; `y`, `q` or `Enter` confirms, any other key stays. `Ctrl+C` always quits at once. |

**The plain look**, if braille or colour interpolation is a problem in your terminal:

```toml
graph_style = "bars"
graph_fade  = false
```

`graph_style` governs *every* chart routed through the graph module — the Dashboard's hero
tiles and throughput plot, per-interface sparklines, in-row connection lines, RTT history,
timeline tracks, and Lite's charts. There is one braille renderer behind it, shared with the
Dense view's mirrored plot, so no two graphs in the tool can drift apart in texture or in
colour. The Dense view is the one place that stays braille regardless of the setting: it has
no fallback layout that would fit in blocks.

One asymmetry worth knowing under `bars`. The mirrored half of a shared-axis graph — the
upload series hanging below the Dashboard's zero line — draws at three fill levels rather
than eight. The bottom-anchored eighths (`▁`–`▇`) are all in Unicode's Block Elements range;
their top-anchored counterparts past `▔` and `▀` are in Symbols for Legacy Computing, whose
font coverage is the thing `bars` exists to avoid depending on. The upward half keeps its
full resolution.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#appearance)._
