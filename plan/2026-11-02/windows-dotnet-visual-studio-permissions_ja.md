# Claude Code の Windows .NET / Visual Studio データへの権限を追加

[English](https://github.com/kkamegawa/dotfiles/wiki/windows-dotnet-visual-studio-permissions)

## 概要

この計画では、NuGet、.NET global tools、Visual Studioで使うユーザープロファイル内のパスを、Windows版Claude Codeの `permissions.additionalDirectories` に追加します。対象パスは `.chezmoi.homeDir` から組み立て、Visual Studioのインスタンス別フォルダーは設定適用時に展開します。

## 対応Issue

| 種別 | Issue |
|---|---|
| 親Issue | [Issue #101](https://github.com/kkamegawa/dotfiles/issues/101) |

## 背景

Claude Codeのファイルツールが作業フォルダー外のパスにアクセスすると、許可を求めることがあります。現在のWindows overlayにはVisual StudioとCodex for Visual Studioのログ、およびインスタンス別の `VSExtensions` がありますが、NuGetのglobal packages、.NET global tools、Visual Studioのユーザー設定と拡張機能は含まれていません。

## 設計

Windows overlayに次のホームディレクトリ由来のパスを追加します。

- `~/.nuget/packages`
- `~/.dotnet/tools`
- `~/AppData/Local/NuGet/v3-cache`
- `~/AppData/Local/Microsoft/VisualStudio/<instance>/Settings`
- `~/AppData/Local/Microsoft/VisualStudio/<instance>/Extensions`

既存のログと `VSExtensions` の設定、およびローカルの `additionalDirectories` を保持するマージ動作は維持します。インスタンス名を含む `Settings`、`Extensions`、`VSExtensions` は、chezmoiの `glob` で適用時に展開します。`additionalDirectories` に登録した場所は書き込みも可能になるため、アクセス範囲を必要な開発データのフォルダーに限定します。

Microsoftの資料では、Windowsの[NuGet global packagesとHTTP cache](https://learn.microsoft.com/nuget/consume-packages/managing-the-global-packages-and-cache-folders)、[.NET global tools](https://learn.microsoft.com/dotnet/core/tools/dotnet-tool-install#installation-locations)、[Visual Studioユーザー設定](https://learn.microsoft.com/visualstudio/ide/personalizing-the-visual-studio-ide?view=visualstudio)、[ユーザー単位のVisual Studio拡張機能](https://learn.microsoft.com/visualstudio/ide/finding-and-using-visual-studio-extensions?view=visualstudio#manage-extensions)の場所が説明されています。確認日: 2026-11-02。

## 実装フェーズ

1. ホームディレクトリ由来のNuGet/.NETツールのパスと、Visual Studio設定・拡張機能のglob展開をWindows overlayに追加します。
2. パスの用途と読み書き可能であることをClaude設定の英語・日本語ドキュメントに記載します。
3. 管理設定を適用し、描画結果と稼働中の `permissions.additionalDirectories` を確認します。

## 検証

Windows設定を描画してJSONとして解析します。上記5パスが現在のホームディレクトリから作られ、既存のVisual Studio/Codexのログと `VSExtensions` が残り、ローカル配列項目もマージされることを確認します。最後に設定を `~/.claude/settings.json` へ適用し、管理対象のパス一覧を読み戻します。
