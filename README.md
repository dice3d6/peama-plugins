# peama-plugins

麻雀牌のパズルのアプリ「Peama（ペアま）」のプラグイン（`*.peamapack`）。

アプリ: <https://foo-tec.com/peama/>（macOS・iPhone・iPad。無料）

## 取り込み方

アプリの「牌」→「GitHub の URL から追加…」に、次の URL を入れる。

| プラグイン | URL |
|---|---|
| ホロライブ（`hololive.peamapack`。非公式のファン作品） | `https://github.com/dice3d6/peama-plugins/releases/download/hololive-v1.1.0/hololive.zip` |

zip は Releases に置いている（タグ `{プラグインの ID}-v{版}`、ファイル名 `{プラグインの ID}.zip`）。フォルダを手元に落として「ファイルから追加…」で選んでもよい。

## 配るときの手順

1. `{ID}.peamapack/manifest.json` の `version` を上げてコミットし、push する
2. zip を作る: `ditto -c -k --norsrc --keepParent {ID}.peamapack {ID}.zip`
3. Release を作って zip を付ける: `gh release create {ID}-v{版} {ID}.zip --repo dice3d6/peama-plugins --title "{名前} {版}"`
4. この README の URL を新しいタグに直す
