# ScreenTime Slack Reporter — 長期方針の見直し

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-27（Asia/Tokyo）。基準: screen-time-slack-reporter-android @ commit 1e8dcfde060e602b3470443d46c2ddabae9c5f4b。
文書の役割: 本文件が全体計画（長期計画）の正本。短期計画は [ORDER.md](../ORDER.md)、実行Workは [MILESTONES.md](MILESTONES.md)、現在の一手は [GOAL.md](GOAL.md)、専任ワーカー指示書は [DOT.md](DOT.md)。

## 目的と変更してはいけない条件

- 目的: 子ども端末の「1日の利用時間」と「アプリ別利用時間」を、保護者が指定した時刻に毎日1回Slackへ自動通知するAndroidアプリを確実に届ける（README.md:1-3）。
- 最終的な成果と判定範囲: 設定した送信時刻に日次レポートがSlackへ届くこと。判定範囲は本リポのアプリ実装（`app/`）とCI（`.github/workflows/`）。実機端末・Slack工作区は保護者の環境であり、実機確認は所有者の協力が必要。
- 保護制約・資源・権限: Webhook URL等の秘密をリポへ格納しない（README 注意事項）。使用状況データはSlack通知以外で端末外へ送らない。default branchへの直接push・履歴書き換え禁止。通常開発はTAS route（topic branch + PR、mergeはTAS）。
- 他担当/外部システムとの責務境界: Slack API・Android OS（UsageStatsManager・WorkManager・通知権限）は外部依存。スクリーンショット撮影は所有者の実機が必要。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-001|none（Task Packetに事業参照の指定なし。リポ目的から計画）|none|none|OI-20261227-522（dot-milestone-loop適用）|`app/src/main/java/jp/co/screentime/slackreporter/workers/`、`app/src/test/java/jp/co/screentime/slackreporter/workers/`|指定時刻配信の正確性（[MILESTONES.md](MILESTONES.md) M1）|
|PLAN-002|none（同上）|none|none|同上|`app/src/test/`、`.github/workflows/coverage-check.yml`|品質基盤の維持（CI 70% line coverage gate）|
|PLAN-003|none（同上）|none|none|同上|`README.md`|初回利用者の導入支援（ISS-002 スクリーンショット）|

IDはTask Packetまたは許可された事業正本の値だけを記す。今回の任務では事業参照が提供されていないため `none` と理由を記録し、リポの既存目的（README）に接続する。
Plan IDはリポ内で一意に発行し、文言・commit・再試行で変更しない。この表のID列が計画キー（`repository ID + Plan ID`）。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: 所有者による目的・制約変更、PLAN-001 Workの受入完了または失敗、計画スコープ内の新証拠が前提を崩す場合、共通契約変更、リンク欠落・重複の検出。計画キーと受入証拠が有効でスコープ内に差分がなければ全体を再分析しない。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|利用時間の取得|`app/src/main/java/jp/co/screentime/slackreporter/data/usage/UsageStatsDataSource.kt`|実装済み・受入済み（単体テストあり）|`app/src/test/java/.../data/usage/UsageStatsDataSourceTest.kt`、2026-12-27観測|実機での長期運転観測は所有者環境|
|Slack送信|`data/slack/SlackWebhookClient.kt`、`SlackMessageBuilder.kt`、`SlackWebhookValidator.kt`|実装済み・受入済み（単体テストあり、mockで検証）|各Test.kt、2026-12-27観測|実Webhook呼出しは所有者環境（本番API実呼出し禁止）|
|設定の永続化|`data/settings/PreferencesDataStore.kt`、`EncryptedPreferences.kt`|実装済み（DataStoreは受入済み、EncryptedPreferencesは単体テストなし）|`PreferencesDataStoreTest.kt`、2026-12-27観測|特になし（暗号化はOS標準機能の委譲）|
|定時実行のスケジュール|`workers/WorkScheduler.kt`|実装済み・受入済み（初回delay計算のテストあり）|`WorkSchedulerTest.kt`、2026-12-27観測|24時間周期のPeriodicWorkは実行完了時刻基準で日ごとにずれ、また既存の`.audit/proposal/changes/PR-001..007`対応後も時刻再指定が即時反映されない場合がある。指定時刻配信の核心的な未達|
|失敗時のリトライと通知|`workers/DailySlackReportWorker.kt`、`platform/NotificationHelper.kt`|実装済み・受入済み（Worker単体テスト、API 33+ runtime権限は PR-007）|commit 9d619e3、2026-12-27観測|特になし|
|品質ゲート|`.github/workflows/`（android-ci、coverage-check 70% gate 他）|運転確認済み（PR単位で稼働）|ワークフロー定義、2026-12-27観測|CI実行結果の直近確認は実行時に必要|
|ドキュメント|`README.md`、`CHANGELOG.md`|整備済み（CHANGELOGは PR-005）|commit履歴、2026-12-27観測|ISS-002 スクリーンショット未掲載（実機撮影は所有者依存、`.audit/proposal/changes/PR-008.md`）|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|`.audit/proposal/roadmap.md` の順序（PR-001 セキュリティ→PR-002 通知→ドキュメント）|PR-001〜PR-007 は実装・merge済み（commit 9d619e3ほか、PR-003 IoDispatcher・PR-004 UiStateテスト・PR-005 CHANGELOG・PR-006 例外処理テスト・PR-007 通知権限）|終了（完了として記録）|提案簿のStatus欄が古いまま残っているが実装は着地済み。影響先: ORDER.md|
|テストカバレッジ0%を最優先（GAP-001/003）|29件の単体テストファイルが存在し、coverage gate 70%を運用中|後回し（PLAN-002で維持のみ）|GAP-001/002は `.audit/analysis/gap.yml` でRESOLVED済み。新規の網羅拡大は根拠ある不足が出た時のみ|
|ドキュメント整備を第3位（roadmap.md）|ISS-002（スクリーンショット）のみ残存|後回し（PLAN-003）|実機撮影が必要で所有者協力依存。自律実行可能な作業ではない|
|（新規）指定時刻配信の正確性を明示的に計画していなかった|WorkSchedulerは初回initialDelayのみで周期は完了時刻基準。指定時刻から日々ずれる構造的リスクが実装証拠から確認できる|変更（PLAN-001を最優先に新設）|READMEの核心約束「1日1回、指定時刻に」への直結。影響先: MILESTONES.md M1、GOAL.md|

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|S1 指定時刻配信の正確性（PLAN-001）|設定した時刻に日次レポートが毎日届く（ずれない）|スケジュール再計算の単体テスト成功・全テスト成功（STS-001）、実機での定期受信確認（STS-002）|WorkSchedulerの周期方式（STS-001）、実機は所有者環境（STS-002）|STS-001受入後、STS-002は所有者実機確認で判定|
|S2 品質基盤の維持（PLAN-002）|変更があっても品質が保たれる |CI（coverage-check 70% gate 他）のgreen|特になし。根拠ある不足が出た時だけWork化|PLAN-001の受入、または新証拠|
|S3 導入支援ドキュメント（PLAN-003）|初回利用者が導入前に画面を把握できる|READMEへのスクリーンショット掲載|実機撮影が所有者依存|所有者からの素材提供|

現在の実行波は [MILESTONES.md](MILESTONES.md)（M1）に約30分単位で定義する。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。
目的・保護条件以外の計画を変えるときは理由、影響する依存、再検証範囲を残す。

<!-- END: GENERATED -->
