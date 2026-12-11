# GitHub Copilot Evals と pstack-ghcp を Copilot CLI に追加

[English](https://github.com/kkamegawa/dotfiles/wiki/copilot-only-plugins)

## 概要

chezmoi で管理する dotfiles に GitHub Copilot Evals と pstack-ghcp を追加し、GitHub Copilot CLI に配布する。

## 関連 Issue

[Issue #157](https://github.com/kkamegawa/dotfiles/issues/157)

## 背景

両プロジェクトとも GitHub Copilot 用のマーケットプレースを公開している。chezmoi の共通プラグイン一覧では、エントリごとに対象ツールを指定できる。

## 設計

`home/.chezmoidata/agent-plugins.yaml` に `eval@github-copilot-evals` と `pstack-ghcp@pstack-ghcp` を宣言し、それぞれに `tools: [copilot]` を指定する。chezmoi の適用時に、既存の同期スクリプトが Copilot CLI でマーケットプレースの登録とプラグインのインストールまたは更新を行う。

## 実装

2件のマーケットプレースを追加し、README と日英のアーキテクチャ文書の一覧を更新する。

## 検証

Windows と macOS/Linux の同期テンプレートを展開し、Copilot が両エントリを選択して Codex がスキップすることを確認する。Claude Code の設定を展開し、両エントリがマーケットプレースとプラグインの設定に含まれないことを確認する。

## 参照

- [GitHub Copilot Evals](https://github.com/github/evals)
- [pstack-ghcp](https://github.com/TsuyoshiUshio/pstack-ghcp)
