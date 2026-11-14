# macOS では .NET の STS / LTS 最新版 SDK のみを保持

[English](https://github.com/kkamegawa/dotfiles/wiki/latest-dotnet-sts-lts-sdks)

## 概要

macOS の mise で、サポート中の .NET SDK チャネルである STS と LTS の最新版を管理します。2026-11-14 時点では .NET 11 SDK 11.0.100 と .NET 10 SDK 10.0.404 です。管理対象ルートから .NET 8 SDK と古い .NET 10 SDK を削除し、runtime ディレクトリと `~/.dotnet/tools` を維持します。Windows の設定は変更しません。

## 関連 Issue

| 種別 | Issue |
|---|---|
| 親 | [Issue #128](https://github.com/kkamegawa/dotfiles/issues/128) |

## 背景

従来の macOS 設定は .NET 10 と .NET 8 を選び、過去の SDK を完全バージョンで保持していました。2026-11-10 に .NET 11 が最新 STS チャネルとなり、.NET 10 は最新 LTS チャネルのままです。.NET 8 のサポートも 2026-11-10 に終了しました。ユーザーはサポート中の各チャネルの最新版 SDK と、古い SDK の削除を依頼しました。

資料: [.NET 10 ダウンロード](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)、[.NET 11 ダウンロード](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)、[mise .NET backend](https://mise.jdx.dev/lang/dotnet.html)、[mise upgrade](https://mise.jdx.dev/cli/upgrade.html)。

## 設計

- macOS の mise 要求を `dotnet = ["sts", "lts"]` にします。この alias は、サポート中の最新安定チャネルを追跡します。承認日現在は .NET 11 と .NET 10 です。
- chezmoi template が過去の完全 SDK バージョンを追加しないよう、`~/.config/dotfiles/dotnet-retained-sdks.json` は空にします。
- macOS の更新 hook は要求チャネルを導入・更新し、置き換えた SDK を prune した後、`mise prune --tools dotnet` を実行して要求されていない SDK を削除します。対象は dotnet に限定し、Windows PowerShell の動作は維持します。
- legacy な `~/.dotnet/sdk` から .NET 8 SDK のディレクトリだけを削除し、`~/.dotnet/tools` と runtime ディレクトリは維持します。
- mise backend は .NET の共有 root を使います。SDK の削除は `sdk/<version>` ディレクトリを削除し、runtime ディレクトリは別に管理します。
- 英語・日本語の macOS SDK 管理文書と、既存テストの設定値を更新します。

## 実装フェーズ

1. macOS の mise チャネルを `sts` と `lts` に変更し、古い SDK 固定を空にして、macOS 専用更新 hook で置き換え済み・未要求の SDK を prune します。
2. STS と LTS の最新版 SDK を導入し、管理対象共有 root の旧バージョンを削除します。legacy なユーザー root からは .NET 8 SDK ディレクトリだけを削除します。
3. 英語・日本語の設計文書を更新し、設定、SDK inventory、runtime の保持、Windows 設定を確認します。

## 検証

2026-11-14 に次を確認しました。

- `mise latest dotnet@sts` は 11.0.100、`mise latest dotnet@lts` は 10.0.404 を返しました。
- `mise install dotnet@sts dotnet@lts` は成功しました。11.0.100 は新規導入され、10.0.404 は導入済みでした。
- `mise prune --dry-run --tools dotnet` は削除対象の旧 SDK を8件表示しました。`mise prune --tools dotnet --yes` で削除しました。
- 管理対象 root の `dotnet --list-sdks` は 10.0.404 と 11.0.100 だけになりました。
- legacy な `~/.dotnet/sdk` にあった唯一の SDK 8.0.404 を削除しました。`~/.dotnet/tools` は残り、共有 runtime root には .NET 8 / 10 / 11 の runtime が残っています。
- macOS updater の `sh -n` と `git diff --check` は成功しました。dotnet environment の自動テストは実行していません。
- 両言語のページと Home index について Wiki route のローカル検証は成功しました。公開済み英語ページは GitHub Wiki 上に表示され、日本語の対応ページも Wiki のページ一覧にあります。
