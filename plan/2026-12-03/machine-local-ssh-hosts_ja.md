# マシン固有の SSH ホストを chezmoi の管理外に置く

追跡: [Issue #142](https://github.com/kkamegawa/dotfiles/issues/142)

## 目的

内部ホストの定義を各マシンに保持し、`chezmoi apply` で消えないようにする。定義はリポジトリに含めない。

## 設計

- 管理対象の `~/.ssh/config` は、どの `Host` ブロックよりも前に `Include config.d/*.conf` を置く。OpenSSH は最初に得た値を採用するため、ローカルの定義が共通の既定値より優先される。
- `~/.ssh/config.d/` 配下のファイルは chezmoi で管理しない。定義は各マシンが持つ。
- テンプレートの空白制御で、全 OS 分岐の先頭の余分な空行をなくす。

## 作業項目

1. `home/private_dot_ssh/config.tmpl` を更新する。
2. プレースホルダだけを使った設定手順を `docs/ssh-config.md` と `docs/ssh-config_ja.md` に追加し、操作ガイドからリンクする。
3. Windows、macOS、WSL、Linux 向けにテンプレートを展開し、2回目の apply で差分が出ないことを確認する。

## 移行

最初の `chezmoi apply` の前に、既存のローカル設定（`Host` と `Match` のブロック、グローバルオプション、`Include` 行）をすべて `~/.ssh/config.d/` へ移す。重複する `Host` はこのときにまとめる。
