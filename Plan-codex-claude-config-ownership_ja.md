# 計画: Codex と Claude の設定における共通設定とローカル設定の所有権分離

- Issue: [#68](https://github.com/kkamegawa/dotfiles/issues/68)
- Pull request: [#74](https://github.com/kkamegawa/dotfiles/pull/74)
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
- 配列: 管理値で置換します。ただし宣言した和集合パス（Claude の `permissions.*`、sandbox の各リスト、`hooks.<event>`）では、管理側の要素は必ず存在し、ローカルの追加要素は残ります。
- リポジトリのフックスクリプトを実行する Claude のフックエントリは、リポジトリ所有です。削除して断片から再追加します。それ以外のフックエントリは保持します。
- 冪等: 2回目の apply では何も変わりません。既存ファイルが不正な場合は、上書きせずに apply が失敗します。
- ファイルモードは維持します（Codex は `private_` で `600`）。結果は再シリアライズされるため、最初の apply でコメントが消え、テーブルがインデントし直され、キーが並べ替えられます。

## 方式

各ファイルは chezmoi の `modify_` テンプレート（`chezmoi:modify-template` マーカーを持ち、`.tmpl` 拡張子なし）で生成します。chezmoi は現在のファイルを `.chezmoi.stdin` として渡します。テンプレートは `fromToml` / `fromJson` で解析し、管理断片をマージして結果を出力します。実行時にインタープリタ、uv、Python は不要で、同じソースが Windows、macOS、Linux/WSL、Dev Container で動きます。

スパイクの結果（#69）: 通常のファイルはアプリの編集後に `has changed since chezmoi last wrote it` の確認が出ますが、`modify_` ファイルでは出ません。これにより、uv/tomlkit のヘルパーを `run_after` スクリプトから呼ぶ当初案をやめました。テンプレート方式で受け入れたコストは、コメントが消えることとキーが並べ替えられることです。

## 実装

1. スパイク: 一時 HOME で `modify_` の状態チェックの挙動を確認します（#69、完了）。
2. 設計書: `docs/ai-tool-config.md` と `docs/ai-tool-config_ja.md` を追加し、`docs/architecture.md` の AI ツール表と README を更新します（#70）。
3. 共通ロジックとテスト: `home/.chezmoitemplates/merge/deep`（和集合パス付きのディープマージ）、`scripts/tests/test_config_merge.py`、`lint.yml` の ubuntu/windows 向け `config-merge-tests` ジョブ（#71）。
4. Codex: 断片 `codex/{paths,common.toml,darwin.toml,linux.toml,windows.toml}` と `dot_codex/modify_private_config.toml`。`node_repl`、`marketplaces.*`、`plugins.*`、`projects.*` はローカルのままにし、`dot_codex/config.toml.tmpl` を削除します（#72）。
5. Claude: 断片 `claude/{paths,common.json,unix.json,windows.json}` と `dot_claude/modify_settings.json`。`enabledPlugins` と他ツールのフックはローカルのままにし、重複する `attribution` キーと `dot_claude/settings.json.tmpl` を削除します（#73）。

## 検証

- テスト（13ケース）: 新規ファイル、アプリ所有キーの保持、管理値の優先（`false` を含む）、整数が整数のままであること、配列の和集合とフックの所有権、冪等性、不正入力で失敗してもファイルが変わらないこと、OS overlay。
- CI: ubuntu と windows でテストを実行します。
- 実ファイルのコピーで、旧テンプレートが出力していた全キーが同じ値を保ち、既存キーが失われないことを確認します。
- macOS と Windows でメンテナーが `chezmoi apply` を手動実行し、確認が出ないこと、管理キーが反映されること、アプリ所有のキーが変わらないことを確認します。
