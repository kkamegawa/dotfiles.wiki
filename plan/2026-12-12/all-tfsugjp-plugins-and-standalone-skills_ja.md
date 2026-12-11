# TFSUG.JP の全プラグインと単体スキルを管理する

[English](https://github.com/kkamegawa/dotfiles/wiki/all-tfsugjp-plugins-and-standalone-skills)

## 概要

TFSUG.JP マーケットプレースの全13プラグインを chezmoi で管理し、上流の単体スキル2件をこのリポジトリで使えるようにする。

## 関連 Issue

| 作業 | Issue |
| --- | --- |
| TFSUG.JP 全体の設定 | [#159](https://github.com/kkamegawa/dotfiles/issues/159) |
| マーケットプレースの一覧 | [#160](https://github.com/kkamegawa/dotfiles/issues/160) |
| 単体スキルのディレクトリ | [#161](https://github.com/kkamegawa/dotfiles/issues/161) |

## 背景

共通のマーケットプレース設定では TFSUG.JP の3プラグインを宣言している。上流のマーケットプレースでは13プラグインが公開され、別途2件の単体スキルがリポジトリ内のディレクトリとして配布されている。

## 設計

`home/.chezmoidata/agent-plugins.yaml` の既存の TFSUG.JP エントリに残り10プラグインを追加する。このエントリは既定の動作により GitHub Copilot CLI、Claude Code、Codex を対象とする。

`project-documentation` と `azure-guardrails` は、リポジトリ単位で検出できるように上流のディレクトリ全体を `.github/skills/` にコピーする。テンプレート、参照資料、設定例、付属ファイルも含める。guardrails のフックスクリプトは付属ファイルとして追加する。フックを登録する場合は別途セットアップを行う。

## 実装

1. マーケットプレースの一覧を上流のマニフェストに合わせる。
2. 上流のリビジョン `003d6c360c624d1d391c5ce4787dcfac575deb7b` から単体スキル2件のディレクトリをコピーする。

## 検証

Windows と POSIX 用の同期テンプレートおよび Claude Code 設定を展開する。各クライアントに対して選択される TFSUG.JP のプラグインを上流のマニフェストと照合する。単体スキルのファイルを上流のリビジョンと比較し、両ディレクトリに `SKILL.md` があることを確認する。

## 参照

- [TFSUG.JP Agent Skills](https://github.com/tfsugjp/skills/tree/003d6c360c624d1d391c5ce4787dcfac575deb7b)
