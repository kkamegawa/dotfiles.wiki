# Apple Container を署名付き pkg から導入

[English](install-apple-container-signed-package)

## 概要

macOS の mise 管理から Docker と Docker Desktop の cask を削除し、Apple 署名付き pkg から Apple Container を一度だけ導入します。通常の chezmoi 実行では Apple Container を更新しません。

## トラッキング

| 種類 | Issue |
| --- | --- |
| 親 | [Issue #105](https://github.com/kkamegawa/dotfiles/issues/105) |

## 背景

現在の macOS mise 設定では、Docker と Docker Desktop を Homebrew cask として宣言しています。この変更では、その2項目を Apple Container の署名付きインストーラ pkg に置き換えます。既存の Docker インストールはユーザーが別途削除します。

## 設計

- mise 設定から `brew-cask:docker` と `brew-cask:docker-desktop` だけを削除します。`pypi:docker-squash` と Windows の Docker Desktop 設定は維持します。
- `home/run_once_after_35-install-apple-container.sh` を追加します。Apple silicon と macOS 26 以降でのみ導入します。
- `com.apple.container-installer` の pkg receipt がある場合は既存導入を変更しません。receipt がなく `container` 実行ファイルが存在する場合は、別の導入を上書きしないようスキップします。
- Apple の最新 GitHub release からバージョン付きの署名済み pkg を選びます。導入前に SHA-256 digest とインストーラ署名の両方を検証します。どちらかを確認できない場合は失敗し、未署名 pkg は使いません。
- 初回導入では管理者権限を求める場合があります。Docker / Docker Desktop の削除、Apple Container の起動、後続の chezmoi 実行での更新は行いません。
- 手動更新では、`container system stop` でサービスを停止してから `/usr/local/bin/update-container.sh` を実行します。

## 実装フェーズ

1. macOS の Docker cask 2項目を削除し、Apple Container の一度限りの導入フックを追加します。
2. `docs/homebrew_en.md` と `docs/homebrew_ja.md` に管理方法と手動更新手順を記載します。
3. 変更を確認し、シェル構文と chezmoi のテンプレート展開を検証します。

## 検証

- 新しいフックに `sh -n` を実行します。
- macOS と別の対応 OS で chezmoi テンプレートの展開を確認します。
- 最終差分を確認し、`git diff --check` を実行します。
- 検証中に Docker / Docker Desktop を削除したり、Apple Container を導入・更新したり、パッケージ更新を実行したりしません。
