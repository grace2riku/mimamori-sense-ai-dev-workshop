# AIコーディングエージェントを使用した組込みソフトウェア開発

家庭用見守り端末「MimamoriSense」の個人開発事例を紹介する社内講座の資料作成用リポジトリです。

## 講座の目的

AIコーディングエージェントを使った組込みソフトウェア開発の流れがイメージできること。

## 講座概要

Renesas社製評価ボードで「家庭内見守り端末」をテーマに、AIコーディングエージェント（Claude Code、Codex）を使用して開発し、プログラミングコンテストに応募しました。

業務ではなく個人開発の事例として、組込みソフトウェア開発でAIコーディングエージェントをどう使い、結果がどうだったのかを紹介します。

- 対象プロジェクト: [grace2riku/mimamori-sense](https://github.com/grace2riku/mimamori-sense)
- 講座資料用リポジトリ名: `mimamori-sense-ai-dev-workshop`
- 作成先・公開範囲: `grace2riku` 配下・公開

## 資料構成

| パス | 内容 |
| --- | --- |
| [docs/outline.md](docs/outline.md) | 講座構成案と未決定事項 |
| [docs/project-notes.md](docs/project-notes.md) | 対象プロジェクトの調査メモ・出典 |
| [slides/workshop.md](slides/workshop.md) | Marp形式のスライド原稿 |
| [docs/authoring.md](docs/authoring.md) | 環境構築・編集・PDF生成の手順 |
| themes/ | スライドの共通CSSテーマ |
| assets/ | 図・写真などの素材 |
| dist/ | 生成したPDF・HTML（Git管理対象外） |

## 資料の編集とPDF生成

MarkdownをMarpでスライド化し、最終成果物をPDFとして配布します。Node.js 22以上とGoogle Chromeなどの対応ブラウザを用意し、初回はリポジトリのルートで実行してください。

```bash
npm install
npm run build
```

`slides/workshop.md` を編集し、VSCodeのMarkdownプレビューで表示を確認します。`npm run build:pdf` で `dist/workshop.pdf` を生成できます。詳しくは[資料作成手順](docs/authoring.md)を参照してください。

## 作成の進め方

1. 講座時間と受講者の前提知識を決める（資料はMarkdown / Marp → PDF）。
2. 開発履歴と実体験から、紹介する具体的な事例を選ぶ。
3. 講座構成を固め、スライドと説明用の図を作る。
4. 内容・出典・所要時間を確認して配布版を作る。

## 変更管理

原稿と素材をこのリポジトリで管理します。変更は内容のまとまりごとにコミットし、メッセージに変更の目的を記載します。資料が完成した時点で、開催回や版に対応するタグを付けます。

元プロジェクトのコードは参照リンクで扱い、必要な抜粋には参照元とコミットを記載します。公開リポジトリのため、社内限定情報や認証情報を含むログを追加しないでください。
