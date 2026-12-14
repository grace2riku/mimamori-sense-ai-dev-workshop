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

生成物の `dist/` と依存パッケージの `node_modules/` はGit管理対象外です。原稿・テーマ・設定・ロックファイルを管理し、配布PDFはGitHub Releasesに添付します。2026-12-15の講座に向け、12-14の公開を目標とします。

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

### PDFのしおり

`npm run build:pdf` は `--pdf-outlines --pdf-outlines.pages=false` でしおりを有効にし、見出しだけを使います。表紙を含め、各スライドに `##` の見出しを1つ置いてください。画像を全面に載せる `source-page` では、見出しはしおりに使い、本文では非表示にします。

## 配布前の確認

- `npm run build` が成功すること。
- PDFを開き、日本語の文字化け、はみ出し、画像抜けがないこと。
- 原稿とPDFのスライド数が一致すること。
- PDFのしおりに各スライド名が同じ階層で1回ずつ並び、選択すると該当ページに移動すること。
- 出典・事実・未確認事項の扱いを確認すること。

## 困ったとき

- `marp: command not found`：ルートで `npm install` を実行してください。
- ブラウザが見つからない：Chromeなどをインストールしてください。自動検出できないmacOS環境では、次のように指定できます。

  ```bash
  npm run build:pdf -- --browser-path '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
  ```

- テーマが反映されない：リポジトリのルートをVSCodeで開き、拡張機能が有効になっていることを確認してください。
- 日本語が崩れる：利用するOSに日本語フォントを用意し、`themes/workshop.css` のフォント指定を確認してください。
- PDF生成が `Timed out after waiting 30000ms` で止まる：`npm run build:pdf -- --browser-timeout 120` でブラウザ操作の待ち時間を延長できます。Issue #14の全46枚の確認版はこの指定で生成しました。
- npm接続エラー：ネットワークに接続できるターミナルで実行してください。社内プロキシが必要な場合は社内の設定に従ってください。

## 公式資料

- [Marp CLI](https://github.com/marp-team/marp-cli)
- [Marp for VS Code](https://github.com/marp-team/marp-vscode)
- [Marpit Markdownの記法](https://marpit.marp.app/markdown)

## 今回の配布版の確認（Issue #14）

- 開催条件は本編75分＋質疑15分、休憩なし。デモ動画を本編に含める。2026-12-13に起動・転倒検出をまとめた動画1本の原本映像を確認。時刻設定は機能紹介のみとし、デモの時間配分は [outline.md](outline.md#デモ動画の計画issue-14) で確認する。
- 動画はPDF内での再生を前提にせず、当日は別途ローカルファイルを再生する。
- PDFのS09eには起動・人物検出・転倒検出・通常表示への復帰の静止画4点と説明を配置する。時刻設定はS09の機能紹介だけとし、デモは省略する。
- 動画の撮影条件・版と静止画の出典を `assets/README.md` に記録する。YouTubeへの投稿報告は記録済み。動画ファイルのRelease添付の有無は別途決める。
- 最終確認後、対象コミットに開催回・版を示すタグを付け、Releaseへ `dist/workshop.pdf` を添付する。
- Release本文には開催日、対象版、資料の概要、残る未確認事項があればその扱いを記載する。
- 公開目標は2026-12-14。公開後は添付PDFを取得して表示と版を確認する。

動画リンクと代替静止画は配置済み。発表用PCでの再生・音量確認、リハーサル、全ページ確認、タグ・Release作成の状況は [release-checklist.md](release-checklist.md) に記録する。公開前の準備がすべて完了するまでIssue #14を開いたまま管理する。
