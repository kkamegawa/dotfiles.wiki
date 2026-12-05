# Dev Container では ~/.ssh を chezmoi の対象外にする

追跡: [Issue #143](https://github.com/kkamegawa/dotfiles/issues/143)

## 目的

Dev Container には、chezmoi から `~/.ssh` 配下のファイルを一切配置しない。

## 設計

chezmoi は無視パターンを適用先のパスと照合するため、`home/.chezmoiignore` の Dev Container 用ブロックで `.ssh` と `.ssh/**` を指定する。

## 検証

一時 config と使い捨ての適用先を使い、`isDevContainer` が `true` なら `chezmoi managed` に `.ssh` 配下が現れず、`false` なら引き続き現れることを確認する。

既存のコンテナにすでにあるファイルはそのまま残す。
