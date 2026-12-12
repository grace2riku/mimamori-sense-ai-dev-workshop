# 図・写真の管理

講座に使用する図や写真をこのディレクトリに保存します。

スライドからは `![説明](../assets/ファイル名.png)` で参照します。画像の大きさを指定する場合は `![w:700 説明](../assets/ファイル名.png)` のように記述します。

追加時には、出典・撮影条件・参照コミットなど必要な情報をこのファイルに追記してください。

HTML出力は `dist/` に置くため、同じ相対パスで素材を参照できます。HTMLを他の場所へ移す場合は、`dist/` と `assets/` の位置関係を維持してください。PDFには使用した画像が埋め込まれます。

## development-cycle.svg

- 使用先：スライド15「開発の流れの全体像」
- 本講座用に作成した説明図。根拠は `docs/brief.md` の講師談と `docs/research.md` R03。実際の画面やログではない
- 実装と実機確認の反復を示す。工程の所要時間やAIの貢献率を表していない
- SVGの文字・図形を直接編集可能。外部画像は使用していない

## 実機写真・起動画面（Issue #5）

確認日：2026-12-08。元プロジェクトの既存素材を目視確認し、以下の4点を選定した。
画像生成による実機写真の代替は行っていない。

### 共通の出典・条件

- 取得元：`grace2riku/mimamori-sense`、参照コミット [`2ed736657c396a204c8e81cbb5e3ada080f51ac1`](https://github.com/grace2riku/mimamori-sense/commit/2ed736657c396a204c8e81cbb5e3ada080f51ac1)。資料・画像を取得した版であり、写真撮影時のファームウェアとは区別する。
- 撮影時のファームウェア：元[README](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)の記録では、タグ `tron-programming-contest-2026`、コミット `c9922cf20d52afd16b2b3a1357d0d0a81f321994`。今回の作業で実機を再撮影・再測定したものではない。
- 構成：EK-RA8P1、OV5640カメラ、LCD拡張ボード、スピーカー。元READMEと写真で確認。細かな接続条件は同コミットのセットアップ手順書を参照。
- 撮影者・正確な撮影日時・給電条件は未確認。LCD内の日時表示を撮影日時の証明にしない。写真内のFPS・CPU使用率等も表示例として扱い、性能の代表値にしない。
- 加工：元ファイルをそのまま複製し、Git blob SHAで一致を確認。色補正・合成・人物の編集なし。JPEGの向き情報を維持する。S08・S09と元デザインは全体を縮小表示。S30の実機写真のみ、CSSで画面付近を拡大して表示枠外を隠し、元デザインと比較しやすくする（画像ファイル自体は無加工）。見出しに「画面部分」と明記。
- 公開可否：2026-12-08に講師が「4点ともそのまま掲載可能」と回答し、本講座の公開PDFへの掲載を了承。`hardware.jpeg`と`normal.jpeg`のLCD内に人物の顔が写ることを含めて確認済み。元リポジトリでも公開済み。

| 保存名／使用先 | 撮影対象・内容 | 元ファイル（上記参照コミット） | Git blob SHA |
| --- | --- | --- | --- |
| `hardware.jpeg`／S08 | 評価ボード、カメラ、LCD、スピーカーを組み合わせた実機の外観 | `doc/submission/images/hardware.jpeg` | `5413675be4f401bf9edc86be2ea7f79fb7ba23a8` |
| `normal.jpeg`／S09 | 実機LCDの通常画面。カメラ映像、人物検出枠、日時等の表示例 | `doc/submission/images/normal.jpeg` | `87018cf7e21bfeed3cc11222fc3717eb66bf32fb` |
| `startup.jpeg`／S30 | 実機LCDの起動画面。元デザインに回転リングを重ねた表示例 | `doc/submission/images/startup.jpeg` | `6929877984e7bc68430877f1b55dd9eb3caf800a` |
| `startup-design.png`／S30 | 採用した元デザイン。写真ではない。ChatGPTへ依頼して一発採用したという経緯は講師談 | `doc/mimamori_sense_start_disp.png` | `b2c133bd5f297c7c7d3bf9eca696e0afc1dc0597` |

### 元デザインと実機表示の違い

- [起動画面の設計記録](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/design/startup-screen.md)と[変換手順](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/scripts/startup-screen/README.md)に、縦横比を保って1024×600へ縮小し、RGB565へ変換、圧縮格納して表示前に展開する工程が記録されている。
- 中央の回転リングは元画像にないUI要素として追加。静止写真から回転速度や表示時間の実測値を読み取らない。
- 実機写真には撮影角度・反射・色味の違いがある。元画像との色再現の定量比較には用いない。
- 元画像と実機表示に残る「家族通知」はデザイン上の文言。今回の実装では未実現であり、S11・S30で区別する。
- 今回の写真は既存の応募資料にある表示例。Issue #14で予定している新規デモ動画や、その動画からの代替静止画とは区別する。

## 実機ログ（Issue #7、原稿内に直接掲載）

- 使用先：S24。画像化せず、編集可能なテキストとして `slides/workshop.md` に配置。
- 出典：[MimamoriSense Issue #203の完了コメント](https://github.com/grace2riku/mimamori-sense/issues/203#issuecomment-5389283671)、2026-08-24 09:12 JST投稿、2026-12-10確認。
- `touch read` の押下時出力から連続4行を引用。後続のRaw・Point行を省略し「抜粋」と明示。架空ログ・新規測定・端末画面のスクリーンショットではない。
- 公開範囲：元プロジェクトの公開コメントにあるコマンド・状態・座標だけを短く引用し、出典を併記。掲載部分に個人情報・認証情報なし。写真4点に対する講師の掲載了承を本ログに流用していない。
- コード参照版は `9e6b6098a427149f4ec5f64090ffcf00dc0db9ca`。実測時ファームウェアのコミット・給電詳細は未特定。参照版との関係、操作条件、原文との対応は `docs/research.md` R10を参照。

## e2 studio設定画面と操作手順書（Issue #6）

- 提供日：2026-12-11。講師が講座掲載用に提供した4点。講師回答「この手順書をベースに設定を行った」をS20へ反映。
- 撮影日、撮影時e2 studio/FSP版、プロジェクトのコミットは未確認。手順書画像のURLはmain。調査参照版2ed7366を撮影時の版とはしない。
- 原画像は無加工で保存。スライドではCSSにより設定表・ピン割当部分を拡大し、枠外を隠す。数値の書き換え・合成なし。手順書画像のブラウザ上部やアカウントアイコンは表示範囲外。
- 設定画面の警告・エラーアイコンから原因は特定していない。手順書との表示値の対応を示す用途であり、コード生成・ビルド・実機動作の成功証明とはしない。

| 保存名 | 内容・使用先 |
| --- | --- |
| `issue-6/doc_issue-11-i2c-master-camera.png` | 元Issue #11の操作手順書、Generalの設定表。S20左 |
| `issue-6/camera_プロパティ_1.png` | Name・Channel・Rate等。S20右 |
| `issue-6/camera_プロパティ_2.png` | アドレス・コールバック・ピン割当等。S21左 |
| `issue-6/pin_iic1.png` | PinsタブのIIC1設定。S21右 |

日本語ファイル名の参照はGitに登録されたNFC表記に統一（macOS上の表示・保存時の正規化とは区別）。対応する設定値と固定参照ソースは `docs/research.md` R11。

## FSP設定GUIへの入口（Issue #17）

- 2026-12-11に講師が別Issueでの説明追加用に提供。S19a（PDFの24ページ目）へ配置。
- `e2_studio_top.png`：トップ画面とCPU0のconfiguration.xmlの位置。
- `cpu0_config_top.png`：FSP Configurationが開いた画面（Clocksタブ）。開くたびに必ずClocksが選択されるとは説明しない。
- 原画像は無加工で保存。CSSで左はCPU0のプロジェクト名からconfiguration.xmlまで、右はFSP Configurationの設定領域とタブを拡大表示。数値の書き換え・画像合成なし。
- 撮影日・IDE/FSP版・撮影対象コミットは未確認。提供日を撮影日とはしない。警告・エラーアイコンを含み、設定の妥当性・コード生成・ビルド・実機動作の成功の根拠にはしない。
- 配置と説明の対応は[Issue #17](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/17)で追跡。


## model-deployment.svg（Issue #8）

- 使用先：S28（PDFの33ページ目）。Phase 3 round1の学習・変換・組込み・実機確認を示す講座用の説明図。
- 出典：元[Issue #147／PR #149](https://github.com/grace2riku/mimamori-sense/pull/149)、参照コミット `3afdb0219a3fe3fa906e22b3c60c387681be09e6` のPhase 3方針書と反映差分。対応は `docs/research.md` R13。
- 2026-12-11に本講座用に作成。外部画像・実行画面・実測ログの転載なし。SVG内の文字・図形を編集可能。
- 2026年6月の更新例で、8月のColab CLI導入とは時期が異なる。最終提出版のモデルや性能を保証する図ではない。
- S27の操作例は原稿の表として配置。固定参照ガイドの要約で、端末画面や今回実行したログではない。認証情報・アカウント情報は掲載しない。


## 公開資料としての出典整理（Issue #13）

確認日：2026-12-12。Issue #13確認時の画像・図は12ファイル。Issue #20で指定PDFの4ページを追加し、現在は16ファイル。各節の出典と条件を引き継ぎ、PDFのS39にもクレジットを記載する。

| 素材 | 公開・使用範囲の根拠 | 記載する出典・クレジット |
| --- | --- | --- |
| `hardware.jpeg`、`normal.jpeg`、`startup.jpeg`、`startup-design.png` | 2026-12-08の講師の公開PDF掲載了承。顔の写り込みを含む既存4点への回答で、後から追加する動画等へは流用しない | MimamoriSense、取得コミット2ed7366、元ファイル名。写真の撮影時ファームウェアはc9922cf。元デザインはChatGPTへの依頼によるもの（講師談） |
| `issue-6/doc_issue-11-i2c-master-camera.png` | 講師が講座掲載用に提供した手順書画面。S20では設定表を説明する範囲を拡大表示 | 講師提供キャプチャ、元Issue #11の手順書。内容照合用の固定参照版2ed7366へのリンクをS20に記載 |
| `issue-6/camera_プロパティ_1.png`、`issue-6/camera_プロパティ_2.png`、`issue-6/pin_iic1.png` | 講師が講座掲載用に提供したe2 studio設定画面。設定値とGUIの対応を説明する用途 | 講師提供キャプチャ／Renesas e2 studio。S20・S21に配置 |
| `e2_studio_top.png`、`cpu0_config_top.png` | 講師が講座への説明追加用に提供した画面。設定画面への入口を説明する用途 | 講師提供キャプチャ／Renesas e2 studio。S19aに配置 |
| `development-cycle.svg`、`model-deployment.svg` | 本講座用に作成した文字・図形による説明図。外部画像の転載なし | 本講座用説明図。根拠となる講師談・Issue・コミットは各節とresearch R03・R13に記載 |
| S24のテキストログ（別画像なし） | 元Issue #203の公開コメントから必要部分を抜粋。元データ全体の転載ではない | 公開コメントへのリンクと「抜粋」をS24に記載 |

講師提供は画像の提供経緯を示す表記であり、画面内のGUI・第三者の表示を講師の著作物とする意味ではない。第三者ソフトウェア全体や元プロジェクト全体のライセンスを、写真・画像へ一律に適用しない。追加の個別クレジット指定は既存の講師回答には記録されていないため、上表の提供元・製品名・元資料を記載する。

画面6点の原画像も目視確認。手順書画像にはブラウザのアカウントアイコンやmainのURL表示が含まれるが、既存のS20の表示範囲外。元画像は提供された状態で公開リポジトリに保持されており、CSSによる表示範囲の指定を元データの匿名化とは説明しない。撮影日・IDE/FSP版・撮影対象コミットは引き続き未確認。

原稿にない動画・静止画や、回路図・マニュアルのページ画像は、この表の対象に含めない。Issue #14で追加する際は出典・撮影条件・公開範囲を別途記録する。照合した文書の版とリンク点検結果は `docs/research.md` R15を参照。

## TRON2026紹介資料 p2〜5（Issue #20）

- 使用先：S09a〜S09d（講座PDFの10〜13ページ）。2026-12-12の講師による指定PDF p2〜5の追加依頼に基づく掲載。
- 出典：[MimamoriSense-TRON2026.pdf](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf)、参照コミット `2ed736657c396a204c8e81cbb5e3ada080f51ac1`、PDFのGit blob SHA `ffa34991e3e75b7ccf975ad27a1c6db1d08bd516`。
- 保存名：`issue-20/tron2026-p02.png`〜`tron2026-p05.png`。各ページに埋め込まれた1920×1080の画像をpypdfで抽出。内容の変更・切り抜き・再描画なし。スライド上では縦横比を保って縮小表示。
- 元PDFのページ番号02〜05を保持し、講座の出典表記とページ番号は下端の別領域に配置。
- p5の実機写真は元資料の表示例。今回の実機測定やIssue #14の新規動画からの切り出しではない。写真内の日時・FPS等を撮影条件の証明や性能の代表値にはしない。
- 抽出の再現方法：`PdfReader(source).pages[n - 1].images[0].data` をPNGとして保存（n=2〜5、各ページの画像数が1であることを確認）。取得PDFは上記Git blob SHAで照合する。
