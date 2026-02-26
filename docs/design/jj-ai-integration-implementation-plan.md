# jj AIセッション/チェックポイント統合 実装計画

## 概要
`~/Downloads/jj_ai_entire_integration_design_spec_0.9.1.md` をベースに、jj本体へ AI セッション/チェックポイント統合を段階導入する実装計画を定義する。

この計画では以下を確定事項として採用する。

- `session_id` は **ULID** を採用する。
- `events.jsonl.zst` 圧縮は初期実装で必須にせず、**M6で導入**する。

## 目的
- AIセッションと `commit_id/change_id/op_id` の確実な紐付け
- `jj ai checkpoint` を中心にした安全な巻き戻し/再開
- 必要時のみ Entire v1 互換で export/push 可能にする

## 非目的
- モデルAPI呼び出しや課金管理
- Entire CLI の完全互換移植
- 初期段階での高度な暗号化鍵管理

## 実装方針（決定）

### 1. ID設計
- `session_id`: ULID（26文字、時系列ソート可能）
- `checkpoint_id`: 12 hex（48bit、blake3先頭6byte）
- 衝突時は salt 再生成で最大3回再試行

### 2. 圧縮導入タイミング
- M1-M5: `events.jsonl`（平文JSONL）を一次形式にする
- M6: `events.jsonl.zst` を追加し、doctor/cleanで互換運用

理由:
- 先に機能安定（セッション/復元/export）を完了させる
- 圧縮は性能改善だが、復旧性や基本UXに比べて優先度が低い

### 3. `jj commit` 以外への連動方針（具体）
本件は「どのコマンドで COMMITTED checkpoint を自動生成するか」の範囲定義である。

#### 3.1 対象コマンドと意味
- `jj commit`: 変更を確定し新しい空changeへ進む。仕様上「確定点」が明確。
- `jj describe`: 既存コミットの説明文のみ変更する操作。内容確定の境界とは限らない。
- `jj squash`: 複数変更を統合する履歴編集。構造変化が大きく checkpoint の意味付けが難しい。
- `jj split`: 変更を分割する履歴編集。checkpoint と 1:1 に対応しない。

#### 3.2 採用する段階導入
- **M3で自動連動するのは `jj commit` のみ**。
- `describe/squash/split` は M3 時点では自動COMMITTED化しない。
- ただし M3 時点で次を実装し、後続拡張を可能にする。
  - 共通関数 `record_committed_checkpoint(trigger, commit_id, note)` を用意
  - trigger enum に `COMMIT` 以外の拡張余地を残す

#### 3.3 なぜこの順番か
- `jj commit` は「確定マイルストーン」と意味が一致するため誤記録リスクが低い。
- `describe/squash/split` まで同時対応すると、以下の複雑性が急増する。
  - 既存 checkpoint の commit_id 差し替え整合
  - trailer 重複/欠落の扱い
  - rewrite 後の参照再マッピング
- まず `commit` のみで確実に動かし、その後に rewrite 系コマンドへ安全に拡張する。

#### 3.4 拡張計画（M5以降）
- M5: `describe` 連動の検証（説明変更のみで checkpoint 追加すべきかを評価）
- M6以降: `squash/split` を opt-in 設定で試験導入
  - 例: `ai.checkpoint.on_rewrite = false`（既定）
  - 有効時は trigger を `REWRITE` として記録

## マイルストーン

## M0: 仕様固定と基盤準備（2-3日）
- `ai.*` 設定キーを config schema へ追加
- `cli/src/commands/mod.rs` に `ai` サブコマンド骨組み追加
- `lib/src/lib.rs` へ `pub mod ai;` 追加
- エラーコード/JSON出力方針をCLI共通に合わせる

DoD:
- `jj ai --help` が表示される
- config に `ai.enabled` などが追加される

## M1: ローカルセッション管理（1.5週）
対象: `enable/start/event/checkpoint/status/end`

- AiStore v1 実装（`.jj/repo/ai/v1/`）
- `sessions/<id>/manifest.json`
- `sessions/<id>/events.jsonl`
- `sessions/<id>/checkpoints/<id>.json`
- `indexes/active_session_by_workspace.json`
- 排他ロック（`LOCK`）と atomic write

DoD:
- セッション開始→イベント投入→checkpoint→終了がローカル永続化される
- `jj ai status` で active と checkpoint 数が確認できる

## M2: ローカル復元・説明（1週）
対象: `rewind/resume/explain`

- `rewind --to <checkpoint>`（既定: working copyのみ）
- `rewind --restore-view [--yes]`（要確認）
- `resume`（親セッションを辿って新規セッション開始）
- `explain`（一覧/個別/フルログ）

DoD:
- 指定 checkpoint に戻せる
- explain で checkpoint とイベント履歴を参照できる

## M3: commit連動（0.5-1週）
対象: `jj commit` のみ自動連動

- `Entire-Checkpoint: <id>` trailer 付与
- `COMMITTED` checkpoint 生成
- trailer 付与後に `final_commit_id` を再取得して記録
- 連動共通関数を追加し、将来の rewrite 連動に備える

DoD:
- `jj commit` 実行時に trailer が付く
- 同一IDの COMMITTED checkpoint が保存される

## M4: Entire export + push（1-1.5週）
対象: `export/push`

- `entire/checkpoints/v1` 互換ツリー生成
- shard 構造、`metadata.json`、`content_hash.txt`、`0/full.jsonl` 等を出力
- `exported_checkpoint_ids.table` を一次情報源として冪等化
- `jj ai push` で code bookmark + export bookmark を同時push

DoD:
- export結果が期待構造で生成される
- remote へ push 可能

## M5: attribution/token精緻化（0.5-1週）
- pre-agent / agent-response 境界の集計改善
- token_usage 取り込み改善
- `describe` 連動の設計検証（有効化は未定）

DoD:
- attribution/token の記録精度が安定
- rewrite連動の仕様案が確定

## M6: 運用耐性（1週）
対象: `doctor/clean/reset` + 圧縮導入

- 不整合検知と修復提案
- index 再構築
- 壊れた events 末尾の切り捨て復旧
- `events.jsonl.zst` 対応（読み書き・移行）

DoD:
- 代表的不整合ケースを自動検知できる
- doctor/clean/reset の統合テストが通る

## 変更対象（想定）
- `lib/src/ai/*`（新規）
- `cli/src/commands/ai/*`（新規）
- `cli/src/commands/mod.rs`
- `cli/src/config-schema.json`
- `lib/src/config/misc.toml`
- `cli/src/commands/commit.rs`（M3）

## テスト計画

### ユニット（lib）
- ULID生成と checkpoint_id 形式
- manifest/checkpoint/events 読み書き
- lock / atomic write / crash後復旧
- export 生成スナップショット

### 統合（cli）
- `start -> event -> checkpoint -> rewind`
- `commit` trailer + COMMITTED checkpoint
- export tree 構造
- push 引数の妥当性

### 耐久
- 同一workspace並行操作
- events巨大化
- export中断後の再実行

## リスクと対策
- rewrite系コマンド連動時の整合崩れ
  - 対策: M3でcommitのみに限定し、共通関数を先に抽象化
- ログ肥大
  - 対策: M6でzstd+rotation
- restore-viewの誤用
  - 対策: `--yes` 明示必須 + 影響範囲表示

## 受け入れ基準
- M1-M4で設計書の中核ユースケース（U1/U2/U4）を満たす
- M6で不整合復旧と運用性を満たす
- 既存jjワークフローへの非侵襲（`ai.enabled=false` で挙動不変）
