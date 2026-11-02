# Add Windows .NET and Visual Studio data paths to Claude Code permissions

[日本語](https://github.com/kkamegawa/dotfiles/wiki/windows-dotnet-visual-studio-permissions_ja)

## Summary

This plan expands the Windows Claude Code `permissions.additionalDirectories` list with narrowly scoped user-profile paths used by NuGet, .NET global tools, and Visual Studio. Profile paths come from `.chezmoi.homeDir`; Visual Studio instance folders are expanded when the configuration is applied.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #101](https://github.com/kkamegawa/dotfiles/issues/101) |

## Background

Claude Code can request approval when its file tools access paths outside its working directories. On Windows, the managed overlay currently includes Visual Studio and Codex for Visual Studio logs plus per-instance `VSExtensions`, but not the NuGet global packages folder, .NET global tools, or Visual Studio per-user settings and extensions.

## Design

Add the following home-derived paths to the Windows overlay:

- `~/.nuget/packages`
- `~/.dotnet/tools`
- `~/AppData/Local/NuGet/v3-cache`
- `~/AppData/Local/Microsoft/VisualStudio/<instance>/Settings`
- `~/AppData/Local/Microsoft/VisualStudio/<instance>/Extensions`

Preserve the existing log and `VSExtensions` entries and the merge behavior that retains locally configured `additionalDirectories`. Expand the instance-specific `Settings`, `Extensions`, and `VSExtensions` paths with chezmoi `glob` at apply time. Because every `additionalDirectories` entry is writable, keep access limited to these development data folders.

Microsoft documents the Windows locations for [NuGet global packages and HTTP cache](https://learn.microsoft.com/nuget/consume-packages/managing-the-global-packages-and-cache-folders), [.NET global tools](https://learn.microsoft.com/dotnet/core/tools/dotnet-tool-install#installation-locations), [Visual Studio user settings](https://learn.microsoft.com/visualstudio/ide/personalizing-the-visual-studio-ide?view=visualstudio), and [per-user Visual Studio extensions](https://learn.microsoft.com/visualstudio/ide/finding-and-using-visual-studio-extensions?view=visualstudio#manage-extensions). Sources checked on 2026-11-02.

## Implementation phases

1. Add the home-derived NuGet and .NET tool paths plus glob-expanded Visual Studio settings and extension paths to the Windows overlay.
2. Update the English and Japanese Claude configuration documentation with the path purposes and read/write behavior.
3. Apply the managed settings and inspect the rendered and live `permissions.additionalDirectories` entries.

## Verification

Render the Windows configuration and parse the result as JSON. Confirm that the five paths above use the current home directory, that existing Visual Studio/Codex log and `VSExtensions` entries remain, and that local union entries are preserved. Apply the settings to `~/.claude/settings.json` and read back the managed path list.
