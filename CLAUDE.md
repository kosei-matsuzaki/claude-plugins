# CLAUDE.md

Claude Code のプラグイン置き場。何が入っているかは [README.md](README.md) と [claude-keeper/README.md](claude-keeper/README.md) にある。

ビルドもテストも無い。中身は Markdown と JSON だけ。

## 直すときの決まり

- プラグインを変えたら `claude-keeper/.claude-plugin/plugin.json` の `version` を上げる。
  上げないと、インストール済みの環境は古いバージョンのキャッシュを使い続ける。コミットの件名は `claude-keeper X.Y.Z` にする
- `claude-keeper/templates/` の中身は、setup がプロジェクトへそのままコピーする。ファイル名を変えたら
  `claude-keeper/commands/setup.md` の `${CLAUDE_PLUGIN_ROOT}/templates/...` も直す
- 依存プラグインの名前と入れ方は 3 か所にある: `templates/nihongo.md` の 0 節、`commands/setup.md` の 6 節、
  `claude-keeper/README.md`。1 か所を直したら残りも直す
- スキル名は `natural-japanese:natural-japanese`、`natural-japanese:critical-thinking`、`yomiyasu:yomiyasu`。
  プレフィックスを外すと呼べない
- yomiyasu は最終稿を別のファイルに保存して検査する。`templates/nihongo.md` で元のファイルを直接書き換えさせない

## 書くもの

文書は日本語で書く。日本語の文書や文言を直すときは `/nihongo <範囲>` を使う。
