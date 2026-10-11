# Plan: Manage user-scope winget packages with mise

- Issue: [#62](https://github.com/kkamegawa/dotfiles/issues/62)
- Pull request: [#63](https://github.com/kkamegawa/dotfiles/pull/63)
- Japanese version: [Plan-winget-to-mise_ja](Plan-winget-to-mise_ja)

## Context

On Windows, every app was declared in the WinGet DSC configuration (`reference/windows/configuration.dsc.yaml`) or in `home/run_once_before_10-install-packages.ps1`. On macOS, mise's built-in `brew:` / `brew-cask:` bootstrap package managers already declare packages in `home/dot_config/mise/config.toml.tmpl`.

mise also has a built-in `winget` bootstrap package manager. This plan declares every winget package that installs in **user scope** through it, so Windows follows the same pattern as macOS. winget still installs and upgrades the packages, so existing installs are recognized as-is and nothing is reinstalled.

## Classification rule

| Install location | Managed by |
| --- | --- |
| User scope (`%LOCALAPPDATA%\Microsoft\WinGet\Packages`, `%LOCALAPPDATA%\Programs`, other per-user folders) | mise `winget:` entries |
| `C:\Program Files`, including MSIX apps in `Program Files\WindowsApps` | WinGet DSC |
| Microsoft Store (`msstore` source) | WinGet DSC |
| Bootstrap (chezmoi, mise) | `install.ps1` / `run_once_before_10-install-packages.ps1` and WinGet DSC |
| Fonts | WinGet DSC |

The classification is based on the real install location (uninstall registry entries, install paths, and `winget show --scope user`).

## Packages moved to mise (29)

- CLIs: ghq, fzf, Gitleaks, uv, APM, Edit, azd, AzCopy, Bicep, Komac, 1Password CLI, FFmpeg, youtube-dl, lastexecrecord, Codex CLI, GitHub Copilot CLI (Prerelease), Claude Code CLI, ripgrep, Helm
- GUI apps: VS Code, VS Code Insiders, Azure Storage Explorer, WinSCP, GitHub Desktop, GitHub Copilot App, JetBrains Toolbox, PowerToys, Claude, Microsoft Scout

ripgrep and Helm were installed with winget but were not declared anywhere before.

## Implementation

1. `home/dot_config/mise/config.toml.tmpl`: add `"winget:<PackageIdentifier>" = { os = ["windows"] }` entries under `[bootstrap.packages]`.
2. `reference/windows/configuration.dsc.yaml`: remove the moved resources and explain the split in the header comment.
3. `home/run_once_before_10-install-packages.ps1`: install only `jdx.mise`.
4. New `home/run_once_after_20-mise-install.ps1`: run `mise install` and `mise bootstrap packages apply --yes` once after the first `chezmoi apply`.
   - Reload the persistent PATH first, because mise installed earlier in the same apply is not yet in the current process PATH.
   - Throw when mise is missing or a command returns a nonzero exit code, so chezmoi does not record the `run_once_` script as done after a failure.
5. `home/run_after_20-mise-upgrade.ps1`: also run `mise bootstrap packages apply --yes` on Mondays.
6. `home/.chezmoiignore`: skip the new script on non-Windows hosts.
7. Docs: add `docs/winget_en.md` and `docs/winget_ja.md`; update README, `docs/windows.md`, `docs/architecture.md`, and `docs/operations.md`.

## Verification

- `mise bootstrap packages apply --manager winget --dry-run`: 26 packages are already installed. The other 3 (Claude Code CLI, JetBrains Toolbox, Microsoft Scout) will be installed; they were not installed by the DSC file on the test machine either.
- `winget configure validate` for the DSC file: no issues found.
- PSScriptAnalyzer (Warning/Error): no issues found.
- CI-style `chezmoi init --apply --dry-run` on Windows: succeeded.
