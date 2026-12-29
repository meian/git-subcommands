# 設計とリポジトリ構成

利用者向けのコマンド仕様、対応シェル、導入手順は [日本語 README](../../README.ja.md) と [英語 README](../../README.md) を参照する。
日英 README の同期とサブコマンドの実行権限は [AGENTS.md](../../AGENTS.md) の運用ルールに従う。

## サブコマンド

Git は `PATH` 上の実行可能な `git-<name>` を `git <name>` として起動する。
[src/](../../src/) に置くサブコマンドは Bash で動作し、スクリプト自身の場所から相対パスで [lib/common.sh](../../lib/common.sh) を読み込む。
配置や配布方法を変更するときは、`src/` と `lib/` の位置関係を保つ。

全コマンドが `git` に依存する。
共通ライブラリは依存確認、エラー出力、ブランチ一覧の取得、`git last` のオフセット解析を担う。

| 実装 | 変更時に確認する挙動 |
| --- | --- |
| [git-latest](../../src/git-latest) | 対象ブランチへ一度切り替えて `git pull --ff-only` で更新する。成功後は `git switch -` で元のブランチに戻れる |
| [git-local-branch](../../src/git-local-branch) | ローカルブランチ名を固定文字列で絞り込み、`fzf` で選択する。`fzf` の未導入、候補なし、選択キャンセルはいずれも切り替え前にエラーになる |
| [git-merged](../../src/git-merged) | `HEAD` に取り込まれたローカルブランチのうち、現在のブランチを除いて表示する。`-clean` では表示対象を `git branch -d` で削除する |
| [git-last](../../src/git-last) | 引数なしでは `HEAD`、`-n` では `HEAD~n` のパッチを表示する。`n` は先頭にゼロのない正の整数とする |

## インストーラーとアンインストーラー

[install.sh](../../install.sh) と [uninstall.sh](../../uninstall.sh) は README のパイプ実行手順に合わせて `sh` で動作する。
サブコマンド実行時の Bash と、シェル設定の反映先である Bash・Zsh は用途が異なる。

- インストーラーは `git` で対象 ref を確認し、リポジトリを `~/.local/share/git-subcommands` に配置する。標準の取得先と既定ブランチは `GIT_SUBCOMMANDS_REPO_URL` と `GIT_SUBCOMMANDS_DEFAULT_REF` で上書きできる
- `--branch` と `--tag` は排他的に指定する。`--update` だけを指定した場合は、既存チェックアウトのブランチまたはタグを優先し、判別できなければ保存された ref を参照する
- 既存のインストール先で `git pull --ff-only` を使うのは、`--update` だけを指定し、更新対象がブランチの場合に限る
- タグの更新時や、`--update` に `--branch` を併せて指定した場合は、再クローンしてインストール先全体を置き換える。たとえば、現在のブランチが `main` でも、`--update --branch main` でインストール先の未追跡ファイルは削除される
- `.install-ref` には ref の種別・名前とリビジョンを記録する。従来の一行形式も読み込む。同じ種別・名前で `--update` を指定せずに再実行すると、ref の存在確認は行い、再取得を省いてシェル設定を再適用する
- `.bashrc` と `.zshrc` の管理ブロックは `~/.git-subcommands.rc` を読み込む。`.git-subcommands.rc` はインストール先の `src/` を `PATH` に追加し、重複を避ける
- アンインストーラーは配置したリポジトリと `.git-subcommands.rc` を削除し、両プロファイルの管理ブロックを取り除く。設定の変更は管理ブロックに限定し、プロファイルのシンボリックリンクを維持する

## 設計の経緯

- 公開スクリプトをリポジトリ直下から `src/` に集約した際、共通ライブラリの参照先を調整し、配置と実行権限を検証するテストを追加した。[PR #1](https://github.com/meian/git-subcommands/pull/1)
- 日本語版 README と相互リンクを追加し、両言語の内容を同期するルールを `AGENTS.md` に定めた。[Issue #2](https://github.com/meian/git-subcommands/issues/2)、[PR #3](https://github.com/meian/git-subcommands/pull/3)
- インストール機能の当初案では `~/.local/bin` にサブコマンドのリンクを置く予定だった。マージされた実装では、インストール先の `src/` を `PATH` に追加する方式を採用した。[Issue #4](https://github.com/meian/git-subcommands/issues/4)、[PR #5](https://github.com/meian/git-subcommands/pull/5)
- インストーラーの導入と実行権限ルールの明文化を受け、日英 README から手動の `chmod` と `PATH` 設定を削除した。[Issue #6](https://github.com/meian/git-subcommands/issues/6)、[PR #7](https://github.com/meian/git-subcommands/pull/7)
