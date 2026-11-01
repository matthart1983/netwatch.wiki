# Keyboard controls

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Keyboard-Controls.md). Development-only behavior is labeled unreleased.

The [context-aware key reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#keyboard-controls) is the maintained keybinding list. Press `?` for help in the current view.

In the full view, `1`–`9` and `0` select tabs, `,` opens Settings and `V` changes view. On Packets, `c` starts/stops capture, `/` sets a display filter and `s` opens the selected stream.

`p` pauses UI-driven updates; it is not a guarantee that capture, background workers or outbound traffic stop. Use capture controls to stop capture, and quit the process to end the session. Modal and tab-specific actions take precedence over global shortcuts.
