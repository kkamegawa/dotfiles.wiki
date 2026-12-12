# 3つのエージェントの作業管理

[English](https://github.com/kkamegawa/dotfiles/wiki/agent-work-tracking)

[#163](https://github.com/kkamegawa/dotfiles/issues/163)

## 目的と方針

レビュー対象を絞るため、設計・ADR、実装とテスト、利用者向け文書を依存順に分ける。GitHub では stacked PR を、Azure Repos では親のソースを子のターゲットにする構成を使う。各 PR と Issue または Work Item の関連を検証し、未完了の親を閉じない。

作業項目、自動テスト、手動テストを本文で分ける。作業項目ごとに検証してコミットし、確認済みの項目をチェックしてコミット ID とテスト結果をコメントする。検証だけなら対象のコミットを参照する。履歴変更時は対応関係と結果を再確認する。task.md は明示指定時のみ扱う。

## 実装順と検証

Codex、Claude、Copilot の配布元を1つの設定変更として更新する。共通部分の一致と個別ルールの保持を差分で確認する。

[PR #164](https://github.com/kkamegawa/dotfiles/pull/164)
