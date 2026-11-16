# Codex と Claude Code の相互レビュー設定

[English](codex-claude-reciprocal-review)

## 概要

Claude Code では公式 Codex プラグインを使い、Codex では専用 MCP ツール経由で Claude CLI を起動します。両方向で明示的なレビュー依頼から起動し、既存のログインを使用します。

## 追跡

| 種別 | Issue |
| --- | --- |
| 親 Issue | [#132](https://github.com/kkamegawa/dotfiles/issues/132) |
| Claude Code 設定 | [#133](https://github.com/kkamegawa/dotfiles/issues/133) |
| Codex MCP | [#134](https://github.com/kkamegawa/dotfiles/issues/134) |
| 検証と文書 | [#135](https://github.com/kkamegawa/dotfiles/issues/135) |

## 背景

別のハーネスから CLI を起動すると、ユーザー設定、認証、実行状態へのアクセスが制限されることがあります。専用の入口で各 CLI を既存アカウントから初期化し、レビュー処理を対象の入力に限定します。

## 設計

- 公式プラグインの設定がない場合は有効を既定とし、ローカルで明示的に無効にした場合はその値を保持します。Unix ではインストール済み companion の `review`、`status`、`result`、`cancel` を shell sandbox の例外に登録します。導入済みの版の scripts ディレクトリを Claude Code の作業ディレクトリに加え、ファイル編集と Unix shell sandbox からの書き込みを拒否します。適用時に旧版向けのパスと例外を差し替えます。ネイティブ Windows では Git Bash で公式コマンドを実行します。
- companion と broker はホスト上で初期化します。Codex のレビュー中の shell 権限は読み取り専用にし、権限昇格を要求しません。前景・背景の呼び出しは公式プラグインのライフサイクルが渡す状態ディレクトリを使います。
- ローカルの Codex CLI とデスクトップは stdio MCP 登録を共有します。適用時に Node と Claude の実行ファイルを解決します。ツールは合計 128 KiB までの差分と任意の周辺コードを受け取り、空の一時ディレクトリから既存認証、safe mode、ツール無効、セッション保存無効、Sonnet・medium、１ターンで Claude を起動します。
- 起動元マーカーで公式 Codex プラグインからの呼び戻しを拒否します。Claude の結果を解析し、失敗を区別して返します。Claude の上限は 240 秒、MCP 呼び出しの上限は 270 秒です。

## 実装段階

1. Claude Code の設定マージとプラグインの例外管理を追加します。
2. stdio ツールと Codex の管理設定を実装します。
3. ローカルの両方向のレビューを検証し、構成ガイドを更新します。

## 検証

macOS・Linux・Windows の設定マージで、旧版ルールの除去、無関係な設定の保持、明示的な無効化を確認します。Codex レビューの前景・背景実行、状態・結果取得、取消、後始末を確認します。既知の不具合と上限に近い入力を Codex の両クライアントから Claude に渡し、エラー、取消、sandbox の境界、再帰防止を検証します。
