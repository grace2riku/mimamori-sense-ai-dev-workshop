# 対象プロジェクトの調査メモ

初回確認日: 2026-12-06／出典・参照版の再確認: 2026-12-12

## 講師から共有された情報

- 家庭用見守り端末「MimamoriSense」を個人開発した。
- Renesas社製評価ボードを使用し、プログラミングコンテストに応募した。
- 開発にClaude CodeとCodexを使用した。

## READMEから確認した概要

出典: [MimamoriSense README](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/README.md)

取得したREADMEのblob SHA: `7afa33227a1da3048ed21fd836ea5a6b4fc82a48`

- コンテスト名: TRONプログラミングコンテスト2026。
- 評価ボード: Renesas EK-RA8P1。
- カメラ画像からAIで人物を検出し、検出枠の形状と連続した判定結果から転倒状態を判定する。
- LCDへの表示、転倒状態に連動する警報、タッチ操作による日付・時刻設定を備える。
- CPU0ではμT-Kernel 3.0 BSP2を使用する。
- AIによる人物検出と、検出結果に基づく転倒判定は別の処理である。

READMEに記載された最終提出タグは `tron-programming-contest-2026`、コミットは `c9922cf20d52afd16b2b3a1357d0d0a81f321994`。2026-12-12にGitHubのタグ参照と実装を照合し、CPU0でμT-Kernelによる表示・AI推論等、CPU1でFreeRTOSによるLED点滅を確認した（Issue #11、[research.md R14](research.md#r14os移植と別コア配置の振り返りq12issue-11)）。

## 2026-12-12に照合した資料

- [セットアップ手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/setup-guide.md)
- [操作マニュアル](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/operation-manual.md)
- [動作評価手順書](https://github.com/grace2riku/mimamori-sense/blob/2ed736657c396a204c8e81cbb5e3ada080f51ac1/doc/submission/evaluation-guide.md)

READMEを含む4文書は参照コミット `2ed736657c396a204c8e81cbb5e3ada080f51ac1` で再確認。採用した説明との対応と確認範囲は[research.md R15](research.md#r15出典参照版と素材の公開範囲issue-13)を参照。文書確認と、手順の実機再現・試験実施を区別する。開発時の会話そのものは未確認。

## 現時点では未確認の情報

上記は2026-12-06の初期調査です。2026-12-07に講師から開発期間・分担・試行錯誤が共有されました。最新の確認結果は[research.md](research.md)、記録時間は[effort.md](effort.md)、未確定事項は[open-questions.md](open-questions.md)を参照してください。

実際の依頼文の全文、効果の数値、コンテストの審査結果などは未確認。リポジトリの完成状態だけからAIの貢献や開発過程を推定しない。
