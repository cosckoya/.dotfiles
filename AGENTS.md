# AGENTS.md — OpenCode Operating Guide

## Repo Identity

**NOT an application.** This is a shared-home dotfiles repo for OpenCode. Configuration lives in `.opencode/` (project) and `~/.config/opencode/` (global).

## No CI, Tests, Linters, or Build

There is no local CI/CD, test framework, linter, typechecker, or build step. Verification is manual:

```bash
time zsh -ic exit                  # startup perf (target: <110ms)
zsh -n zshrc                        # syntax check
make help                           # Makefile syntax
pre-commit run --all-files          # all pre-commit hooks
```

## ZSH Startup Performance

Hard constraint: **under 110ms**. Every edit to `*.zsh` or `zshrc` should be followed by a manual profile (OpenCode has no PostToolUse hook). Run manually:

```bash
zsh --startuptime /tmp/zsh.log -i -c exit && sort -k2 -n /tmp/zsh.log | tail -20
```

## Makefile

Idempotent symlink installer. Key targets: `all` (mise + profile), `profile` (ZSH + Tmux + Kitty + Neovim), `zsh`, `tmux`, `kitty`, `neovim`, `install-nvim`, `mise`, `clean`, `pre-commit-setup`.

## Pre-commit

Validates on commit: Makefile syntax, ZSH syntax (`zsh -n`), Lua syntax (`luac -p`), secrets, trailing whitespace, LF line endings, merge conflicts. Runs in CI too.

## Never Commit Runtime Files

OpenCode generates temp files. Before any `git add`, check `git status` for:

`shell-snapshots/` `file-history/` `sessions/` `cache/` `plans/` `tasks/` `backups/` `.opencode/`

These are covered by `.gitignore`. Do not reintroduce them.

## Settings

- `~/.config/opencode/opencode.json` — authoritative permissions source of truth (global)
- Machine-specific preferences live in `~/.config/opencode/` only, never committed
- No `opencode.json` in repo — OpenCode config is at `~/.config/opencode/`

## Commit Conventions

Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`, `perf:`). Committer: `cosckoya`. **Every commit must include** `Co-Authored-By: Roy Batty <roy.batty@cosckoya.bot>`. Push directly (no force-push without permission). Branches: `main` (stable) | `develop` (active).

## Source of Truth

`AGENTS.md` > `docs/*.dotfiles.md` > `~/.config/opencode/rules/`. If docs conflict with executable config (Makefile, CI, pre-commit), trust the executable. Skills reference rules and docs — do not duplicate content.

<!-- 2026-12-13: Language, ZSH Conventions, Color Scheme and Key Files moved to docs/agents-archive.md (not loaded by OpenCode) to reduce injected instruction size. Nothing deleted. -->
