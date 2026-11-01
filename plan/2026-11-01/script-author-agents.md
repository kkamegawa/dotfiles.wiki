# スクリプト作成サブエージェント

## 概要

Codex、Claude Code、GitHub Copilot CLI の個人設定に、スクリプト作成を担当するサブエージェントを配布する。3製品で共通の作成・検証ルールを使用し、各製品の定義形式に展開する。

## 関連 Issue

| 種別 | Issue |
| --- | --- |
| 親 | [Issue #96](https://github.com/kkamegawa/dotfiles/issues/96) |
| Codex・Claude Code | [Issue #97](https://github.com/kkamegawa/dotfiles/issues/97) |
| Copilot CLI | [Issue #98](https://github.com/kkamegawa/dotfiles/issues/98) |
| 検証・文書 | [Issue #99](https://github.com/kkamegawa/dotfiles/issues/99) |

## 設計

- ドキュメントの実行例は、ユーザーまたは実行環境の指定がなければ Bash と PowerShell 7 の両方を用意する。Azure のコマンド例は Azure CLI を使用する。
- 独立したスクリプトは、対象の Windows、Linux、macOS、シェル、既存規約に合わせる。複数形式が同じ操作を提供する場合は入力、出力、終了状態、エラー処理を揃える。
- 共通ルールを chezmoi テンプレートにまとめ、Codex の TOML、Claude Code と Copilot CLI の Markdown 定義を生成する。
- 各製品の指示から担当エージェントへ委任し、委任できない場合にも定義のルールを参照する。
- Copilot CLI は個人用エージェントディレクトリへ配置し、既存の APM 管理リンクを変更しない。既存のローカル変更を保持する。

## 実装と検証

1. Codex と Claude Code のエージェントを追加する。
2. Copilot CLI のエージェントを追加する。
3. 共有ルール、3製品の形式と配布先、利用可能なプラットフォームの展開を検証し、関連文書を更新する。

検証結果では、実行した環境と未検証の環境を区別する。実サービスを操作する検証は、この計画自体からは許可しない。
