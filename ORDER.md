# ORDER.md — 短期計画

[長期計画 docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) ／ [GOAL](docs/GOAL.md) ／ [MILESTONES](docs/MILESTONES.md) ／ [DOT指示書](docs/DOT.md)

事業参照: none（Task Packetに事業参照の指定なし。リポ目的（README: 子ども端末の利用時間を毎日指定時刻にSlack通知）から計画）。

## 現在の計画ノード

|Plan ID|状態|到達点（GOAL_LONG_TERM.mdの段階）|Work（MILESTONES.md）|直近の成果・制約|
|---|---|---|---|---|
|PLAN-001|進行中|S1 指定時刻配信の正確性|[STS-001](docs/MILESTONES.md#work-sts-001) ready / [STS-002](docs/MILESTONES.md#work-sts-002) pending|PR-001〜007までの品質改善は着地済み。残る構造的未達はスケジュール drift（初回initialDelayのみ・周期は完了時刻基準）|
|PLAN-002|待機|S2 品質基盤の維持|—（根拠ある不足が出た時だけWork化）|29件の単体テストとcoverage-check 70% gateを運用中|
|PLAN-003|待機|S3 導入支援ドキュメント|—|ISS-002 スクリーンショット（`.audit/proposal/changes/PR-008.md`）。実機撮影は所有者依存|

## 順序と制約

1. PLAN-001（STS-001 → STS-002）。READMEの核心約束「1日1回、指定時刻に」への直結度が最も高い。
2. PLAN-002は維持任務（新規WorkはCI失敗や根拠あるカバレッジ不足が出た時のみ）。
3. PLAN-003は所有者素材提供待ち。自律側から催促・実装しない。

制約: 秘密の格納禁止・本番Slack API実呼出し禁止（mock検証）・TAS route（topic branch + PR、mergeはTAS）。
Workの受入条件は [MILESTONES.md](docs/MILESTONES.md) の各Workカードが正本。
