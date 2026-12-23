# claude-plugins

個人開発リポジトリで使う Claude Code プラグイン置き場。

```
/plugin marketplace add kosei-matsuzaki/claude-plugins
/plugin install claude-keeper@kosei-plugins
```

| プラグイン | 何をするか |
|---|---|
| [claude-keeper](claude-keeper/) | `/claude-keeper:setup` の 1 本で `.claude/` と `CLAUDE.md` を作り直す。日本語の文書と文言を直す `/nihongo` を置く |

## 手元で直すとき

```bash
/plugin marketplace add ~/university/artifacts/claude-plugins
```

ローカルパスで登録しておくと、編集がそのまま反映される。
GitHub 版と両方入れると衝突するので、どちらか片方にする。
