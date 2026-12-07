# 講座の根拠・調査メモ

確認日: 2026-12-07。公開一次資料とGitHub履歴を参照。講師の経験と記録上の事実を分ける。
★の状態は[open-questions.md](open-questions.md)を参照。

## R01：作品・コンテスト・ハードウェア

- [TRONプログラミングコンテスト2026応募案内](https://www.tron.org/ja/programming_contest-2026/apply/): テーマ「TRON×AI」、RTOSアプリケーションの学生・一般部門を確認。講師が一般部門に応募したことは講師申告
- [EK-RA8P1製品ページ](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1): Cortex-M85/M33、カメラ・表示・音声などの周辺機能、FSP/e2 studioを使う開発環境を確認。Design Packageにはログインしてダウンロードする表示あり
- [RA8P1製品ページ](https://www.renesas.com/en/products/ra8p1): Ethos-U55 NPU搭載を確認
- [対象README](https://github.com/grace2riku/mimamori-sense/blob/main/README.md): 最終実装はAIによる人物検出と、検出枠・連続フレームによる転倒判定を分けている。取得時のblob SHAは`7afa33227a1da3048ed21fd836ea5a6b4fc82a48`
- [セットアップ手順書](https://github.com/grace2riku/mimamori-sense/blob/main/doc/submission/setup-guide.md): CPU0/CPU1・e2 studio内のプロジェクト名と提出版の構成を確認
- [操作マニュアル](https://github.com/grace2riku/mimamori-sense/blob/main/doc/submission/operation-manual.md)、[動作評価手順書](https://github.com/grace2riku/mimamori-sense/blob/main/doc/submission/evaluation-guide.md): 既存READMEからの参照先。講座の写真・実演例を選ぶ段階で詳しく照合する

公式ページのキット構成には拡張ボードの種類で記載が揺れる箇所があるため、講座の実機構成は対象プロジェクトの手順書・写真を優先する。マニュアルのページ数は未確認。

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

## R03：設計の根本対策（Q05）

- [コミット 6d763f3](https://github.com/grace2riku/mimamori-sense/commit/6d763f303ce7c68ec523d29f897d631c4d5d4c3a): 2026-08-25 20:48 JST。「PR #205 のふりかえりに基づく設計合意ゲートを導入」
- [マージコミット 1722e2d](https://github.com/grace2riku/mimamori-sense/commit/1722e2d787e264687a82e516ca411b7be0a9aa8b): 同日、PR #207としてマージした記録

差分で確認した変更:

1. 実装Issueのテンプレートに、呼び出し元、同時呼び出し、許容待ち時間、下位APIの所要時間、失敗の返し方、実行コンテキストを追加
2. Claude用のIssue実装手順に、コードを書く前に設計メモを作り、人の確認を受ける工程を追加
3. 要求されていない汎用性を作らないこと、デバイス操作の所有者など、設計上のルールを追加

講座では「誰が呼ぶか」「どれだけ待てるか」「失敗時どうするか」に絞って説明する。
コミット本文にはレビュー往復回数・破棄行数もあるが、今回の調査ではPRの全履歴を再集計していない。本文の数値を独立検証済みの測定値として掲載しない。対策後の改善率も未確認。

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

## R05：白画面と電源の説明（Q10）

- [#221](https://github.com/grace2riku/mimamori-sense/issues/221): 当時のハードウェア側切り分けの記録
- [#230](https://github.com/grace2riku/mimamori-sense/issues/230): 過去の給電不足という結論を再評価。異なるビルド・条件を混ぜないことが重要
- [#232](https://github.com/grace2riku/mimamori-sense/issues/232): 起動時の200ms暫定待ちと後続調査。RTC保持など条件を変えた場合の再発を記載。根本原因の特定済みとはしていない

これらは調査時点ごとの仮説・観測が混在する記録。早い時期の断定を最終結論として引用しない。
講師の「電源ICをAIに説明してもらった」という経験は紹介できるが、「電源ICが原因で解決した」とは言えない。
型番、説明の具体例、物理測定の有無、現在の解決状況は要確認。

## R06：設定案内で驚いた具体例の候補（Q13）

- [18883bd](https://github.com/grace2riku/mimamori-sense/commit/18883bda34d2dfd37c89fea3e4ba133253156795): 2026-08-22、Issue #45の音声コーデック用FSPモジュール追加
- コミット本文に、回路図のI2Cアドレス、ユーザーズマニュアルのピン割当・ジャンパー設定を参照した記録がある
- 講師が実際に驚いた会話と同じ事例かは未確認。全案内が正しかったという裏付けにはしない

## R07：費用・期間・記録時間

- 期間2025年12月〜2026年9月末、Colab約8,400円は講師申告・概算
- Claude Code/Codexの支払額は未確認。請求情報を推測で補わない
- WakaTimeの集計条件と結果は[effort.md](effort.md)に保存。メール原文・個別メールURLは公開資料へ転載しない

## 講師談として扱うもの

応募動機、コーディングしなかったという実感、未実現機能、GUIを人が操作する判断、NT-Shellの確認手順、OS移植の反省、起動画面の一発採用、驚いたこと。
これらをGitHubから独立に立証した事実や、一般的な製品性能として表現しない。

## R08：「コーディングしなかった」の範囲（Q11）

2026-12-07の講師回答で、次のいずれも行っていないと確認した。

- アプリコードの手書き・直接修正
- 設定ファイル・スクリプトの直接編集
- 生成コードの直接修正

「コーディングしませんでした」はこの範囲の講師談として掲載する。
人が担当したGUI設定・コード生成・実機操作・判断とは区別する。
手書きの有無は講師回答に基づき、コミットやWakaTimeから独立に立証した事実とはしない。
