# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal shell aliases and zsh configuration repo. It is sourced into `~/.zshrc` at login — there is no build step, compiled output, or test suite.

## Installation

```zsh
# Automated (appends bootstrap source to ~/.zshrc and symlinks .tool-versions):
cd ~/.dotfiles && ./install.sh

# Manual reload in the current shell:
source ~/.dotfiles/bootstrap.sh

# Symlink .tool-versions to $HOME (run once after cloning):
source ~/.dotfiles/util/init.sh
```

## How it works

`bootstrap.sh` is the entry point. It:
1. Sources every `*_aliases` file in `bash/` (public aliases)
2. Sources every `*_aliases` file in `personal/bash/` and `wrk/bash/` (private git submodules)
3. Sources every `*.zsh` file in `zsh/` **except** `plugins.zsh`

`zsh/plugins.zsh` must be sourced **before** `source $ZSH/oh-my-zsh.sh` in `~/.zshrc` because it sets the Oh My Zsh `plugins` array.

## Repository structure

| Path | Purpose |
|------|---------|
| `bash/*_aliases` | Public shell aliases (AWS, Docker, Git, k8s, Terraform, OpenTofu, etc.) |
| `zsh/plugins.zsh` | Oh My Zsh plugin list — must load before OMZ |
| `zsh/keybindings.zsh` | Key bindings (history-substring-search, Ctrl+↑/↓) |
| `zsh/history.zsh` | Zsh history options |
| `.config/atuin/` | Atuin shell history config |
| `.config/mise/` | mise tool version manager config |
| `personal/` | Git submodule — private personal aliases |
| `wrk/` | Git submodule — private work aliases |
| `bootstrap.sh` | Sources all aliases and zsh configs |
| `install.sh` | One-time install: patches `~/.zshrc` and calls `util/init.sh` |
| `bootstrap_asdf.sh` | Registers asdf plugins (legacy, run once) |
| `util/init.sh` | Symlinks `.tool-versions` → `$HOME/.tool-versions` |

## Adding aliases

- Drop a new `<topic>_aliases` file in `bash/` — `bootstrap.sh` picks it up automatically via glob.
- Follow the naming convention: `<topic>_aliases` (no extension).

## Git submodules

```zsh
# Initialize/update submodules after cloning:
git submodule update --init --recursive
```

The `personal` and `wrk` submodules are private repos and may not be accessible.
