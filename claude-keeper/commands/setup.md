---
description: .claude/ と CLAUDE.md を作り直す。既存のスキル・コマンド・エージェントは消すかどうかを聞いてから消す
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion
---

このリポジトリの `.claude/` と `CLAUDE.md` を作り直す。無ければ作り、あれば置き換える。
終わったときに `.claude/` に残っているのは、setup が置いたものと、ユーザーが残すと答えたものだけになる。

setup が置くものは 4 つ。

| 置くもの | 元 | 加工 |
|---|---|---|
| `.claude/commands/nihongo.md` | `${CLAUDE_PLUGIN_ROOT}/templates/nihongo.md` | そのままコピーする。1 文字も変えない |
| `.claude/nihongo-style.md` | `${CLAUDE_PLUGIN_ROOT}/templates/nihongo-style.md` | そのままコピーする。既にあるときは残すかどうかを聞く(3 節) |
| `.claude/settings.json` | `${CLAUDE_PLUGIN_ROOT}/templates/settings.json` | 既存を残すときは中身を足し合わせる(4 節) |
| `CLAUDE.md` | このリポジトリを読んで書く | 毎回書き直す(5 節) |

`/nihongo` は natural-japanese と yomiyasu を使って、指定した範囲の日本語を直すコマンド。
`settings.json` にはこの 2 つのプラグインの設定を書いておく。リポジトリを開いた人に入れるよう促すためだ。
`nihongo-style.md` は `/nihongo` が当てる文体の決まりで、ユーザーが自分の好みに書き換えて使う。

## 1. 今あるものを見る

```bash
git rev-parse --is-inside-work-tree
find .claude -type f 2>/dev/null | sort
git ls-files .claude CLAUDE.md .claude/CLAUDE.md
ls CLAUDE.md .claude/CLAUDE.md docs/.docs-policy.yml .code-policy.yml .code-keeper 2>/dev/null
```

git で管理していないファイルは、消すと戻せない。どれが管理外かをここで控えておく。
git リポジトリでなければ、すべてが戻せない。そのことを 3 節の問いに書く。

`.claude/` も `CLAUDE.md` も無ければ、2 節と 3 節は飛ばす。

## 2. 種類ごとに分ける

見つけたものを次の種類に分ける。setup が置く `.claude/commands/nihongo.md` は分けずに上書きする。
中身が雛形と違っていたら、上書きしたことを報告に書く。

| 種類 | 含むもの |
|---|---|
| スキル | `.claude/skills/<名前>/`(フォルダごとに 1 件) |
| コマンド | `.claude/commands/*.md` |
| エージェント | `.claude/agents/*.md` |
| フック・その他 | `.claude/hooks/`、`.claude/output-styles/`、`.claude/rules/`、ほかの何にも当たらないファイル |
| 設定 | `.claude/settings.json`、`.claude/settings.local.json` |
| 文体の決まり | `.claude/nihongo-style.md` |
| 旧 claude-keeper の残り | `.claude/policy.yml`、`.claude/judgments.yml`、`.claude/manifest.json`、`docs/.docs-policy.yml`、`.code-policy.yml`、`.code-keeper/` |

旧 claude-keeper(1.0 より前)が生成したコマンド・エージェント・スキルは、名前の後ろに
「(旧 claude-keeper)」と付けて見せる。次の名前がそれに当たる。

- コマンド: `standup` `docs` `code` `ship` `critique` `routine` `market` `design`
- エージェント: `code-steward` `critic` `docs-auditor` `duplication-auditor` `marketer` `reviewer` `user-voice`
- スキル: `flat-view` `claude-md` `docs-style` `single-source` `code-comments`

各ファイルの先頭(frontmatter の `description`)を読み、何をするものかを 1 行で言えるようにしておく。

## 3. 消すかどうかを聞く

AskUserQuestion で、空でない種類ごとに 1 問ずつ聞く。1 回の呼び出しで 4 問まで。5 種類以上あれば 2 回に分ける。

問いの文にはその種類の中身を名前で並べる(10 件を超えたら最初の 10 件と残りの件数)。
git で管理していないものがあれば、その名前と「消すと戻せない」を問いの文に書く。

選択肢は次のとおり。

| 種類 | 選択肢 |
|---|---|
| スキル・コマンド・エージェント・フック・その他 | 「全部消す」「全部残す」「1 つずつ選ぶ」(2 件以上あるときだけ) |
| 旧 claude-keeper の残り | 「全部消す (Recommended)」「全部残す」。1.0 からは何も読まない |
| `settings.json` | 「残して、依存プラグインの設定だけ足す (Recommended)」「消して作り直す」 |
| `settings.local.json` | 「残す (Recommended)」「消す」。個人の設定で、ふつう git に入っていない |
| `nihongo-style.md` | 「残す (Recommended)」「雛形で作り直す」。ユーザーが好みに書き換えたものかもしれない |

「1 つずつ選ぶ」と答えた種類は、続けて multiSelect で「消すものを選んでください」と聞く。
1 問に 4 件まで、1 回に 4 問まで。選ばれなかったものは残す。各選択肢の説明には 2 節で読んだ 1 行を入れる。

`CLAUDE.md` は聞かずに置き換える。ただし git で管理していないときだけは、
「CLAUDE.md は git の外にあり、置き換えると元に戻せない」と書いて、置き換えてよいか聞く。
断られたら `CLAUDE.md` には触らず、報告にそう書く。

## 4. 消して、置く

消すと答えたものは**全部消す**。中身を確かめ直したり、一部を残したりしない。

```bash
rm -rf <消すと答えたファイルとフォルダ>
find .claude -type d -empty -delete
```

そのあと置く。

1. `.claude/commands/nihongo.md`: `${CLAUDE_PLUGIN_ROOT}/templates/nihongo.md` をそのままコピーする
2. `.claude/settings.json`:
   - 無い、または消したなら、`${CLAUDE_PLUGIN_ROOT}/templates/settings.json` をそのままコピーする
   - 残すなら、雛形の `extraKnownMarketplaces` と `enabledPlugins` の項目を足す。既にある項目は変えない。
     ほかのキー(`permissions`、`env`、`hooks` など)には触らない。書いたあとで JSON として読めるか確かめる
3. `.claude/nihongo-style.md`: 無い、または「雛形で作り直す」と答えたなら、`${CLAUDE_PLUGIN_ROOT}/templates/nihongo-style.md` をそのままコピーする。残すと答えたなら触らない
4. `.claude/settings.local.json` は、消すと答えたとき以外は触らない

## 5. CLAUDE.md を書く

`CLAUDE.md` は毎セッション全文が読まれる。長さがそのまま費用になるので、60 行以内を目安にする。
**書くのは、書いていないと Claude が間違えることだけ。**

読むもの:

- `README.md`、ルートにあるビルドの定義(`package.json`、`pyproject.toml`、`Makefile`、`Cargo.toml` など)
- ソースの上 2 階層の構成、`git log --oneline -20`
- 置き換える前の `CLAUDE.md`(あれば)。材料として読む。そのまま写さない

書くもの:

- 1 行目に、何のリポジトリか。詳しくは README を指す
- 動かすコマンド(ビルド、テスト、lint、起動)。ビルドの定義に実在するものだけを書く
- 守らないと壊れる決まりごと。前の `CLAUDE.md` にあった決まりごとは、コードを見て今も正しいと確かめられたものだけ残す
- 日本語の文書や文言を直すときは `/nihongo <範囲>` を使うこと

書かないもの: README の写し、どのリポジトリにも当てはまる一般論、ディレクトリの一覧、開発の経緯、
コードを読めば分かること。

前の `CLAUDE.md` から残さなかった節は、見出しと残さなかった理由を報告に書く。

## 6. 依存プラグインを確かめる

`natural-japanese:natural-japanese`、`natural-japanese:critical-thinking`、`yomiyasu:yomiyasu` が
使えるスキルに含まれているか見る。欠けていたら、報告の最後に次を載せる。

```
/plugin marketplace add coji/natural-japanese
/plugin install natural-japanese@natural-japanese
/plugin marketplace add nanaism/yomiyasu
/plugin install yomiyasu@yomiyasu
```

入れたあとは Claude Code を開き直す必要がある。

## 7. 報告する

- 消したもの(種類ごとに名前を並べる)と、残したもの
- 置いたもの(`nihongo.md` を上書きしたか、`settings.json` を作ったか足したか、`nihongo-style.md` を置いたか残したか)
- 文体の決まりは `.claude/nihongo-style.md` を書き換えると変えられること
- `CLAUDE.md` の見出しの構成と、置き換える前の `CLAUDE.md` から残さなかった節
- 依存プラグインが入っているか。入っていなければ入れ方
- 使い方の例: `/nihongo docs/`、`/nihongo src/components/ README.md`、`/nihongo --check docs/`
- 戻し方: git で管理していたものは `git restore` と `git checkout` で戻せる
