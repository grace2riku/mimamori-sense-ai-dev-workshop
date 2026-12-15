# 講座の根拠・調査メモ

出典・参照版の横断確認：2026-12-12、R15参照。

確認日: 2026-12-07。公開一次資料とGitHub履歴を参照。講師の経験と記録上の事実を分ける。
★の状態は[open-questions.md](open-questions.md)を参照。

## R01：作品・コンテスト・ハードウェア

- [TRONプログラミングコンテスト2026応募案内](https://www.tron.org/ja/programming_contest-2026/apply/): テーマ「TRON×AI」、RTOSアプリケーションの学生・一般部門を確認。講師が一般部門に応募したことは講師申告
- [EK-RA8P1製品ページ](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1): Cortex-M85/M33、カメラ・表示・音声などの周辺機能、FSP/e2 studioを使う開発環境を確認。Design Packageにはログインしてダウンロードする表示あり
- [RA8P1製品ページ](https://www.renesas.com/en/products/ra8p1): Ethos-U55 NPU搭載を確認
- [対象README](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md): 最終実装はAIによる人物検出と、検出枠・連続フレームによる転倒判定を分けている。取得時のblob SHAは`7afa33227a1da3048ed21fd836ea5a6b4fc82a48`
- [セットアップ手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/setup-guide.md): CPU0/CPU1・e2 studio内のプロジェクト名と提出版の構成を確認
- [操作マニュアル](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/operation-manual.md)、[動作評価手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/evaluation-guide.md): 2026-12-12に講座の採用内容と照合済み（R15）。操作仕様・評価の期待結果を、今回実施した評価結果とはしない

公式ページのキット構成には拡張ボードの種類で記載が揺れる箇所があるため、講座の実機構成は対象プロジェクトの手順書・写真を優先する。マニュアルの版・参照箇所・実ページ数の追補はR11を参照。

## R02：Colab CLIへの移行（Q04）

- [Issue #179](https://github.com/grace2riku/mimamori-sense/issues/179): 2026-08-09起票、8/10クローズ。WindowsのVSCodeからWSL2を介してgoogle-colab-cliを使う環境の構築
- [コミット 2d92106](https://github.com/grace2riku/mimamori-sense/commit/2d921061db7d9fb47a9a7a5f06fcdf992b02d4c6): 2026-08-10 00:08 JST。手順書と補助スクリプトを追加。コミット本文と差分を確認
- [導入時の手順書](https://github.com/grace2riku/mimamori-sense/blob/2d921061db7d9fb47a9a7a5f06fcdf992b02d4c6/doc/colab-cli-setup-guide/colab-cli-setup-guide.md)

伝える内容: ブラウザとDrive経由の手作業から、学習起動・ログ追跡・成果物回収をCLIで扱う形へ寄せた。Driveの認証など人が担当する操作は残る。学習処理自体はColab側で行う。

モデルの学習と組込みを説明する関連候補:

- [#128](https://github.com/grace2riku/mimamori-sense/issues/128): darknetベースYOLO-Fastestの学習とEthos-U55へのデプロイ
- [#131](https://github.com/grace2riku/mimamori-sense/issues/131): 再学習とMCU側パラメータの整合、メモリ・処理時間の制約を含む
- [#147](https://github.com/grace2riku/mimamori-sense/issues/147): 人物検出モデルのMCU反映

各Issueの途中の指標・目標を最終提出版の達成値として扱わない。

## R03：設計合意ゲートの導入（Q05 / Issue #9）

2026-12-11追補。対象はS31・S32（PDFの32・33ページ）。**効果の数値は掲載せず、定性的な振り返りとして確定する。** 工程の追加、導入前のコード修正、導入後の効果を区別する。

### 出典と参照版

- [元PR #205](https://github.com/grace2riku/mimamori-sense/pull/205)：Issue #47の警報音生成・再生。レビューコメント、コミット一覧、下記2件の修正差分を確認。最終headは`ba8b504d40062acbbb2886741aaed9fbd91ee2eb`、マージは`ca37125695c894eed253665932244fbafe97a757`。PR本文には途中の同期的なAPIの説明も残るため、最終仕様の根拠に本文だけを使わない。
- [94b1eae](https://github.com/grace2riku/mimamori-sense/commit/94b1eae25797c5a5ddadd46526f23648e0a62186)：要求の順序管理を見直し、警報音モジュール内の音声開始・停止を`alarm_task`に集約。差分で`alarm_lock/unlock`や順序付け用変数の削除、`alarm_post_request`と`alarm_reconcile`の追加を確認。
- [9b41a0d](https://github.com/grace2riku/mimamori-sense/commit/9b41a0ddfbc7fb2ab569cb9957a056cf1abf589e)：結果を待つ`alarm_wait_settled`を削除。成功の戻り値を「要求の受付」とし、実行結果は状態照会で確認する形へ変更。上記2件はゲート導入**前**の修正。
- [元PR #207](https://github.com/grace2riku/mimamori-sense/pull/207)：#205の振り返りをもとに工程を追加。本文と最終差分を確認。
- [導入コミット6d763f3](https://github.com/grace2riku/mimamori-sense/commit/6d763f303ce7c68ec523d29f897d631c4d5d4c3a)：2026-08-25 20:48 JST（committer時刻）。最初の工程定義。
- [マージ1722e2d](https://github.com/grace2riku/mimamori-sense/commit/1722e2d787e264687a82e516ca411b7be0a9aa8b)：2026-08-25 23:17 JSTにPR #207をマージ。最終headは`b988d290650dad39d5c1ab096a1ce38be2d323ab`。講座の工程説明はレビュー後の最終版を優先する。

### 前提不足と対策の対応

| 確認する前提 | #205の記録・#207の振り返り | 導入した対策（#207最終版） |
| --- | --- | --- |
| どの処理が音声再生を依頼するか／同時に依頼するか | [当時のレビュー返信](https://github.com/grace2riku/mimamori-sense/pull/205#discussion_r3843154775)では要求元はNT-Shellの確認コマンドだけで、複数の要求元が競合する経路は現時点では発生しないと説明。一方、将来の転倒検出からの利用には言及している。#207は、実装前に呼び出し元を確定せず複数タスクを想定したことを反省点としている | 既存の呼び出し元を列挙し、関数の登録先から間接的に呼ばれる経路も追う。現在と将来予定を分け、要求されていない汎用性を作らない |
| どれだけ待つか／誰が機器を動かすか | [作り直しの説明](https://github.com/grace2riku/mimamori-sense/pull/205#discussion_r3845104939)では、他の処理を待たせるロックを保持したまま音声開始処理が長く待つ構造から、要求順の管理が複雑化したと記録。94b1eaeで専任の処理へ集約 | 呼び出し元が待てる時間と、下位処理の最悪所要時間を分けて確認。内部の待ち、再試行間の待ち、失敗後の後始末まで調べる。機器操作を担当する処理と、共有データの保護方法を設計メモに書く |
| 受付・完了・失敗をどう伝えるか | [レビュー指摘](https://github.com/grace2riku/mimamori-sense/pull/205#discussion_r3848945535)では、同じタイムアウト値が「まだ処理待ち」と「実行済みだが失敗」を表し、案内が誤る問題を指摘。[9b41a0dの説明](https://github.com/grace2riku/mimamori-sense/pull/205#discussion_r3849113397)で受付と結果照会を分離 | 同じエラー値が、呼び出し元の次の行動を変える別々の状態を表していないか確認。原因が複数でも次の行動が同じなら、必ずしも値を分ける必要はない |

コード上の競合シナリオと実機観測は区別する。上記の問題がすべて実機で発生した、または前提不足だけが全指摘の原因だったとは言わない。

### 追加された工程と初回版からの補足

最終版の[実装Issueテンプレート](https://github.com/grace2riku/mimamori-sense/blob/1722e2d787e264687a82e516ca411b7be0a9aa8b/.github/ISSUE_TEMPLATE/implementation.md)、[Claude用実装手順 §2.5](https://github.com/grace2riku/mimamori-sense/blob/1722e2d787e264687a82e516ca411b7be0a9aa8b/.claude/commands/implement-issue.md)、[CLAUDE.mdの実装前の設計ルール](https://github.com/grace2riku/mimamori-sense/blob/1722e2d787e264687a82e516ca411b7be0a9aa8b/CLAUDE.md)を参照。

1. 呼び出し元、同時呼び出し、許容待ち時間、下位処理の所要時間、失敗の返し方、割り込み処理などの制約を整理する。
2. 設計メモに根拠、データを読み書きする処理、共有時の保護方法、採らなかった案と理由を書く。
3. 人が承認してから実装する。前提が崩れたらメモを更新し、再承認を受ける。

初回6d763f3の「単一なら排他は不要」は、最終版では「要求元同士の順序付け」と「別の処理が共有データを読む際の同期」を分ける説明に修正されている。また、ロック保持中の機器操作禁止には、資源そのものを保護するロックは別という適用範囲の補足がある。これらを一律の組込み設計ルールとして教えない。

### 講座での掲載区分と効果の扱い

- **講師の経験**：Claude Codeで実装・修正し、Codexでレビューする往復に時間を要した（2026-12-07講師確認、R04）。この経験全体を#205だけの出来事と限定しない。
- **記録上の事実**：#205で設計を作り直した差分と、#207で実装前の確認工程を定義・マージした記録。振り返りの原因分析は「#207の振り返りでは」と帰属を明示する。
- **教材用の例**：S32のLCD質問は架空例。#205の警報音やS17・S23・S24のタッチ実例を再現した質問ではない。許容時間の値や合意した回答は創作しない。
- **改善の狙い**：前提の食い違いを実装前に見つける。工程が常に守られたこと、導入後に手戻りや時間が減ったことは未検証。定性的にも「減った」と断定しない。
- **数値の掲載判断**：レビュー往復回数、破棄行数、削減率は掲載しない。初回コミット・PR本文と最終差分では行数の説明にも修正がある。今回、全履歴の往復の定義・行数分類や導入前後の比較条件を再集計していないため、本文中の数値を独立検証済みの測定値として扱わない。PRの経過時間は実作業時間ではない。

## R04：Codexへの切り替え（Q06）

- [1f4a08e](https://github.com/grace2riku/mimamori-sense/commit/1f4a08e6594039ca495043ec4db2c0ac6a3fb45d): 2026-09-25 20:08 JST、Codex用エージェントとプロジェクト指示を追加（コミット履歴で確認）
- [2cc7f14](https://github.com/grace2riku/mimamori-sense/commit/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133): 同日20:17 JST、Issue実装ワークフローをCodex用スキルへ移行（差分まで確認）
- [当該スキル](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.agents/skills/implement-issue/SKILL.md): 設計確認・実装・実機確認・PR作成の手順を定義

記録から言えるのは「9/25にCodex用作業手順を導入・移行した」こと。
Codexレビューの記録は以前からあるため、9/25をCodexの初回利用日とはしない。

2026-12-07の講師確認（コミットからの推定とは区別）:

- 9月下旬に実装担当をClaude CodeからCodexへ切り替えた。
- 切り替え前はClaude Codeで実装し、Codexでレビューしていた。Claude Codeで指摘を修正し再プッシュしても別件の指摘が入り、修正とレビューの往復に非常に時間がかかった。
- そのため、レビューを担うCodexに実装も任せようと考えたことが切り替え理由。
- 切り替え後はClaude Codeを使っていない。

厳密な主担当変更日は確定せず「9月下旬」と記載する。切り替え後の改善効果・削減率は未確認。製品一般の能力比較として扱わない。

## R05：白画面の観測・仮説・暫定対策（Q10 / Issue #10）

2026-12-12調査。対象はS12・S35（PDFの12・36ページ）。元Issue #221/#230/#232の本文、#221の追加コメント、固定参照の調査記録と暫定対策差分を確認した。**公開記録上の根本原因は未確定。実機不具合の解決を本教材Issueの完了条件にはしない。**

### 出典と時点

- [元Issue #221](https://github.com/grace2riku/mimamori-sense/issues/221)と[2026-08-29の追加コメント](https://github.com/grace2riku/mimamori-sense/issues/221#issuecomment-5461379744)：表示用メモリや設定値、信号ピンの読み取り結果からハード側を疑った当時の記録。「ソフト起因ではない」「故障箇所はMCUの先」という断定は後続調査を踏まえ、現在の結論には採用しない。
- [元Issue #230](https://github.com/grace2riku/mimamori-sense/issues/230)：給電不足という旧判断を再評価した記録。本文の「命令配置に依存」「待ち時間等は除外」は当時の解釈。下記の固定配置で待ち要求だけを変えた試験より前の情報であり、最終結論として転記しない。
- [調査記録 issue-230.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/design/issue-230.md)：§20は仕様監査、§28は待ち要求を変えた試験、§31〜32は通常ソースへの暫定対策と当初の受入記録。参照コミット`2ed736657c396a204c8e81cbb5e3ada080f51ac1`。§32の正常10/10の後に、#232で再発が報告されている。
- [暫定対策4685202](https://github.com/grace2riku/mimamori-sense/commit/4685202ea6f50872fd8015b18b3fc94fff5e14ae)：`hal_warmstart.c`に200ms要求を追加。時計用回路の設定後、ピンと外部メモリの初期化前に待つ。待ち関数へ渡す設定値であり、実時間や必要最小時間の実測値ではない。
- [元Issue #232](https://github.com/grace2riku/mimamori-sense/issues/232)：2026-09-23の追加報告で同じPOST_C版の再発を記録。2026-12-12確認時もopenでコメントなし。#221/#230もopen。公開記録だけから、その後の講師の実機状況まで断定しない。

### ビルド・給電・起動条件別の観測

以下は元記録に残る表示結果。今回の教材作成で実機試験をやり直した値ではない。試験版と通常版、給電条件、時計保持条件を混ぜて成功率・改善率を算出しない。

| 記録・対象ビルド | 給電・起動条件 | 記録上の観測 | 言える範囲／制約 |
| --- | --- | --- | --- |
| #221当時の診断版（測定時の完全なコミットは本調査で未特定） | 当該観測の給電元・電源OFF時間は本文から特定できない | 画面が白でも、表示用メモリには画像があり、設定値やピン読み取りは期待値。タッチ操作にも反応 | MCU内部の読み取りであり、パネル側の電源電圧や信号波形が正常だと証明したものではない |
| #225で正常とされた実験変更入りビルド（#230による再評価） | ACアダプタ。未コミットのリセット・表示設定・待ち等の実験変更を含む | 正常10/10との旧報告 | 給電だけを変えた比較とは扱えない。正確なビルドの対応が崩れていたことが教材上の要点 |
| #230の通常main `4f29028` | 上記と同じACアダプタ、OFF 30秒の比較手順 | 白15/15 | 「ACアダプタにすれば解決」という旧結論を支持しない。電源ICの故障や給電の影響全般まで否定する結果ではない |
| §28の実験ペア `W_wait_short_CPU0` / `W_wait_200ms_CPU0` | 共通B_CPU1、同じ基板・ACアダプタ・セッション、OFF 30秒を依頼。条件変更の報告なし | 200µs要求版は白10/10、200ms要求版は正常10/10 | 固定配置・同じ制御経路で、待ち要求の即値2バイトを変更。RTC操作を一部省いた実験版で、通常版や全条件の成功を意味しない |
| §31の通常ソース `main-wait-r1`（基点`8daefbf`＋未コミット修正） | 同じACアダプタ、OFF 30秒を依頼。条件変更の報告なし。時計設定より前で200ms要求 | 正常5/10・白5/10 | 実験版の成功をそのまま通常版に転記できない。無対策版との同一セッション比較による改善率ではない |
| §32の通常ソース `main-wait-r2`（POST_C版） | 同じACアダプタ・基板、OFF 30秒を依頼。時計設定後、ピン・外部メモリ初期化前で200ms要求 | 当初は正常10/10 | 当時の条件で暫定採用。実験ペアとは命令配置が異なる。配布CPU0 MOTのSHA-256は`265f8f8e6a9744fa6055b0be5d823c67afbd8cbcd321eff70e31610809754fcf`、CPU1は`8cb5d5e9040d0a9bb0ad72d233d21115b5e68cba3c0524e03f3e0fb4d31d2c53` |
| #232の同じPOST_C版 `MAIN_wait200_postc_CPU0/CPU1.mot` | 書込み内容はRFPで照合済み。PC接続で時刻設定後、ACアダプタに変更。OFF 30秒。前回からスピーカー接続・時計用電池ON・時刻設定済みの3条件を同時に変更 | 正常5/10・白5/10 | 200msの暫定待ちで再発を防げなかった。どの条件が影響したかは未分離。時刻設定時点ですでに白く、設定操作で白く変化したという報告ではない |

RTCは時刻を保持する時計用回路。主電源を切っても電池で保持される場合があるため、「OFF 30秒」だけで同じ初期状態に戻ったとみなさない。

### 電源ICの仕様と、観測できていないこと

- 元調査記録§20.4では、表示基板のU2をISL78010、バックライト用U1をISL97682と特定している。[Parallel Graphics Expansion Board 1 v1 User’s Manual](https://www.renesas.com/en/document/mat/parallel-graphics-expansion-board-1-v1-users-manual) Rev.1.01 §4.5（本文p.12）でもU2=ISL78010を確認した。これは搭載部品の記録であり、講師がAIに説明してもらった部品と同一かは特定できていない。
- [ISL78010 Datasheet](https://www.renesas.com/en/document/dst/isl78010-datasheet) FN6501 Rev.2.00（2013-12-04）、p.1に異常検出後の停止保持機能を記載。解除条件は出力系統によって異なり、入力電源またはENの切替が必要。VLOGICはENでは解除できず入力電源の切替が必要。2026-12-12にメーカー資料を確認。
- **保護機能が存在することと、この実機で保護停止が起きたことは別。** 参照した元調査記録では、電源IC停止の実発生やパネル側電源の起動波形は未観測とされている。後述の講師の記憶とは根拠・時点を分け、矛盾を推測で解消しない。バックライト点灯やMCUの設定値だけでLCD駆動電圧の正常を判断しない。
- [当時の給電手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/hardware-setup-guide/power-supply.md)には訂正前後の記述が混在し、§2は電源電圧の変化を実測していない仮説と明記している。アダプタの電流表記を消費電流の実測値として採用しない。

### 2026-12-12の講師回答（経験・記憶と推測）

- AIに説明してもらった電源ICの説明記録は、現時点で見つからなかった。講師の記憶では「電源ICが異常を検出していたことは確認できたが、なぜ異常を検出するかまでは特定できなかった」。対象ICの型番、異常検出を確認した方法、テスター／オシロ等による物理測定の有無・結果は今回の回答では特定できない。記録を確認済みの測定事実とはせず、講師の記憶として掲載する。
- 別の評価ボードでも問題が発生し、ボード固有の問題ではないと推測した。#230にも2台での再現記録がある。ただし全個体差や基板共通の問題を除外できたとは言わない。
- Renesasのサンプルプログラムでも白画面になり、MimamoriSenseだけの問題ではないかもしれない、ハードウェア側の問題かもしれないと推測した。#230の純正`quickstart_ek_ra8p1_ep`の記録は基板2で白0/10、基板1で白1/10。同じ症状が出たことは、同じ根本原因の証明やソフト起因全般の否定ではない。
- PCからUSB Type-Cでの給電を、出力電圧5.1V・供給能力3.8Aのアダプタへ変更した。直ったように見えたが変更後も再発した。3.8Aは供給能力であり、基板の消費電流を実測した値ではない。#230の再評価と併せ、給電変更だけの効果を断定しない。
- 一度白画面になると、しばらく時間が経たないと元に戻らないように見えた。具体的な経過時間や、その間の電源操作・通電状態は今回の回答では不明。「通電したまま待てば復帰」「何秒待てば復帰」と補わない。
- **講師の現在の結論：電源ONで白画面になる原因は特定できず、問題は解決していない。** 追加の原因究明・実機試験はこの教材Issueでは要求しない。

### 掲載方針と確認結果

- S12は白画面調査に時間を使ったという講師の振り返り。項目別の工数や効果は示さない。
- S35は別ボード・純正サンプル・給電変更の観測と当時の推測を表で分け、電源ICの異常検出は講師の記憶として紹介する。200ms暫定対策と条件変更後の再発は講師ノートと本節に残す。
- 教訓は、AIの説明を仮説として扱い、ビルド・給電・起動条件を添えた実機観測と照合すること。「電源ICが原因で解決した」「200ms待てば解決」とはしない。
- 講師への確認は2026-12-12回答で実施済み。説明記録未発見・型番と確認方法等が未特定という限界を明記して掲載方針を確定する。未検証内容の追加調査を完了の必須条件にはせず、原因未特定・未解決を明示する。

## R06：設定案内で驚いた3つの点（Q13）

- [18883bd](https://github.com/grace2riku/mimamori-sense/commit/18883bda34d2dfd37c89fea3e4ba133253156795): 2026-08-22、Issue #45の音声コーデック用FSPモジュール追加
- コミット本文に、回路図のI2Cアドレス、ユーザーズマニュアルのピン割当・ジャンパー設定を参照した記録がある
- 2026-12-12講師確認：音声設定のときも含め、UMのジャンパー設定を正しく認識できたことに驚いた。当時の会話そのものは未確認。全案内が正しかったという裏付けにはしない

### Issue #12：候補の照合（2026-12-12）

対象は元Issue #45の音声設定。講師回答を受け、J41の初期接続をS36の具体例として採用。驚いた体験は音声設定だけに限定しない。

- [方式選定コメント](https://github.com/grace2riku/mimamori-sense/issues/45#issuecomment-5380866293)と[操作手順書rev5](https://github.com/grace2riku/mimamori-sense/blob/18883bda34d2dfd37c89fea3e4ba133253156795/doc/fsp-setup-guide/issue-45-audio-output-modules.md)を確認。固定参照は `18883bda34d2dfd37c89fea3e4ba133253156795`。
- 手順書§1-8-3は「J41の1–2／3–4は初期設定で短絡済みなので変更不要」と案内する。ジャンパーを実際に変更した事例とは説明しない。
- 同§5・§7はMCLK用GPT2とPD06のピン設定を案内。コミット差分にもGPT2／PD06の追加を確認。GUI案内とボード接続の対応を示す公開記録として扱う。

| 照合対象 | 今回確認した根拠 | 確認範囲 |
| --- | --- | --- |
| J41の初期状態 | [英語版UM Rev.1.04](https://www.renesas.com/en/document/mat/ek-ra8p1-v1-users-manual)、R20UT5309EG0104、Table 2（本文p.14／PDF18枚目） | 1–2でDATOUTとP406、3–4でDATINとP405を接続する初期設定が手順書と一致 |
| 音声端子とGUI設定の対応 | 同UM §6.6、Table 32（本文p.39／PDF43枚目）、手順書§1-8・§5・§7 | MCLK=PD06、DATIN=P405（J41-4）、DATOUT=P406（J41-2）の対応。GPT2の選択は手順書・設定差分による根拠 |
| 回路図との対応 | 手順書§1-8・§12が `ek-ra8p1-v1-schematic.pdf` p.18を参照 | J41の結線とI2Cアドレス0x1Aを参照した記録を確認。今回この回路図の実ページを再照合したわけではない |

手順書が挙げる日本語版UM（R20UT5309JG0104）のページ番号と、今回取得した英語版のページ番号は異なる。今回の公開参照には上表の英語版の番号を用い、当時AIへ渡した版と同一とは断定しない。

元Issueのコメントはコード生成・ビルド成功を報告する一方、コミット本文は「この時点では音は鳴らない」と明記している。発音に必要な初期化は元Issue #46の範囲。今回ビルド・実機試験は実施していない。手順書には改訂・暫定値・未確認項目もあるため、一度の案内ですべて正しかったとは説明しない。

### 講師の経験・評価と原稿への反映

2026-12-12講師回答の3点をS36へ反映した。

1. クロック・ピン設定は `e2studio/solution.xml`、コア固有設定は `e2studio_CPU0/configuration.xml` と `e2studio_CPU1/configuration.xml` で行うとAIに教わった。比較的新しいマイコンのe2 studioの使い方まで提示してくれることに驚いた。
2. FSP設定ガイドとGUI表示名がほぼ一致し、とくに迷わず設定でき、動作した。
3. UMを読み、ジャンパーピン設定を正しく伝えてくれたことに驚いた。音声設定もその経験に含まれる。

ファイル構成の補助確認：固定参照18883bdの[solution.xml](https://github.com/grace2riku/mimamori-sense/blob/18883bda34d2dfd37c89fea3e4ba133253156795/e2studio/solution.xml)にはクロック・ピン構成、各コアのconfiguration.xmlにはCPU0／CPU1のCore指定を確認した。コア側にもピン構成は存在する。ファイル内容の確認だけからIDEの編集可否・同期動作まで断定せず、編集先の案内を教わったことは講師談として扱う。S19aにも共通設定の編集先を補足し、表示タブと編集先を混同しないようにした。

S20・S21のカメラI2CはガイドとGUIの対応を示す既存例。S36の音声J41の例とは区別する。「動いた」は講師の開発経験であり、元#45単独で発音したという意味にはしない。新たなIDE操作・実機試験はしていない。

公開手順書とUMの参照箇所をS36へ掲載。2026-12-12講師との確認により、今回の掲載範囲は「UMのジャンパー設定をAIが正しく読み取った経験」とし、公開手順書とUMの照合を根拠とする。起票時に含めた回路図の直接照合は、この掲載範囲の完了条件から外す。回路図を今回直接確認したという主張はしない。

## R07：費用・期間・記録時間

- 期間2025年12月〜2026年9月末、Colab約8,400円は講師申告・概算
- 費用の確認結果は以下。現在の料金表から過去の支払いを推計しない
- WakaTimeの集計条件と結果は[effort.md](effort.md)に保存。メール原文・個別メールURLは公開資料へ転載しない

### 開発期間とWakaTime記録時間（Q03・Issue #3）

2026-12-08確認。期間の定義は[brief.md](brief.md)の「開発期間と集計対象の定義」に置き、**2025-12-01〜2026-09-30（両端を含む）**を対象とする。

- 講師判断：関連候補7件すべてを、見守り端末の開発に必要な工数として算入する。
- 元の4名称は `mimamori-sense`、`mimamori_sense`、`mimamori_sense_CPU0`、`mimamori_sense_CPU1`。リポジトリ名とe2 studioのプロジェクト名に対応する。
- Gmailの検索結果56件から対象44週の本文を再確認。元の4名称10201分＋関連7名称544分＝10745分、**179時間5分（約179.1時間）**。名称別と週別の合計が一致した。
- 活動対象週で選び、11/24〜11/30週は除外。9/28〜10/4週には対象11名称の掲載がなく、期間外の時間を加算していない。週報のタイムゾーンは未確認で、日付は週報表記に従う。
- 週報の表示値の合算であり、未記録の実機作業・待ち時間等を含む総工数ではない。Coding分類や変更行数から手書きの有無・AI貢献率を算出しない。

名称別・週別の明細と境界週の扱いは[effort.md](effort.md)に記録。メール原文・個別URL・別プロジェクトの活動記録は保存しない。

### サービス利用料（Q02・Issue #2）

確認日：2026-12-08。調査対象は2025-12-01〜2026-09-30の支払い。10月以降の支払いは含めない。

ClaudeはGmailのAnthropic領収メール本文でプラン・支払額を確認した。請求書と領収書を二重計上せず、支払済みの領収額を集計。

| 支払月 | プラン | 支払額（米ドル） | 確認できた内訳 |
| --- | --- | ---: | --- |
| 2025年12月 | Claude Pro | 20.00 | 税の内訳はメール本文に記載なし |
| 2026年1月 | Max 5x | 99.97 | 100.00からPro未使用分0.03を控除。税の内訳は本文に記載なし |
| 2026年2〜3月 | Max 5x | 200.00 | 各100.00。税の内訳は本文に記載なし |
| 2026年4〜9月 | Max 5x | 660.00 | 各110.00（税抜100.00＋日本の消費税10%） |
| 月額契約合計 | 10回分 | 979.97 | 確認済み領収額の合計 |

- 2025年12月に別途5.00米ドルの「One-time credit purchase」の領収メールあり。用途不明のため、2026-12-08の講師指定で本開発の掲載費用から除外する。調査上の領収額はこれを含め984.97米ドルだが、掲載する月額契約額は979.97米ドル。
- 同日の5.00米ドルの決済失敗通知は支払いとして加算しない。
- 9月支払い分の契約期間には10月初旬を含む。利用日数による按分は行っていない。
- Claude契約全体の支払いであり、本開発専用の費用とは断定しない。カード会社の円換算額・手数料は未確認。

ChatGPT ProはGmailで該当する請求・領収メールを確認できなかった。2026-12-08に講師が契約情報を調べ、**2026年9月22日にChatGPT Proを契約し、税込94.15米ドルの支払いがあった**と申告。メールは配信されていなかったとのこと。

- この金額は講師確認の支払額として扱い、メールや請求書を直接確認した事実とは区別する。
- 講師確認：94.15米ドルは税込、2026年9月末までの追加課金なし。税額の内訳、請求対象期間、本開発専用の支出かどうかは未確認。94.15米ドルを通常の月額料金とはみなさない。
- 2026-12-08の講師判断：Colabは本開発にかかった費用の概算として約8,400円（3〜9月、約1,200円×7か月）を掲載する。実支払額を確認した値とは区別する。
- 掲載範囲はサービス利用料の目安とし、ハードウェア費は含めない。評価ボードはコンテスト事務局から提供された（講師談）。接続したスピーカー、RTC電池ホルダー、ピンヘッダの費用も講師指定で除外する。
- 米ドルの支払額を下記の平均レートで円換算してColab概算と合算する。本開発だけへの按分は行わず、開発費全体の厳密な総額とはしない。
- 公開資料には金額・プラン・集計条件だけを残し、メール原文、個別メールURL、請求番号、アカウント・決済情報は転載しない。

### 円換算とサービス利用料の合計

概算用の換算レートには、日本銀行「東京市場 ドル・円 スポット 17時時点／月中平均」（系列コード `FM08'FXERM07`）の2025年12月〜2026年9月の10か月単純平均を使用する。
出典：[日本銀行・主要時系列統計データ表](https://www.stat-search.boj.or.jp/ssi/mtshtml/fm08_m_1.html)、2026-12-08確認。

| 月 | 月中平均（円／米ドル） |
| --- | ---: |
| 2025-12 | 155.85 |
| 2026-01 | 156.79 |
| 2026-02 | 155.23 |
| 2026-03 | 158.64 |
| 2026-04 | 159.28 |
| 2026-05 | 158.34 |
| 2026-06 | 160.69 |
| 2026-07 | 162.45 |
| 2026-08 | 158.81 |
| 2026-09 | 156.23 |

- 上記10値の単純平均：158.231円／米ドル。小数第2位へ丸めた **158.23円／米ドル** を計算に使用する。
- 各月を等しく重み付けした平均であり、全営業日の日次平均や支払額による加重平均ではない。
- Claude：979.97 × 158.23 = 155,060.6531円 → 約155,061円。
- ChatGPT Pro：94.15 × 158.23 = 14,897.3545円 → 約14,897円。
- Colab：約8,400円。
- 合計：(979.97 + 94.15) × 158.23 + 8,400 = 178,358.0076円 → 約178,358円。スライドでは **約17.8万円** と表示する。
- カード会社の決済レート・為替手数料を再現した実支払総額ではなく、サービス利用料の規模を示す概算。用途不明のClaudeクレジット5米ドルとハードウェア費は含めない。

## 講師談として扱うもの

応募動機、未実現機能、GUIを人が操作する判断、NT-Shellの確認手順、OS移植の反省、起動画面の一発採用、驚いたこと。
これらをGitHubから独立に立証した事実や、一般的な製品性能として表現しない。

## R08：「コーディングしなかった」の範囲（Q11）

2026-12-07の講師回答で、次のいずれも行っていないと確認した。

- アプリコードの手書き・直接修正
- 設定ファイル・スクリプトの直接編集
- 生成コードの直接修正

2026-12-14の[講師訂正（Issue #29）](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/29)を受け、上記の範囲で講師が直接コーディングしなかったことを講師確認済みの事実として扱う。S10ではコード作成の依頼先と直接編集の範囲を示す。
人が担当したGUI設定・コード生成・実機操作・判断とは区別する。
手書きの有無は講師回答に基づき、コミットやWakaTimeから独立に立証した事実とはしない。

## R09：実機写真と起動画面（Q08・Issue #5）

2026-12-08確認。元プロジェクトの参照コミットは `2ed736657c396a204c8e81cbb5e3ada080f51ac1`。

- 同コミットの[README](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)と `doc/submission/images/` を確認。実機外観 `hardware.jpeg`、通常画面 `normal.jpeg`、起動画面 `startup.jpeg` をS08・S09・S30へ配置。
- 元デザインは `doc/mimamori_sense_start_disp.png`。S30で実機写真と並べて表示し、画像そのものと組込み後のUIを区別する。取得した4点はGit blob SHAで元データとの一致を確認した。
- 写真撮影時のファームウェアはREADME記載の `c9922cf20d52afd16b2b3a1357d0d0a81f321994`（タグ `tron-programming-contest-2026`）。画像を取得した資料の参照コミットとは区別する。撮影者・正確な撮影日時・給電条件は未確認。
- [設計記録](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/design/startup-screen.md)と[画像変換手順](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/scripts/startup-screen/README.md)で、1024×600への縮小、RGB565化、圧縮格納・表示前の展開と回転リング追加を確認。
- 「ChatGPTへ依頼し、一発で採用」は講師談。画像生成の会話自体を確認した事実とはしない。画像内の「家族通知」は未実現機能であり、S11・S30に注記する。
- 写真に写る日時・性能値は表示例。写真から検出精度や警報の発音成功を立証しない。
- 2026-12-08に講師が「4点ともそのまま掲載可能」と回答。人物の顔が写る写真を含め、本講座の公開PDFへの掲載を了承。詳細な出典・構成・公開可否は[assets/README.md](../assets/README.md)に集約する。

Issue #14の動画撮影・代替静止画作成は別途継続する。Issue #5の素材配置でデモ制作完了とはしない。

## R10：NT-Shellによるタッチ不応答の確認（Q08・Issue #7）

調査日：2026-12-10。2026-08-23〜24に公開された過去の記録を採用。今回、新規の実機試験は行っていない。

### 選定した事例と出典

- [元Issue #203](https://github.com/grace2riku/mimamori-sense/issues/203)：タッチしてもUIが反応せず、`touch read` が `RELEASED` / `(0, 0)` を返した。音声出力の元Issue #46の作業中に発見し、別Issueへ分離。
- [完了報告](https://github.com/grace2riku/mimamori-sense/issues/203#issuecomment-5389283671)：2026-08-24 09:12 JST。コネクタ接触を直すと設定ボタンと `touch read` が反応したと報告。ソフトウェア修正不要としてクローズ。
- [調査時の注意](https://github.com/grace2riku/mimamori-sense/issues/203#issuecomment-5386165798)：カメラ診断コマンドによる共有I2Cバスへの影響は別件。症状観測前には該当コマンドを実行しておらず、転送失敗も0だったとの記録。接触不良とこの別件のソフト修正を混同しない。
- [元PR #201](https://github.com/grace2riku/mimamori-sense/pull/201)：音声出力とI2C共有バスの実装。タッチの診断情報も追加。接触不良を直したPRではない。

比較した候補：元Issue #172（カメラFPS表示の過大計上）、#206（音声アンダーラン）、#218/#221（LCD白画面）。タッチは操作・期待・異常観測・接触修正後のログとUI確認が短い一連の記録に揃い、受講者が理解しやすいため採用。音声・白画面の原因評価や未解決事項を本事例の結論に持ち込まない。

### コード参照版と実機条件の区別

| 項目 | 確認内容・限界 |
| --- | --- |
| コード参照コミット | `9e6b6098a427149f4ec5f64090ffcf00dc0db9ca`（元PR #201内）。[コミット](https://github.com/grace2riku/mimamori-sense/commit/9e6b6098a427149f4ec5f64090ffcf00dc0db9ca)とソースを確認 |
| コマンド実装 | [e2studio_CPU0/src/port/lv_port_indev.c](https://github.com/grace2riku/mimamori-sense/blob/9e6b6098a427149f4ec5f64090ffcf00dc0db9ca/e2studio_CPU0/src/port/lv_port_indev.c)：`touch_cmd_status`（961行）、`touch_cmd_read`（1063行）、`usrcmd_touch`（1198行）。取得blob SHA `3532aebb38a945350541b4fea72261a9de3bc42e` |
| 実装の意味 | `touch status` は初期化状態・読み出し回数・失敗回数等を表示。`touch read` は単発で読み、状態・座標と生データを表示。IRQ状態にかかわらず直接読む実装 |
| 実機・構成 | 関連PRの実機確認はEK-RA8P1。コードは同ボードのParallel Graphics Expansion Board向け。#203の個別観測時の配線・給電詳細は未記載 |
| 観測時ファームウェア | #203の異常観測・接触修正後のログともコミット明記なし。関連PRの[別の実機確認](https://github.com/grace2riku/mimamori-sense/pull/201#issuecomment-5386701640)は9e6b609を明記するが、#203の測定版と同じとは断定しない |
| 操作条件 | 異常観測では画面に触れたまま `touch read`。接触修正後は非押下・押下をそれぞれ読み、UIの反応も確認したとの報告 |
| 期待結果 | 押下時に押下状態と位置を取得でき、設定ボタンが反応する。座標(557,280)そのものを固定の期待値としない |
| 異常時の観測 | 押下中でも `RELEASED` / `(0, 0)`。状態診断はRead count 182、Lock fails 0、Xfer fails 0。182は掲載時の累計であり試験回数ではない |
| 接触修正後の観測 | 非押下時は `RELEASED` / `(0, 0)`、押下時は `PRESSED` / `(557, 280)`。設定ボタンも反応。接触不良という結論は当時の報告に基づく |

### スライド掲載ログと事実の扱い

S24には完了報告の押下時ログから次の連続4行を引用する。後続のRaw・Point行は省略し、「抜粋」と表示。公開コメント内の短い技術ログで、掲載箇所に個人情報・認証情報はない。元記録の内容や数値は変更していない。

```text
mimamori>touch read
[Touch Read (single)]
  State  : PRESSED
  Coord  : (557, 280)
```

- 原文の `Point[0]: (557, 281) PRESSED` と `Coord : (557, 280)` は値が異なる。別の出力欄なので取り替えず、今回の引用はCoordまでとする。
- 同じ完了報告の非押下時ログは接触修正後の正常状態。これを修正前の不具合ログとして並べない。修正前の観測はIssue本文の記述を要約する。
- 通信成功の診断値だけでコネクタ接触不良を断定しない。接触を直した後に状態・座標とUI反応が回復したという報告までを示す。
- 2026-12-10の講師回答：「自分が操作してAIへ渡したと思います。確認時のコミットは不明です」。実機操作と結果・ログのAIへの共有は講師の記憶として扱う。公開記録で独立に立証した事実や、断定的な確認済み事項に読み替えない。共有した内容の逐語記録・AIへの依頼文の原文は未確認。
- S17は実在Issueの要約、S23は異常観測の要約、S24は実ログ抜粋と完了報告。S32のLCD質問は教材用の架空例のまま区別する。

掲載方針：実ログと公開Issueの報告を根拠に事例を示し、AIへの共有は講師の記憶として明記する。実測時コミットは講師にも不明のため未特定のまま残し、コード参照版を実測版に読み替えない。この限界を明記してIssue #7の資料反映を完了とする。

## R11：採用サンプル・e2 studio・参照資料（Issue #6）

確認日：2026-12-10。2026-12-11に講師提供画像と設定経緯を追補。S19〜S21・S34に反映。Issue #7のタッチ事例は変更しない。
元プロジェクトの固定参照版は [`2ed736657c396a204c8e81cbb5e3ada080f51ac1`](https://github.com/grace2riku/mimamori-sense/commit/2ed736657c396a204c8e81cbb5e3ada080f51ac1)。これは調査対象ファイルの版であり、初回採用時・画面撮影時・実機測定時の版ではない。

### サンプル名・版と、確認できた利用範囲

| サンプル | 上流の版・参照コミット | 本体との関係と証拠 |
| --- | --- | --- |
| `lvgl/lv_port_renesas_ek_ra8p1` | 更新前 `522075e5303228b6576cc399a82fe5adad35693e`（FSP 6.2.0）→更新後 `6ab5aa5a925025bd086127089faeb6f9765d801b`（FSP 6.3.0） | 表示系の移植元。本体コミット `6308de26dfceca59defd0b2373e27785738487ec` の差分で `glcdc_port.c` の変更、`dave2d_cache_management.c` の追加、FreeRTOS計測フックと設定の取り込みを確認。レポート§3は採用／見送りを区別 |
| `renesas/ra-fsp-examples` の `example_projects/ek_ra8p1/_quickstart/quickstart_ek_ra8p1_ep` | `v6.3.0.example.1`、`a7f7046a1f501de9bc71bf393a453851a2ca6d14`（FSP 6.3.0） | カメラ用I2C設定等の参照元。元Issue #11の手順書が参照先と本体に設定する値を明記。#139の比較レポートはFSP 6.4.0へ移行しない判断を記録。プロジェクト全体をそのまま採用した証拠とはしない |

根拠：

- [本体の取り込みコミット 6308de2](https://github.com/grace2riku/mimamori-sense/commit/6308de26dfceca59defd0b2373e27785738487ec)：差分まで確認。レポート記載日は6/2、コミット日時は6/2 16:02 UTC（6/3 01:02 JST）。日付を初回採用日として流用しない。
- [LVGL更新レポート](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/analysis_report/lv_port_renesas_ek_ra8p1_update_report.md)：§1.1の版、§3の本体への反映。OSPI対応等はこの更新では見送り。後日のOSPI採用有無をこの判断から断定しない。更新前の版は確認できたが、初回採用日・最初の取り込みコミットは未特定。
- [Quickstart比較レポート](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/analysis_report/quickstart_ek_ra8p1_ep_update_report.md)：§1.1、§2〜3。記録上の環境はe2 studio 2025-12、FSP 6.3.0。今回最新版との差分を再計算したものではない。
- [元Issue #11](https://github.com/grace2riku/mimamori-sense/issues/11)と[操作手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/fsp-setup-guide/issue-11-i2c-master-camera.md)：参照プロジェクトとの比較、手順1〜2、生成ファイルの対応。

「Renesasのサンプルから始めた」「OSを含む構成を出発点にした」は従来の講師談。LVGL移植サンプルの公開元はLVGLのリポジトリなので、S19では名称を分けた。FreeRTOSフックは当時の取り込み例であり、最終提出版CPU0のOSをFreeRTOSとは説明しない。参照ディレクトリの存在だけから、RUHMIを含む全コードの採用を推定しない。

### 操作手順書とカメラ用I2Cの設定画面を対応づける

S21で示すピン設定の対象：`e2studio_CPU0/configuration.xml` → **Pins** → **Peripherals > Connectivity:IIC > IIC1**。手順書に記載されたSDA1=P511、SCL1=P512と、ボード端子をつなぐ説明を選んだ。クロックツリー全体の詳細は本編に追加しない。

| 段階 | 確認箇所（固定参照版2ed7366） | 講座で説明すること |
| --- | --- | --- |
| 設定 | 操作手順書の手順1・2、`configuration.xml` のFSP 6.3.0指定、`g_i2c_master_camera`、SYS_I2Cのピン名 | ピン・ドライバ・コールバック名を設定する |
| 生成 | [pin_data.c L241–249](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/ra_gen/pin_data.c#L241-L249) | P511/P512がIIC周辺機能として出力されている |
| 生成 | [hal_data.c L419–467](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/ra_gen/hal_data.c#L419-L467) | Channel 1、Standard、7bitアドレス0x3C、`i2c_camera_callback`への参照。設定上の100kHzと生成コメントの計算値97809bps、実測値は別 |
| 追加処理 | [camera_thread_entry.c](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/src/camera_thread_entry.c) | ユーザー側の処理が生成された構成とドライバを使って読み書きする。画像転送自体をI2Cで行う説明ではない |

注意：初期手順書にはタッチとカメラが別チャネルという記述があるが、参照版の `camera_thread_entry.c` は両者のIIC1共有と切り替えを説明する。初期の設計案を最終構成として再掲しない。今回確認したのは文書・ソースであり、コード再生成や実機試験はしていない。

2026-12-11講師確認：カメラI2C設定は `issue-11-i2c-master-camera.md` の操作手順書をベースに行った。講師提供の4枚をS20・S21に掲載する。従来の「代表1枚」案から、手順書→プロパティ→ピンを対応づける2ページ構成へ変更した。撮影日・e2 studio/FSPの版・撮影対象コミットは未確認で、過去に実際に操作した瞬間のキャプチャとは断定しない。

| 画像 | 目視照合した内容 | 使用先 |
| --- | --- | --- |
| `doc_issue-11-i2c-master-camera.png` | 操作手順書1-2のGeneral表。Name、Channel、Rate等を指示 | S20左 |
| `camera_プロパティ_1.png` | Name=g_i2c_master_camera、Channel=1、Rate=Standard、Custom Rate=0、Rise/Fall Time=120、Duty Cycle=50 | S20右 |
| `camera_プロパティ_2.png` | Slave Address=0x3C、Address Mode=7-Bit、Timeout Mode=Short Mode、Timeout during SCL Low=Enabled、Callback=i2c_camera_callback、Priority 4、SCL1=P512、SDA1=P511 | S21左 |
| `pin_iic1.png` | PinsのIIC1でSCL1=P512、SDA1=P511 | S21右 |

保存先は `assets/issue-6/`。日本語ファイル名の参照はGit上のNFC表記に統一。画面の表示値と手順書の指示が対応することを確認した。手順書画像のURLはmainのため、固定参照版2ed7366を画像撮影時のコミットとはしない。

元画像にはClocks/Pinsやプロジェクトに警告・エラーアイコンが見える。原因は未調査。値の対応を示す画像であり、全設定の妥当性・コード生成／ビルド成功・実機動作を証明するものではない。画面の必要箇所をCSSで拡大表示し、原画像は無加工で保持する。新たな実機試験・コード生成は実施していない。

GUIへの入口（e2 studioトップ→CPU0のconfiguration.xml→FSP Configuration）は講師指定により別の[Issue #17](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/17)で管理する。今回提供の `assets/e2_studio_top.png` と `assets/cpu0_config_top.png` をS19aへ配置済み。導入の確認結果はR12を参照。

### マニュアルと回路図：今回照合した版

| 文書 | 版・文書番号 | 参照箇所と用途 | ページ数の扱い |
| --- | --- | --- | --- |
| [EK-RA8P1 v1 User’s Manual](https://www.renesas.com/en/document/mat/ek-ra8p1-v1-users-manual) | Rev.1.04、R20UT5309EG0104、2025-10-10 | §8.3、Table 36、本文p.49＝PDFの53枚目。カメラJ35-20のSCL=P512、J35-21のSDA=P511を実ページで目視照合。§10、本文p.53＝PDFの57枚目はDesign Packageの案内 | 公式PDFを取得し `pypdf.PdfReader` で**全60枚**を実測。本文の「Page … of 54」と混同しない。スライド本文には総数を載せない |
| `EK-RA8P1` 回路図、`ek-ra8p1-v1-schematic.pdf` | ローカルDesign Packageの表紙：Document Number `d019752_04_S11`、Version `1003`、Product Issue `mp`、Variant `customer`、改訂欄 `1.0 MP Release`（4 Mar 2025） | 表紙の目次で9枚目「RA8P1 MCU - Ports」、15枚目「CEU Camera」、18枚目「Audio Devices」を特定。今回のピン説明の公開根拠は上記UMを使用 | ローカルPDF全18枚を実測。版情報はローカル所蔵版で、講師が開発時にAIへ渡した版と同一かは未確認 |

公式UM取得日：2026-12-10。SHA-256：`ac00c271931c806c1ad7e993a1a3cb9abcac89e10e8ee706bb1f8736ba8ebf8a`。取得URLの内容は将来更新され得るため、文書番号・版と照合する。回路図・UMのPDFやページ画像はリポジトリに追加しない。回路図の配布条件が未確認であることと、UMの公開リンクから参照できることを区別する。

RA8P1 MCU自体のHardware ManualはボードUMと別文書。検索ではR01UH1064EJ0130が見つかったが、今回本文の取得・検証ができていないため、ページ数・クロック章のページや開発時の参照版を確定値として載せない。

### 講師経験と公開根拠の区別・残作業

- 講師談（2026-12-12訂正、[Issue #18](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/18)、brief.md）：ユーザーズマニュアルをAIに渡した。この共有に苦労はしていない。UMはMyRenesasへのログイン不要で入手でき、S34のカメラ端子の確認はUMの情報で足りたため、回路図は不要だった。
- 講師談（同訂正）：回路図の入手にはMyRenesasへのログインが必要だった。ローカルに保存してAIに読ませた回路図は白画面調査で使用した。白画面は原因未特定・未解決（R05、Issue #10）。回路図による解決や原因確定は主張しない。
- 公開根拠：UM §10のDesign Package案内と、今回照合したTable 36。これは過去のダウンロード・AIへの共有操作を立証するログではない。
- 未確認：初回採用時の厳密な版／取り込みコミット、当時AIへ渡したマニュアル・回路図の版、画像撮影時のIDE/FSP版・コミット。推測では補わない。
- Issue #6の完了条件照合：使用・取り込みを確認できたサンプルの版・コミット・範囲、設定画面と生成コードの関係、マニュアルの版・参照ページ・実測枚数、講師経験と公開根拠の区別、原稿と関連文書への反映を確認。初回採用日・最初の取り込みコミット等は確認済みの更新時点の採用根拠とは区別し、未確認のまま明記する。GUIへの入口はIssue #17の範囲とする。


## R12. FSP設定GUIへの入口（Issue #17）

確認日：2026-12-11。講師提供の `assets/e2_studio_top.png` と `assets/cpu0_config_top.png` を目視確認し、S19aへ配置。

- 左画像ではCPU0とCPU1それぞれに `configuration.xml` がある。CPU0のプロジェクト名とファイル位置が見える範囲を拡大し、対象を明確にした。
- 右画像では `[mimamori_sense_CPU0] FSP Configuration` とClocksの内容、および下部のStacks・Pins・Clocksタブを確認。Clocksは表示例であり、開くたびに初期選択されるという仕様は示さない。
- 講師提供の操作説明に基づき「CPU0のconfiguration.xmlを開く → FSP Configuration → 設定タブ」の順を説明する。今回IDEを操作・再現検証したものではない。
- Stacks（ドライバ）・Pins（端子割当）・Clocks（クロック）の役割を短く補足。次のS20・S21のカメラI2CプロパティとIIC1端子割当に接続する。設定・生成コードの固定参照根拠はR11。
- 出典は2026-12-11に講師が資料追加用に提供した画像。撮影日・IDE/FSP版・撮影対象コミットは未確認。参照コミット2ed7366や提供日から撮影条件を推定しない。
- 警告／エラーアイコンは表示されたまま扱い、設定・コード生成・ビルド・実機動作の成功の証拠とはしない。
- S19aを追加して全41枚。既存の管理IDは維持し、構成表にPDFページとの対応を記載。追加説明を含む時間調整はIssue #14のリハーサルで行う。
- 検証：HTML生成成功。PDF生成はサンドボックス内のブラウザ起動失敗後、許可済みの `npm run build:pdf` をサンドボックス外で実行して成功。PDF全41ページと原稿の41枚を照合し、20〜22ページをPNG化して導入・カメラ設定2枚の文字、画像、余白、ページ送りを目視確認。`git diff --check` も問題なし。全編の配布前確認・リハーサルはIssue #14で継続する。


## R13. Colab操作とモデル組込みの代表例（Issue #8）

確認日：2026-12-11。公開Issue・PR・固定参照ファイルを照合。S26〜S28に反映。今回、Colabの認証・学習、モデル変換、ファームウェアのビルド・実機測定は行っていない。

### 代表例の選定と時期

- 元Issue #128は初回の学習・デプロイ、#131は精度改善の目標と候補を含む。今回の代表例は、採用モデル、更新差分、実機確認報告が揃う[元Issue #147](https://github.com/grace2riku/mimamori-sense/issues/147)／[PR #149](https://github.com/grace2riku/mimamori-sense/pull/149)とした。
- モデル反映は2026-06-07。Colab CLI導入（元Issue #179）は2026-08-09〜10。S27とS28は操作環境の工夫とモデル反映の別事例として日付を表示する。6月のround1を8月導入のCLIで学習したという説明にはしない。
- 作品の処理概要は[README（2ed7366）](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)を参照。人物検出モデルの出力を受け、検出枠の縦横比と連続した結果から転倒状態を判定する。6月のモデル更新履歴から、最終提出版のモデルが同一であるとは推定しない。

### S27：CLIの操作例

講師の経験（[Issue #34](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/34)）。当初はブラウザでColabを操作していたが、学習スクリプトの修正に非常に時間がかかり、使いづらさを感じたため、ターミナルから操作できるgoogle-colab-cliに切り替えた。

初版は `2d921061db7d9fb47a9a7a5f06fcdf992b02d4c6`。その後レビューで準備手順・保存先などが変更されているため、説明の採用参照版は[PR #180](https://github.com/grace2riku/mimamori-sense/pull/180)のマージコミット `e6579044cc82b18fa85e1e57ccb9bd943c40b577` とする。

根拠：[運用ガイド §3〜4](https://github.com/grace2riku/mimamori-sense/blob/e6579044cc82b18fa85e1e57ccb9bd943c40b577/doc/colab-cli-setup-guide/colab-cli-setup-guide.md)。導入当時のgoogle-colab-cli 0.6.0の記録であり、現行版の操作保証ではない。

| 紹介する操作 | 固定参照ガイドの記載 | 掲載時の扱い |
| --- | --- | --- |
| 学習起動 | §4⑦：`colab --auth=adc exec -s trainer -f dataset/scripts/colab_cli/train_launch.py --timeout 300` | 疎通確認用の起動例。本番学習の完走例とはしない |
| ログ追跡 | §4⑧：同じexecで `dataset/scripts/colab_cli/poll.py` を実行 | 学習ログと完了・失敗状態を確認。`colab log` は操作履歴であり用途が異なる |
| 成果物回収 | §4⑩：`colab --auth=adc download -s trainer /content/backup_smoke/xxx_final.weights ./xxx_final.weights` | xxxはガイドの仮名。実際の生成ファイル名に合わせる。stopの前に回収する |

S27の表は引数を省いた操作の要約であり、コピーして通し実行する手順書ではない。前提はセッション作成、Drive承認、setup、準備セルとエラー確認、学習前後のDrive保全確認。完全な手順は出典に委ねる。

- 学習処理の実行先はColab GPUランタイム。開発PCのWSL2からCLIで操作する。
- 初回ADC認証はブラウザでアカウント選択・承認と認証コード入力が必要。Driveマウントにもブラウザでの承認とターミナルのEnter入力が残る。このプロジェクトの当時の運用として説明し、一般にAIが認証を代行できないという仕様には広げない。
- [総括コメント](https://github.com/grace2riku/mimamori-sense/issues/179#issuecomment-5235650293)は環境構築、データ展開、準備セル、ガードの動作を報告。[マージ後の最終コメント](https://github.com/grace2riku/mimamori-sense/issues/179#issuecomment-5236011485)では環境構築まで実機確認、改修後の学習本体は未検証と明記。環境の動作確認と、本番学習・評価・変換の通し実行成功を区別する。学習時間の見積もりやレビュー件数を効果の測定値として掲載しない。

### S28：Phase 3 round1のモデル反映

参照コミット：PR #149のマージ `3afdb0219a3fe3fa906e22b3c60c387681be09e6`（2026-06-07）。

| 工程 | 確認した記録・差分 |
| --- | --- |
| 学習・選定 | 同版の[Phase 3方針書 §6.1.1〜6.1.3](https://github.com/grace2riku/mimamori-sense/blob/3afdb0219a3fe3fa906e22b3c60c387681be09e6/doc/report/f003_03j_person_detection_phase3_plan.md)にround1の評価と採用決定。重み名は `yolo-fastest-person-192_final-phase3r1.weights` |
| 変換 | PR #149にdarknetの重み→Keras→TFLite INT8、Vela互換性確認、RUHMI/MERA 2.6.0での再生成を報告 |
| モデル組込み | `dataset/models/yolo_fastest_person_darknet_int8.tflite` と `mera/` の6ファイルを更新。バイナリモデルの中身を再検証したものではない |
| 後処理整合 | `fall_detection_postprocess.h`のscale/zero_point、同`.c`のアンカーを更新。PRの差分と説明が対応 |
| 実機評価 | PR本文にe2 studioビルド成功、`ai nms`の設定反映、`ai detect`で立位・転倒姿勢の人物検出を報告。今回の実機再現結果ではない |

[PR #149の差分](https://github.com/grace2riku/mimamori-sense/pull/149/files)で確認した後処理の具体例：

- Branch0のscale/zero_point：`0.11560755 / 31` → `0.10168789 / 32`。
- Branch1：`0.13658379 / 49` → `0.11527412 / 36`。
- Branch0のアンカー：`(89,66), (106,127), (167,155)` → `(50,121), (121,109), (155,166)`。
- Branch1：`(8,20), (25,53), (46,114)` → `(8,20), (25,55), (81,63)`。
- S28では初心者向けに「モデルの更新に合わせて、人物の位置・大きさを計算する設定も変更する」と表記する。モデル名・round1と量子化パラメータ・アンカーの詳細は発表者メモと本記録に残す。モデルの差し替えに合わせて後処理側も揃える点を主題とする。

学習時の指標は6月の評価条件に依存し、最終提出版の性能ではない。方針書ではRecallの目標未達、round2との評価データ条件の違いも記録されているため、性能比較表や「構造上これ以上改善不能」という断定は講座へ転載しない。PRの単発の検出scoreを転倒判定全体の精度にも置き換えない。モデル反映を通した開発工程の例に限定する。

工程図は `assets/model-deployment.svg`。公開記録をもとに講座用に作成した説明図で、スクリーンショットや実測ログではない。


### 資料の検証と残作業

- HTML・PDF生成成功。原稿とPDFはともに41枚で、ページ追加なし。
- S26〜S28（PDFの27〜29ページ）をPNG化して文字・図・出典・余白を目視確認。はみ出し・画像抜けなし。
- SVGのXML構文、原稿内のローカル画像参照、`git diff --check` を確認。
- Issue #8の資料反映を準備済み。対応コミットまたはPRのIssueへの紐づけはコミット・プッシュ後に行う。全編の配布前確認・リハーサルはIssue #14で継続する。

## R14：OS移植と別コア配置の振り返り（Q12・Issue #11）

確認日：2026-12-12。対象はS29。元プロジェクトの移行手順書・差分・提出タグの実装を照合した。実機の再測定は行っていない。

### 講師談と履歴の対応

2026-12-07の講師談（brief.md「OS移植」）は「FreeRTOSでハードウェア制御を確認してからTRON系RTOSへ移す方針」「車輪の再開発だったと感じた」。前者に対応する段階移行は履歴で確認できる。後者は本人の振り返りであり、移植が不要だったことや別案の優位性を実証するものではない。

| 時期（2026年） | 記録で確認した工程・範囲 | 元プロジェクトの参照 |
| --- | --- | --- |
| 移行前 | FreeRTOS上でカメラ・LVGL・AI推論等の機能を実装。移行手順書§3が依存箇所を棚卸し | カメラ `b521257`、AI推論 `462f16a`、LVGL更新 `6308de2`。サンプルの版はR11 |
| 6/10〜6/11 | CPU0を対象に移行手順書を作成し、μT-Kernel 3.0 BSP2を組み込んでビルドを確立 | `27eac53`（元#151）、`3218e1b`・`336179c`（元#152） |
| 6/12 | 起動、NT-Shell、カメラの順に移行 | `e4e980e`・`85bf3da`（元#153）、`c99b0e4`（元#154）、`eee6093`（元#155） |
| 6/12 | LVGLのOS依存部分の方針を決め、LCD/LVGLを移行。その後AI推論タスクとイベント同期を移行 | `104f608`（元#159）、`047c214`（元#156）、`349558f`（元#157） |
| 6〜7月 | 統合確認の手順と結果を整理。測定済み・未測定の項目が混在 | `45c8e33`以降のR-008記録。全項目完了とは説明しない |
| 8/13〜8/14 | Dave2Dのメモリ確保をμT-Kernelへ移し、CPU0の不要なFreeRTOSコード・設定を撤去 | `232fac9`、`d089009`（元#186、PR #197・#198）。CPU1は対象外 |

主要な固定参照：

- [移行手順書（d089009）](https://github.com/grace2riku/mimamori-sense/blob/d0890099178db9bec0682b10f509870d20cfa873/doc/migration/mtk3-migration-guide.md)：§1〜3の対象と順序、§7の各機能、§9の更新履歴、§10のFreeRTOS撤去。前半には移行当初の「FreeRTOS設定を残す」方針が残っているため、§10の最終状態と時期を分けて読む。
- [LCD/LVGL移行の差分（047c214）](https://github.com/grace2riku/mimamori-sense/commit/047c214e1bdb711591508fea33481ba299527281)：カスタムOSAL（OS依存部分）、Vsync・描画完了の同期、タッチI2C等を変更。[実機確認の追記（e737f90）](https://github.com/grace2riku/mimamori-sense/commit/e737f9057d58b7bb0dfed2a7135fb6df0caf588b)は当時のユーザー報告。
- [AI推論移行の差分（349558f）](https://github.com/grace2riku/mimamori-sense/commit/349558fbdab780e19036e144afd3cac9371f7a26)：タスク・待ち・イベント同期を移行。転倒判定ロジックはOS API非依存で無変更と記録され、AIモデルの作り直しを意味しない。
- [統合確認記録（c7a6faf）](https://github.com/grace2riku/mimamori-sense/blob/c7a6faf7bb4d4f8859a7ab522630d200b5d0468e/doc/migration/r008-integration-kpi.md)：冒頭で測定済み・未測定を区別。ここにある途中段階の構成説明を最終提出版へそのまま当てはめない。
- [Dave2Dヒープ移行（232fac9）](https://github.com/grace2riku/mimamori-sense/commit/232fac91eede52b6ef61f800a31ae6c6b3bd7b9c)、[CPU0のFreeRTOS撤去（d089009）](https://github.com/grace2riku/mimamori-sense/commit/d0890099178db9bec0682b10f509870d20cfa873)：OS起動の移行と依存コードの撤去は別工程。6月にFreeRTOS依存をすべて解消したとは説明しない。FSP設定の「No RTOS」は生成側の設定で、実行OSがμT-Kernelであることと矛盾しない。

### 提出版の構成

GitHub APIで `refs/tags/tron-programming-contest-2026` を確認。注釈付きタグオブジェクト `786e67630e62ff1b0904a724d2ef9fda519b20fe` が指すコミットは `c9922cf20d52afd16b2b3a1357d0d0a81f321994`。以下はすべてこのコミットの実装を読んだ結果である。

| コア | 実装で確認した内容 | 固定参照 |
| --- | --- | --- |
| CPU0 | μT-Kernel起動後、LED、NT-Shell、カメラ、LVGL、AI推論、音声、警報の各タスクを生成・起動。CPU1もここから起動する | [hal_warmstart.c](https://github.com/grace2riku/mimamori-sense/blob/c9922cf20d52afd16b2b3a1357d0d0a81f321994/e2studio_CPU0/src/hal_warmstart.c#L173)、[usermain.c](https://github.com/grace2riku/mimamori-sense/blob/c9922cf20d52afd16b2b3a1357d0d0a81f321994/e2studio_CPU0/src/usermain.c#L413) |
| CPU0のLVGL | `LV_USE_OS` は `LV_OS_CUSTOM`。μT-Kernel用のOS依存部分を使用 | [lv_conf_user.h](https://github.com/grace2riku/mimamori-sense/blob/c9922cf20d52afd16b2b3a1357d0d0a81f321994/e2studio_CPU0/src/lv_conf_user.h#L79) |
| CPU1 | `main()` がblinkyスレッドを生成しFreeRTOSスケジューラを起動。処理本体はLED点滅。表示・AI推論をCPU1へ配置した構成ではない | [main.c](https://github.com/grace2riku/mimamori-sense/blob/c9922cf20d52afd16b2b3a1357d0d0a81f321994/e2studio_CPU1/ra_gen/main.c#L97)、[blinky_thread_entry.c](https://github.com/grace2riku/mimamori-sense/blob/c9922cf20d52afd16b2b3a1357d0d0a81f321994/e2studio_CPU1/src/blinky_thread_entry.c) |

### 別コア配置案の扱い

講師の代替案は「CPU0：μT-Kernel・AI推論、CPU1：FreeRTOS・LVGL表示」。未実装・未検証の振り返りとして掲載する。CPU1で表示が動作していた、移植を省けた、性能が改善した、という確認済みの事実にはしない。カメラ・タッチ・警報などを含めた全機能の配置は未設計である。

検討する場合に必要な論点（いずれも別案では未検証）：

- **CPU間通信**：画像・推論結果・表示要求の受け渡し、転送量と遅延、起動順序と異常時の扱い。
- **共有資源**：フレームバッファ等の所有と同期、キャッシュ整合、LCD・描画・カメラ等の周辺回路や割り込みをどちらのコアが扱うか。CPU1から必要な資源を利用できるかも含めて確認する。
- **処理能力と工数**：CPU1での描画速度・メモリ使用量、OS移植を減らせる範囲とCPU間連携の追加作業。比較測定・工数評価はない。
- **応募条件**：[公式応募案内](https://www.tron.org/ja/programming_contest-2026/apply/)の「μT-Kernel 3.0の入手と技術情報」では、トロンフォーラム提供のμT-KernelをボードのOSとして使うことを要求している（2026-12-12確認）。この記述だけで、別案の混在OS構成が条件を満たすとは判定しない。別案に対する主催者確認も未実施。

Issue #11では別案の実装・性能検証を完了条件としない。S29・構成表・Q12・初期調査メモへ反映し、対応コミットまたはPRのIssueへの紐づけはコミット・プッシュ後に行う。全編の配布前確認・リハーサルはIssue #14で継続する。


## R15：出典・参照版と素材の公開範囲（Issue #13）

確認日：2026-12-12。対象は現時点の全41枚、原稿の発表者メモ、README、docs内Markdown、assets/README.md。新規デモ動画とその静止画はIssue #14で追加時に確認する。

### 提出タグ・文書版・ファイルの識別

GitHubのタグ参照と注釈付きタグのオブジェクトを取得し、次の対応を確認した。

- タグ名：`tron-programming-contest-2026`
- タグオブジェクトSHA：`786e67630e62ff1b0904a724d2ef9fda519b20fe`（type: tag）
- 指しているコミット：`c9922cf20d52afd16b2b3a1357d0d0a81f321994`（type: commit）
- 公開参照：[提出版のツリー](https://github.com/grace2riku/mimamori-sense/tree/c9922cf20d52afd16b2b3a1357d0d0a81f321994)。タグ名だけでなくコミットを固定する。

以下の4文書は、既存素材の取得版でもある `2ed736657c396a204c8e81cbb5e3ada080f51ac1` で本文を取得・照合した。この文書版を提出ファームウェアの版や撮影時の版に読み替えない。READMEのblob SHAは初期調査時に記録した値と一致した。

| 文書 | Git blob SHA | 確認箇所 | 採用する説明と限界 |
| --- | --- | --- | --- |
| [README.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md) | `7afa33227a1da3048ed21fd836ea5a6b4fc82a48` | 主な機能・ソース構成・提出タグ | S08・S09・S29・S30。人物検出と転倒判定を分け、写真の撮影時ファームウェアを文書参照版と区別 |
| [setup-guide.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/setup-guide.md) | `5dd8658031870e3c1dd477ad612d7e9fcb038df6` | §2–7：機材・接続・環境・プロジェクト | S08・S19a、effort.mdのプロジェクト名対応。§6はクリーン環境での確認を要する手順案であり、今回の再ビルド成功を主張しない |
| [operation-manual.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/operation-manual.md) | `7ad8574e6d9d312b610127f7b228b652338ae030` | §3–7・付録：起動・表示・警報・時刻設定 | S09・S30とIssue #14のデモ方針。約5秒は初回描画後の遷移で、電源ONからの起動時間ではない。転倒表示だけで発音成功としない |
| [evaluation-guide.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/evaluation-guide.md) | `035157cef9a36a352a520efee7a0d03d756fbd88` | §1・3–9：期待結果・再現条件・制約 | S09の動作紹介の参照先。評価手順と実施済み結果を区別。着座・1m以内は記録された再現条件で、検出距離の上限や事故識別の精度ではない |

setup-guideの環境表はe2 studio 2025-12／FSP 6.3.0／LLVM 21.1.1。これを開発期間全体で不変だった環境や、講師提供画面の撮影時環境とはしない。元文書に残る機材区分・クリーン環境確認などの未完了記載も、今回実施済みにはしない。

### リンクと版の扱い

- S39、R01、project-notes、effortの元プロジェクト文書リンクを上記コミットに固定。S39には文書版と提出ファームウェアの版を併記。
- S40等の開発経緯は各作業当時のコミットを維持。例：設計対策の導入版6d763f3とレビュー後1722e2d、6月のモデル反映3afdb02と8月のColab CLI導入を一つの版へ揃えない。
- リポジトリトップやRelease一覧は案内先として維持。Issue・PR・コメントは経緯の参照先であり編集可能。固定コミット、確認日、照合した内容を本調査記録に残す。
- 公式製品ページ・コンテスト案内・マニュアルURLは可変。2026-12-12に再取得し、マニュアルの文書番号・版はR05・R11の記録と対応させた。EK-RA8P1 UMはR20UT5309EG0104 Rev.1.04。回路図やマニュアルのPDF・ページ画像は教材へ追加していない。

### 参照切れの点検

文書リンクの固定後に外部URLを抽出し、GitHubはコネクタで本文・対象リソースを取得した。到達確認と、全ソースの意味・実機動作の再検証は区別する。

- GitHubの一意な参照先72件（フラグメントを除いたURL）は取得成功。コメント参照11件は個別IDでも取得成功。
- 行番号リンク6件は参照ファイルの範囲内にあることを確認。setup-guideの見出しリンクは対象の「6. プロジェクトの読み込みとビルド」と照合。
- GitHub以外の8 URLも確認。Renesasの製品2ページ・マニュアル2点・ISL78010データシート、TRON応募案内、日本銀行の月次為替表は本文を取得。Marpitの記法ページは応答したが、取得ツールでは本文を抽出できなかった（資料制作手順の参考先）。日本銀行のURLは初回取得でエラーとなったが、検索結果から再取得できた。金額・換算条件を変更する作業ではない。
- 原稿の画像参照12件はすべて実在し、assets内の画像・図12ファイルを網羅。元プロジェクトから複製した写真3点と起動画面デザイン1点は、再計算したGit blob SHAがassets/README.mdの取得時記録と一致。
- 原稿・docsに元プロジェクトの `blob/main` 参照は残っていない。提供済み手順書画像内のmain表示は原画像の記録として保持し、リンクの固定と画像撮影時の版確定を混同しない。

### 素材の出典・公開範囲

全12ファイルと原稿内のログの扱いをassets/README.mdに整理した。写真4点の掲載了承、講座掲載用に提供された画面6点、講座用説明図2点、公開Issueからの短いログ抜粋を区別する。各画像の原データを今回変更していない。S39に写真・設定画面・説明図のクレジットを追加し、既存のS20・S24・S28等の個別出典も保持する。

撮影日・撮影時環境など確認できない項目は未確認のまま記載する。講師の評価、手順書の期待結果、公開記録上の事実を混同せず、一般的な正確性・性能・信頼性を保証する表現へ広げない。

### 生成物の確認と完了条件

- HTML・PDFの生成成功。PDFは41ページで、原稿の構成を維持。
- S39（PDF40ページ目）の6リンクをPDF注釈から読み出し、READMEと3手順書が固定コミットのURLになっていることを確認。
- S39を画像として確認し、参考資料6件・版情報・クレジットが表示範囲に収まることを確認。
- ローカル文書リンクの参照先と `git diff --check` を確認。素材ファイル自体は変更していない。

Issue #13の技術的な確認・原稿反映は上記の範囲で実施済み。対応コミットまたはPRのIssueへの記録は、コミット・公開後に行う。全ページの最終目視確認、撮影・リハーサル・Release作成はIssue #14の範囲。

## R16：システム構成等の4ページ追加（Issue #20）

確認日：2026-12-12。講師指定の紹介PDF p2〜5を、S09直後のS09a〜S09dとして追加。

- 出典：[MimamoriSense-TRON2026.pdf](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/presentation/MimamoriSense-TRON2026.pdf)。参照コミットは `2ed736657c396a204c8e81cbb5e3ada080f51ac1`。取得PDFのGit blob SHAは `ffa34991e3e75b7ccf975ad27a1c6db1d08bd516` でリポジトリの記録と一致。
- 内容：全体構成、画像処理の流れ、転倒判定の状態遷移、実機画面。元ページの画像を抽出して全体を保持し、内容を改変せず掲載。保存先・抽出方法・写真の扱いは `assets/README.md`。
- 原稿とPDFは45枚。追加4枚はPDFの10〜13ページ。既存の管理IDは維持し、構成表とREADMEの枚数を更新。
- 検証：HTML生成成功。PDF生成はサンドボックス内でブラウザを起動できず、許可済みの `npm run build:pdf` をサンドボックス外で再実行して成功。追加4ページと前後の9・14ページをPNG化し、図・日本語・写真・出典・ページ番号の表示と挿入順を目視確認。
- 章別時間は据え置き。4枚追加後の所要時間と全編の配布前確認はIssue #14で扱う。

## R17：指示ファイルの記載先と役割（Issue #21）

確認日：2026-12-12。S16へ、この開発でのClaude Code／Codexと指示ファイルの対応、ファイルの役割を追記。スライド追加はなく全45枚、S16はPDFの20ページ。

### 確認した実プロジェクトの記録

参照コミット：`2ed736657c396a204c8e81cbb5e3ada080f51ac1`。これは今回照合した文書の版であり、開発開始時の記載内容を証明するものではない。

- [CLAUDE.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/CLAUDE.md)：リポジトリ直下。blob `0bc7bae60094b117355a2d46282289ffe54e8f2d`。
- [AGENTS.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/AGENTS.md)：リポジトリ直下。blob `771b0fdbbf260940ed495779b9e7581caf50f758`。
- 両ファイルの概要は開発時の標準ルールを定義。プロジェクト構造の節で `doc/product-requirements.md` を要求定義書として案内。成果物の検証や実装前の設計ルールも記載している。
- [doc/product-requirements.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/product-requirements.md)：blob `746936214d35ff07655f646564af3297dea98fe2`。§1.2〜1.3に目的・μT-Kernel 3.0・コンテスト・EK-RA8P1を記載。目的の詳細を両指示ファイルへ直接列挙したかのようには説明しない。
- S16の目的・制約は既存の講師談の整理を維持し、初回プロンプトや指示ファイルからの逐語引用とはしない。
- 両指示ファイルの末尾には参考として残した初回版があり、FreeRTOSの記載を含む。現在の構成として転載しない。白画面についての断定的な記述も、本Issueの説明へ転用しない。

### 一般的な役割の根拠

- [Claude Code公式：How Claude remembers your project](https://code.claude.com/docs/en/memory)：CLAUDE.mdはプロジェクトの継続的な指示・文脈を渡すMarkdownファイル。
- [OpenAI公式：Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)：AGENTS.mdでプロジェクトの指示・文脈を与え、作業前に読み込む。
- 上記公式文書を2026-12-12に確認。S16はこの開発での使い分けとして示し、ファイル名の排他性や、記載したルールの遵守保証は主張しない。読み込み優先順位等の詳細は今回の説明対象外。

### 検証

- HTML生成と、許可済みのサンドボックス外PDF生成に成功。PDFは45ページのまま。
- S16（PDFの20ページ）を画像化し、対応表、役割説明、目的・制約、要求定義書への参照、出典とページ番号が欠けずに表示されることを目視確認。
- `git diff --check` に問題なし。専用CSSクラスはS16だけに適用。

## R18：作成したスキルとカスタムコマンドの一覧（Issue #22）

確認日：2026-12-12。S18に実ファイルの名前・対象ツール・用途を追加。参照コミットは `2ed736657c396a204c8e81cbb5e3ada080f51ac1`。

### 確認範囲と出典

GitHubの再帰ツリー（`truncated: false`）でスキルとカスタムコマンドのパスを確認し、以下の3ファイルの本文を固定コミットで照合した。公開リポジトリのこの版にある一覧であり、リポジトリ外の個人設定や削除済みの手順を含む全履歴の一覧ではない。

- [`.claude/commands/implement-issue.md`](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.claude/commands/implement-issue.md)
  - Git blob SHA：`f316399f15c6ce4049180843be650a260a00072d`。
  - Claude Code用カスタムコマンド。Issue確認、作業ブランチ作成、設計合意ゲート、分野別の実装、セルフ検証、ユーザーによる実機確認を経てコミット・プッシュ・PR作成へ進む手順。設計承認は§2.5、実機確認は§4、PR作成は§5に記載。
- [`.claude/commands/pr-review.md`](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.claude/commands/pr-review.md)
  - Git blob SHA：`794c6527b32531a3102fd1dc04f6ebb47a4fad42`。
  - Claude Code用カスタムコマンド。PRの差分と変更ファイルを読み、品質・可読性・エラー処理・テスト・自動生成コードの変更有無・メモリ／スタックを確認する。動作主張のコード追跡、置換漏れ、文書間整合も確認し、結果をPRコメントとして投稿する手順。
- [`.agents/skills/implement-issue/SKILL.md`](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/.agents/skills/implement-issue/SKILL.md)
  - Git blob SHA：`32b0c6bcabd9afde85f87360ca11bd8c9d45993d`。
  - Codex用スキル。入力と作業範囲を確認し、設計承認、実装、セルフ検証、必要な実機確認を経てPR作成まで進む。コミット・プッシュ・PR作成は依頼範囲に含まれる場合に行う。文書のみなど実機確認が不要な場合は理由を示す規定がある。

### スライドでの扱い

- スキルを「AIが繰り返す作業の手順書」と説明し、Claude Code側はカスタムコマンドを含むと明記。`SKILL.md`形式は1件、カスタムコマンドは2件。同名の`implement-issue`は移行前後の手順として区別する。
- Codex用への移行は2026-09-25の`2cc7f14ea2b1382e53e8d74eab7fb35b34b66133`で確認済み（R04）。今回の固定参照版を初回作成日や初回使用日の根拠にはしない。
- 元のS18の「レビュー対応→マージ→mainへ戻る」は講師が説明した運用。この3ファイルには一連の後処理として定義されていないため、ファイルの用途一覧に置き換えた。自動マージ用のスキルがあるとは説明しない。
- 専門分野別のエージェント定義はスキル一覧には含めない。ファイルに定義された手順の確認と、実際の利用頻度・全工程の遵守・工数削減の実績は区別する。
- 今回は資料の出典として読み取り、元プロジェクトのスキルやコマンドを実行したものではない。

### 検証

- HTML・PDF生成に成功。PDFは45ページを維持。PDF生成時のブラウザ起動はサンドボックス内で失敗したため、許可済みのサンドボックス外ビルドで再実行した。
- S18（PDF22ページ）を画像化し、3件の表・補足・出典・ページ番号の表示を目視確認。出典3件のPDFリンクが固定コミットを指すことも確認。
- `git diff --check` に問題なし。専用CSSクラスはS18だけに適用。

## R19：NT-Shellの採用理由とhelp実行ログ（Issue #23）

確認日：2026-12-12。対象は「NT-Shellで要素技術を確認する」。Issue本文ではS23とあるが、現原稿の管理IDはS22。既存IDを変更せずタイトルで対応する。

- 採用理由は[講座Issue #23](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/23)の講師指定：「カメラ、LCD、タッチなど、MimamoriSenseの要素技術をシリアルコンソールからのコマンドで確認できるようにしたかったため」。原稿では短く言い換えて反映。
- 公開リポジトリの再帰ツリー（参照コミット`2ed736657c396a204c8e81cbb5e3ada080f51ac1`）から関連文書を探し、[doc/question/ntshell_migration.md](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/question/ntshell_migration.md)を確認。「動作確認」に`ra8p1> help`の表示例があるが、移植提案内の例であり、実機で取得した記録や対象ファームウェアの版は確認できない。掲載する実行結果として採用しない。
- GitHub Issue検索（`help`、`mimamori>help`、`help in:comments`）と[元Issue #182のコメント](https://github.com/grace2riku/mimamori-sense/issues/182)も確認。`help / info / led`の動作確認OKという報告はあるが、helpの出力全文ではない。
- 初回調査では掲載可能な実行ログを特定できず、コード上の登録コマンドから実行結果を再構成せずに、講師へログと対象ファームウェアのコミット／タグの確認を求めた（Q16）。資料の参照コミットと実行時ファームウェアの版を混同しない。
- 初回調査時点では採用理由のみ反映。以下の追補で対象版とhelpの文面を確認した時点では、実機実行ログの掲載・取得元の記録を未完了としていた。その後の講師判断による掲載条件の確定は本節末尾を参照。

### main最新のhelp文面の確認

講師指定により対象版を元プロジェクトのmain最新とする。2026-12-12にブランチ参照を取得し、`2ed736657c396a204c8e81cbb5e3ada080f51ac1`を指すことを確認。これは掲載対象の指定であり、実機への書き込み・実行の報告ではない。

- [usrcmd.c](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/src/usrcmd.c#L141)：`cmdlist[]`に19件を登録。`usrcmd_help()`（L246以降）は、引数なしでは見出し・区切り線を表示後、登録順にコマンド名（左寄せ12桁）と説明を出力する。
- [usrcmd.h](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/src/usrcmd.h)：`NTSHELL_CMD`は名前・説明・ハンドラをそのまま登録するマクロ。テーブルとhelpの列挙部分には条件付き除外がない。
- [diag_config.h](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/e2studio_CPU0/src/diag_config.h)：一部の診断サブコマンドは既定ビルドでは無効。helpに名前が出ることと、列挙された全サブコマンドを実行できることは区別する。

以下はソースに定義された表示を転記したもの。実機取得ログではない。プロンプトや起動メッセージは付け足さない。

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

講師の全文掲載指定により、S22の次にS22aを追加。見出し・区切り線・19コマンドの21行を、説明文も含めて省略せず掲載。対象版と文面はソースで確認済み。実機ログの取得元・取得日は確認しておらず、掲載内容を実機取得ログとは説明しない。

検証：HTML・PDF生成成功（全46ページ）。採用理由はPDF27ページ、help全文は28ページ。21行が調査記録と一致すること、全文・出典・フッターが重ならず表示されることを確認。`git diff --check`に問題なし。

### 講師判断による掲載条件の確定

2026-12-13追補：[講座Issue #23](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/23)に記録された2026-12-12の講師判断を反映。本Issueの完了判定では、指定版ソースで確認したhelp表示の転記を、実機での実行結果の掲載と同等として受け入れた。採用理由、help全文21行、取得元と参照コミットの記録が揃ったためIssueは完了しており、実機helpログの追加取得は今回の配布条件に含めない。

取得元は上記固定コミットのソースファイルであり、実機でログを取得・実行確認したという意味ではない。資料の「ソースからの転記」という表記は維持する。

## R20：Claude CodeとCodexのモデル名（S05・[Issue #26](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/26)）

2026-12-14確認。対象は `docs/brief.md`「開発期間と集計対象の定義」の2025-12-01〜2026-09-30（両端を含む）。MimamoriSenseの `2ed736657c396a204c8e81cbb5e3ada080f51ac1` からたどれる458コミットの author date を日本時間に換算し、本文の `Co-Authored-By` を名称別に集計した。

### Claude Codeの共同著者署名

| 署名の原文（メールアドレスを除く） | 最初の記録 | 最後の記録 |
| --- | --- | --- |
| Claude Opus 4.5 | [2026-02-01（ea29704）](https://github.com/grace2riku/mimamori-sense/commit/ea29704924a14346cb90f8bd95ae27572bde4682) | [2026-02-17（651c3ff）](https://github.com/grace2riku/mimamori-sense/commit/651c3ffb12842b2b8bb86b6dd435e2d76389d57e) |
| Claude Opus 4.6 | [2026-02-11（fc5a83f）](https://github.com/grace2riku/mimamori-sense/commit/fc5a83f3f64a84246e36889f79640953b68b4c00) | [2026-03-14（d341513）](https://github.com/grace2riku/mimamori-sense/commit/d341513243657a5fce1816cfdee8177ba1693cf8) |
| Claude Opus 4.6 (1M context) | [2026-03-18（1a18d94）](https://github.com/grace2riku/mimamori-sense/commit/1a18d9452792ec034838a5f1a25bf2d2cf7e566e) | [2026-04-19（f22bf7e）](https://github.com/grace2riku/mimamori-sense/commit/f22bf7e4d023e2784f1524156fbd7bc4a2988153) |
| Claude Opus 4.7 (1M context) | [2026-05-31（0e06ffa）](https://github.com/grace2riku/mimamori-sense/commit/0e06ffa4fd38646f454c6656ef41dbb6595885ba) | [2026-05-31（93462a8）](https://github.com/grace2riku/mimamori-sense/commit/93462a8f2ea722584cb2e46bba843e69283a8285) |
| Claude Opus 4.8 (1M context) | [2026-06-03（6308de2）](https://github.com/grace2riku/mimamori-sense/commit/6308de26dfceca59defd0b2373e27785738487ec) | [2026-06-12（4ee6c61）](https://github.com/grace2riku/mimamori-sense/commit/4ee6c615ee4f8ed2f33c421e33321b798577b868) |
| Claude Fable 5 | [2026-06-12（349558f）](https://github.com/grace2riku/mimamori-sense/commit/349558fbdab780e19036e144afd3cac9371f7a26) | [2026-07-25（37917fd）](https://github.com/grace2riku/mimamori-sense/commit/37917fd6892a42a91b0b4e6c9130abcb0a3d0771) |
| Claude Opus 5 (1M context) | [2026-07-26（bcf2e24）](https://github.com/grace2riku/mimamori-sense/commit/bcf2e245e044dce499ca81067435bf89d0b239f8) | [2026-09-22（58309a8）](https://github.com/grace2riku/mimamori-sense/commit/58309a8e007f221ed8702fdd349699198f6939ac) |

最初のコミットは2026-02-01。2025年12月〜2026年1月は履歴がなく、2026-09-23〜09-30も該当署名がない。署名からは連続使用期間、切替日、各作業の実行モデルまでは分からない。S05では `(1M context)` を省略し、Opus 4.6の2表記をまとめた。

### Codexの確認範囲

S05には講師の申告（[Issue #32](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/32)）に基づき「GPT-6 Astra」と記載。MimamoriSenseでの具体的な使用時期は未確認。

[レビュー反映](https://github.com/grace2riku/mimamori-sense/commit/336179cda6bea140e235307eac0b85483d200cc1)、[エージェント定義](https://github.com/grace2riku/mimamori-sense/commit/1f4a08e6594039ca495043ec4db2c0ac6a3fb45d)、[PR #240のレビュー](https://github.com/grace2riku/mimamori-sense/pull/240#issuecomment-5852699230)にはモデル名がない。講師端末に残る通常・アーカイブのセッションとスレッド一覧も、作業ディレクトリまたはGitリポジトリがMimamoriSenseに一致するものに絞り、ターンの記録日時またはスレッド作成日（日本時間）とモデル欄を調べた。対象期間のモデル名は記録から特定できず。別端末や削除済みの記録は未確認。

### 公式発表との照合

[Anthropicのリリースノート](https://platform.claude.com/docs/en/release-notes/overview)に記載された提供開始日は、Claude Opus 4.5が2025-11-24、4.6が2026-02-05、4.7が04-16、4.8が05-28、Claude Fable 5が06-09、Claude Opus 5が07-24。いずれも署名の初出より前で、モデル名も一致した。公開日やツールの既定モデルから利用実績を補っていない。

## R21：ClaudeとGPTの発表年表（S05a・S05b、[Issue #27](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/27)）

2026-12-15確認。2025-12-01〜2026-12-14（両端を含む）の主な発表を抜粋。日付は各社の公式掲載日を使い、日本時間に換算しない。提供対象や機能は発表時点の各社の説明。個々のアカウントで使えた日や、講師の利用日は推定しない。

Claude（claude.ai）とChatGPTは対話サービス、Claude CodeとCodexは開発用エージェント。GPT-5.2-Codexなどはモデル名で、APIはプログラムからモデルを呼び出す手段。S05aでは製品への搭載とAPI公開、S05bでは限定提供と一般提供の違いを取り上げる。一般提供でもプランなどの条件は残る。

| 公式掲載日 | モデルと公式出典 | 発表時点の変化 |
| --- | --- | --- |
| 2025-12-11 | [GPT-5.2](https://openai.com/index/introducing-gpt-5-2/) | ChatGPTは有料プランから順次展開。APIは同日提供。 |
| 2025-12-18 | [GPT-5.2-Codex](https://openai.com/index/introducing-gpt-5-2-codex/) | ChatGPT有料ユーザー向けにCodexで提供。APIは後日と予告。 |
| 2026-02-05 | [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6) | claude.aiとAPIで提供。Claude Codeで複数エージェントの協調作業も発表。 |
| 2026-02-05 | [GPT-5.3-Codex](https://openai.com/index/introducing-gpt-5-3-codex/) | 長時間の開発作業に対応。Codexでの提供を発表。 |
| 2026-02-17 | [Claude Sonnet 4.6](https://www.anthropic.com/news/claude-sonnet-4-6) | claude.aiのFree・Proで標準モデルに採用。 |
| 2026-03-05 | [GPT-5.4](https://openai.com/index/introducing-gpt-5-4/) | ChatGPTではGPT-5.4 Thinking。CodexとAPIでも提供。 |
| 2026-04-16 | [Claude Opus 4.7](https://www.anthropic.com/news/models) | コーディングや複数段階の作業を改善。 |
| 2026-04-23 | [GPT-5.5](https://openai.com/index/introducing-gpt-5-5/) | ChatGPTとCodexで展開開始。4/24の追記でAPI提供を確認。 |
| 2026-05-28 | [Claude Opus 4.8](https://www.anthropic.com/news/models) | 長時間の作業での一貫性を改善。 |
| 2026-06-09 | [Claude Fable 5 と Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) | Fableは一般向け、Mythosは対象組織限定。両モデルとも6/12に提供停止、7/1に再開（同記事の更新欄）。 |
| 2026-06-26 | [GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/)（限定プレビュー） | 一部の利用者向けに先行公開。 |
| 2026-07-09 | [GPT-5.6](https://openai.com/index/gpt-5-6/) | Sol、Terra、Lunaの一般提供。ChatGPTでのSolの展開は[リリースノート](https://help.openai.com/en/articles/9624314-model-release-notes)にも記載。 |
| 2026-07-24 | [Claude Opus 5](https://www.anthropic.com/news/models) | 長時間動作するエージェント向けの改善。 |
| 2026-09-03 | [GPT-6 Astra](https://openai.com/index/gpt-6-astra/) | 一部組織から順次展開。[System Card](https://deploymentsafety.openai.com/gpt-6-astra)で日付を照合。 |
| 2026-09-22 | [Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5) | 非効率なコードの検出・修正を改善。[公式モデル一覧](https://www.anthropic.com/news/models)で日付を照合。 |
| 2026-11-09 | [Claude Fable 5.2 と Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2) | 出力を高速化し、追加の高速モードも提供。 |
| 2026-11-17 | [GPT-6.2 Astra と Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) | 両モデルのAPI提供を[リリースノート](https://help.openai.com/en/articles/9624314-model-release-notes)で確認。 |
| 2026-12-11 | [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) | ChatGPTとCodexで動画・音声の理解に対応。API提供も[リリースノート](https://help.openai.com/en/articles/9624314-model-release-notes)に掲載。 |

### 開発記録と日付の扱い

- R20の署名にある[Opus 4.5](https://www.anthropic.com/news/models)は年表開始前の2025-11-24に発表。4.6、4.7、4.8、5、Fable 5は期間内の発表。署名の初出と発表日は独立に扱い、Codexの開発期間中の使用モデルは発表日から推定しない（R20）。
- [brief.md](brief.md)の開発・工数・費用の集計期間は2025-12-01〜2026-09-30のまま。11月と12月の発表は開発終了後の参考情報。
- GPT-6.3 Astraは公式発表とModel Release Notesに基づき12/11を採用。申告の12/13が個別の利用可能日などを指すかは未確認。

## R22：RA8P1と評価ボードの構成（S08・[Issue #28](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/28)）

2026-12-15確認。起票時の8ページは、年表2枚の追加後は10ページに相当する。

- [ルネサスの発売発表（2025-07-01）](https://www.renesas.com/ja/about/newsroom/renesas-sets-new-mcu-performance-bar-1-ghz-ra8p1-devices-ai-acceleration)によると、RA8P1は2025年7月に発売・量産開始。評価ボードの入手日や開発開始日とは区別する。Ethos-U55はニューラルネットワークの演算をCPUから引き受ける専用回路。Cortex-M33はオプションのため、2コアの説明は今回の搭載品に限る。
- [EK-RA8P1の製品情報](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1)の搭載品 R7KA8P1KFLCAC は、Cortex-M85（最大1 GHz）とCortex-M33（最大250 MHz）、内蔵MRAM 1 MB、SRAM 2 MBを備える。周波数はメーカー仕様。実機の動作周波数や推論の高速化率の実測値は掲載しない。
- 同ページで、ボード側の外部SDRAM 64 MB、カメラ・表示用コネクタ、スピーカー出力付き音声コーデックを確認。実機の接続はR01の[セットアップ手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/setup-guide.md)とR09の写真を参照。音声出力は[元PR #201](https://github.com/grace2riku/mimamori-sense/pull/201)、コア別の実装はR14を参照。

## R23：サブエージェントの定義と実装の委任（S18a〜S18c・[Issue #30](https://github.com/grace2riku/mimamori-sense-ai-dev-workshop/issues/30)）

2026-12-15確認。R18の手順一覧を補うため、開発期間内の[2026-09-25のスキル移行時点](https://github.com/grace2riku/mimamori-sense/commit/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133)に固定して確認した。

- [Claude Code用の定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/agents)は `.claude/agents/<名前>.md`、[Codex用の定義](https://github.com/grace2riku/mimamori-sense/tree/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.codex/agents)は `.codex/agents/<名前>.toml`。両ディレクトリのファイル名と各定義の description を照合。共通の13種類をS18bに7件、S18cに6件掲載した。
- [Claude Codeのカスタムコマンド](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/commands/implement-issue.md)の§3はIssueの内容から担当を選ぶ。タイトルが R- で始まる移植を優先する。12種類を明記し、F-003-1〜4は ai-model-research に割り当てる。[ai-model-optimize の定義](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.claude/agents/ai-model-optimize.md)はあるが、§3で個別には指定していない。
- [Codexのスキル](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.agents/skills/implement-issue/SKILL.md)の§3は13種類を明記し、F-003-3a〜3dを [ai-model-optimize](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.codex/agents/ai-model-optimize.toml) に割り当てる。独立した作業を並行でき、対応する担当が利用可能なら委任する。利用不可または分割の利点がなければ親が同じ専門指示に従って実装する。
- S18aの警報音は両手順の§2.5〜5と [audio-output](https://github.com/grace2riku/mimamori-sense/blob/2cc7f14ea2b1382e53e8d74eab7fb35b34b66133/.codex/agents/audio-output.toml) を基にした説明用の例。設計承認後に実装を委任し、親がコードをたどって結果を検証し、問題を修正してから人に実機確認を依頼する。CodexでのPR作成は依頼範囲に含まれる場合に限る。
- 確認範囲は定義と手順。全種類の使用有無、起動回数、並列実行の実績は未確認。
