# Push tmux session name to the outer terminal title (`set-titles`)

## Goal
Each iTerm pane runs a tmux client attached to one descriptively-named session (`ctbk`, `epc-www`, `_claude`, …). iTerm pane titles should show that session name, and iTerm tab titles (set via `itp title <tab>` in `~/.rc/iterm`) render as `<tab> - <active pane's session name>`.

## Change
Add to `tmux.conf` (near the other title/border settings, e.g. above the `pane-border-status` block):

```tmux
# Tell the outer terminal (iTerm) which session this client is on; iTerm shows it as the
# pane title, and `itp title` tab titles interpolate it (`\(currentSession.autoName)`).
set -g set-titles on
set -g set-titles-string '#S'
```

## Context
- Was applied only at runtime (`tmux set -g …` from the `~/.rc/iterm` session), so the Dec 22 server restart dropped it (`set-titles off`); persisting it in `tmux.conf` fixes that.
- Clients get the `title` terminal feature from the existing `terminal-features[0] xterm*:…:title`, so tmux emits OSC 0 with the session name; iTerm stores it in the session's `terminalIconName` / `autoName`.
- Verified: after enabling, every tmux-attached iTerm session's `autoName` equals its tmux session name (checked via the iTerm Python API), and tab titles of the form `hccs - \(currentSession.autoName)` follow pane focus.
- Side effect: the iTerm window title also becomes the active pane's session name (fine).

## Verify
After reloading the config: `tmux show -g set-titles set-titles-string` (one option per `show` call), and confirm iTerm pane titles read `<session> (tmux)`.

## Status
Done: added above the `pane-border-status` block and re-applied to the live server. After that, all 29 tmux-attached iTerm sessions' names read `<session> (tmux)` (via AppleScript `name of session`).
