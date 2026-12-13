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
- 開催日: 2026年12月15日
- 時間: 本編75分（事前撮影したデモ動画を含む）＋質疑15分、休憩なし
- PDF公開目標: 2026年12月14日、[GitHub Releases](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/releases)
- デモ動画: [起動・転倒検出の動画をYouTubeへ投稿済み](https://youtube.com/shorts/BolcgQrADgg)（22秒との講師報告、提供MOVは21秒）。2026-12-13に原本映像を確認。時刻設定は機能紹介のみ。動画リンクと代替静止画を配置済み。2026-12-13講師報告で再生・音量確認はOK（[計画・進捗](docs/outline.md#デモ動画の計画issue-14)）

## 資料構成

| パス | 内容 |
| --- | --- |
| [docs/brief.md](docs/brief.md) | 講師からの構成案・制作条件 |
| [docs/outline.md](docs/outline.md) | 90分の時間配分案と46枚の構成 |
| [docs/open-questions.md](docs/open-questions.md) | ★の確認事項・素材待ち |
| [docs/research.md](docs/research.md) | 開発履歴・一次資料の確認結果 |
| [docs/effort.md](docs/effort.md) | WakaTime記録時間の集計（対象11名称・179時間5分） |
| [docs/project-notes.md](docs/project-notes.md) | 対象プロジェクトの調査メモ・出典 |
| [slides/workshop.md](slides/workshop.md) | Marp形式のスライド原稿 |
| [docs/authoring.md](docs/authoring.md) | 環境構築・編集・PDF生成の手順 |
| [docs/release-checklist.md](docs/release-checklist.md) | 配布前確認とリハーサルの記録 |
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

1. 90分（質疑込み）、AIエージェント初心者向けの条件で構成を整理する。
2. 46枚の原稿と残る確認事項を確認する。氏名・自己紹介は講師提供原稿を反映済み。
3. 写真・設定画面・実機ログなど、紹介する具体例を追加する。
4. 本編75分＋質疑15分（休憩なし）でリハーサルし、内容・出典・所要時間を確認して配布版を作る。

現時点のPDFは作成中です。採用サンプル・設定と生成コードの関係・マニュアル参照箇所を整理しました（Issue #6、docs/research.md R11）。講師提供の手順書・プロパティ・ピン設定画面を配置済みです。GUIへの入口の説明も追加済み（Issue #17）、一部の採用時点情報は確認待ちです。開発の反復図と、元Issue #203のタッチ不応答を扱う実例・公開ログを追加しています（Issue #7、調査記録はdocs/research.md R10、AIへの共有は講師の記憶として記載）。Colabの操作例と6月のround1モデル反映の工程図をS27・S28へ追加しました（Issue #8、docs/research.md R13）。8月のCLI導入とは時期を区別しています。設計確認のLCD質問は教材用の架空例です。実機外観・通常画面・起動画面の写真と、採用した起動画面の元デザインも配置済みです（Issue #5、出典・公開了承はassets/README.md）。動画リンクと代替静止画4点をS09eへ配置しました（Issue #14）。未確認事項は本文・発表者メモ・確認事項一覧に明記し、講師談・記録上の事実・説明用の例を区別しています。

## 変更管理

原稿と素材をこのリポジトリで管理します。変更は内容のまとまりごとにコミットし、メッセージに変更の目的を記載します。資料が完成した時点で、開催回や版に対応するタグを付けます。

元プロジェクトのコードは参照リンクで扱い、必要な抜粋には参照元とコミットを記載します。公開リポジトリのため、社内限定情報や認証情報を含むログを追加しないでください。
