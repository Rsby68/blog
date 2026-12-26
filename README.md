# セットアップ手順

最初に `YOUR NAME` と `YOUR-GITHUB-ID` を全ファイルで置換してください
（_quarto.yml / index.qmd / posts/_metadata.yml / CLAUDE.md）。

## 1. 執筆環境（ローカル）
1. **Quarto** をインストール: https://quarto.org/docs/get-started/
2. **VS Code** に拡張機能「Quarto」を入れる（プレビュー・数式補完・引用補完）
3. このフォルダで `quarto preview` → ブラウザで表示を確認しながら書ける

## 2. 文献管理（Zotero）
1. Zotero 本体とブラウザ拡張（Zotero Connector）を入れる
2. Zotero プラグイン **Better BibTeX** を入れる
3. 設定 → Better BibTeX → 引用キーの形式を `auth.lower + year`（例: kamenica2011）に
4. ブログ用コレクションを作り、右クリック →「コレクションをエクスポート」
   - 形式: Better BibTeX、「自動更新を有効にする」にチェック
   - 保存先: このリポジトリの `references.bib`
5. 以後、Zotero に文献を足すだけで .bib が更新され、記事中で `[@key]` と書けば引用できる

## 3. 公開（GitHub Pages）
1. GitHub に `blog` リポジトリを作って push
2. 初回だけローカルで `quarto publish gh-pages` を実行（gh-pages ブランチが作られる）
3. 以降は main に push するたびに GitHub Actions が自動で公開
4. URL: https://YOUR-GITHUB-ID.github.io/blog
5. 独自ドメインを使う場合は、Settings → Pages で設定し、`_quarto.yml` の site-url を変更

## 4. Zenn（転載先）
1. 別リポジトリ（例: `zenn-content`）を作り、`npx zenn init`
2. Zenn の設定画面で GitHub 連携をして、そのリポジトリを指定
3. 実装寄りの記事だけ転載する。手順は CLAUDE.md に記載（Claude Code に頼める）

## 記事の書き方
- 新しい記事: `posts/<slug>/index.qmd` を作る（下の雛形をコピーすると楽）
  - 論文精読: `posts/paper-reading-01/` ／ 雑多なブログ: `posts/notes-01/`
  - ゲーム理論シリーズ: `posts/game-theory-01/` ／ 神経進化シリーズ: `posts/neuroevolution-01/`
- `draft: true` の間は公開されない
- コードを実行する記事は `quarto render` してから `_freeze/` ごと commit する
