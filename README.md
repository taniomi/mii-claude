# mii-claude

My personal Claude Code and tmux settings, so I can set up a new computer quickly.

## What's here

- `claude/statusline-command.sh`: three-line status line showing the path, the git branch/worktree, the model, context usage and the 5-hour rate limit
- `claude/settings.statusLine.json`: the `statusLine` entry for `~/.claude/settings.json` (`__HOME__` is replaced at install time)
- `claude/themes/kanagawa-wave.json`: Kanagawa Wave color theme, ported from my opencode theme
- `claude/themes/dark-tmux.json`: the built-in dark theme with the colors it gets inside tmux, where Claude Code rounds them to the 256-color palette, so it looks the same without tmux
- `tmux/tmux.conf`: tmux config (prefix `C-a`, mouse on, windows/panes numbered from 1)
- `install.sh`: copies the script into `~/.claude`, merges the entry into `settings.json` keeping every other setting, copies the themes into `~/.claude/themes`, and installs `tmux.conf` as `~/.tmux.conf` (existing files are backed up as `.bak`)

## Install on a new machine

Requires `bash`, `git` and `jq`.

```bash
git clone <repo-url> ~/sandbox/mii-claude
~/sandbox/mii-claude/install.sh
```

Restart Claude Code to pick up the new status line, choose the theme with `/theme`, and run `tmux source-file ~/.tmux.conf` in any open tmux session.
