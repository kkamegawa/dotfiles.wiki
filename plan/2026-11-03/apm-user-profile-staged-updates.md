# Refresh APM Skills into Native User Profiles During chezmoi Apply

[日本語](https://github.com/kkamegawa/dotfiles/wiki/apm-user-profile-staged-updates_ja)

## Summary

Manage the selected APM repositories through a chezmoi-managed user manifest. Each `chezmoi apply` refreshes them in an isolated candidate tree and publishes validated output to native user profile folders only after APM and validation succeed. Codex and Copilot share `~/.agents/skills`; Claude Code uses `~/.claude/skills`. Existing Copilot settings from the non-marketplace dependency remain available, and distribution does not rely on symbolic links.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |
| Sub-issue | [Issue #108](https://github.com/kkamegawa/dotfiles/issues/108) |
| Sub-issue | [Issue #109](https://github.com/kkamegawa/dotfiles/issues/109) |
| Sub-issue | [Issue #110](https://github.com/kkamegawa/dotfiles/issues/110) |

## Background

The current `home/apm.yml` contains more marketplace dependencies than the selected profile needs. The one-time APM setup scripts create symbolic links for `~/.github/agents` and `~/.copilot/skills`, but they do not refresh APM dependencies on every chezmoi apply. Symbolic-link support also varies across Windows environments and consuming tools.

The requested profile uses seven marketplace repositories while retaining the separate `kkamegawa/copilot-settings` dependency. Updates must be staged so a failed repository refresh or invalid output cannot partially replace the working profile.

## Design

- Manage the user-scope manifest at `~/.apm/apm.yml` from `home/dot_apm/apm.yml`. Keep `kkamegawa/copilot-settings`, set the marketplace dependencies to `tfsugjp/skills`, `microsoft/skills`, `dotnet/skills`, `microsoft/azure-skills`, `microsoft/azure-sql-database-container`, `Azure/azure-functions-skills`, and `microsoft/win-dev-skills`, and explicitly select `claude`, `codex`, and `copilot`.
- Replace the one-time link setup scripts with Bash and PowerShell 7 `run_after` update scripts, so every chezmoi apply stages a fresh manifest copy and APM output. Use `apm install --refresh --root <candidate> --target claude,codex,copilot`; do not use `--global`, which is incompatible with `--root`.
- Validate the candidate output before publishing. APM, download, or validation failures leave the live profile untouched.
- Publish Claude skills from `.claude/skills` to `~/.claude/skills`. Publish Codex and Copilot skills from `.agents/skills` to the shared `~/.agents/skills` folder. GitHub documents both `~/.agents/skills` and `~/.copilot/skills` for Copilot personal skills; using the shared path avoids maintaining a duplicate skill tree.
- Preserve the non-marketplace Copilot settings dependency and publish its APM-owned artifacts only to documented Copilot user-profile locations. Track files owned by the updater, preserve unrelated profile files and settings, and stop publication if the staged output contains an artifact whose user destination is not defined.
- Replace only legacy links whose resolved targets exactly match the old APM directories, and only after successful publication. Materialize the documented `~/.github/agents` compatibility path as a real directory for consumers that still use it. Keep real user directories and unrecognized links intact.
- Prepare each destination with a backup and restore the prior managed files if a later destination write fails. The destinations cannot be updated globally atomically; rollback restores the previous managed files and reports any recovery error.
- Update the README, architecture, operations, and AI-tool configuration documentation in English and Japanese to explain update timing, destinations, legacy-link handling, and recovery.

## Implementation phases

1. Move and narrow the chezmoi-managed APM manifest while retaining the separate Copilot settings dependency and declaring explicit targets.
2. Replace the one-time symlink setup with cross-platform candidate refresh, validation, native-profile publication, and rollback scripts.
3. Update English and Japanese setup documentation and review manifest, mappings, and failure handling against the acceptance criteria.

## Verification

- Validate the manifest format and render the chezmoi destinations without applying changes to the active profile.
- Review the Bash and PowerShell scripts for candidate isolation, explicit targets, complete output mapping, unmanaged-file preservation, and rollback behavior.
- Validate the wiki plan links and paired language pages. Do not run a live APM refresh or publish files into the current user profile during implementation review.

## References

| Source | Checked | Relevant guidance |
|---|---|---|
| [APM primitives and targets](https://github.com/microsoft/apm/blob/main/docs/src/content/docs/concepts/primitives-and-targets.md) | 2026-11-03 | Codex skills use `.agents/`; Claude uses `.claude/`; Copilot has partial global deployment. |
| [APM command guide](https://github.com/microsoft/apm/blob/main/packages/apm-guide/.apm/skills/apm-usage/commands.md) | 2026-11-03 | `--root` redirects project output and cannot be combined with `--global`; `--refresh` refreshes upstream dependencies. |
| [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | 2026-11-03 | Copilot supports personal skills under `~/.agents/skills` or `~/.copilot/skills`. |
| [GitHub Copilot CLI configuration directory](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference) | 2026-11-03 | User-level agents, hooks, instructions, skills, and MCP configuration live under `~/.copilot`. |
