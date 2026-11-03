# chezmoi apply 時に APM スキルをネイティブなユーザープロファイルへ更新

[English](https://github.com/kkamegawa/dotfiles/wiki/apm-user-profile-staged-updates)

## 概要

選択した APM リポジトリを chezmoi 管理のユーザーマニフェストで管理します。各 `chezmoi apply` で隔離した候補ツリーに更新し、APM と出力の検証が成功した後にのみ、ネイティブなユーザープロファイルへ反映します。Codex と Copilot は `~/.agents/skills` を共有し、Claude Code は `~/.claude/skills` を使います。marketplace 以外の既存 Copilot 設定も利用可能な状態に保ち、シンボリックリンクに依存しません。

## トラッキング

| 種類 | Issue |
|---|---|
| 親 Issue | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |
| 子 Issue | [Issue #108](https://github.com/kkamegawa/dotfiles/issues/108) |
| 子 Issue | [Issue #109](https://github.com/kkamegawa/dotfiles/issues/109) |
| 子 Issue | [Issue #110](https://github.com/kkamegawa/dotfiles/issues/110) |

## 背景

現在の `home/apm.yml` には、選択したプロファイルに必要な数を超える marketplace 依存関係があります。APM の一度限りのセットアップスクリプトは `~/.github/agents` と `~/.copilot/skills` にシンボリックリンクを作成しますが、chezmoi apply のたびに APM 依存関係を更新するものではありません。Windows 環境や利用するツールによって、シンボリックリンクの扱いにも差があります。

対象プロファイルでは marketplace リポジトリを7つ使い、別管理の `kkamegawa/copilot-settings` 依存関係を維持します。更新に失敗した場合や出力が不正な場合に、稼働中のプロファイルが部分的に置き換わらないよう、更新をステージングします。

## 設計

- `home/dot_apm/apm.yml` から `~/.apm/apm.yml` を管理します。`kkamegawa/copilot-settings` は維持し、marketplace 依存関係を `tfsugjp/skills`、`microsoft/skills`、`dotnet/skills`、`microsoft/azure-skills`、`microsoft/azure-sql-database-container`、`Azure/azure-functions-skills`、`microsoft/win-dev-skills` に限定し、`claude`、`codex`、`copilot` を明示的に選択します。
- 一度限りのリンク設定スクリプトを、Bash と PowerShell 7 の `run_after` 更新スクリプトに置き換えます。各 chezmoi apply で manifest のコピーと APM 出力を更新します。`apm install --refresh --root <candidate> --target claude,codex,copilot` を使い、`--root` と併用できない `--global` は使いません。
- 反映前に候補出力を検証します。APM、ダウンロード、または検証の失敗時は、現在のプロファイルを変更しません。
- Claude のスキルは `.claude/skills` から `~/.claude/skills` へ反映します。Codex と Copilot のスキルは `.agents/skills` から共有先の `~/.agents/skills` へ反映します。GitHub は Copilot の個人用スキルとして `~/.agents/skills` と `~/.copilot/skills` の両方を文書化しています。共有先を使うことでスキルの重複管理を避けます。
- marketplace 以外の Copilot 設定依存関係を維持し、その APM 管理対象を文書化済みの Copilot ユーザープロファイル先にのみ反映します。更新スクリプトの管理ファイルを記録し、無関係なプロファイルのファイルや設定を維持します。反映先が定義されていない成果物が候補出力にあれば、処理を中止します。
- APM の旧ディレクトリを指すことが確認できたリンクだけを、反映成功後に置き換えます。引き続きそのパスを使うツール向けに、文書化されている `~/.github/agents` は実体のあるフォルダーとして維持します。実フォルダーと行き先を確認できないリンクには手を加えません。
- 各反映先のバックアップを作り、後続の書き込みに失敗したら管理ファイルを元に戻します。複数の反映先を全体として一度に更新することはできませんが、ロールバックで以前の管理ファイルを復元し、復元時のエラーも報告します。
- README、アーキテクチャ、運用、AI ツール設定の英語・日本語文書を更新し、更新タイミング、反映先、旧リンクの扱い、復旧方法を説明します。

## 実装フェーズ

1. chezmoi 管理の APM manifest を移動・整理し、別管理の Copilot 設定依存関係を維持したうえで対象を明示します。
2. 一度限りのシンボリックリンク設定を、クロスプラットフォームの候補更新、検証、ネイティブなプロファイルへの反映、ロールバックスクリプトに置き換えます。
3. 英語・日本語のセットアップ文書を更新し、manifest、出力先、失敗時の処理を受入条件に照らして確認します。

## 検証

- manifest 形式を検証し、稼働中のプロファイルには反映せずに chezmoi の出力先を確認します。
- Bash と PowerShell の候補分離、対象指定、全出力のマッピング、未管理ファイルの維持、ロールバック処理を確認します。
- Wiki の計画リンクと英日ページを検証します。実装レビュー中に実際の APM 更新や現在のユーザープロファイルへの反映は行いません。

## 参照資料

| 資料 | 確認日 | 関連する内容 |
|---|---|---|
| [APM primitives and targets](https://github.com/microsoft/apm/blob/main/docs/src/content/docs/concepts/primitives-and-targets.md) | 2026-11-03 | Codex のスキルは `.agents/`、Claude は `.claude/` を使い、Copilot のグローバル反映には制限があります。 |
| [APM command guide](https://github.com/microsoft/apm/blob/main/packages/apm-guide/.apm/skills/apm-usage/commands.md) | 2026-11-03 | `--root` はプロジェクト出力先を変更し、`--global` と併用できません。`--refresh` は上流の依存関係を更新します。 |
| [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | 2026-11-03 | Copilot の個人用スキルは `~/.agents/skills` または `~/.copilot/skills` に配置できます。 |
| [GitHub Copilot CLI configuration directory](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference) | 2026-11-03 | ユーザースコープの agent、hooks、instructions、skills、MCP 設定は `~/.copilot` に配置します。 |

