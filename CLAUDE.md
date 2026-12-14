# peama-plugins

Peama（麻雀牌のパズルのアプリ）のプラグインを置くリポジトリ。Peama のリポジトリからは `submodules/peama-plugins` に submodule として入っている。

## Git 運用ルール

このリポジトリでは、ユーザー共通の Git 運用ルール（push はユーザーの明示指示時のみ）より次を優先する。

- **commit と push は、作業単位が終わったら明示の指示を待たずに行ってよい。** push 先は `origin`（GitHub の `dice3d6/peama-plugins`。公開リポジトリ）
- **コミットは GitHub アカウント `dice3d6` の名前で作る。** 各クローンの `.git/config` に `user.name = dice3d6`、`user.email = 363067313+dice3d6@users.noreply.github.com` を設定する（個人のメールアドレスをコミットに残さないため）。設定がないクローンでは、コミットする前に設定する
- `origin` の URL は `git@github-dice3d6:dice3d6/peama-plugins.git`（SSH の設定にある別名 `github-dice3d6` を使い、dice3d6 の鍵で push する）
- 強制 push（`--force` 等）と履歴の書き換えは、ユーザーの明示指示がある場合だけ行う
- Peama 側の submodule の参照を新しいコミットに進めるのは、Peama のリポジトリでのコミットになる（Peama の Git 運用ルールに従う）
