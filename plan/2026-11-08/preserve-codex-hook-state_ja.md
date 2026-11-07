# Codex 設定マージ時に hook state を保持する

[English](https://github.com/kkamegawa/dotfiles/wiki/preserve-codex-hook-state)

## 概要

chezmoi がリポジトリ管理のフックをマージするとき、Codex のローカルな `hooks.state` メタデータを維持します。通常のフックイベントは引き続き配列として検証し、他のハンドラーも保持します。

## 関連情報

この不具合に該当する既存の追跡 Issue は見つかりませんでした。

## 背景

Codex は `config.toml` の `[hooks.state.*]` にフックの信頼情報を保存します。これはイベント配列ではなくマップです。共有フックマージ処理が `hooks` 配下のすべてのキーをイベントとして扱ったため、`Existing hook event must be an array` で失敗し、`chezmoi apply` を完了できませんでした。

## 設計

Codex の `hooks.state` マップだけを通常のイベント処理から除外します。現在の設定内の値を変更せず、通常イベントの配列検証と管理対象ハンドラーの調整は維持します。`hooks.state` を含む設定を使った回帰テストを追加し、値が適用後も保持されることを確認します。

## 実装フェーズ

1. 共有マージテンプレートを変更し、Codex の `hooks.state` を保持しながら通常イベントの検証を維持します。
2. `hooks.state` を含む設定を適用する回帰テストを追加し、信頼情報が変わらないことを確認します。

## 検証

実際の Codex 設定に対する `chezmoi apply --dry-run` は成功し、`git diff --check` も成功しました。Python shim にバージョンが設定されていないため、Python の回帰テストは実行できませんでした。また、`uv` による単体 Python ランタイムのダウンロードもこの環境では失敗しました。
