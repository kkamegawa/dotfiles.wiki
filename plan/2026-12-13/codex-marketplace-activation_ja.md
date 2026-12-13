# Windows で marketplace の更新反映に失敗した場合の復旧

[English](https://github.com/kkamegawa/dotfiles/wiki/codex-marketplace-activation) · [Issue #165](https://github.com/kkamegawa/dotfiles/issues/165)

Windows の同期フックは、Codex が旧 marketplace を退避する際のディレクトリロックを検知する。更新版を反映する段階でもアクセス拒否が発生することがある。

既存の再試行ループで両方のエラーを識別する。再試行しても失敗する場合は、設定の所有元とリビジョン固定を確認する既存のスナップショット復旧処理に進む。報告された日本語の診断と無関係なエラーの挙動を、隔離した回帰テストで確認する。
