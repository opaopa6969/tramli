# Validating transitions with FlowDefinition when the application owns the state column

[日本語](definition-as-validator-ja.md)

## When to use this pattern

Use this pattern when a column in an application table is the source of truth for the current state and the application needs to commit business data, the state change, and an audit event in one database transaction. This keeps the state in one place and applies the application's row-level security (RLS) and locks to the transition. Use tramli's `FlowDefinition` and guards for validation, and let the application execute the transition. This setup needs no `FlowEngine`, `FlowInstance`, or `FlowStore`.

Use it for explicit operations with known destinations and guards that can make synchronous decisions without side effects. When the workflow needs the engine to execute automatic chains, branches, or subflows, see the [async integration guide](../async-integration.md).

## Minimal Rust and PostgreSQL example

`FlowDefinition::transitions_from` lists the edges leaving a state. Check the destination, transition type, and operation, and reject the request if no edge matches. The example assumes a guarded `External` edge for approval with no processor or timeout. No other operation shares its source and destination. If operations share that pair, match the operation's explicit trigger using `TransitionGuard::external_trigger` and reject zero or multiple matches.

The following is Rust pseudocode. The application supplies the state type, column conversions, error type, and `begin_rls`, which sets up the authenticated actor's RLS context for the transaction. The same transaction reads the row, updates it, and inserts the audit event. The approval guard uses `ApprovalFacts` to make its decision and returns no data needed by later steps. If the guard reads facts from other rows, choose locks or an isolation level that keeps those facts consistent through commit.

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

An unknown column value, invalid edge, or failed guard leaves the state and audit table untouched. If the audit insert fails, dropping the uncommitted sqlx transaction rolls back the update.

## What the application owns

- Apply the same transition rules to every path that writes the state. If some paths write SQL directly, restrict those paths or enforce the rules at the database boundary. Test that column values and all write paths conform to the declaration.
- Keep using `build()` to check the definition's structure and declared data dependencies. Supply the actual inputs in a `FlowContext` before evaluating the guard. If later steps use data returned by an accepting guard, the application passes that data along.
- A direct guard call only evaluates that guard. The engine's event routing, guard failure counts and retry limits, expiry, timeouts and completion, processors, state entry and exit actions, automatic chains, branch and subflow execution, error routing and context restoration, and execution logging do not run. Implement the behavior the application needs explicitly.

## Current location and related requests

The current location on the application map comes from interpreting the column value read by the application as a state in the corresponding map version. Available operations also depend on the viewer's role and prerequisite data. See the plan to generate a current-location function skeleton and a conformance test for the column-to-state mapping. [tramli-appspec#767](https://github.com/opaopa6969/tramli-appspec/issues/767)

**Defer an async `FlowStore`.** Rust's `FlowStore::get` returns a borrowed `FlowInstance` synchronously, and the synchronous engine uses that instance. Making the store asynchronous alone would leave both business-row state ownership and participation in an existing application transaction unresolved. Revisit transaction boundaries and ownership when a concrete use case needs both engine execution and asynchronous instance persistence. For persistence of engine-managed instances, see the [custom FlowStore guide](custom-flowstore.md) and [FlowStore schema](flowstore-schema.md).

For the request to generate Rust `FlowDefinition` from tramli-appspec, see [tramli-appspec#723](https://github.com/opaopa6969/tramli-appspec/issues/723).
