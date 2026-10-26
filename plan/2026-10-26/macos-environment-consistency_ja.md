# macOS の CLI・IDE・エージェント環境を統一する

[English](https://github.com/kkamegawa/dotfiles/wiki/macos-environment-consistency)

関連 Issue: [親 Issue #83](https://github.com/kkamegawa/dotfiles/issues/83)、[設定 #86](https://github.com/kkamegawa/dotfiles/issues/86)、[検証と文書 #85](https://github.com/kkamegawa/dotfiles/issues/85)、[移行スクリプト実装 #84](https://github.com/kkamegawa/dotfiles/issues/84)。

## 背景

一貫した開発環境では、ターミナル、Finder や Dock から起動した IDE、AI エージェントの非ログイン子プロセスで、同じツールとランタイムを解決できる必要があります。これらの起動経路が同じシェル初期化ファイルや `PATH` を継承するとは限りません。また、プロジェクト SDK の選択、実行ファイルの検索、apphost のランタイム探索は別々の判断です。

この計画では、Windows と Linux の管理方法を維持しながら、macOS でそれぞれの責務を明示し、検証可能にする方法を定めます。.NET は具体例として扱いますが、この Wiki ページは環境の管理分担と一貫性を説明するもので、SDK 移行手順は記載しません。

## 目標

- macOS の CLI、VS Code、VS Code Insiders、Rider、Codex、Claude Code、リポジトリ管理の自動処理が、一貫した管理対象 SDK とランタイム環境を参照する。
- プロジェクト SDK の選択は各プロジェクトの設定に任せる。
- シェル環境変数を継承しない apphost も適切なランタイムを探索できるようにする。
- アプリ管理設定、private runtime、資格情報、cache、無関係な `PATH` エントリを保持する。
- chezmoi template と隔離された自動テストで設定と検証を再現できるようにする。
- GUI の手動確認を自動テストやシェルのみの証拠と区別する。

## 環境の管理分担

| 対象 | 管理者 | 期待する動作 |
|---|---|---|
| ツールと SDK のバージョン | mise | 対応チャンネルと明示保持するバージョンを管理設定に記述 |
| プロジェクト SDK 選択 | プロジェクト設定 | 各 repository の SDK と roll-forward 方針を尊重し、他 repository は書き換えない |
| 対話シェル環境 | chezmoi profile と mise activation | activation 前に安定した環境を初期化し、`PATH` と runtime 変数を冪等に保つ |
| GUI apphost 探索 | macOS アーキテクチャ別 runtime 登録 | ネイティブアーキテクチャの登録を安定した管理 root に向ける |
| IDE 固有の拡張 runtime | IDE 拡張機能 | private runtime を維持し、拡張機能の起動 runtime と project SDK を混同しない |
| エージェント子プロセス | 管理対象エージェント設定 | login shell を使わない場合に絶対パスと runtime 変数を渡す |
| リポジトリ自動処理 | 共通 runner と task 定義 | 呼び出し元の作業ディレクトリから独立した SDK 選択 context を使う |

シェル profile だけでは、独立して起動した GUI アプリや profile を読まないプロセスを設定できません。起動経路に合わせて、明示的な環境または OS の runtime 登録が必要です。runtime 探索は CLI 実行ファイルを選ばず、どちらもプロジェクト SDK の方針を上書きしません。

## 設計判断

### 安定した管理 root と明示的なバージョン

同じ runtime を必要とする macOS ツールに、安定した管理 root を一つ使用します。チャンネル宣言とプロジェクト設定が必要とする完全バージョンは分けて管理します。通常更新で利用中の SDK が暗黙に削除されないよう、完全バージョンを明示的に保持します。pruning 方針を全ツールに広げず、対象ツールの更新に限定します。

### 冪等なシェル初期化

プロファイルの早期 return ガードと mise activation より前に管理環境を初期化します。macOS のログイン時パス初期化、zsh profile の複数回読み込み、PowerShell activation を考慮します。`PATH` の重複を避け、アーキテクチャ別 runtime 変数を管理 root に一致させます。

### IDE とエージェントの起動動作

IDE をターミナルと Finder/Dock の両方から起動し、プロセスを完全に再起動して検証します。プロジェクト SDK は IDE が提供する project/toolset 設定で選び、拡張機能専用の runtime ダウンロード先と混同しません。login shell を起動しないエージェント子プロセスには、アプリが管理する設定から環境を渡し、既存の設定キーと cache path を維持します。

### リポジトリ自動処理

リポジトリ管理の file-based program と保守 task には明示的な SDK context を用意します。入出力と終了コードを保ち、呼び出し元 project の SDK pin が runner の SDK 選択を変えないようにします。SDK の導入・更新は sandbox 内のエージェント実行から分離します。

### OS ごとに更新 hook を一つにする

各 OS の global tool 更新 hook を一つに定めます。macOS hook は tool 保守より先に管理 SDK を導入します。対象 OS でない hook を直接実行した場合も、tool を変更する前に停止します。管理対象 tool の一覧を維持し、重複する tool がある場合は native package の管理者を明示します。

## 実装作業

1. macOS の mise 宣言を共有 root の native SDK backend に切り替え、他の package 宣言を維持する。
2. zsh と PowerShell profile が activation 前に同じアーキテクチャ対応の基本環境を初期化し、複数回読み込んでも安全にする。
3. macOS update hook と初回セットアップの順序を揃え、SDK 導入後に一つの hook だけが global tool を保守する。
4. GUI 起動する agent に明示環境を渡し、sandbox 権限を広げずにリポジトリ自動処理を専用 SDK context に接続する。
5. 管理分担、ユーザーが行うホスト変更、検証境界、復旧方針を英日両方のリポジトリ文書に記録する。
6. platform ごとの設定描画と hook 順序を含む隔離テストを CI に追加する。

## 検証

自動検証では macOS ARM64/Intel、Windows、Linux 向け template を描画し、設定を parse します。OS ごとの管理分担、保持 SDK 宣言、環境変数、profile の冪等性、hook 順序を確認します。状態を持つスクリプトのテストは隔離 directory と fake command を使い、実 SDK に触れずに read-only plan、失敗処理、再開、rollback を確認します。

手動受け入れ確認は自動検証と分けて記録します。

- 繰り返し profile を読み込んだ terminal shell と PowerShell
- Finder/Dock 起動した VS Code と Insiders。project-system SDK の証拠と代表的な build/run/test を含む
- 設定済み solution ごとの Rider 設定と build
- login shell を使わない agent 子プロセス
- shell 変数がない状態での apphost runtime 探索
- 異なる SDK pin を持つ project 上での repository hook と task

自動テストは GUI の動作や利用者のホスト設定を証明しません。手動確認ごとにアプリ、起動経路、対象 project、選択された SDK/runtime、実行コマンドと結果を記録します。未実行の確認を合格として報告しません。

## 受け入れ条件

- CLI、IDE、agent、自動処理が project SDK 方針を変えず、想定した管理環境を使う。
- profile 継承がなくても GUI runtime 探索が動く。
- profile は冪等で、activation が競合する root や重複 path を追加しない。
- OS ごとに指定した hook のみが SDK 導入後に global tool を更新する。
- Windows/Linux の動作、無関係な package 宣言、アプリ設定、user cache、資格情報データを維持する。
- CI が隔離した platform 描画と script 動作を扱い、GUI の手動証拠を明示する。
- リポジトリ文書で設定済み動作、自動検証、ユーザー実機確認を区別する。

## 関連文書

- [リポジトリのアーキテクチャ](https://github.com/kkamegawa/dotfiles/blob/main/docs/architecture_ja.md)
- [AI ツール設定](https://github.com/kkamegawa/dotfiles/blob/main/docs/ai-tool-config_ja.md)
- [運用ガイド](https://github.com/kkamegawa/dotfiles/blob/main/docs/operations_ja.md)
