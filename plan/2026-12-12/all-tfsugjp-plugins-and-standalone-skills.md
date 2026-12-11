# Manage all TFSUG.JP plugins and standalone skills

[日本語](https://github.com/kkamegawa/dotfiles/wiki/all-tfsugjp-plugins-and-standalone-skills_ja)

## Summary

Manage all 13 plugins in the TFSUG.JP marketplace through chezmoi and make the two upstream standalone skills available in this repository.

## Tracking

| Work | Issue |
| --- | --- |
| Complete TFSUG.JP setup | [#159](https://github.com/kkamegawa/dotfiles/issues/159) |
| Marketplace inventory | [#160](https://github.com/kkamegawa/dotfiles/issues/160) |
| Standalone skill directories | [#161](https://github.com/kkamegawa/dotfiles/issues/161) |

## Background

The shared marketplace inventory declares three TFSUG.JP plugins. The upstream marketplace publishes 13 plugins, and two additional standalone skills are distributed as repository directories.

## Design

Add the remaining ten plugins to the existing TFSUG.JP marketplace entry in `home/.chezmoidata/agent-plugins.yaml`. The entry targets GitHub Copilot CLI, Claude Code, and Codex through the existing defaults.

Copy the complete upstream `project-documentation` and `azure-guardrails` directories into `.github/skills/` for repository-level discovery. The copy includes templates, references, examples, and supporting files. The repository adds the guardrails hook script as a companion file. Hook registration remains a separate setup action.

## Implementation

1. Expand the marketplace entry to match the upstream manifests.
2. Copy the two standalone skill directories from upstream revision `003d6c360c624d1d391c5ce4787dcfac575deb7b`.

## Verification

Render the Windows and POSIX sync templates and the Claude Code settings. Compare each client's selected TFSUG.JP plugins with the upstream manifests. Verify the standalone skill files against the source revision and confirm that each directory contains `SKILL.md`.

## Sources

- [TFSUG.JP Agent Skills](https://github.com/tfsugjp/skills/tree/003d6c360c624d1d391c5ce4787dcfac575deb7b)
