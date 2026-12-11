# Add GitHub Copilot Evals and pstack-ghcp to Copilot CLI

[日本語](https://github.com/kkamegawa/dotfiles/wiki/copilot-only-plugins_ja)

## Summary

Add GitHub Copilot Evals and pstack-ghcp to the dotfiles managed by chezmoi for GitHub Copilot CLI.

## Tracking

[Issue #157](https://github.com/kkamegawa/dotfiles/issues/157)

## Background

Both upstream projects publish a GitHub Copilot marketplace. The shared chezmoi plugin inventory supports targeting individual tools.

## Design

Declare `eval@github-copilot-evals` and `pstack-ghcp@pstack-ghcp` in `home/.chezmoidata/agent-plugins.yaml` with `tools: [copilot]` on each entry. The existing sync scripts use the Copilot CLI to register marketplaces and install or update plugins during chezmoi application.

## Implementation

Add the two marketplace entries and update the current inventory in the README and both architecture documents.

## Verification

Render the Windows and macOS/Linux sync templates and verify that Copilot selects both entries and Codex skips them. Render the Claude Code settings and confirm that both entries are absent from the marketplace and plugin settings.

## Sources

- [GitHub Copilot Evals](https://github.com/github/evals)
- [pstack-ghcp](https://github.com/TsuyoshiUshio/pstack-ghcp)
