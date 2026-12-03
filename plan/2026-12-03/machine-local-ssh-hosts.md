# Keep machine-local SSH hosts outside chezmoi

Tracking: [Issue #142](https://github.com/kkamegawa/dotfiles/issues/142)

## Goal

Internal host definitions stay on each machine, survive `chezmoi apply`, and never enter the repository.

## Design

- The managed `~/.ssh/config` starts with `Include config.d/*.conf`, before any `Host` block. OpenSSH uses the first value it obtains, so local definitions take precedence over shared defaults.
- Files under `~/.ssh/config.d/` are not managed by chezmoi. Each machine owns its own definitions.
- Template whitespace control removes the stray leading blank lines on every OS branch.

## Work items

1. Update `home/private_dot_ssh/config.tmpl`.
2. Add `docs/ssh-config.md` and `docs/ssh-config_ja.md` with placeholder-only setup steps and link them from the operations guides.
3. Render the template for Windows, macOS, WSL and Linux, and confirm that a second apply produces no diff.

## Migration

Move every existing local setting (`Host` and `Match` blocks, global options, `Include` lines) into `~/.ssh/config.d/` before the first `chezmoi apply`, and merge duplicate `Host` entries while doing so.
