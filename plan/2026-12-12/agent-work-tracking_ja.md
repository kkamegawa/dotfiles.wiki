# 3つのエージェントの作業管理

[English](https://github.com/kkamegawa/dotfiles/wiki/agent-work-tracking)

[#163](https://github.com/kkamegawa/dotfiles/issues/163)

## 目的と方針

レビュー対象を絞るため、設計・ADR、実装とテスト、利用者向け文書を依存順に分ける。GitHub では stacked PR を、Azure Repos では親のソースを子のターゲットにする構成を使う。各 PR と Issue または Work Item の関連を検証し、未完了の親を閉じない。

作業項目、自動テスト、手動テストを本文で分ける。作業項目ごとに検証してコミットし、確認済みの項目をチェックしてコミット ID とテスト結果をコメントする。検証だけなら対象のコミットを参照する。履歴変更時は対応関係と結果を再確認する。task.md は明示指定時のみ扱う。

常時読み込む指示には原則と作業段階ごとの参照先だけを残す。実装開始・再開と進捗記録には `github-work-tracking` または `azure-devops-work-tracking` を使い、計画・Wiki・PR の手順は必要な段階で読む。共通部分の文字数、クライアント固有の指示、スキル参照の整合性を確認する。

## 実装順と検証

Codex、Claude、Copilot の配布元を1つの設定変更として更新する。共通部分の一致と個別ルールの保持を差分で確認する。

[PR #164](https://github.com/kkamegawa/dotfiles/pull/164)
