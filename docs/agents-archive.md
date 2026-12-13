# Archived AGENTS.md sections

Moved 2026-12-13 to reduce injected instruction size.
OpenCode does not load this file (not AGENTS.md, not in `instructions`).

## Language

English only — all responses, code, comments, documentation, commit messages, and development. No exceptions.

---

## ZSH Conventions

- Tool checks: `command -v`, never `which`
- PATH: `[[ -d ~/bin ]] && path=(~/bin $path)`
- Lazy-loading: self-removing completion wrapper functions
- Indentation: 2-space, no tabs
- No commented-out code (delete it)
- No startup-time tool calls without `command -v` guard

---

## Color Scheme

WCAG AAA (7:1+) on `#100814` background. Drizzt Do'Urden palette. All components (ZSH, Tmux, Kitty, Neovim) share one palette.

---

## Key Files

| Path | Purpose |
|------|---------|
| `zshrc` | Entry point: module loader + Zinit bootstrap |
| `zsh.d/*.zsh` | 6 single-purpose modules |
| `config/tmux.conf` | Tmux config (native syntax) |
| `config/kitty.conf` | Kitty terminal settings |
| `config/nvim/` | Neovim Lua (lazy.nvim + Mason) |
| `Makefile` | Symlink installer |
| `.pre-commit-config.yaml` | Git hooks |
| `~/.config/opencode/opencode.json` | AI tool permissions |
| `zsh.d/config.zsh` | TMUX_AUTOSTART_* env vars (user editable) |
| `docs/design-system.dotfiles.md` | Design tokens, architecture layers, extensibility contract |

---
