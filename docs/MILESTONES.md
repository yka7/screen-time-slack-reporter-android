# ScreenTime Slack Reporter — マイルストーンと小作業

<!-- BEGIN: GENERATED -->

計画基準: 2026-12-27（Asia/Tokyo）/ commit 1e8dcfde060e602b3470443d46c2ddabae9c5f4b。
長期方針: [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。短期計画: [ORDER.md](../ORDER.md)。現在の一手: [GOAL.md](GOAL.md)。専任ワーカー指示書: [DOT.md](DOT.md)。
状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## 構造と実行する範囲

MVVM + Repository（domain/data/presentation/workers）。本リポが所有するのは `app/` の実装とテスト、`.github/workflows/` のCI。WorkManager・UsageStatsManager・Slack APIは外部依存（mockで検証）。実機での受信確認は所有者環境。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|PLAN-001|[GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) 指定時刻配信の正確性（S1）|STS-001, STS-002|

canonical planが適用されるWorkカードの `Plan Ref` はこの表のPlan IDを一つだけ指す。事業参照は提供されていないためORDER側に `none` と理由を記録し、ここでは計画ノードへの参照だけを保持する。

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|M1|設定した時刻に日次Slackレポートが毎日ずれずに届く|STS-001, STS-002|STS-001の受入（テスト証拠）+ STS-002の実機確認|STS-001約30分+STS-002は実機待ち|

依存: STS-001 → STS-002（実機確認はスケジュール修正の着地後）。
独立して進められる作業: なし（現行波はM1のみ）。
2枠×約30分は標準枠の単純和。実機確認・追加修正・実走超過は別。

## 作業カード

### Work STS-001
Status: ready
Task: WorkSchedulerの日次スケジュールが初回initialDelayのみで周期は完了時刻基準となり指定時刻から日々ずれる問題を、実行完了時に翌日の設定時刻へ遅延を再計算して自己再スケジュールする方式へ修正する
Acceptance: 実行完了時点から翌日設定時刻への遅延再計算を検証する単体テストを追加し ./gradlew testDebugUnitTest が全件成功すること。既存WorkSchedulerTestを含む全テストがgreenであること

### Work STS-001 補足

- **主旨**: READMEの核心約束「1日1回、指定時刻にSlackへ通知」が現在の周期方式では日ごとに遅れ、権限・ネットワーク待ちでさらに累積する。計画ノード PLAN-001（S1）の技術的未達を最初に潰す。
- **Plan Ref**: PLAN-001
- **ゴール・成果物**: `workers/WorkScheduler.kt`（および必要なら `DailySlackReportWorker.kt`）のスケジュール再計算と、それを検証する単体テスト。
- **入力・対象**: `app/src/main/java/jp/co/screentime/slackreporter/workers/WorkScheduler.kt`、`app/src/test/java/jp/co/screentime/slackreporter/workers/WorkSchedulerTest.kt`。実装方式（自己再スケジュールするOneTimeWork連鎖、または周期再計算）は実行時に既存コードとAndroidX WorkManagerの契約から選ぶ。
- **作業**: 遅延再計算ロジックの切り出し・再適用、単体テスト追加（日跨ぎ・同時刻・過去時刻の既存境界ケースを維持）、既存テストの回帰確認。
- **必要検証・証拠**: `./gradlew testDebugUnitTest` の成功ログ。カバレッジゲート（70%）はCIで確認。
- **依存・着手条件**: なし（独立して着手可能）。
- **担当・変更範囲**: 本リポのworkers層とテスト。実機・Slack実環境は対象外。
- **待ち・失敗・再開**: テスト失敗時は原因を記録して修正。WorkManager仕様上不可能な場合は証拠とともにPLAN-001を再評価。
- **条件付き不要の判定**: 指定時刻からのずれがWorkManager仕様で許容範囲であると実測・文献で示された場合は不要と判定できる（その根拠を記録する）。

### Work STS-002
Status: pending
Task: STS-001着地後、所有者の実機端末で日次レポートが指定時刻に複数日連続で届くことを確認する
Acceptance: 所有者による実機での受信確認結果（日付・時刻）を記録すること。確認できない場合は観測結果と残る障害を記録してwaitingとすること

### Work STS-002 補足

- **主旨**: S1の最終判定は実運転での届いていること。実装テストだけでは利用者の成果を確認できない。
- **Plan Ref**: PLAN-001
- **依存・着手条件**: STS-001の受入完了と所有者の実機協力。自律実行では着手しない。

## 完了と再計画

- 1WPは1振る舞い・1課題・1境界。設計が成果のWPを除き、設計だけで実装をdoneにしない。
- pending/ready/in_progress/waiting/done/not_neededを区別する。doneにはACと必要な配達ゲートが要る。
- 条件付き前段がnot_neededの場合: STS-001がnot_neededならPLAN-001の前提をGOAL_LONG_TERM.mdで再評価し、STS-002はその結果に従う（自動完了にも自動永久待機にもしない）。
- 実行時刻・commit/hash・PR・run等は実行元から取得する。欠測を0で埋めない。
- runtime進捗とraw証拠は実行runの報告経路に置く（本リポに台帳を作らない）。
- 現在の実行波の終了条件: M1（STS-001受入+STS-002判定記録）の着地。次の波はGOAL_LONG_TERM.mdのS2/S3から根拠ある作業のみ。

<!-- END: GENERATED -->
