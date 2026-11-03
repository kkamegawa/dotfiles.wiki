# chezmoi 更新時に macOS の Homebrew cask を更新

[English](https://github.com/kkamegawa/dotfiles/wiki/update-homebrew-casks-on-chezmoi-update)

## 概要

macOS の chezmoi 更新時に、cask の現在の管理元を通じて更新します。mise 管理の cask は mise で、Homebrew 管理の cask は Homebrew で更新し、既存の管理元は変更しません。

## トラッキング

| 種類 | Issue |
|---|---|
| 親 Issue | [Issue #6](https://github.com/kkamegawa/dotfiles/issues/6) |

## 背景

macOS の更新フックは、global mise ツールと設定済みの Homebrew formula を更新しますが、cask の更新は実行しません。提供された `mise bootstrap packages status --json` の出力では、設定済み cask は導入済みです。cask の dry-run では Homebrew 管理 cask が変更されず、mise 管理の Orchard は 2.6.0 から 2.6.1 への更新候補として表示されました。formula の dry-run では、設定済み formula はすべて pour 済みと表示されました。

パッケージを設定に宣言しても、既存 cask の管理元は Homebrew から mise に移りません。Homebrew が管理する cask は mise がスキップします。詳細は [mise の Homebrew cask ドキュメント](https://mise.jdx.dev/bootstrap/packages/brew-cask.html)を参照してください。

## 設計

- 既存 cask の管理元を維持します。
- `mise bootstrap packages upgrade --manager brew-cask --yes` で mise 管理 cask を更新します。
- `brew` コマンドが使用できる場合は、`brew upgrade --cask` で Homebrew 管理 cask を更新します。`--greedy` は指定せず、自動更新アプリや `:latest` cask に対する Homebrew の通常動作を維持します。[Homebrew の upgrade マニュアル](https://docs.brew.sh/Manpage)を参照してください。
- Homebrew がない場合は、明確なスキップメッセージを出して mise 管理パッケージの更新を続けます。
- 既存の global mise ツールと `brew` formula の更新処理は維持します。
- 2種類の cask 更新方法を説明するため、英語と日本語の Homebrew 文書を更新します。

## 実装フェーズ

1. macOS の `run_after_20-mise-upgrade.sh` フックに、mise 管理 cask の更新と Homebrew 管理 cask の条件付き更新を追加します。
2. 通常更新時の動作とパッケージの管理元を説明するため、`docs/homebrew_en.md` と `docs/homebrew_ja.md` を更新します。
3. 既存の cask 一覧と管理元を維持しながら、フックと文書の変更を確認します。

## 検証

- 提供された読み取り専用の status と dry-run 出力を基準にします。Homebrew 管理 cask は mise にスキップされ、Orchard は更新候補であり、設定済み formula に更新候補がないことを確認済みです。
- 最終フックを読み、パッケージ設定の適用後に cask 更新を行うこと、formula とツールの更新が残っていること、Homebrew がない場合にそのコマンドをスキップすること、`--greedy` を使わないことを確認します。
- 英語・日本語文書で動作説明とリンクが一致していることを確認します。この変更の検証では実際のパッケージ更新を実行しません。
