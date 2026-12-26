# Strix Uralensis の研究ノート

ゲーム理論 × AIエージェントの研究ログです。[Quarto](https://quarto.org/) で作り、GitHub Pages で公開しています。

公開サイト: https://rsby68.github.io/blog/

## 記事を書く

1. 種類に合う雛形をフォルダごとコピーし、`posts/<slug>/` という名前にする

   | 種類 | 雛形 |
   |---|---|
   | 論文精読 | `posts/paper-reading-01/` |
   | 雑多なブログ | `posts/notes-01/` |
   | ゲーム理論シリーズ | `posts/game-theory-01/` |
   | 神経進化シリーズ | `posts/neuroevolution-01/` |

   ```sh
   cp -r posts/notes-01 posts/my-new-post
   ```

2. `index.qmd` の先頭にある `title`、`description`（一覧に出る概要）、`date`、`categories` を書き換える
3. `quarto preview` を実行し、ブラウザで表示を確認しながら本文を書く
4. 公開するときに `draft: true` の行を消す
5. commit して `main` に push する。GitHub Actions が数分でサイトに反映する

`draft: true` の記事はサイトに出ません。ただし、このリポジトリは公開なので、push した下書きのファイルは誰でも読めます。

### よく使う書き方

| 内容 | 書き方 |
|---|---|
| 引用 | `[@kamenica2011]`（文末に参考文献が自動で並ぶ） |
| 数式 | `$E[X]$`、独立した行は `$$ ... $$` |
| 脚注 | `本文^[脚注の中身]` |

### コードを実行する記事

公開時の GitHub Actions ではコードを実行しません。手元で次を実行し、できた `_freeze/` も一緒に commit します。

```sh
quarto render posts/<slug>/index.qmd
```

## 文献を追加する

文献は `references.bib` にまとめています。Zotero のプラグイン Better BibTeX から自動で書き出すため、直接編集せず Zotero 側で追加・修正します。

新しい環境で設定するとき:

1. [Zotero](https://www.zotero.org/) と [Better BibTeX](https://retorque.re/zotero-better-bibtex/) を入れる
2. 引用キーの形式を `auth.lower + year`（例: `kamenica2011`）にする
3. ブログ用コレクションを Better BibTeX 形式で `references.bib` に書き出し、「自動更新」を有効にする

## 執筆環境を用意する

1. [Quarto](https://quarto.org/docs/get-started/) をインストールする
2. VS Code を使う場合は、拡張機能「Quarto」を入れる
3. このリポジトリを clone し、フォルダ内で `quarto preview` を実行する

## ファイル構成

| 場所 | 内容 |
|---|---|
| `posts/` | 記事。著者名などの共通設定は `posts/_metadata.yml` |
| `index.qmd` / `about.qmd` | トップページ / About ページ |
| `_quarto.yml` | サイト名、メニュー、フォントなどの設定 |
| `theme/` | 配色と見た目（`light.scss`、`dark.scss`、共通の `base.scss`） |
| `images/` | ロゴ |
| `references.bib` | 参考文献 |
| `CLAUDE.md` | AI に頼む作業の範囲と、Zenn への転載手順 |
