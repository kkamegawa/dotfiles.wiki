Welcome to the dotfiles wiki! This index groups approved implementation plans by area.

[日本語](https://github.com/kkamegawa/dotfiles/wiki/Home_ja)

## Package management

| Plan | Date | Tracking | 日本語 |
| --- | --- | --- | --- |
| [Manage user-scope winget packages with mise](https://github.com/kkamegawa/dotfiles/wiki/Plan-winget-to-mise) | 2026-10-12 | [Issue #62](https://github.com/kkamegawa/dotfiles/issues/62) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/Plan-winget-to-mise_ja) |
| [Force upgrades for mise-managed WinGet packages](https://github.com/kkamegawa/dotfiles/wiki/force-mise-winget-upgrades) | 2026-10-23 | [Issue #75](https://github.com/kkamegawa/dotfiles/issues/75) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/force-mise-winget-upgrades_ja) |
| [Update macOS Homebrew casks during chezmoi updates](https://github.com/kkamegawa/dotfiles/wiki/update-homebrew-casks-on-chezmoi-update) | 2026-11-03 | [Issue #6](https://github.com/kkamegawa/dotfiles/issues/6) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/update-homebrew-casks-on-chezmoi-update_ja) |
| [Install Apple Container from Apple's signed package](https://github.com/kkamegawa/dotfiles/wiki/install-apple-container-signed-package) | 2026-11-03 | [Issue #105](https://github.com/kkamegawa/dotfiles/issues/105) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/install-apple-container-signed-package_ja) |

## Agent configuration

| Plan | Date | Tracking | 日本語 |
| --- | --- | --- | --- |
| [Fix the MicrosoftDocs plugin declaration](https://github.com/kkamegawa/dotfiles/wiki/microsoftdocs-marketplace) | 2026-12-20 | [Issue #173](https://github.com/kkamegawa/dotfiles/issues/173) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/microsoftdocs-marketplace_ja) |
| [Separate shared and local ownership for Codex and Claude configs](https://github.com/kkamegawa/dotfiles/wiki/Plan-codex-claude-config-ownership) | 2026-10-19 | [Issue #68](https://github.com/kkamegawa/dotfiles/issues/68) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/Plan-codex-claude-config-ownership_ja) |
| [Script author subagent (Japanese-only plan)](https://github.com/kkamegawa/dotfiles/wiki/script-author-agents) | 2026-11-01 | [Issue #96](https://github.com/kkamegawa/dotfiles/issues/96) | — |
| [Add Windows .NET and Visual Studio data paths to Claude Code permissions](https://github.com/kkamegawa/dotfiles/wiki/windows-dotnet-visual-studio-permissions) | 2026-11-02 | [Issue #101](https://github.com/kkamegawa/dotfiles/issues/101) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/windows-dotnet-visual-studio-permissions_ja) |
| [Refresh APM skills into native user profiles during chezmoi apply](https://github.com/kkamegawa/dotfiles/wiki/apm-user-profile-staged-updates) | 2026-11-03 | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/apm-user-profile-staged-updates_ja) |
| [Accept APM local installation metadata in staged outputs](https://github.com/kkamegawa/dotfiles/wiki/apm-local-installation-metadata) | 2026-11-08 | [Issue #109](https://github.com/kkamegawa/dotfiles/issues/109) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/apm-local-installation-metadata_ja) |
| [Preserve Codex hook state during config merge](https://github.com/kkamegawa/dotfiles/wiki/preserve-codex-hook-state) | 2026-11-08 | — | [日本語](https://github.com/kkamegawa/dotfiles/wiki/preserve-codex-hook-state_ja) |
| [Configure reciprocal reviews between Codex and Claude Code](https://github.com/kkamegawa/dotfiles/wiki/codex-claude-reciprocal-review) | 2026-11-16 | [#132](https://github.com/kkamegawa/dotfiles/issues/132) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/codex-claude-reciprocal-review_ja) |
| [Run APM profile updates on demand](https://github.com/kkamegawa/dotfiles/wiki/manual-apm-profile-updates) | 2026-12-01 | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/manual-apm-profile-updates_ja) |
| [Add GitHub Copilot Evals and pstack-ghcp to Copilot CLI](https://github.com/kkamegawa/dotfiles/wiki/copilot-only-plugins) | 2026-12-12 | [Issue #157](https://github.com/kkamegawa/dotfiles/issues/157) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/copilot-only-plugins_ja) |
| [Manage all TFSUG.JP plugins and standalone skills](https://github.com/kkamegawa/dotfiles/wiki/all-tfsugjp-plugins-and-standalone-skills) | 2026-12-12 | [Issue #159](https://github.com/kkamegawa/dotfiles/issues/159) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/all-tfsugjp-plugins-and-standalone-skills_ja) |
| [Work tracking for three agents](https://github.com/kkamegawa/dotfiles/wiki/agent-work-tracking) | 2026-12-12 | [Issue #163](https://github.com/kkamegawa/dotfiles/issues/163) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/agent-work-tracking_ja) |
| [Recover from Windows marketplace activation failures](https://github.com/kkamegawa/dotfiles/wiki/codex-marketplace-activation) | 2026-12-13 | [Issue #165](https://github.com/kkamegawa/dotfiles/issues/165) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/codex-marketplace-activation_ja) |

## Development environment

| Plan | Date | Tracking | 日本語 |
| --- | --- | --- | --- |
| [Exclude ~/.ssh from chezmoi in dev containers](https://github.com/kkamegawa/dotfiles/wiki/devcontainer-ssh-ignore) | 2026-12-05 | [Issue #143](https://github.com/kkamegawa/dotfiles/issues/143) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/devcontainer-ssh-ignore_ja) |
| [Keep machine-local SSH hosts outside chezmoi](https://github.com/kkamegawa/dotfiles/wiki/machine-local-ssh-hosts) | 2026-12-03 | [Issue #142](https://github.com/kkamegawa/dotfiles/issues/142) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/machine-local-ssh-hosts_ja) |
| [Unify macOS development environments across CLI, IDEs, and agents](https://github.com/kkamegawa/dotfiles/wiki/macos-environment-consistency) | 2026-10-26 | [Issue #83](https://github.com/kkamegawa/dotfiles/issues/83) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/macos-environment-consistency_ja) |
| [Keep the latest .NET STS and LTS SDKs on macOS](https://github.com/kkamegawa/dotfiles/wiki/latest-dotnet-sts-lts-sdks) | 2026-11-14 | [Issue #128](https://github.com/kkamegawa/dotfiles/issues/128) | [日本語](https://github.com/kkamegawa/dotfiles/wiki/latest-dotnet-sts-lts-sdks_ja) |
