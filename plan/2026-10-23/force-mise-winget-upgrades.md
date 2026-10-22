# Force upgrades for mise-managed WinGet packages

[日本語](force-mise-winget-upgrades_ja)

## Summary

Always pass `--force` when the Windows chezmoi update script upgrades installed WinGet packages declared in mise. This lets WinGet replace modified portable-package contents instead of stopping with `0x8A150057`.

## Tracking

| Type | Issue |
| --- | --- |
| Fix | [Issue #75](https://github.com/kkamegawa/dotfiles/issues/75) |

## Background

mise 2026.10.14 builds WinGet upgrade arguments internally and exposes no additional-argument or force option for `mise bootstrap packages upgrade`. A modified 1Password CLI portable package stops the Windows update hook. `--force` permits replacement of those modified contents.

## Design

`home/run_after_20-mise-upgrade.ps1` obtains package IDs, installed states, and requested versions through `mise bootstrap packages status --json`. It selects only available WinGet packages that are installed and desired present, refreshes WinGet sources once, and calls `winget upgrade --id <ID> --exact --force` for each selected package.

Each upgrade preserves silent execution, source/package agreement acceptance, disabled interaction, and any explicit version pin. Exit code `0x8A15002B` means no applicable upgrade and succeeds. Other query, source-refresh, and installer failures stop the script with useful context. Missing packages remain the responsibility of the existing bootstrap apply step.

The mise package declarations, runtime install/upgrade, bootstrap apply, and macOS/Linux behavior stay as configured. Package IDs are read from mise rather than duplicated in the script. Automated verification uses mocked commands and does not upgrade applications.

## Implementation phases

1. Record the approved plan and tracking issue, then implement the WinGet upgrade function in the Windows update script.
2. Verify exact-ID and force arguments, installed-state filtering, version pins, no-op exits, and error propagation. Run PowerShell parsing and PSScriptAnalyzer on changed PowerShell files.

## Verification

Use focused command stubs to cover installed and missing packages, pinned and latest requests, unavailable/empty managers, failed or invalid status output, failed source refresh, successful upgrades, no applicable upgrades, and failed installers. Confirm the existing mise install/upgrade/apply commands still execute in order. Check the working-tree diff for unrelated changes.
