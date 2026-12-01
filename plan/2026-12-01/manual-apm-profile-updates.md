# Run APM profile updates on demand

[日本語](https://github.com/kkamegawa/dotfiles/wiki/manual-apm-profile-updates_ja)

## Summary

Move APM dependency installation and updates to explicit mise tasks. Keep staged validation and publication to the user profile for Claude Code, Codex, and GitHub Copilot.

## Tracking

| Type | Issue |
| --- | --- |
| Related deployment design | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |

## Background

The current chezmoi hook refreshes dependencies in a fresh staging directory on every apply or update. One observed Windows run took 318 seconds. The staging lockfile is removed with the directory, so subsequent runs cannot reuse the resolved commits.

## Design

- `mise run apm-profile-install` installs the manifest for initial setup or reapplies it. When available, it seeds the staging directory with the last published lockfile and reuses compatible pins.
- `mise run apm-profile-update` explicitly resolves upstream refs with `apm install --update`. Ordinary chezmoi runs only deploy the local scripts and task definitions.
- Keep `apm.lock.yaml` in the local APM profile state directory. Publish it only when the generated files and settings pass validation and the ownership ledger can be saved. A failed run keeps the previously published state.
- Keep the existing manifest and the same three targets. Preserve user-owned files and settings. Plugins and their user-scope registrations remain available after staging cleanup.

The [APM install reference](https://microsoft.github.io/apm/reference/cli/install/) describes lockfile replay and explicit ref updates.

## Implementation phases

1. Move the PowerShell and Bash entry points from automatic hooks into installed scripts and expose the two mise tasks.
2. Seed the staging directory from the saved lockfile and include lockfile publication in the existing publisher transaction.
3. Update the architecture, setup, operations, and troubleshooting documentation.

## Verification

Check default chezmoi apply and update, first installation, pinned reinstallation, explicit updates, and failure recovery. Exercise PowerShell and Bash with isolated users and confirm the Claude Code and Copilot user-scope registrations survive staging cleanup.
