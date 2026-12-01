# APM プロファイルを必要なときに更新する

[English](https://github.com/kkamegawa/dotfiles/wiki/manual-apm-profile-updates)

## 概要

APM の依存関係のインストールと更新を、明示的に実行する mise タスクへ移す。候補の検証と、Claude Code、Codex、GitHub Copilot のユーザープロファイルへの反映処理を維持する。

## 関連 Issue

| 種別 | Issue |
| --- | --- |
| 関連する配布設計 | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |

## 背景

現行の chezmoi フックは apply/update のたびに新しい候補フォルダーで依存関係を更新する。Windows での実行例では 318 秒かかった。ロックファイルは候補フォルダーとともに削除されるため、次回は解決済みのコミットを再利用できない。

## 設計

- `mise run apm-profile-install` は初回設定とマニフェストの再適用に使う。前回反映したロックファイルがあれば候補フォルダーへコピーし、マニフェストと整合する固定コミットを再利用する。
- `mise run apm-profile-update` は `apm install --update` で上流の参照を明示的に解決し直す。通常の chezmoi 実行ではローカルのスクリプトとタスク定義を配置する。
- `apm.lock.yaml` はローカルの APM プロファイル状態ディレクトリに保存する。成果物と設定の検証が通り、所有台帳を保存できる場合にロックファイルを更新する。失敗時は前回の反映状態を維持する。
- 既存のマニフェストと 3 つの配布先を使う。利用者が管理するファイルや設定は維持する。プラグインとユーザースコープの登録は候補フォルダーの削除後も利用できる。

ロックファイルによる復元と明示的な参照更新は [APM install のリファレンス](https://microsoft.github.io/apm/reference/cli/install/) を参照する。

## 実装手順

1. PowerShell と Bash の自動フックを配置用スクリプトへ移し、2 つの mise タスクから呼び出す。
2. 保存済みのロックファイルを候補フォルダーに引き継ぎ、既存の反映処理と併せてロックファイルを保存する。
3. アーキテクチャ、セットアップ、運用、トラブルシューティングの文書を更新する。

## 検証

通常の chezmoi apply/update、初回導入、固定コミットでの再適用、明示的な更新、失敗時の復旧を確認する。PowerShell と Bash を隔離したユーザー環境で検証し、候補の削除後も Claude Code と Copilot のユーザースコープの登録が残ることを確認する。
