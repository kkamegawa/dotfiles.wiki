# APM のローカルインストール情報をステージング出力で許可

[English](https://github.com/kkamegawa/dotfiles/wiki/apm-local-installation-metadata)

## Summary

候補ルートに APM のローカルインストール識別情報があっても、安全に検証したうえでユーザープロファイルへの反映対象から除外するよう、ステージング出力の検証処理を更新します。新しい APM が `.apm-local/` を作成しても、APM のインストール成功後にプロファイル反映が失敗しないようにします。

## Tracking

| 種別 | Issue |
|---|---|
| Parent | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |
| Sub-issue | [Issue #109](https://github.com/kkamegawa/dotfiles/issues/109) |

## Background

APM は隔離した候補フォルダーへの依存関係インストールに成功しますが、その後パブリッシャーがルート直下の `.apm-local` を未対応の出力として拒否します。APM は `.apm-local/installation` をローカルインストール識別情報として使用します。`pr-malicious-scan.agent.md` の解析警告は別件で、今回の反映失敗の原因ではありません。

## Design

候補ルートの許可リストに `.apm-local` を加えますが、その内容は反映しません。実フォルダーでシンボリックリンクを含まず、直下の通常ファイルが `.gitignore` と `installation` だけであることを確認します。未知の項目や下位フォルダーは拒否し、将来追加される APM メタデータを無検証で許可しないようにします。既存のステージング、プロファイル所有権、ロールバック動作は維持します。

APM の `--root` はインストール出力先を変更しつつ、マニフェストは現在の作業フォルダーから解決します: [APM install リファレンス](https://microsoft.github.io/apm/reference/cli/install/)。デプロイメント台帳では `.apm-local/installation` をローカルのインストール識別情報として扱います: [deployment ledger ソース](https://github.com/microsoft/apm/blob/2920043258932f0f67e6f01df7b9047eb42f358c/src/apm_cli/core/deployment_ledger.py)。

## Implementation phases

1. 期待される APM ローカル識別ファイルだけを認識し、反映対象から除外するようにステージング出力の検証を拡張します。
2. リポジトリのアーキテクチャ文書を両方更新し、変更ファイルと構文を確認します。

## Verification

検証処理がシンボリックリンクと想定外の `.apm-local` 内容を引き続き拒否し、識別ファイルがユーザープロファイルの反映先に含まれないことを確認します。この計画ではランタイムテストの実行結果を主張しません。テスト実行は別途依頼があった場合に行います。
