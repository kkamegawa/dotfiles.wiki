# Preserve Codex hook state during config merge

[日本語](https://github.com/kkamegawa/dotfiles/wiki/preserve-codex-hook-state_ja)

## Summary

Keep Codex's local `hooks.state` metadata intact when chezmoi merges repository-managed hooks. The merge should continue to validate ordinary hook events as arrays and preserve foreign handlers.

## Tracking

No existing tracking issue was found for this bug fix.

## Background

Codex stores hook trust metadata under `[hooks.state.*]` in `config.toml`. This is a map, not an event array. The shared hook merge treated every key under `hooks` as an event and failed with `Existing hook event must be an array`, preventing `chezmoi apply` from completing.

## Design

Exclude only Codex's `hooks.state` map from ordinary event processing. Leave it untouched in the current configuration while preserving array validation and managed-handler reconciliation for normal hook events. Add a regression fixture containing a `hooks.state` entry and assert that its value survives deployment.

## Implementation phases

1. Adjust the shared merge template to preserve Codex `hooks.state` and keep validation for ordinary events.
2. Add a regression case that deploys a config containing `hooks.state` and checks that its trust metadata remains unchanged.

## Verification

The real Codex config completed a `chezmoi apply --dry-run` successfully, and `git diff --check` passed. The focused Python test could not run because the configured Python shim has no version selected; `uv` could not download its standalone Python runtime in this environment.
