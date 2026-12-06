# Markdown / Marpでの資料作成

## 必要な環境

- Node.js 22以上（このリポジトリの `.nvmrc` は22系を指定）
- npm
- Google Chrome、Microsoft Edge、Firefoxのいずれか（PDF生成用）
- VSCodeと拡張機能「Marp for VS Code」（プレビュー用）

Marp CLIはプロジェクト内の開発依存として4.5.1に固定しています。グローバルインストールは不要です。

## 初回セットアップ

リポジトリのルートで実行します。

```bash
npm install
npm run build
```

初回の `npm install` で生成される `package-lock.json` もGitにコミットしてください。それ以降の環境構築では `npm ci` を使用すると依存パッケージをロックファイルに合わせてインストールできます。

VSCode拡張が未導入の場合は、拡張機能画面で `@recommended` を検索し、Marp for VS Codeをインストールします。

## 編集とプレビュー

1. `slides/workshop.md` を開きます。
2. コマンドパレットから「Markdown: Open Preview to the Side」を実行します。
3. Markdownを編集して保存すると、スライドのプレビューが更新されます。

テーマは `themes/workshop.css` で変更します。VSCodeとCLIの両方で同じテーマを読み込む設定です。文字の見た目は利用可能なフォントに依存するため、最終PDFで日本語表示と改行位置を確認してください。

## コマンドと出力先

| コマンド | 内容 | 出力先 |
| --- | --- | --- |
| `npm run build` | HTMLとPDFを生成 | `dist/workshop.html`、`dist/workshop.pdf` |
| `npm run build:pdf` | 配布用PDFを生成 | `dist/workshop.pdf` |
| `npm run build:html` | ブラウザ閲覧用HTMLを生成 | `dist/workshop.html` |
| `npm run watch` | 原稿の変更を監視してHTMLを再生成 | `dist/workshop.html` |

`watch` はCtrl+Cで終了します。ブラウザで開いたHTMLは必要に応じて再読み込みしてください。通常の編集ではVSCodeのプレビューが便利です。

VSCodeの「ターミナル → ビルドタスクの実行」からもPDFを生成できます。拡張機能の「Marp: Export Slide Deck...」でも書き出せますが、配布版は上記のnpmコマンドに統一します。

生成物の `dist/` と依存パッケージの `node_modules/` はGit管理対象外です。原稿・テーマ・設定・ロックファイルを管理し、配布PDFは必要に応じてGitHub Releasesなどに添付します。

## 基本的な書き方

ファイル冒頭の `marp: true` などを含むブロックは設定です。本文中の `---` がスライドの区切りになります。

```markdown
## スライドのタイトル

- 伝えたい内容
- 具体例

---

## 次のスライド

![w:700 実機写真](../assets/hardware.jpeg)

<!-- 発表者用メモ。通常のPDFには表示されません。 -->
```

上記の画像名は記法の例です。画像を配置してから参照してください。PDF生成ではリポジトリ内の画像を読み込むため `--allow-local-files` を指定しています。HTMLは素材への相対参照を保持するため、単独配布にはPDFを使用してください。

## 配布前の確認

- `npm run build` が成功すること。
- PDFを開き、日本語の文字化け、はみ出し、画像抜けがないこと。
- 原稿とPDFのスライド数が一致すること。
- 出典・事実・未確認事項の扱いを確認すること。

## 困ったとき

- `marp: command not found`：ルートで `npm install` を実行してください。
- ブラウザが見つからない：Chromeなどをインストールしてください。自動検出できないmacOS環境では、次のように指定できます。

  ```bash
  npm run build:pdf -- --browser-path '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
  ```

- テーマが反映されない：リポジトリのルートをVSCodeで開き、拡張機能が有効になっていることを確認してください。
- 日本語が崩れる：利用するOSに日本語フォントを用意し、`themes/workshop.css` のフォント指定を確認してください。
- npm接続エラー：ネットワークに接続できるターミナルで実行してください。社内プロキシが必要な場合は社内の設定に従ってください。

## 公式資料

- [Marp CLI](https://github.com/marp-team/marp-cli)
- [Marp for VS Code](https://github.com/marp-team/marp-vscode)
- [Marpit Markdownの記法](https://marpit.marp.app/markdown)
