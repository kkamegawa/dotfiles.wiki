# mise 管理の WinGet パッケージを強制更新

[English](force-mise-winget-upgrades)

## 概要

Windows の chezmoi 更新スクリプトで、mise に宣言された導入済み WinGet パッケージを更新するとき、常に `--force` を指定します。portable パッケージの内容が変更されていても、`0x8A150057` で停止せず WinGet が置き換えられるようにします。

## 関連 Issue

| 種別 | Issue |
| --- | --- |
| 修正 | [Issue #75](https://github.com/kkamegawa/dotfiles/issues/75) |

## 背景

mise 2026.10.14 は WinGet の更新引数を内部で組み立てており、`mise bootstrap packages upgrade` に追加引数や force のオプションがありません。1Password CLI の portable パッケージの内容変更で Windows の更新フックが停止します。`--force` は変更された内容の置き換えを許可します。

## 設計

`home/run_after_20-mise-upgrade.ps1` で `mise bootstrap packages status --json` からパッケージ ID、導入状態、指定バージョンを取得します。利用可能な WinGet の導入済み・存在を要求するパッケージだけを選び、WinGet ソースを一度更新してから、対象ごとに `winget upgrade --id <ID> --exact --force` を実行します。

更新ではサイレント実行、ソースとパッケージの契約への同意、対話の無効化、明示的なバージョン指定を維持します。終了コード `0x8A15002B` は適用可能な更新なしとして成功扱いにします。それ以外の照会・ソース更新・インストーラーの失敗では、状況が分かるエラーで停止します。未導入パッケージは既存の bootstrap apply が扱います。

mise のパッケージ宣言、ランタイムの導入・更新、bootstrap apply、macOS/Linux の動作は既存設定を維持します。パッケージ ID はスクリプトに重複定義せず mise から取得します。自動検証ではコマンドを模擬し、実際のアプリは更新しません。

## 実装手順

1. 承認済み計画と関連 Issue を登録し、Windows の更新スクリプトに WinGet 更新関数を実装します。
2. 完全一致と force の引数、導入状態による絞り込み、バージョン指定、更新不要時の終了、エラー伝播を検証します。変更した PowerShell ファイルの構文確認と PSScriptAnalyzer を実行します。

## 検証

コマンドのスタブを使い、導入済み・未導入、バージョン指定・latest、利用不可・空のマネージャー、状態取得の失敗・不正な出力、ソース更新失敗、更新成功、更新不要、インストーラー失敗を検証します。既存の mise install/upgrade/apply が所定の順序で実行されることを確認します。作業ツリーの差分に無関係な変更がないことを確認します。
