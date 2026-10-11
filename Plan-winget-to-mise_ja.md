# 計画: ユーザースコープの winget パッケージを mise で管理する

- Issue: [#62](https://github.com/kkamegawa/dotfiles/issues/62)
- Pull request: [#63](https://github.com/kkamegawa/dotfiles/pull/63)
- 英語版: [Plan-winget-to-mise](Plan-winget-to-mise)

## 背景

これまで Windows のアプリは、すべて WinGet DSC 構成（`reference/windows/configuration.dsc.yaml`）か `home/run_once_before_10-install-packages.ps1` で宣言していました。一方 macOS では、mise に組み込まれた `brew:` / `brew-cask:` の bootstrap パッケージマネージャーを使い、`home/dot_config/mise/config.toml.tmpl` でパッケージを宣言しています。

mise には `winget` の bootstrap パッケージマネージャーも組み込まれています。この計画では、winget が**ユーザースコープ**にインストールするパッケージをすべてこのマネージャーで宣言し、Windows も macOS と同じ方式にそろえます。インストールと更新は引き続き winget が行うため、既存のインストールはそのまま認識され、入れ直しは発生しません。

## 振り分けのルール

| インストール先 | 管理方法 |
| --- | --- |
| ユーザースコープ（`%LOCALAPPDATA%\Microsoft\WinGet\Packages`、`%LOCALAPPDATA%\Programs` などのユーザー別フォルダー） | mise の `winget:` エントリ |
| `C:\Program Files`（`Program Files\WindowsApps` にある MSIX アプリを含む） | WinGet DSC |
| Microsoft Store（`msstore` ソース） | WinGet DSC |
| ブートストラップ（chezmoi, mise） | `install.ps1` / `run_once_before_10-install-packages.ps1` と WinGet DSC |
| フォント | WinGet DSC |

振り分けは実際のインストール先（アンインストール情報のレジストリ、インストールパス、`winget show --scope user`）で判断しました。

## mise に移したパッケージ（29 件）

- CLI: ghq, fzf, Gitleaks, uv, APM, Edit, azd, AzCopy, Bicep, Komac, 1Password CLI, FFmpeg, youtube-dl, lastexecrecord, Codex CLI, GitHub Copilot CLI (Prerelease), Claude Code CLI, ripgrep, Helm
- GUI アプリ: VS Code, VS Code Insiders, Azure Storage Explorer, WinSCP, GitHub Desktop, GitHub Copilot App, JetBrains Toolbox, PowerToys, Claude, Microsoft Scout

ripgrep と Helm は winget でインストール済みでしたが、これまでどこにも宣言されていませんでした。

## 実装内容

1. `home/dot_config/mise/config.toml.tmpl`: `[bootstrap.packages]` に `"winget:<PackageIdentifier>" = { os = ["windows"] }` のエントリを追加します。
2. `reference/windows/configuration.dsc.yaml`: 移したリソースを削除し、管理の分担をヘッダーコメントに書きます。
3. `home/run_once_before_10-install-packages.ps1`: `jdx.mise` だけをインストールします。
4. `home/run_once_after_20-mise-install.ps1`（新規）: 最初の `chezmoi apply` の後に、`mise install` と `mise bootstrap packages apply --yes` を 1 回だけ実行します。
   - 同じ apply の中で先にインストールした mise は、実行中のプロセスの PATH にまだ入っていません。そのため、最初に永続化された PATH を読み込み直します。
   - mise が見つからないときや、コマンドが 0 以外の終了コードを返したときはエラーで止めます。これにより、失敗したのに chezmoi が `run_once_` スクリプトを実行済みとして記録することを防ぎます。
5. `home/run_after_20-mise-upgrade.ps1`: 毎週月曜日に `mise bootstrap packages apply --yes` も実行します。
6. `home/.chezmoiignore`: Windows 以外のホストでは新しいスクリプトを実行しないようにします。
7. ドキュメント: `docs/winget_en.md` と `docs/winget_ja.md` を追加し、README・`docs/windows.md`・`docs/architecture.md`・`docs/operations.md` を更新します。

## 検証

- `mise bootstrap packages apply --manager winget --dry-run`: 26 件はインストール済みです。残り 3 件（Claude Code CLI、JetBrains Toolbox、Microsoft Scout）はインストールされます。この 3 件は、検証に使った端末では DSC ファイルでも未導入でした。
- DSC ファイルの `winget configure validate`: 問題なし
- PSScriptAnalyzer（Warning/Error）: 問題なし
- CI と同じ形の Windows での `chezmoi init --apply --dry-run`: 成功
