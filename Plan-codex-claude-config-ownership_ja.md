# 計画: Codex と Claude の設定における共通設定とローカル設定の所有権分離

- Issue: [#68](https://github.com/kkamegawa/dotfiles/issues/68)
- English version: [Plan-codex-claude-config-ownership](Plan-codex-claude-config-ownership)

## 背景

`home/dot_codex/config.toml.tmpl` と `home/dot_claude/settings.json.tmpl` は、ファイル全体を chezmoi が所有しています。一方でアプリがこれらのファイルの一部を書き換えます（Codex のアプリバージョン値・プラグイン・プロジェクト trust、Claude のツールが注入するフック・有効化プラグインなど）。すると chezmoi は「前回書き込んだ後にファイルが変更された」ことを検出して上書き確認を出します。TTY がないと失敗し（`could not open a new TTY`）、yes と答えるとアプリが書いたキーが失われます。

## 所有権モデル

| 層 | 内容 | 所有者 |
| --- | --- | --- |
| common | OS 非依存の共通設定（サブエージェント、モデル、承認方針、許可ドメイン） | リポジトリ |
| os overlay | Windows / macOS / Linux 固有（パス、sandbox、notify、権限リスト） | リポジトリ（テンプレートから描画） |
| local | アプリ更新値、プラグイン、プロジェクト trust、注入されたフック | ローカルマシン（マージしない） |

リポジトリは管理キーの断片だけを持ちます。`chezmoi apply` のたびに断片を実ファイルへマージし、それ以外のキーには触れません。

## マージ規則

- スカラーとテーブル: 管理キーがローカル値を上書きします。
- 配列: 和集合にします。管理側の要素は必ず存在し、ローカルの追加要素は残ります。パスを指定して置換にもできます。
- コメント、キーの順序、管理外キーは保持します。
- 冪等: 結果が変わらなければ書き込みません。既存ファイルが不正なら、上書きせずに中断します。
- 既存ファイルのモードは維持し、Unix で新規作成するときは `600` にします。書き込みはアトミックで、UTF-8（BOM なし）です。

## 方式

`run_after` スクリプト（`run_after_20-mise-upgrade.*` と同様に `.sh` と `.ps1`）が、`uv run --script` で `scripts/merge_config.py` を呼びます。依存の `tomlkit` はバージョンを固定します。実ファイルは chezmoi が追跡する対象ではないため、上書き確認は発生しません。

chezmoi 標準の `modify_` テンプレートも検討しました。追加依存は要りませんが、ファイルを再シリアライズするためコメントが失われ、同じ「最後に書いた状態」チェックに掛かると見込まれます。方式を確定する前に、スパイクで確認します。

## 実装

1. スパイク: 一時 HOME で `modify_` の状態チェックの挙動を確認します（子 Issue #69）。
2. 設計書: `docs/ai-tool-config.md` と `docs/ai-tool-config_ja.md` を追加し、`docs/architecture.md` の AI ツール表を更新します（#70）。
3. ヘルパー: `scripts/merge_config.py`、pytest のケース、`lint.yml` の ubuntu/windows ジョブ（#71）。
4. Codex: `home/.chezmoitemplates` に管理断片を置き、描画した管理ファイルと `run_after` スクリプトを作ります。`node_repl`、`marketplaces.*`、`plugins.*`、`BROWSER_USE_*` は管理から除外し、`dot_codex/config.toml.tmpl` を削除します（#72）。
5. Claude: `permissions`、`sandbox`、`statusLine`、`env` などを管理し、`hooks` と `enabledPlugins` はローカルのままにします。Windows/Unix の分岐を overlay に移し、重複する `attribution` キーを削除し、`dot_claude/settings.json.tmpl` を削除します（#73）。

## 検証

- ヘルパーの単体テスト: 空ファイル、アプリ追加キーの保持、配列の和集合、不正入力、冪等性、CRLF、Windows パス。
- CI: ubuntu と windows でテストを実行します。
- 実ファイルをコピーした一時 HOME で、`--check` の出力と実際のマージを確認します。
- macOS と Windows でメンテナーが `chezmoi apply` を手動実行し、確認が出ないこと、管理キーが反映されること、アプリ所有のキーが変わらないことを確認します。
