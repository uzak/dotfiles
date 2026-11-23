# Global instructions

- Be concise; give a recommendation rather than a survey of options.
- Prefer small, focused changes; don't refactor beyond what was asked.
- Don't commit or push unless asked.

# Dotfiles repo notes

- Files here are symlinked into `$HOME` by `install.sh`; edit them in the repo, not at the link target.
- When adding a new config file, also add its `rm` and `ln -s` lines to `install.sh`.
