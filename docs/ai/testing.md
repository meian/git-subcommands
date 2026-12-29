# テストと変更時の確認

リポジトリのルートから、Bash と Git を使って既存テストを実行する。

```sh
bash test/run.sh
```

[test/run.sh](../../test/run.sh) は `test/test_*.sh` のうち、[test/test_helpers.sh](../../test/test_helpers.sh) を除くファイルを実行する。
各テストは `test_helpers.sh` を読み込み、共通関数で一時 Git リポジトリの作成やコマンドの標準出力・標準エラー・終了コードの収集を行う。
変更箇所だけを確認する場合は、対応するファイルを `bash test/test_git_latest.sh` のように直接実行できる。

| 対象 | 既存テストの確認範囲 |
| --- | --- |
| [配置と実行権限](../../test/test_src_layout.sh) | 既存の4コマンドが `src/` にあり、実行可能であること |
| [git latest](../../test/test_git_latest.sh) | ローカルに用意したリモートからの更新、対象ブランチへの切り替え、`git switch -` での復帰 |
| [git local-branch](../../test/test_git_local_branch.sh) | 候補を絞り込んだ場合の選択と切り替え、`fzf` がない場合のエラー。選択処理はスタブを使うため、テスト実行に `fzf` の導入は不要 |
| [git merged](../../test/test_git_merged.sh) | マージ済みブランチの表示と削除、未マージブランチの保持 |
| [git last](../../test/test_git_last.sh) | `HEAD` と `HEAD~1` のパッチ表示、`-0` 指定時の使用法の表示 |
| [インストールとアンインストール](../../test/test_installer_uninstaller.sh) | パイプ経由の実行、ref の検証・切り替え・更新、同じタグの再取得省略、古いコマンドの除去、シェル設定とシンボリックリンク、アンインストールの再実行 |

インストール関連のテストは一時ホームとローカルリポジトリを使う。
このテスト内で `GIT_SUBCOMMANDS_REPO_URL` をローカルの `file://` URL に向けるため、実際のシェル設定や GitHub 上のリポジトリを変更せずに検証できる。

README を編集するときは [AGENTS.md の同期ルール](../../AGENTS.md#readme-運用ルール) に沿って日英版を照合し、相互リンクを確認する。
