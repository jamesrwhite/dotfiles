# Per-pane titles via tmux

Status: idea — not started

## Problem

Ghostty (as of 1.4.0) only shows the title of the focused split, in the
window titlebar/tab. There is no config option to render a title bar on every
split pane, so it's hard to tell panes apart at a glance.

## Proposal

Run tmux inside Ghostty and let tmux own splits, since it can draw a title on
every pane border. Keep the existing Ghostty shortcuts by remapping them to
send tmux key sequences (Cmd shortcuts never reach the terminal on macOS, so
Ghostty has to translate them).

### tmux config (`tmux/tmux.conf`)

```
set -g pane-border-status top
set -g pane-border-format " #{pane_index}: #{pane_title} — #{b:pane_current_path} "
set -g mouse on
set -g allow-passthrough on   # so Claude Code notifications still reach Ghostty
```

### Ghostty keybinds (`ghostty/config.ghostty`)

`\x02` is Ctrl-b, tmux's default prefix.

```
command = tmux new-session -A -s main

keybind = super+d=text:\x02%
keybind = super+shift+d=text:\x02"
keybind = super+w=text:\x02x
keybind = super+alt+arrow_left=text:\x02\x1b[D
keybind = super+alt+arrow_right=text:\x02\x1b[C
keybind = super+alt+arrow_up=text:\x02\x1b[A
keybind = super+alt+arrow_down=text:\x02\x1b[B
keybind = super+shift+enter=text:\x02z
```

For `super+[` / `super+]` (previous/next split), bind unused tmux keys to
`select-pane -t :.-` / `select-pane -t :.+` rather than reusing `p`/`n`,
which switch windows.

## Work needed

- Add `tmux` to `brew/Brewfile`
- Add `tmux/tmux.conf` and symlink it to `~/.config/tmux/tmux.conf` via the `Makefile`
- Add the keybinds and `command` to `ghostty/config.ghostty`

## Trade-offs

- Every window must run inside tmux. Otherwise the remapped shortcuts type
  raw keys into the shell. The `command =` line takes care of this.
- Ghostty's native splits are effectively replaced by tmux panes.
- Scrollback and copy-on-select behave differently under tmux (mouse mode
  covers most of it).
- Decide whether to use one shared session (`-A -s main`) or a fresh session
  per window.

## Alternatives considered

- **Starship prompt:** show the directory or repo in each pane's prompt.
  Simplest option, but the label scrolls away with output.
- **Stronger dimming of unfocused splits:** `unfocused-split-opacity` /
  `unfocused-split-fill`. Makes the focused pane easier to spot but doesn't
  add titles.
- **Zellij:** has pane frames by default, but its default keys clash more
  with remapped shortcuts.
