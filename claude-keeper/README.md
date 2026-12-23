# claude-keeper

リポジトリの `.claude/` と `CLAUDE.md` を作り直すプラグイン。コマンドは `/claude-keeper:setup` の 1 本だけ。

```
/plugin marketplace add kosei-matsuzaki/claude-plugins
/plugin install claude-keeper@kosei-plugins
/claude-keeper:setup
```

## setup がすること

1. `.claude/` の中身を、スキル・コマンド・エージェント・フック・設定に分けて見せ、種類ごとに消すかどうかを聞く。
   消すと答えたものは全部消す。1 件ずつ選ぶこともできる
2. `.claude/commands/nihongo.md` と、文体の決まり `.claude/nihongo-style.md` を置く。文体の決まりが既にあれば残せる
3. `.claude/settings.json` に、`/nihongo` が使う 2 つのプラグインの設定を書く。既存の設定は残せる
4. リポジトリを読んで `CLAUDE.md` を書き直す。無ければ作る

git で管理していないファイルを消すときと、git の外にある `CLAUDE.md` を置き換えるときは、
戻せないことを伝えてから聞く。

## 置かれる `/nihongo`

Claude が書いた文書と、開発物に出てくる日本語の文言を直す。範囲は自分で指定する。

```
/nihongo docs/
/nihongo src/components/ README.md
/nihongo --check docs/          診断だけ。書き換えない
```

4 工程で直す。

| 工程 | 使うスキル | 見るもの |
|---|---|---|
| 整理 | [natural-japanese](https://github.com/coji/natural-japanese) の `critical-thinking` | 主張と根拠の対応、矛盾、前提。判断を求める文書だけ |
| 書き直し | natural-japanese の `natural-japanese` | AI らしい書き癖、翻訳調、読みにくさ |
| 文体 | なし(`.claude/nihongo-style.md` を読む) | このプロジェクトで好む調子と言い回し。ルールで拾えないニュアンス |
| 仕上げ | [yomiyasu](https://github.com/nanaism/yomiyasu) | 比喩の動詞、主語と述語のねじれ、飾り。意味が変わっていないかの確認 |

コードの中ではコメント・UI の文字列・エラーメッセージの日本語だけを直す。
識別子とプレースホルダーには触れない。

natural-japanese と yomiyasu は、意味の分かる言葉を好みで言い換えない作りになっている。
「いま → 現在」「使う → 使用する」のような好みによる言い換えは、文体の工程が `.claude/nihongo-style.md` を見て行う。
このファイルに決まりと言い換えの表を足していくと、そのプロジェクトの言い回しに寄っていく。

`/nihongo` はプロジェクトに置かれるので、claude-keeper をアンインストールしても動く。
動かすには次の 2 つのプラグインが要る。

```
/plugin marketplace add coji/natural-japanese
/plugin install natural-japanese@natural-japanese
/plugin marketplace add nanaism/yomiyasu
/plugin install yomiyasu@yomiyasu
```

## 置いてあるもの

| パス | 中身 |
|---|---|
| [commands/setup.md](commands/setup.md) | setup の手順 |
| [templates/nihongo.md](templates/nihongo.md) | プロジェクトにコピーする `/nihongo` |
| [templates/nihongo-style.md](templates/nihongo-style.md) | プロジェクトにコピーする文体の決まりの雛形 |
| [templates/settings.json](templates/settings.json) | `.claude/settings.json` に足す依存プラグインの設定 |

## 0.x から上げるとき

0.x の `init` `check` `refresh` と、それが生成した `/standup` `/docs` `/code` などは 1.0 で無くなった。
`/claude-keeper:setup` を実行すると、0.x の生成物を「旧 claude-keeper」と書いて見せるので、そこで消せる。
`.claude/policy.yml` `.claude/judgments.yml` `.claude/manifest.json` も 1.0 は読まない。
