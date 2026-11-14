# Keep the latest .NET STS and LTS SDKs on macOS

[日本語](https://github.com/kkamegawa/dotfiles/wiki/latest-dotnet-sts-lts-sdks_ja)

## Summary

Configure macOS mise to track the latest supported .NET SDK channels, STS and LTS. As of 2026-11-14 these are .NET 11 SDK 11.0.100 and .NET 10 SDK 10.0.404. Remove the .NET 8 SDK and older .NET 10 SDKs from the managed roots. Keep only the newest runtime patch for each installed SDK major, remove runtimes for uninstalled SDK majors from the managed and legacy user roots, preserve `~/.dotnet/tools`, and leave Windows configuration unchanged.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #128](https://github.com/kkamegawa/dotfiles/issues/128) |

## Background

The previous macOS configuration selected .NET 10 and .NET 8 and retained exact historical SDK versions. .NET 11 became the latest STS channel on 2026-11-10, while .NET 10 remains the latest LTS channel. .NET 8 support ended on 2026-11-10. The user requested the latest SDK from each supported channel and removal of older SDK installs, then expanded the scope to remove older shared runtimes too.

Sources: [.NET 10 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [.NET 11 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/11.0), [mise .NET backend](https://mise.jdx.dev/lang/dotnet.html), and [mise upgrade](https://mise.jdx.dev/cli/upgrade.html).

## Design

- Set the macOS mise request to `dotnet = ["sts", "lts"]`. These aliases follow the newest supported stable channels; on the approval date they resolve to .NET 11 and .NET 10.
- The chezmoi template validates the legacy `dotnet-retained-sdks.json` manifest but ignores its version entries under the latest-only policy, so existing pins cannot re-add old SDKs.
- Update the macOS upgrade hook to install and upgrade the requested channels, prune replaced versions, and run `mise prune --tools dotnet` to remove SDKs that are no longer requested. This is scoped to dotnet; Windows PowerShell behavior stays unchanged.
- Remove the legacy .NET 8 SDK directory from `~/.dotnet/sdk`; runtime cleanup also removes versioned runtime and `host/fxr` directories while preserving `~/.dotnet/tools`.
- In the shared mise root, keep the highest installed patch for each runtime family and SDK major still installed; remove older runtime patches and runtime majors with no SDK. Apply the same major cleanup to `~/.dotnet`, preserving `~/.dotnet/tools`.
- Remove only versioned runtime and `host/fxr` directories; preserve runtime families and user data outside the targeted roots.
- Update the English and Japanese macOS SDK management documents and the configuration expectation in the existing test.

## Implementation phases

1. Change the macOS mise channels to `sts` and `lts`, clear exact historical pins, and update the macOS-only upgrade hook to prune replaced and unrequested SDKs and old runtimes.
2. Install the latest STS and LTS SDKs, remove obsolete SDK/runtime versions from the managed shared root, and remove the legacy .NET 8 SDK/runtime while preserving `~/.dotnet/tools`.
3. Update the English and Japanese design documents and verify configuration, SDK and runtime inventory, retained tools, and unchanged Windows configuration.

## Verification

Observed on 2026-11-14:

- `mise latest dotnet@sts` resolved to 11.0.100; `mise latest dotnet@lts` resolved to 10.0.404.
- `mise install dotnet@sts dotnet@lts` succeeded; 11.0.100 was installed and 10.0.404 was already installed.
- `mise prune --dry-run --tools dotnet` listed exactly eight obsolete SDK versions for removal. `mise prune --tools dotnet --yes` removed them.
- `dotnet --list-sdks` lists only 10.0.404 and 11.0.100 in the managed root.
- A read-only runtime-prune preview listed the obsolete versions before deletion. After applying cleanup, `dotnet --list-runtimes` reports only .NET 10.0.15 and 11.0.0 for both `Microsoft.NETCore.App` and `Microsoft.AspNetCore.App`; `host/fxr` contains only 10.0.15 and 11.0.0.
- No versioned runtimes remain under legacy `~/.dotnet`; `~/.dotnet/tools` remains populated (18 entries). The only SDK previously present in legacy `~/.dotnet/sdk`, 8.0.404, was removed.
- `sh -n` for the macOS updater and `git diff --check` passed. The automated dotnet environment tests were not run.
- The local Wiki route validator passed for both language pages and Home indexes. The published English page rendered successfully in GitHub Wiki; the paired Japanese page is present in the Wiki page list.
