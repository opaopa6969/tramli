# DB 列を状態の正本にし、FlowDefinition で遷移を検証する

[English](definition-as-validator.md)

## 採用する条件

業務テーブルの列が現在の状態の正本で、業務データの更新・状態の遷移・監査イベントをアプリの同じ DB トランザクションで確定したい場合に推奨します。状態を持つ場所が一つになり、アプリの行レベルセキュリティ（RLS）とロックを遷移にも適用できます。tramli は `FlowDefinition` とガードの評価に使い、アプリが遷移を実行します。この構成では `FlowEngine`、`FlowInstance`、`FlowStore` は不要です。

対象は、呼び出す操作と行き先が明示され、ガードを副作用のない同期判定として評価できる遷移です。自動遷移の連鎖、分岐、サブフローなどの実行が必要なら、[非同期 I/O の統合ガイド](../async-integration.md)のエンジンを使う構成を選びます。

## Rust と PostgreSQL の最小例

`FlowDefinition::transitions_from` は指定した起点の遷移を列挙します。行き先・遷移種別・操作との対応を確認し、対応する辺がなければ拒否します。この例の定義には承認操作に対応するガード付きの `External` 辺があり、プロセッサーとタイムアウトは設定していません。同じ起点と終点の組を複数の操作で共有する場合は、`TransitionGuard::external_trigger` で明示された操作のトリガーも照合し、候補が 1 件に決まらなければ拒否します。

次は Rust の疑似コードです。状態型・列値の変換・エラー型・`begin_rls` はアプリで定義します。認証済みの利用者の権限を `begin_rls` でトランザクションに設定し、同じトランザクションで行取得から監査イベントの挿入まで行います。承認ガードは `ApprovalFacts` を受け取って判定するだけで、後続の処理にデータを渡さない前提です。ガードが別の行の値に依存する場合は、判定に使った値もコミットまで整合するようロックや分離レベルを選びます。

```rust
use tramli::{FlowContext, FlowDefinition, GuardOutput, TransitionType};

async fn approve(
    pool: &sqlx::PgPool,
    definition: &FlowDefinition<ReviewState>,
    actor: &Actor,
    review_id: i64,
) -> Result<(), AppError> {
    let mut tx = begin_rls(pool, actor).await?;
    let (status, submitted_by): (String, i64) = sqlx::query_as(
        "SELECT status, submitted_by FROM reviews WHERE id = $1 FOR UPDATE",
    )
    .bind(review_id)
    .fetch_one(&mut *tx)
    .await?;

    let from = ReviewState::from_column(&status)?;
    let to = ReviewState::Approved;
    let outgoing = definition.transitions_from(from);
    let mut candidates = outgoing.into_iter().filter(|edge| {
        edge.transition_type == TransitionType::External && edge.to == to
    });
    let edge = candidates.next().ok_or(AppError::InvalidTransition)?;
    if candidates.next().is_some() {
        return Err(AppError::AmbiguousTransition);
    }

    let guard = edge.guard.as_ref().ok_or(AppError::MissingGuard)?;
    let mut ctx = FlowContext::new(review_id.to_string());
    ctx.put(ApprovalFacts { actor_id: actor.id, submitted_by });
    if !guard.requires().iter().all(|id| ctx.has_type_id(id)) {
        return Err(AppError::MissingGuardInput);
    }
    match guard.validate(&ctx) {
        GuardOutput::Accepted { .. } => {}
        GuardOutput::Rejected { reason } => return Err(AppError::Rejected(reason)),
        GuardOutput::Expired => return Err(AppError::Expired),
    }

    let updated = sqlx::query(
        "UPDATE reviews SET status = $1, approved_by = $2 WHERE id = $3",
    )
    .bind(to.as_column())
    .bind(actor.id)
    .bind(review_id)
    .execute(&mut *tx)
    .await?;
    if updated.rows_affected() != 1 {
        return Err(AppError::UpdateFailed);
    }

    sqlx::query(
        "INSERT INTO review_audit (review_id, actor_id, from_state, to_state)
         VALUES ($1, $2, $3, $4)",
    )
    .bind(review_id)
    .bind(actor.id)
    .bind(from.as_column())
    .bind(to.as_column())
    .execute(&mut *tx)
    .await?;
    tx.commit().await?;
    Ok(())
}
```

列値の変換、遷移の選択、ガードの判定のいずれかに失敗したら、状態と監査イベントを変更せず終了します。監査イベントの挿入に失敗した場合も、`sqlx` の未コミットのトランザクションが破棄され、更新がロールバックされます。

## アプリが引き受ける責務

- 状態を書き換えるすべての経路で、同じ遷移規則を適用します。直接 SQL を実行する処理があれば、書き込み経路を制限するか、DB 側でも規則を守らせます。列値・宣言・書き込み経路の一致はアプリのテストで確かめます。
- `build()` による定義の構造とデータ依存の検証は利用できます。実行時の入力はアプリで揃え、`FlowContext` に詰めてからガードを評価します。ガードの受理時に返るデータを後続処理で使う設計なら、その受け渡しもアプリが担います。
- ガードの直接呼び出しで行われるのは、そのガードの判定です。エンジンのイベント振り分け、ガード失敗の計数と再試行上限、期限・タイムアウト・完了の処理、プロセッサー、状態の入出時の処理、自動遷移・分岐・サブフロー、エラー経路とコンテキスト復元、実行ログの記録は走りません。必要なものはアプリの処理として明示します。

## 現在地と関連する要望

アプリケーション・マップ上の現在地は、アプリが読み出した列値を、対象の地図の版に対応する状態に読み替えたものです。使える操作は、現在の状態に加えて閲覧者の役割や前提データに基づきます。現在地を返す関数の骨組みと列値の読み替えの一致テストを生成する計画は [tramli-appspec#767](https://github.com/opaopa6969/tramli-appspec/issues/767) を参照してください。

**async の `FlowStore` は保留します。** Rust の `FlowStore::get` は同期で `FlowInstance` への参照を返し、同期エンジンがそのインスタンスを使います。ストアを非同期にするだけでは、業務行を状態の正本にする構成や、アプリの既存トランザクションへの参加は実現しません。エンジンによる実行とインスタンスの非同期永続化を両方必要とする具体例が出た時点で、トランザクション境界と所有権を含めて再検討します。エンジンで管理するインスタンスの永続化は [カスタム FlowStore](custom-flowstore.md) と [FlowStore のスキーマ](flowstore-schema.md) を参照してください。

tramli-appspec から Rust の `FlowDefinition` を生成する要望は [tramli-appspec#723](https://github.com/opaopa6969/tramli-appspec/issues/723) を参照してください。
