# Keep the latest .NET STS and LTS SDKs on macOS

[日本語](https://github.com/kkamegawa/dotfiles/wiki/latest-dotnet-sts-lts-sdks_ja)

## Summary

Configure macOS mise to track the latest supported .NET SDK channels, STS and LTS. As of 2026-11-14 these are .NET 11 SDK 11.0.100 and .NET 10 SDK 10.0.404. Remove the .NET 8 SDK and older .NET 10 SDKs from the managed roots, keep runtime directories and `~/.dotnet/tools`, and leave Windows configuration unchanged.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #128](https://github.com/kkamegawa/dotfiles/issues/128) |

## Background

The previous macOS configuration selected .NET 10 and .NET 8 and retained exact historical SDK versions. .NET 11 became the latest STS channel on 2026-11-10, while .NET 10 remains the latest LTS channel. .NET 8 support ended on 2026-11-10. The user requested the latest SDK from each supported channel and removal of older SDK installs.

Sources: [.NET 10 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [.NET 11 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/11.0), [mise .NET backend](https://mise.jdx.dev/lang/dotnet.html), and [mise upgrade](https://mise.jdx.dev/cli/upgrade.html).

## Design

- Set the macOS mise request to `dotnet = ["sts", "lts"]`. These aliases follow the newest supported stable channels; on the approval date they resolve to .NET 11 and .NET 10.
- Keep `~/.config/dotfiles/dotnet-retained-sdks.json` empty so exact historical versions are not re-added by the chezmoi template.
- Update the macOS upgrade hook to install and upgrade the requested channels, prune replaced versions, and run `mise prune --tools dotnet` to remove SDKs that are no longer requested. This is scoped to dotnet; Windows PowerShell behavior stays unchanged.
- Remove the legacy .NET 8 SDK directory from `~/.dotnet/sdk` without deleting `~/.dotnet/tools` or runtime directories.
- The mise backend uses a shared .NET root. Removing an SDK version removes its `sdk/<version>` directory; runtime directories are separate.
- Update the English and Japanese macOS SDK management documents and the configuration expectation in the existing test.

## Implementation phases

1. Change the macOS mise channels to `sts` and `lts`, clear exact historical pins, and update the macOS-only upgrade hook to prune replaced and unrequested SDKs.
2. Install the latest STS and LTS SDKs, remove obsolete versions from the managed shared root, and remove only the .NET 8 SDK directory from the legacy user root.
3. Update the English and Japanese design documents and verify configuration, SDK inventory, runtime preservation, and Windows configuration.

## Verification

- Confirm mise resolves the configured channels to SDK 11.0.100 and SDK 10.0.404 on 2026-11-14.
- Confirm `dotnet --list-sdks` for the managed root lists only the latest STS and LTS SDKs after cleanup.
- Confirm `~/.dotnet/sdk` no longer contains .NET 8 while `~/.dotnet/tools` and runtime directories remain.
- Review the updater's macOS branch and confirm the PowerShell/Windows branch is unchanged.
- Run the existing dotnet environment test and shell syntax validation; report automated and live-host checks separately.
