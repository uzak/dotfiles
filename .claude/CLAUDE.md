# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal dotfiles (zsh/bash, vim/nvim, tmux, mutt/mbsync, newsboat, mpd/vimpc, i3, VSCodium, etc.). There is no build, lint, or test tooling.

## Layout and install model

- `install.sh` is the single source of truth for what gets linked where. It first `rm`s the targets, then `ln -s`es files from `$HOME/repos/dotfiles` into `$HOME`. It is destructive and also sets up mpd, ssh/aws links (from Dropbox) and macOS gpg; don't run it casually.
- Files in the repo are the live config (symlinked), so edit them here, not at the link target.
- When adding a new config file, add both its `rm` and `ln -s` lines to `install.sh`.
- `~/.claude/CLAUDE.md` is a symlink to the root `CLAUDE.md.global` (the user's global instructions). Don't put repo-specific notes there; they live in this file (`.claude/CLAUDE.md`).
- The repo is reached via both `~/Dropbox/repos/dotfiles` and `~/repos/dotfiles` (symlink created by `install.sh`).

## Per-machine / per-OS variants

- Linux vs macOS is branched on `$OSTYPE` (`darwin*`) in `install.sh`: `mpd.conf` vs `mpd.conf.osx`, `Brewfile`, VSCodium settings path.
- Newsboat config is chosen by hostname: `newsboat/config.$(hostname -s)`.
- i3 configs are per host under `.config/i3.<host>`.
- Setup notes for specific machines: `raspi_install.md`, `mac_install.md`.
- `vim/vimrc` is shared by vim (`~/.vimrc`) and neovim (`~/.config/nvim/init.vim`).

## Misc

- `bin/` holds helper scripts (backup, tmux launcher, etc.).
- `mail/` holds the mutt/mbsync/imapfilter/abook stack.
