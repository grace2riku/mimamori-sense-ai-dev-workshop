---
marp: true
theme: workshop
size: 16:9
paginate: true
title: AIコーディングエージェントを使用した組込みソフトウェア開発
description: MimamoriSenseの個人開発事例 / 90分講座の作成中原稿
footer: MimamoriSense / 講座資料・作成中
---

<!-- _class: lead cover -->
<!-- _paginate: false -->
<!-- _footer: "" -->

## AIコーディングエージェントを使用した<br>組込みソフトウェア開発

家庭用見守り端末「MimamoriSense」の個人開発事例

2026年12月15日

阿部 耕二（あべ こうじ）

<!-- S01｜Q01。開催日は2026-12-07、公開用氏名は2026-12-08に講師確認済み。 -->

---

## この講座で持ち帰ってほしいこと

**AIを使った組込み開発の流れをイメージできる**

- ハードウェア制御を含む開発で、何を任せられたか
- 人が担当した判断と実機確認
- うまくいった工夫と、時間がかかったこと

<!-- S02｜AIエージェント初心者向け。組込み経験者もいる前提。技術詳細より進め方を優先。 -->

---

## 目次

1. 自己紹介・AIコーディングエージェントの前提
2. 何をしたのか／結果／費用・期間
3. 開発の流れ
4. 苦労したこと・驚いたこと
5. まとめ・質疑

<!-- S03｜本編75分＋質疑15分、休憩なしで確定。参考資料は末尾。 -->

---

## 自己紹介

**阿部 耕二（あべ こうじ）**

- 医療機器の組込みソフトウェア開発

<!-- S04｜Q01。2026-12-08に講師から受領した公開用の氏名・自己紹介を反映。 -->

---

## AIコーディングエージェントとは

依頼に応じてコードを調べ、ファイルを編集するツールです。

- MimamoriSenseでは、実装や修正、レビューを依頼
- 実行環境と権限の範囲で、コマンドも実行

| 使用したツール | モデル名 |
| --- | --- |
| Claude Code | Claude Opus 4.5、4.6、4.7、4.8、5 と Claude Fable 5 |
| Codex | GPT-6 Astra |

Claudeのモデル名は2026年2月1日〜9月22日の共同著者署名に基づきます。
Codexのモデル名は講師の申告によるもので、使用時期は未確認です。

**実機の挙動は人が観測して報告**

<!-- S05｜講師の構成案と docs/research.md R20（Issue #26、#32）。署名の日付は最初と最後の記録。継続使用や切替日、全作業の実行モデルは分からない。Opus 4.6の署名2種はまとめた。実機の操作まで自動化したとは説明しない。 -->

---

<!-- _class: model-history -->

## Claude と GPT の主な発表（2025年12月〜2026年4月）

ここからの年表は両社の公式発表です。講師の使用記録は前のページにまとめました。

| 発表日 | モデル | 提供先や主な変化 |
| --- | --- | --- |
| 2025/12/11 | [GPT-5.2](https://openai.com/index/introducing-gpt-5-2/) | ChatGPTの有料プランから順次提供 |
| 12/18 | [GPT-5.2-Codex](https://openai.com/index/introducing-gpt-5-2-codex/) | コーディングエージェントのCodexに搭載 |
| 2026/2/5 | [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6) | Claude Codeで複数のエージェントが協力可能に |
| 2/5 | [GPT-5.3-Codex](https://openai.com/index/introducing-gpt-5-3-codex/) | Codexで長時間の開発作業に対応 |
| 3/5 | [GPT-5.4](https://openai.com/index/introducing-gpt-5-4/) | ChatGPT、Codex、APIで提供開始 |
| 4/23 | [GPT-5.5](https://openai.com/index/introducing-gpt-5-5/) | ChatGPTとCodexに搭載。**API公開は翌4/24** |

Claude と ChatGPT は対話に、Claude Code と Codex は開発作業に使えます。
APIを使うと、プログラムからモデルを呼び出せます。

<!-- S05a｜R21。出典は各モデル名のリンク。GPT-5.5を例に、製品への搭載日とAPI公開日が違うことを説明する。 -->

---

<!-- _class: model-history -->

## Claude と GPT の主な発表（2026年5月〜12月14日）

同じモデルでも、限られた利用者が試せる日と一般提供の開始日は異なります。

| 発表日 | モデル | 提供先や主な変化 |
| --- | --- | --- |
| 5/28 | [Claude Opus 4.8](https://www.anthropic.com/news/models) | 長時間の作業での一貫性を改善 |
| 6/9 | [Claude Fable 5 と Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) | Fableは一般提供、Mythosは限定提供 |
| 7/9 | [GPT-5.6 Sol](https://openai.com/index/gpt-5-6/) | **6/26の限定プレビューを経て一般提供** |
| 7/24 | [Claude Opus 5](https://www.anthropic.com/news/models) | 長時間動くエージェントの処理能力を強化 |
| 9/3 | [GPT-6 Astra](https://openai.com/index/gpt-6-astra/) | 一部の組織から順次提供 |
| 9/22 | [Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5) | コードの処理効率を改善する能力を強化 |
| 11/17 | [GPT-6.2 Astra と Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) | 両モデルをAPIで提供 |
| 12/11 | [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) | ChatGPTとCodexで動画や音声の解析に対応 |

**MimamoriSenseの開発と工数・費用の集計は9月30日まで**です。

<!-- S05b｜R21。出典は各モデル名のリンク。公式発表と個人の利用開始日は別。11月以降の例は開発期間外。 -->

---

## 応募したコンテスト

**TRONプログラミングコンテスト2026**

- μT-Kernel 3.0を活用したプログラムを募集
- テーマは「TRON × AI」
- RTOSアプリケーション **一般部門** に応募

[コンテスト概要・応募部門](https://www.tron.org/ja/programming_contest-2026/apply/)

<!-- S06｜一般部門への応募は講師談。概要はTRONフォーラム公式情報を2026-12-07確認。審査結果・受賞有無は記載しない。 -->

---

## 応募した理由

- AIコーディングエージェントを実践で学びたい
- 描画フレームワークを使った画面開発を学びたい
- 身近な課題をきっかけに、社会に役立つものを作りたい

**期限と題材のある個人開発として挑戦した**

<!-- S07｜講師談。応募動機は講師の希望により一般化。 -->

---

<!-- _class: hardware-photo -->

## 使用した評価ボード　Renesas EK-RA8P1

![EK-RA8P1、カメラ、LCD、スピーカーを組み合わせた実機](../assets/hardware.jpeg)

**搭載マイコン RA8P1**（2025年7月発売・量産開始）

- 今回の搭載品は、プログラムを実行するCPUが2コア
  - Cortex-M85（最大1 GHz）
  - Cortex-M33（最大250 MHz）
- 専用回路の **NPU（Ethos-U55）** がAI推論を高速化

**評価ボード EK-RA8P1** での接続

- カメラとタッチ対応LCDをボードに接続
- 音声コーデックを介してスピーカーから警報を鳴らす

<!-- S08｜Q08・Issue #5。写真は元プロジェクトdoc/submission/images/hardware.jpegを無加工で使用（表示サイズのみ調整）。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md および同コミットの写真・setup-guide。撮影時ファームウェアはREADME記載のc9922cf20d52afd16b2b3a1357d0d0a81f321994。撮影者・撮影日時は未確認。構成・公開可否はassets/README.md。Issue #28・調査メモR22。写真の基板と、そこに載るマイコンを指し分ける。搭載品はR7KA8P1KFLCAC。周波数はメーカー仕様上の最大値。人物検出で使うAI推論と、その結果から行う転倒判定は次のページで区別する。開発環境はe2 studioとFSP。2026-12-15確認。発売・量産開始とNPUの出典 https://www.renesas.com/ja/about/newsroom/renesas-sets-new-mcu-performance-bar-1-ghz-ra8p1-devices-ai-acceleration 。ボード仕様の出典: https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1 。写真内の数値を性能の代表値とはしない。 -->

---

<!-- _class: operation-photo -->

## つくったもの：MimamoriSense

![実機LCDの通常画面。カメラ映像に人物検出枠と日時を表示](../assets/normal.jpeg)

家庭用見守り端末

**人物を検出し、転倒状態を判定**

- カメラ映像からAIで人物を検出
- 検出枠の形と連続した結果で判定
- LCDに結果を表示し、転倒時は警報
- タッチ操作で日付・時刻を設定

[対象プロジェクト](https://github.com/grace2riku/mimamori-sense) ／ [動作動画](https://youtube.com/shorts/BolcgQrADgg)

<!-- S09｜Q08・Issue #5。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md （blob 7afa33227a1da3048ed21fd836ea5a6b4fc82a48）および同コミットのdoc/submission/images/normal.jpeg。写真は無加工で使用（表示サイズのみ調整）。撮影時ファームウェアはREADME記載のc9922cf20d52afd16b2b3a1357d0d0a81f321994。写真は通常画面の表示例であり、転倒時の発音成功や精度・信頼性の保証ではない。日時・FPS等は撮影時の表示例で、性能の代表値とはしない。完成品の説明を先に行い、内部実装は後半へ。デモはS09eで再生する。2026-12-13に提供MOVの映像を確認。起動画面→人物検出→赤い転倒検出表示→通常表示を1本で紹介できる。YouTube投稿先：https://youtube.com/shorts/BolcgQrADgg 。22秒との講師報告に対し、提供MOVのメタデータは21秒。時刻設定は2026-12-13講師指定でデモを省き、機能紹介のみ。AIによる音声聴取は未実施。2026-12-13講師報告で再生・音量確認はOK。電源操作そのものは未確認で、動画内の時刻を起動時間・検出遅延の測定値にしない。動画3本で再生計2分30秒、切替・説明込み約4分は旧案。現在は1本に統合し、切替・説明時間をリハーサルで調整する。出典・観察時刻・確認範囲はassets/README.md。この通常画面写真は既存素材。動画から抽出した代替静止画4点はS09eに配置（Issue #14）。 -->

---

<!-- _class: source-page -->
<!-- _footer: "出典：MimamoriSense TRON2026 紹介資料 p2（参照版 2ed7366）" -->

## 家庭内で異変に気づくための見守り

![家庭内で異変に気づくための見守り](../assets/issue-20/tron2026-p02.png)

<!-- S09a｜Issue #20。指定PDF p2を全ページ画像として掲載。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf#page=2 。PDF内の1920×1080画像を抽出し、縦横比を保って表示。内容の改変・切り抜きなし。画像内右下の番号は元PDFのページ番号。講座のページ番号は下端。 -->

---

<!-- _class: source-page -->
<!-- _footer: "出典：MimamoriSense TRON2026 紹介資料 p3（参照版 2ed7366）" -->

## 画像から転倒判定までの処理

![画像から転倒判定までの処理](../assets/issue-20/tron2026-p03.png)

<!-- S09b｜Issue #20。指定PDF p3を全ページ画像として掲載。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf#page=3 。PDF内の1920×1080画像を抽出し、縦横比を保って表示。内容の改変・切り抜きなし。画像内右下の番号は元PDFのページ番号。講座のページ番号は下端。 -->

---

<!-- _class: source-page -->
<!-- _footer: "出典：MimamoriSense TRON2026 紹介資料 p4（参照版 2ed7366）" -->

## 転倒判定の状態遷移

![転倒判定の状態遷移](../assets/issue-20/tron2026-p04.png)

<!-- S09c｜Issue #20。指定PDF p4を全ページ画像として掲載。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf#page=4 。PDF内の1920×1080画像を抽出し、縦横比を保って表示。内容の改変・切り抜きなし。画像内右下の番号は元PDFのページ番号。講座のページ番号は下端。 -->

---

<!-- _class: source-page -->
<!-- _footer: "出典：MimamoriSense TRON2026 紹介資料 p5（参照版 2ed7366）" -->

## 実機画面で見る判定の変化

![実機画面で見る判定の変化](../assets/issue-20/tron2026-p05.png)

<!-- S09d｜Issue #20。指定PDF p5を全ページ画像として掲載。出典: https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf#page=5 。PDF内の1920×1080画像を抽出し、縦横比を保って表示。内容の改変・切り抜きなし。画像内右下の番号は元PDFのページ番号。講座のページ番号は下端。 -->

---

<!-- _class: demo-stills -->
<!-- _footer: "出典：講師提供のMimamoriSense動画（2026-12-13受領）" -->

## 動画で見る起動と転倒検出

[起動・転倒検出の動画を再生（YouTube／約22秒）](https://youtube.com/shorts/BolcgQrADgg)

| 1 起動画面 | 2 人物を検出 | 3 転倒検出の表示 | 4 通常表示に復帰 |
| --- | --- | --- | --- |
| ![動画6秒時点の起動画面](../assets/issue-14/startup-06s.jpg) | ![動画10秒時点の人物検出画面](../assets/issue-14/monitoring-10s.jpg) | ![動画16秒時点の赤い転倒検出表示](../assets/issue-14/fall-16s.jpg) | ![動画20秒時点の通常表示への復帰](../assets/issue-14/recovery-20s.jpg) |
| 6秒時点 | 10秒時点・緑の枠 | 16秒時点・赤の枠 | 20秒時点・緑の枠 |

上体を下げると赤い表示に変わり、その後、緑の通常表示に戻る。

動画から抜き出した実機画面。時刻は動画内の位置。

<!-- S09e｜Issue #14。2026-12-13に講師が提供したMOVの6・10・16・20秒のフレームを抽出。元画像を保持し、CSSでLCD付近を拡大表示。切り出した画面は動画を再生できない場合の代替説明にも使用する。原本21.000秒、YouTubeは講師報告22秒のため本文は約22秒。フレーム時刻を起動時間・検出遅延の測定値にしない。電源操作自体は未確認。AIによる音声聴取は未実施。この場面の表示変化を示す例であり、転倒判定の精度や警報音の出力成功を保証するものではない。時刻設定は2026-12-13の講師指定でデモ対象から外し、S09の機能紹介のみ。発表時は用意したローカル動画を再生する。YouTubeリンクは配布PDFの参照先。2026-12-13講師報告で再生・音量確認はOK。投影時の読みやすさとPDFとの切替は別途確認する。原本の識別・抽出条件はassets/README.md。 -->

---

## 結果：組込み開発にも使えると感じた

- コード作成はAIコーディングエージェントに依頼
- 人は目的を伝え、GUIで設定し、コードを生成
- 人が実機で動作を確認し、結果を判断
- コードができても、確認と調整は必要だった

アプリ・設定ファイル・スクリプト・生成コードの直接編集なし

<!-- S10｜Q11・Issue #29。2026-12-14の講師訂正により、講師が直接コーディングしなかったことは講師確認済みの事実として扱う（research.md R08）。2026-12-07講師確認：アプリコードの手書き・直接修正、設定ファイル・スクリプトの直接編集、生成コードの直接修正はいずれもなし。GUIでの設定操作・コード生成とは区別する。WakaTimeのCoding分類やAI行数比から手書きの有無を断定しない。全開発作業が自動だったという意味にはしない。 -->

---

## 当初の理想と、今回の到達点

主な機能は形になったが、次の機能までは組み込めなかった

- 転倒検出からLINEへ通知
- 転倒の履歴を残す
- 警報音の音量調節・ミュート
- 設定値の保存と、次回起動時の反映

<!-- S11｜未実現機能は講師談。警報そのものは実装済み。RTCバックアップによる時刻保持と、設定値全般の永続化を区別する。 -->

---

## 時間を使ったこと

- **転倒検出のチューニング**：検出結果を見て調整
- **設計品質への指摘対応**：修正と再レビュー
- **白画面の調査**：ソフトの版・給電・起動条件を記録して確認

当初予定した機能追加に使える時間が減った

<!-- S12｜講師の振り返り。項目別の時間比率は未計測。後半で設計と白画面の具体例に戻る。 -->

---

## 開発期間と費用

**2025年12月〜2026年9月末**（講師申告）

| 項目 | 支払額・概算 | 円換算の目安 |
| --- | --- | ---: |
| Claude（Pro → Max 5x） | 979.97米ドル（10回分） | 約155,061円 |
| ChatGPT Pro（Codex） | 税込94.15米ドル | 約14,897円 |
| Google Colab | 約1,200円 × 7か月 | 約8,400円 |
| **サービス利用料 合計** | | **約17.8万円** |

1ドル＝158.23円（対象10か月の月中平均の単純平均）。
円換算は概算。ハードウェア費は対象外。

<!-- S13｜Q02/Q14。2025-12-01〜2026-09-30の支払いを調査。Claudeの月額契約は12月20ドル、1月99.97ドル、2〜3月各100ドル、4〜9月各110ドル。4〜9月は日本の消費税10%を含む。別途5ドルのクレジット購入は用途不明のため、講師の指定で本開発の掲載費用から除外。9月支払い分の契約期間は10月初旬まで含む。ChatGPT Proは2026-12-08の講師確認で税込94.15ドル、9月末までの追加課金なし。いずれも本開発専用の支出とは断定しない。日銀FM08'FXERM07（東京市場ドル・円スポット17時時点/月中平均）の2025-12〜2026-09の10か月単純平均158.231円を小数第2位へ丸め、158.23円/米ドルで換算。合計=(979.97+94.15)×158.23+8,400=178,358.0076円、スライドは約17.8万円。実際のカード円引落額・手数料とは異なる。出典：https://www.stat-search.boj.or.jp/ssi/mtshtml/fm08_m_1.html （2026-12-08確認）。Colabは本開発の費用概算として約8,400円の掲載を講師了承済み。評価ボードはコンテスト事務局から提供。スピーカー、RTC電池ホルダー、ピンヘッダを含むハードウェア費は講師指定で掲載対象外。開発費全体の厳密な総額ではなく、サービス利用料の目安として示す。詳細はdocs/research.mdのR07。 -->

---

## 開発工数の目安

**179時間5分（約179.1時間）**

- 作業時間の記録ツール「WakaTime」で工数の目安を集計
- 対象期間：2025年12月1日〜2026年9月30日
- 本体と関連作業の11名称を合算（170時間1分＋9時間4分）

未記録の実機作業や待ち時間を含む「総工数」ではない

<!-- S14｜Q03・Issue #3。2026-12-08講師確認：関連7件すべてが見守り端末の開発に必要な工数のため算入。元の4名称はmimamori-sense、mimamori_sense、mimamori_sense_CPU0、mimamori_sense_CPU1。同じ開発を記録する名称で、独立した4製品という意味ではない。出典・名称別と週別の明細はdocs/effort.md。WakaTimeメール56件の検索結果から対象44週（no data通知2週を含む）を再確認し、10201分＋544分＝10745分。週報の表示値を合算。期間定義はdocs/brief.md、両端を含む。メール受信日ではなく活動対象週で選び、11/24〜11/30週は除外。9/28〜10/4週には全11名称の掲載がなく、10月分は加算していない。週報のタイムゾーンは未確認で、日付は週報表記に従う。記載なしを作業ゼロとみなさず、記録の網羅性は保証しない。Coding分類や変更行数を手書き・AI貢献率の証拠にしない。対象外プロジェクトやメール全文は掲載しない。 -->

---

## 開発の流れの全体像

![w:1100 開発の反復。目的とIssueを共有し、AIが実装、人が実機確認。結果を返して修正し、レビューと確認を経てマージする。](../assets/development-cycle.svg)

後半には、実装前に人が設計メモを確認する工程も追加

<!-- S15｜講師談をもとにした説明図。時系列の全作業を再現した図ではない。Issueは作業票、PRは変更をレビューして取り込むための単位。目的と完了条件を共有したら、AIがファイルを変更する。人は書き込み・操作で実機の結果を観測し、条件とともに返す。問題があれば修正と再確認を繰り返す。設計確認の追加はresearch.md R03。 -->

---

<!-- _class: project-instructions -->

## 最初に、目的と制約を伝える

**前提や開発ルールを、AIへの指示ファイルに残す**

| この開発で使ったエージェント | 記載先（プロジェクト直下） |
| --- | --- |
| Claude Code | `CLAUDE.md` |
| Codex | `AGENTS.md` |

AIが作業時に参照する、継続的な指示を置くMarkdownファイル。開発ルールや参照文書を残し、次の作業でも前提を共有する。

- 目的：TRONプログラミングコンテストに、AIを活用した作品で応募
- 制約：μT-Kernel 3.0を使い、評価ボード・周辺機器を指定

目的・要件の詳細は `doc/product-requirements.md` に記載し、両ファイルから参照。

出典：[CLAUDE.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/CLAUDE.md) ／ [AGENTS.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/AGENTS.md) ／ [要求定義書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/product-requirements.md)（参照版 `2ed7366`）

<!-- S16｜Issue #21。目的・制約の箇条書きは講師が伝えた要件の整理であり、初回プロンプトや指示ファイル本文の引用ではない。2026-12-12に元プロジェクトのルートCLAUDE.md・AGENTS.mdとdoc/product-requirements.mdを2ed736657c396a204c8e81cbb5e3ada080f51ac1で照合。両指示ファイルは標準ルールを定義し、要求定義書を案内している。要求定義書§1.2〜1.3に目的・μT-Kernel・コンテスト・ボードを記載。対応表はこの開発での使い分けを示す。全製品・全バージョンでファイル名が排他的という説明にはしない。指示ファイルはAIに渡す文脈で、遵守を機械的に保証する設定ではない。両ファイル末尾には参考として残した初回版（FreeRTOS記載）があるため、現在構成の根拠として引用しない。一般的な役割の出典：https://code.claude.com/docs/en/memory 、https://learn.chatgpt.com/docs/agent-configuration/agents-md （確認日2026-12-12）。詳細はresearch.md R17。 -->

---

## タスクをGitHub Issueに分ける

**Issue = 作業内容と完了条件を残す作業票**

実例：タッチしても設定ボタンが反応しない（元Issue #203）

| 書くこと | Issueに残した内容の要約 |
| --- | --- |
| 症状 | 画面に触れても、コマンドは「離している」と返す |
| 調査材料 | 操作条件、状態・座標、通信の診断ログ |
| 完了条件 | タッチ座標を取得でき、設定ボタンも反応する |

出典：[MimamoriSense Issue #203](https://github.com/grace2riku/mimamori-sense/issues/203)

<!-- S17｜Issue #7。元Issue #203の症状・調査材料・受け入れ条件を講座用に要約。実際のAIへの依頼文の引用ではない。音声出力の作業（元Issue #46 / PR #201）中に発見し、タッチ不応答を別Issueに分けた事例。S23・S24で同じ実例を追う。S32のLCD質問は独立した教材用の架空例。参照版・観測条件はresearch.md R10。 -->

---

<!-- _class: project-skills -->

## 作業手順をスキルにまとめる

**スキル = AIが繰り返す作業の手順書**

この開発で用意した手順（Claude Code用カスタムコマンドを含む）

| 名前・対象 | 何をするための手順書か |
| --- | --- |
| `implement-issue`／Claude Code | Issue確認・ブランチ作成から、設計承認・実装・実機確認を経てPRを作成 |
| `pr-review`／Claude Code | PR差分を確認し、品質・テスト・組込みの観点でレビュー結果を投稿 |
| `implement-issue`／Codex | Claude Code用の実装手順を移行。設計承認・実装・検証・実機確認を経てPRを作成 |

- 毎回の依頼で説明し直す内容を減らす
- 後から分かった注意点を、手順へ追加する

出典：[実装手順（Claude Code）](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.claude/commands/implement-issue.md)・[レビュー手順](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.claude/commands/pr-review.md)・[実装スキル（Codex）](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.agents/skills/implement-issue/SKILL.md)（参照版：2ed7366）

<!-- S18｜Issue #22。公開リポジトリの参照版2ed736657c396a204c8e81cbb5e3ada080f51ac1で確認した3ファイルの一覧。SKILL.md形式はCodex用1件、Claude Code用2件は.claude/commandsのカスタムコマンドであり、形式を同一視しない。同名implement-issueを2種類の別用途とは数えない。9/25のCodexへの移行はresearch.md R04。表は手順書に定義された内容であり、実行回数・効果・全工程の遵守実績を示さない。元の「レビュー対応→マージ→mainへ戻る」は講師が説明した運用で、この3ファイルにその全工程が定義されているわけではないため表に置換。詳細・出典はresearch.md R18。 -->

---

<!-- _class: project-skills subagents -->

## サブエージェントに実装を任せる

**`implement-issue` は全体の手順。サブエージェントは分野ごとの専門担当。**

警報音の実装例では、Issue全体を進めるAIを「親エージェント」と呼びます。

| 担当 | 作業の流れ（説明用の例） |
| --- | --- |
| 1. 親エージェントと人 | 親がIssueを読み、警報を鳴らす条件を設計し、人が承認する |
| 2. 音声担当 `audio-output` | 親から依頼を受け、警報音の生成と再生を実装する |
| 3. 親エージェント | 再生処理までコードをたどり、初期化の順序やエラー処理を確認する |
| 4. 人と親エージェント | 人が実機で警報音を確認し、親が依頼に応じてPRを作成する |

出典：[Claude Codeのカスタムコマンド](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/commands/implement-issue.md)・[Codexのスキル](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.agents/skills/implement-issue/SKILL.md)（参照版：2cc7f14）

<!-- S18a｜Issue #30、research.md R23。親はIssue全体を進めるAI。§2.5、§3、§3.5、§4、§5を基に、S-005の音声出力を委任できる場合を例示。実行ログの再現ではない。問題があれば親が修正してから人に提示する。CodexのPR作成は依頼範囲に含む場合。 -->

---

<!-- _class: project-skills subagents -->

## サブエージェント一覧①　OSとハードウェア

| 名前 | 担当する作業 |
| --- | --- |
| `rtos-migration` | FreeRTOSからμT-Kernel 3.0へ移植する |
| `fsp-config-guide` | 人がe2 studioでFSPを設定するための手順書を作る |
| `hw-display-pipeline` | 表示用メモリ、LCDコントローラ、描画エンジンを初期化・制御する |
| `camera-mipi` | MIPI CSI-2でカメラ映像を受信し、VINで画像を取り込む |
| `audio-output` | 音声デバイスを制御し、警報音を生成・再生する |
| `ipc-multicore` | CPU1を起動し、共有メモリを使ってCPU間で通信・同期する |
| `ntshell-debug` | NT-Shellの動作環境と実機確認用のコマンドを作る |

Claude Codeの**カスタムコマンド**はIssueの内容から担当を選びます。\
13種類の定義のうち、振り分け先に明記したのは12種類です。

出典：[Claude Codeの定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/agents)・[Codexの定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.codex/agents)（参照版：2cc7f14）

<!-- S18b｜Issue #30、research.md R23。各行は両ツールの定義の要約。Claude Codeは.claude/agents/配下のMarkdown。R-で始まる移植を優先。表示担当はSDRAM、GLCDC、Dave2Dを扱う。音声担当と、人が操作するための手順を書くFSP担当を対比する。 -->

---

<!-- _class: project-skills subagents -->

## サブエージェント一覧②　画面、AI、アプリと移植

| 名前 | 担当する作業 |
| --- | --- |
| `lvgl-ui` | LVGLを設定し、画面や操作部品を描画する |
| `ai-model-research` | AIモデルを選び、学習データの準備や学習・変換の方針を決める |
| `ai-model-optimize` | モデルの精度を改善し、小型化やNPU向けの変換を検証する |
| `ai-inference-impl` | 画像の前処理、推論、YOLOの検出結果の処理を実装する |
| `fall-detection-app` | 転倒判定とLCD表示を実装し、結合テストで目標値を確認する |
| `port-reference` | 他の担当に当てはまらない参照コードを移植する |

Codexの**スキル**は、Claude Codeの手順にない `ai-model-optimize` を含む13種類を指定します。\
独立して並行できる作業があり、担当を利用できる場合に委任します。\
利用できない場合や分ける利点がない場合は、親が同じ専門指示に従って実装します。

**13種類は定義の数です。どれを何回使ったか、並行して使ったかは未確認です。**

出典：[Claude Codeの定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/agents)・[Codexの定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.codex/agents)（参照版：2cc7f14）

<!-- S18c｜Issue #30、research.md R23。Codexは.codex/agents/配下のTOML。両ツールにai-model-optimizeの定義がある。Codexの§3ではF-003-3a〜3dをこの担当に振り分ける。Claude Codeの§3はF-003-1〜4をai-model-researchにまとめている。 -->

---

## サンプルプログラムから始める

**参照元を決め、必要な部分を本体へ取り込む**

- **表示：LVGLのEK-RA8P1移植サンプル**\
  `522075e`（FSP 6.2.0）→ `6ab5aa5`（FSP 6.3.0）
- **カメラ設定：Renesas Quickstart**\
  `v6.3.0.example.1`（FSP 6.3.0）を参照
- 表示側はキャッシュ管理などを移植。サンプル全体の採用とは区別

出典：[本体への反映記録 #138](https://github.com/grace2riku/mimamori-sense/commit/6308de26dfceca59defd0b2373e27785738487ec) ／ [カメラ設定 #11](https://github.com/grace2riku/mimamori-sense/issues/11)

<!-- S19｜Issue #6、research.md R11。正式名はlvgl/lv_port_renesas_ek_ra8p1、renesas/ra-fsp-examples内のquickstart_ek_ra8p1_ep。LVGLの更新前後の版と本体への反映は6308de2の差分で確認。更新前版を初回採用日の証拠とはしない。Quickstartは設定参照、LVGLは移植・変更の取り込みとして区別。OSを含むサンプルを出発点とした経緯は講師談で、最終版CPU0のOSはμT-Kernel。 -->

---

<!-- _class: fsp-entry -->

## e2 studioからFSP設定を開く

**CPU0の `configuration.xml` を開く → FSP Configuration**

| ① CPU0のプロジェクト内を開く | ② 設定タブで周辺機能を設定する |
| --- | --- |
| ![CPU0のconfiguration.xmlの位置](../assets/e2_studio_top.png) | ![FSP ConfigurationのClocks画面と設定タブ](../assets/cpu0_config_top.png) |

**Stacks：ドライバ ／ Pins：端子割当 ／ Clocks：クロック**

共通のクロック・ピン設定は `e2studio/solution.xml`（講師談）

出典：講師提供画面（部分拡大）。右はClocksを表示した例。

<!-- S19a｜Issue #17、research.md R12。S19とS20の間に追加。CPU0とCPU1を取り違えないようCPU0のconfiguration.xmlを示す。右のClocksは撮影時の表示であり、開いた直後に必ず選択されるとは説明しない。2026-12-12講師回答では共通のクロック・ピン設定はsolution.xml、コア固有設定は各configuration.xml。右のタブ表示だけから共通設定の編集先を説明しない。Stacksはドライバ、Pinsは端子割当、Clocksはクロックの設定という入口だけを紹介し、クロックツリーの詳細は扱わない。次のS20・S21がカメラI2Cの具体例。講師が2026-12-11に資料追加用に提供した画面で、撮影日・IDE/FSP版・撮影対象コミットは未確認。警告・エラーアイコンを含み、設定の妥当性・コード生成・ビルド・実機動作の成功証明にしない。原画像は無加工で保存し、CSSで必要部分を拡大表示。 -->

---

<!-- _class: i2c-guide -->

## 手順書をもとに、カメラI2Cを設定する

講師談：この操作手順書をベースに、人がe2 studioを操作した

| 操作手順書：プロパティの設定 | e2 studio：設定したプロパティ |
| --- | --- |
| ![操作手順書のGeneral設定表](../assets/issue-6/doc_issue-11-i2c-master-camera.png) | ![カメラI2Cのプロパティ画面](../assets/issue-6/camera_プロパティ_1.png) |

**Name＝`g_i2c_master_camera`、Channel＝1、Rate＝Standard**

手順書の項目・値と、GUIの表示を対応づけて確認する

出典：[元Issue #11の操作手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/fsp-setup-guide/issue-11-i2c-master-camera.md) ／ 講師提供キャプチャ（設定部分を拡大）

<!-- S20｜Issue #6。2026-12-11講師確認：この操作手順書をベースにカメラI2C設定を行った。左は手順書1-2 GeneralのName/Channel/Rate付近、右はcamera_プロパティ_1の設定表をCSSで拡大表示。手順書画像のURLはmainであり、画像撮影時コミットは未特定。リンクの2ed7366は内容照合用の版。画像を当時の操作記録やビルド成功の証明とはしない。AIの案内と人のGUI操作という分担は講師談。元画像をassetsに保持。research.md R11。 -->

---

<!-- _class: i2c-settings -->

## プロパティとピンを確認して、コード生成へ

| プロパティ：アドレス・コールバック | Pins：IIC1の端子割当 |
| --- | --- |
| ![カメラI2Cのアドレスとコールバック](../assets/issue-6/camera_プロパティ_2.png) | ![IIC1のピン設定画面](../assets/issue-6/pin_iic1.png) |

**0x3C／7-Bit、SCL1＝P512、SDA1＝P511** が手順書と対応

1. 人が設定を確認し、**Generate Project Content** を実行
2. `ra_gen/` にピン・ドライバの構成が生成される
3. AIに依頼した `src/` の処理からドライバを使い、実機で確認

<!-- S21｜Issue #6。左はcamera_プロパティ_2の設定表、右はpin_iic1の設定部分をCSSで拡大。表示値は手順書1-2と手順2に対応：Slave Address 0x3C、Address Mode 7-Bit、Callback i2c_camera_callback、Priority 4、SCL1=P512、SDA1=P511。元画像には警告・エラーアイコンがあるため、設定が完全に妥当／ビルド成功／実機動作確認済みと画像だけで断定しない。原因は未調査。下段は作業の流れであり、今回コード生成・実機試験を行ったという報告ではない。生成側は2ed7366のpin_data.c L241–249、hal_data.c L419–467、ユーザー側はcamera_thread_entry.cで照合。I2Cはセンサー制御用。初期手順書のタッチと別チャネルという記述を最終構成に一般化しない。GUIを直接AIに任せなかったのは講師の運用判断。Issue #12の講師回答では、FSP設定ガイドとGUI表示名がほぼ一致し、とくに迷わず設定でき動いたと評価。S36で紹介するが、この画面だけを実機動作の証明とはしない。 -->

---

## NT-Shellで要素技術を確認する

**NT-Shell = シリアル経由で確認コマンドを実行する窓口**

- 採用理由：カメラ・LCD・タッチなどの要素技術を、シリアルコンソールのコマンドで確認したかった
- AIに、各機能を試すコマンドと確認用コードを依頼
- 人が端末を操作して、表示・音・ログを確認する

タッチの実例：`touch status` で状態、`touch read` で座標を確認

<!-- S22｜一般的な分担は講師談。コマンドの実装は元PR #201の9e6b6098a427149f4ec5f64090ffcf00dc0db9ca、e2studio_CPU0/src/port/lv_port_indev.cのtouch_cmd_status / touch_cmd_read / usrcmd_touchで照合。機能単体の確認口は、統合後の不具合調査にも使える。実機ログとの対応はresearch.md R10。 -->

---

<!-- _class: ntshell-help -->

## helpで確認できるコマンド一覧

ソースで確認した表示の全文（見出し・区切り線＋19コマンド）

```text
Available commands:
-------------------------------------------
  ai           AI inference: ai model|config|preproc|status|time|detect|nms
  alarm        Alarm tone: alarm start|stop|status|pattern|wave|amp|volume
  audio        Audio out: audio status|init|start|stop|tone|volume|mute|reg
  camera       Camera: camera thread|phy|csi|sensor|status|start|stop|capture|info|fb|display|test
  dave2d       Dave2D GPU: dave2d status|integration|test|bench
  display      GLCDC display: status|fb|dbuf|reg|fbstat|blank|pins|signals|test|backlight
  fall         Fall detection: fall status|count|threshold|set|reset|log|display
  help         Show available commands
  info         Show system information (info sys|ver)
  led          LED control: led list | led <id> <on|off|toggle|blink>
  lvgl         LVGL control: lvgl status|mem|screen|conf|testpat
  md           Dump memory: md <addr> [length]
  mr           Read memory: mr <addr> [size(1|2|4)]
  mw           Write memory: mw <addr> <val> [size] [count]
  reset        Reset the system
  sdram        SDRAM control: sdram status|check|map|test
  time         Time: time | time set YYYY-MM-DD hh:mm:ss | time status
  touch        Touch panel: touch status|info|read|mon
  version      Show firmware version
```

出典：[mainのコマンド定義](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/src/usrcmd.c#L141)（2ed7366）。実機ログではなく、定義された表示の転記。

<!-- S22a｜Issue #23。講師の全文掲載指定により21行を省略せず転記。対象版は講師指定のmain最新、2026-12-12確認時点の2ed736657c396a204c8e81cbb5e3ada080f51ac1。cmdlistとusrcmd_helpの書式を照合。入力行・プロンプトは付け足さない。診断サブコマンドの一部は既定ビルドで無効なため、全機能が実行可能とは説明しない。2026-12-12のIssue #23の講師判断によりソース転記として掲載了承済み。実機ログの追加取得は今回の完了条件に含めない。採用理由は前ページS22へ反映。research.md R19。 -->

---

## タッチ不応答をログで切り分ける

実例：画面に触れた状態で `touch read` を実行

| 確認すること | 期待と観測（元Issue #203） |
| --- | --- |
| 期待 | 押下状態とタッチ座標を取得し、UIが反応する |
| 実際 | `RELEASED`、座標 `(0, 0)`、UIも反応しない |
| 通信の診断 | 読み出し182回、ロック失敗0回、転送失敗0回 |

**通信が成功しても、タッチが検出できたとは限らない**

出典：[MimamoriSense Issue #203](https://github.com/grace2riku/mimamori-sense/issues/203)（2026-08-23の記録）

<!-- S23｜Issue #7。Issue本文の症状とtouch status診断値を要約。182は本文に掲載された累計値であり、今回の試験回数ではない。touch readは押下中でもRELEASED/(0,0)だったという記録。通信成功だけで接触不良を特定したとはしない。レジスタマップ不一致・初期化・リセット線共有は当時の候補。後続コメントで接触修正後の回復を報告。確認時ビルド・給電・配線の詳細は未特定。コード参照版9e6b609と観測時ビルドを同一視しない。research.md R10。 -->

---

## 実機の結果をAIに返す

実例：コネクタの接触を直し、画面とログを再確認

```text
mimamori>touch read
[Touch Read (single)]
  State  : PRESSED
  Coord  : (557, 280)
```

- 設定ボタンも反応し、ソフト修正なしで元Issue #203を完了
- 講師の記憶：自分が操作し、結果・ログをAIへ渡したと思う

出典：[元Issue #203の確認ログ](https://github.com/grace2riku/mimamori-sense/issues/203#issuecomment-5389283671)（2026-08-24、抜粋）

<!-- S24｜Issue #7。公開コメントの接触修正後・押下時ログから連続4行をそのまま引用。RawとPoint[0]以降は省略。元ログのCoord (557,280)とPoint[0] (557,281)は異なるため混ぜず、数値も変更しない。座標はこの観測の一例であり期待値の固定値ではない。非押下時のRELEASED/(0,0)は接触修正後の正常な観測なので、修正前の不具合ログに転用しない。UI反応・接触不良という結論・ソフト修正不要は公開コメントの報告。2026-12-10講師回答「自分が操作してAIへ渡したと思います。確認時のコミットは不明です」に基づき、操作・共有は講師の記憶として本文にも明示。共有した内容の逐語記録やAIとの会話そのものの引用とはしない。実測時コミットは未特定。新規の実機試験は行っていない。research.md R10。 -->

---

## PRとレビューで変更を取り込む

**PR = 変更内容をレビューして取り込むための単位**

- 実装した内容と実機確認結果を残す
- レビュー指摘を確認し、修正・再確認する
- 問題が解消したらマージし、次のIssueへ進む

コードのレビューと、ハードウェアの動作確認は両方必要

<!-- S25｜講師談。レビューOKだけを実機の正常動作の証明にしない。 -->

---

## AIモデルと転倒判定を分ける

MimamoriSenseでは、**AIによる人物検出**と**転倒を判定する処理**を分けました。

1. **人物検出**　AIモデルが画像ごとに人物を見つけ、人物を囲む枠を返します。
2. **転倒判定**　画像ごとに枠の縦横比（幅 ÷ 高さ）を計算します。
   基準値以上の状態が所定の枚数分続くと、転倒と判定します。

途中で人物を見失うと、枚数を数え直すため、転倒の判定が遅れることがあります。

出典：[作品README（2ed7366）](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)

<!-- S26｜Issue #8、#33、research.md R13。2ed7366の e2studio_CPU0/src/fall_detection_logic.c L138–175、L399–425 で幅と高さの比、転倒確定前の連続回数の加算とリセットを確認。S28で扱う6月のround1更新例を最終提出版のモデル同一性の証拠とはしない。講義では学習理論の詳細に入らない。 -->

---

<!-- _class: colab-example -->

## Colabの操作をブラウザからターミナルに切り替えた理由

当初はブラウザでColabを操作していました。モデルの学習スクリプトを修正するのに
非常に時間がかかり、使いづらさを感じていました。

そこで2026年8月に **google-colab-cli** を導入し、VS Codeのターミナル（WSL2）から
Colabを操作できるようにしました。学習はColabのGPUで実行します。

| 操作 | 導入時の操作例（google-colab-cli 0.6.0） |
| --- | --- |
| テスト用スクリプトを起動 | `colab exec` で `train_launch.py` を実行 |
| ログを追う | `colab exec` で `poll.py` を実行 |
| 成果物を回収 | `colab download` で学習済み重みをPCへ保存 |

- 初回認証とDriveのアクセス承認は、人がブラウザで行う
- **成果物を回収してからセッションを停止する**

<!-- S27｜Issue #8、#34、research.md R13。切り替えの理由は講師の経験。出典：[元Issue #179](https://github.com/grace2riku/mimamori-sense/issues/179#issuecomment-5236011485) ／ [運用ガイド §4（e657904）](https://github.com/grace2riku/mimamori-sense/blob/e6579044cc82b18fa85e1e57ccb9bd943c40b577/doc/colab-cli-setup-guide/colab-cli-setup-guide.md)。2026-08-09〜10の環境導入事例。2d92106は初版、レビュー後の採用参照版はPR #180のマージe657904。表は操作の要約で、引数・準備手順を省いた説明用表示。実行する場合は固定参照ガイド§3〜4の全手順を参照。train_launch.pyは本番学習ではなく疎通確認用。セッション作成、Drive承認、setup、準備セルとエラー確認、Drive保全確認を前提とし、回収はstopより先に行う。ログ追跡はpoll.pyであり、colab log（操作履歴）と区別。初回ADC認証とdrivemountの承認・Enter入力は人が担当する。最終コメントには環境構築まで実機で確認、学習本体は未検証とある。今回の資料作成でColabを起動・学習・認証したわけではない。次のS28はCLI導入前の6月の別事例。 -->

---

<!-- _class: model-example -->

## 学習したモデルをマイコンに組み込む

**2026年6月：学習・選定した人物検出モデルをマイコンに組み込む**

![w:1100 学習したround1の重みをTFLite INT8へ変換し、MERA生成コードと後処理設定を組み込み、実機で確認する流れ](../assets/model-deployment.svg)

- **モデルの更新に合わせて、人物の位置・大きさを計算する設定も変更する**
- 実機確認の記録：`ai nms` で設定、`ai detect` で人物検出を確認

PRには立位・転倒姿勢での人物検出を報告。転倒判定全体の精度とは別。

出典：[元Issue #147／PR #149](https://github.com/grace2riku/mimamori-sense/pull/149) ／ [反映コミット 3afdb02](https://github.com/grace2riku/mimamori-sense/commit/3afdb0219a3fe3fa906e22b3c60c387681be09e6)

<!-- S28｜Issue #8、research.md R13。8月のCLI導入より前の、2026-06-07のモデル反映例。採用モデルはPhase 3 round1、yolo-fastest-person-192_final-phase3r1.weights。方針書§6.1.3の採用決定とPR #149の差分を照合。darknet→Keras→TFLite INT8、Velaでの互換性確認、RUHMI/MERA 2.6.0の生成物、後処理のscale/zero_pointとanchorsを更新。量子化は数値を8ビット整数で表す工程と補足する。学習時点のmAP等や単発の検出scoreを最終提出版の性能・転倒判定精度とはしない。PR本文のビルド・実機確認は当時の報告で、今回の再測定ではない。後処理パラメータの具体値はR13に記録。図は公開記録に基づく説明図で実行画面ではない。CLIでこのround1を学習したとは説明しない。 -->

---

<!-- _class: os-migration -->

## OS移植の進め方と振り返り

FreeRTOSで周辺機能を確認後、**CPU0をμT-Kernel 3.0へ段階移行**

- 6月：起動、NT-Shell、カメラ、LCD/LVGL、AI推論の順に移行
- 8月：描画用メモリ管理を移し、CPU0のFreeRTOS依存を撤去

| コア | 提出版（実装を確認） | 講師の別案（未実装・未検証） |
| --- | --- | --- |
| CPU0 | μT-Kernel：表示・AI推論など | μT-Kernel：AI推論 |
| CPU1 | FreeRTOS：LED点滅 | FreeRTOS + LVGL：表示 |

振り返り：「表示をCPU1のFreeRTOSに任せられたのでは？」<br>
CPU間通信・共有資源・応募条件への適合は未検証。工数・性能への効果も未確認。

出典：[移行手順書](https://github.com/grace2riku/mimamori-sense/blob/d0890099178db9bec0682b10f509870d20cfa873/doc/migration/mtk3-migration-guide.md) ／ [提出版 c9922cf](https://github.com/grace2riku/mimamori-sense/tree/c9922cf20d52afd16b2b3a1357d0d0a81f321994)

<!-- S29｜Issue #11 / research.md R14。FreeRTOSで周辺機能を確認してから移す方針と「車輪の再開発だったと感じた」は2026-12-07の講師談。履歴では6/10手順書、6/11 BSP2組込み、6/12起動・NT-Shell・カメラ・LVGL・AI推論を確認。移行対象はCPU0のみ。6月はFreeRTOSのFSP設定を残してμT-Kernelを起動し、LVGLのOS依存部分や同期を置換。Dave2Dのヒープ依存は8/13の232fac9、不要コード撤去は8/14のd089009で対応。FSPのNo RTOS設定はμT-Kernelを使わないという意味ではない。提出タグはc9922cfを指し、CPU0のusermain.cで表示・推論・カメラ・NT-Shell・音声・警報等のタスク生成、CPU1のmain.cとblinky_thread_entry.cでFreeRTOSのLED点滅を確認。表は主要な役割の比較で、別案の全機能配置を定義しない。「表示をCPU1のFreeRTOSに任せられたのでは？」は講師の振り返りの要約で、CPU1でLVGLが動いていたという意味ではない。CPU間の画像・推論結果転送、共有メモリの同期とキャッシュ整合、描画周辺回路・割り込みの所有、CPU1の処理能力、混在OS構成の応募条件への適合は未検証。公式応募案内は指定μT-Kernelの使用を要求しているが、この別案の適合判定にはしない。推奨設計や工数削減・高速化の実績として説明しない。 -->

---

<!-- _class: startup-comparison -->

## 起動画面のデザイン

**ChatGPTに依頼し、一発で採用した**（講師談）

| 採用した元デザイン | 実機での表示（画面部分） |
| --- | --- |
| ![採用した起動画面の元画像](../assets/startup-design.png) | ![回転リングを重ねた実機LCDの起動画面](../assets/startup.jpeg) |

- LCD用に縮小・色形式を変換し、中央に回転リングを追加
- 画像内の「家族通知」はデザイン上の文言。今回の実装では未実現

<!-- S30｜Q08・Issue #5。左はdoc/mimamori_sense_start_disp.png、右はdoc/submission/images/startup.jpeg。いずれも参照コミット2ed736657c396a204c8e81cbb5e3ada080f51ac1から取得し、画像ファイルは無加工。左は全体を縮小表示、右はCSSでLCD付近を拡大して表示枠外を隠す。写真はREADME記載の撮影時ファームウェアc9922cf20d52afd16b2b3a1357d0d0a81f321994の表示例。元デザインの一発採用は講師談で、生成時の会話そのものは未確認。組込み工程は https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/design/startup-screen.md とscripts/startup-screen/README.mdを参照。縦横比を保ち1024×600へ縮小、RGB565化した画素列を圧縮格納し、表示前に展開。回転リングは元画像に含まれないUI要素。写真には撮影角度や反射、色味の違いもあるため、色再現の定量比較には使わない。設計上は初回描画完了イベントから5000ms経過後にメイン画面へ戻るが、電源ONから5秒で起動完了という意味ではない。家族通知の未実現はS11と整合。 -->

---

## 苦労：レビュー対応が続いた

**講師の経験：** Claude Codeで実装・修正、Codexでレビュー。
指摘への対応と再確認の往復に、時間がかかった。

**記録上の事例：警報音の実装（元PR #205 → #207の振り返り）**

| 実装前に詰めきれていなかったこと | 作り直した内容 |
| --- | --- |
| どの処理が音声再生を依頼するか<br>当時は確認コマンドの処理だけ | 複数の処理からの依頼を想定した<br>順序管理を見直した |
| 待ち時間：音声開始の処理が長く待つ可能性 | 開始・停止を専任の処理にまとめた |
| 結果の意味：処理待ちか、失敗か | 依頼の受付と、結果の確認を分けた |

<!-- S31｜Issue #9 / research.md R03。冒頭は2026-12-07の講師談（R04）、表はPR #205のレビュー・修正差分とPR #207の振り返りを要約。当時の要求元はNT-Shellのusrcmd_alarm。将来の転倒検出からの利用には言及があったため「将来要求そのものが存在しなかった」とは言わない。94b1eaeで音声開始・停止をalarm_taskへ集約、9b41a0dで完了待ちを廃止し受付と結果照会を分離。これはゲート導入前の修正であり、導入効果ではない。コード上の競合シナリオを全て実機で観測したとはしない。コミット数・往復回数・破棄行数・削減率は掲載しない。製品一般の設計能力の比較にはしない。 -->

---

## 対策：コードを書く前に設計を確認する

**設計合意ゲート＝実装前に前提を整理し、人が確認する工程**

前提を調べる → 設計メモ → 人の承認 → 実装
前提が変わったら、メモを更新して再確認する。

| 確認する前提 | LCD確認の質問例（教材用の架空例） |
| --- | --- |
| どの処理が機能を使うか | 確認コマンドと画面更新が、同時に表示を依頼するか |
| どれだけ待てるか | 表示の完了まで、依頼した処理を止めてよいか |
| 失敗時どうするか | 処理待ちか失敗かを区別し、どう知らせるか |

狙いは、前提の食い違いを実装前に見つけること。**削減効果は未検証。**
[2026-08-25：元PR #207で工程を追加](https://github.com/grace2riku/mimamori-sense/pull/207)

<!-- S32｜Issue #9 / research.md R03。導入コミット6d763f3と、レビュー後のマージ1722e2dを区別し、最終版の実装Issueテンプレート・Claude用手順・CLAUDE.mdに基づく。設計メモには根拠、データを読み書きする処理、共有時の保護方法、採らなかった案と理由を書く。下位処理の待ち時間は再試行や失敗後の後始末も含める。呼び出し元が1つでも別タスク・割り込みとの同期は別に確認する。表はPR #205の警報音やS17・S23・S24のタッチ実例を再現したものではない。許容時間は要件と既存設計を確認して決める。工程を定義・マージした事実を、常に守られた証拠や手戻りが減った証拠とはしない。 -->

---

## 開発終盤のCodexへの切り替え

**9月下旬、実装担当をClaude CodeからCodexへ変更**（講師談）

- Claude Codeで実装・修正し、Codexでレビューしていた
- 修正後も別の指摘が入り、往復に非常に時間がかかった
- レビューを担うCodexに、実装も任せることにした
- 切り替え後はClaude Codeを使用していない

記録：2026-09-25にCodex用作業手順を追加・移行

<!-- S33｜2026-12-07の講師回答：9月下旬に実装担当を変更。修正後に再プッシュしても別件の指摘が入り、修正とレビューの往復に非常に時間がかかったことが理由。以後Claude Codeは使っていない。記録上の手順移行日は1f4a08e / 2cc7f14で確認済み。9/25を主担当変更の厳密な日付やCodex初回利用日とはしない。切り替え後に指摘や時間が減ったかは未確認。製品一般の優劣や改善率は主張しない。Q06。 -->

---

## 必要なハードウェア情報を渡す

**講師の経験：ユーザーズマニュアルをAIに渡した**

- ユーザーズマニュアルはMyRenesasへのログイン不要で入手できる
- カメラ端子の確認はマニュアルの情報で足り、回路図は不要だった
- マニュアルの記載例：カメラ端子J35のSCL＝P512、SDA＝P511

[EK-RA8P1 v1 User’s Manual](https://www.renesas.com/en/document/mat/ek-ra8p1-v1-users-manual) Rev.1.04\
§8.3、Table 36、本文p.49（PDFの53枚目）

**文書名・版・参照箇所をそろえて渡す**

<!-- S34｜Issue #6・#18、research.md R11。2026-12-12の講師訂正：ユーザーズマニュアルをAIに渡すことに苦労はしていない。UMはMyRenesasへのログイン不要で入手でき、カメラ端子の確認にはUMで足りた。回路図はMyRenesasへログインして取得し、白画面調査でAIに読ませた。S34のカメラ端子の例とは用途を区別する。白画面は原因未特定・未解決（S35・R05）。これらの取得・共有・用途は講師談。今回公式PDFを取得し、R20UT5309EG0104、2025-10-10、全60枚（本文表記は54ページ）を実測。版と表の内容を目視確認。これは今回の照合版であり、当時AIに渡したマニュアルの版とは断定しない。ローカル回路図の文書番号等はR11に記録。回路図・マニュアルのページ画像は転載せず、公開文書へのリンクと要約に留める。大部であることからAIが読めないとは一般化しない。 -->

---

<!-- _class: white-screen -->

## 苦労：電源ONで白画面になる

| 確認した事象（講師談・開発記録） | 当時の推測・その後の確認 |
| --- | --- |
| 別の評価ボードでも白画面が発生 | そのボード固有の問題ではないのでは？ |
| Renesasのサンプルでも白画面が発生 | MimamoriSenseだけの問題ではなく、<br>ハードウェア側の問題かもしれない |
| PCのUSB Type-C給電から<br>5.1V・供給能力3.8Aのアダプタへ変更 | 直ったように見えたが、変更後も再発 |

一度白くなると、しばらく時間が経たないと戻らないように見えた（講師談）。

**講師の記憶：** 電源ICの異常検出は確認したが、検出理由は不明。<br>
AIに説明してもらった当時の記録は見つかっていない。

**結論：電源ON時の白画面は、原因未特定・未解決。**

<!-- S35｜Issue #10 / research.md R05。Issue #18の講師訂正では、MyRenesasへログインして取得した回路図を使ったのはこの白画面調査。回路図によって解決したとはしない。2026-12-12講師回答を反映。別ボードと純正サンプルでの再現は元Issue #230にも記録があり、純正quickstartは基板2で白0/10、基板1で白1/10。サンプルでも必ず白くなるわけではない。ボード固有ではない／MimamoriSenseだけの問題ではなくハード側かもしれない、は当時の推測で、ソフト・ハードの原因確定ではない。アダプタの5.1V・3.8Aは講師申告の出力電圧と供給能力であり、消費電流の実測値ではない。回復までの時間・操作条件は未特定で、一定時間待てば必ず復帰するとは言わない。電源ICの異常検出確認は講師の記憶。説明記録は未発見、対象ICの型番・確認方法・物理測定の有無は今回の回答では特定できず、測定で保護停止を実証したとはしない。既存の調査記録にある未観測の記載をこの記憶で上書きしない。200ms暫定待ちは4685202で追加。当初正常10/10、その後同じPOST_C版でも時計保持・時刻設定・スピーカー接続を同時変更した条件で白5/10（#232）。待ち要求値と実時間・必要最小時間を区別する。2026-12-12の講師結論は原因未特定・未解決。詳細な観測条件・出典はR05。 -->

---

<!-- _class: settings-surprises -->

## 驚いたこと：設定の案内が具体的だった

**講師の経験：比較的新しいマイコンの開発環境まで案内してくれた**

1. **どのファイルで設定するかを教えてくれた**\
   クロック・ピン：`e2studio/solution.xml`\
   コア固有：`e2studio_CPU0/configuration.xml` ／ `e2studio_CPU1/configuration.xml`
2. **FSP設定ガイドとGUIの表示名がほぼ一致していた**\
   とくに迷わず設定でき、動作した（設定画面の例は前掲のカメラI2C設定）
3. **ユーザーズマニュアルからジャンパー設定も読み取れた**\
   音声の例：J41の1–2／3–4は初期状態で接続済み → 変更不要

今回の経験での評価。案内の根拠と実機結果は人が確認する。

参照：[音声設定の手順書 §1-8-3](https://github.com/grace2riku/mimamori-sense/blob/18883bda34d2dfd37c89fea3e4ba133253156795/doc/fsp-setup-guide/issue-45-audio-output-modules.md) ／ [ボードUM Table 2・32](https://www.renesas.com/en/document/mat/ek-ra8p1-v1-users-manual)

<!-- S36｜Issue #12・Q13、research.md R06。2026-12-12講師回答の3点を反映。「比較的新しいマイコンのe2 studioの使い方まで提示」「ガイドとGUI表示名がほぼ一致し、とくに迷わず設定でき動いた」「UMからジャンパー設定を正しく認識」が講師の経験・評価。音声設定だけに限定した感想ではない。ファイルの役割は講師がAIから教わった内容。18883bdのsolution.xmlにクロック・ピン構成、各configuration.xmlにCPU0/CPU1のCore指定を確認。コア側にもピン構成があり、GUIタブが表示されることと共通設定の編集先を同一視しない。S19aはCPU0の周辺機能設定への入口。S20・S21はカメラ設定の画面例で、音声設定画面ではない。J41は元#45の手順書と英語版UM Rev.1.04 Table 2（本文p.14／PDF18枚目）、Table 32（本文p.39／PDF43枚目）で照合。実際にジャンパーを変更したとは言わない。元#45は設定・ビルド段階で、この時点では未発音。講師の「動いた」は開発経験として扱い、#45単独の発音成功とはしない。全案内の正確性や初回からの成功率を一般化しない。当時の会話そのものは未確認。 -->

---

## この開発でのAIと人の分担

| AIに依頼したこと | 人が担ったこと |
| --- | --- |
| タスク分割・コード作成・レビュー | 目的・優先順位・設計の判断 |
| 設定箇所や仕様の説明 | GUI操作・配線・実機操作 |
| ログをもとに調査・修正 | 観測結果の共有・完了の判断 |

**小さく依頼し、実機で確かめ、結果を返す**

<!-- S37｜本講座のまとめ。2026-12-07の講師回答：アプリコードの手書き・直接修正、設定ファイル・スクリプトの直接編集、生成コードの直接修正はいずれもなし。講師確認済みの事実（Q11・Issue #29）。根拠は講師回答で、コミットから推定したものではない。GUIは任せなかった範囲、未実現機能は届かなかった範囲、原因未確定は確認できていない範囲として区別する。 -->

---

<!-- _class: lead -->

## 質疑

<!-- S38｜15分。回答できない仕様や過去の詳細は要確認として持ち帰る。 -->

---

<!-- _class: reference-sources -->

## 参考資料：作品・ハードウェア

- [MimamoriSense：概要・提出版・実装参照](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)
- [セットアップ手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/setup-guide.md)
- [操作マニュアル](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/operation-manual.md)
- [動作評価手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/evaluation-guide.md)
- [TRONコンテスト2026：概要・応募部門](https://www.tron.org/ja/programming_contest-2026/apply/)
- [Renesas EK-RA8P1：製品情報・マニュアル](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1)

文書参照版：`2ed7366` ／ 提出ファームウェア：`c9922cf`\
写真・設定画面：講師提供／MimamoriSense。説明図：本講座用に作成。

<!-- S39｜Issue #13。2026-12-12にREADME・setup-guide・operation-manual・evaluation-guideを2ed736657c396a204c8e81cbb5e3ada080f51ac1で照合しリンクを固定。文書の取得版を提出版や撮影時ファームウェアと混同しない。提出タグtron-programming-contest-2026は注釈付きタグオブジェクト786e67630e62ff1b0904a724d2ef9fda519b20feを経由してc9922cf20d52afd16b2b3a1357d0d0a81f321994を指す。公式サイトは可変URLのため確認日を記録。素材ごとの出典・公開範囲はassets/README.md、文書の照合範囲はresearch.md R15。本編では読み上げず参照用とする。 -->
