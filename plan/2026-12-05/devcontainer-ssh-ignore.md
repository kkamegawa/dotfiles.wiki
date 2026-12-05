# Exclude ~/.ssh from chezmoi in dev containers

Tracking: [Issue #143](https://github.com/kkamegawa/dotfiles/issues/143)

## Goal

Dev containers do not receive any file under `~/.ssh` from chezmoi.

## Design

chezmoi matches ignore patterns against target paths, so the dev container block in `home/.chezmoiignore` ignores `.ssh` and `.ssh/**`.

## Verification

With a temporary config and a scratch destination, `chezmoi managed` lists nothing under `.ssh` when `isDevContainer` is `true` and still lists it when `false`.

Files already present in existing containers are left as they are.
