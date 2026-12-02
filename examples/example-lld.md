# Duplicate-safe inventory adjustment: Low-Level Design (fictional)
Illustrative only; not a validated production design. All names, paths and values are invented for the example.

**HLD:** `docs/inventory-dedup/hld.md` §3 · **PRD:** `docs/inventory-dedup/prd.md` · **Scope:** the inventory event consumer only; the producer is unchanged.

## Context and Scope
The HLD (§3.1) decides that the existing consumer becomes duplicate-safe by recording processed event IDs in the existing relational database, in the same transaction as the adjustment. This LLD designs that change.

Today the consumer `InventoryEventConsumer` `[FACT]` (`src/consumer/inventory_event_consumer.py`) validates each event with `InventoryRules.validate` `[FACT]` and applies it with `AdjustmentRepository.apply` `[FACT]`. A redelivered event is applied again, which is the defect.

Out of scope: producer changes, the event schema, and replays older than the retention window below.

## Requirements and Constraints
- FR-01: a valid event is applied once, however often it is delivered.
- FR-02: existing validation rules are unchanged.
- FR-03: a failed transaction leaves neither a partial adjustment nor a marker.
- NFR-01: added consumer latency at p99 stays under 20 ms (PRD §4).
- Constraint (HLD §3.1): use the existing database; no new data store.
- Confirmed assumption: every event carries a stable `event_id` (confirmed by the author; the producer contract `schemas/inventory_event.json` `[FACT]` marks it required).

## Detailed Design
### Components and interfaces
- `ProcessedEventStore` `[NEW]`, in `src/consumer/processed_event_store.py`, follows the `AdjustmentRepository` pattern `[INFERRED]`: `try_mark(tx, event_id) -> bool` returns `False` when the ID is already recorded.
- `InventoryEventConsumer.handle` `[FACT]` changes: open one transaction, call `try_mark`, and on `True` validate and apply in the same transaction (FR-01, FR-03).

### Data model
Table `processed_event` `[NEW]`: `event_id VARCHAR(64) PRIMARY KEY`, `processed_at TIMESTAMP NOT NULL`, index on `processed_at` for purging. Example row: `('evt-7f3a', '2026-12-01T10:15:00Z')`. Expected volume: 2 million rows per day (PRD §4), about 130 bytes per row.

### Interactions
```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer
    participant DB as Database
    Q->>C: event
    C->>DB: BEGIN; INSERT processed_event ON CONFLICT DO NOTHING
    alt already recorded
        C->>DB: ROLLBACK
        C->>Q: ack (no adjustment)
    else new event
        C->>DB: validate, apply adjustment, COMMIT
        C->>Q: ack
    end
```

### Failure handling and idempotency
- Idempotency key: `event_id`; stored in `processed_event`; kept 14 days, which covers the queue's 7-day redelivery window twice over.
- Concurrent duplicates: the primary key makes the second insert a no-op; no check-then-write race.
- Database call: 2 s statement timeout, from the existing consumer configuration `config/consumer.yaml` `[FACT]`.
- Transient transaction failure: the event is not acked, so the queue redelivers it; max receives 5, then the dead-letter queue `inventory-events-dlq` `[FACT]`, which the existing on-call runbook covers.
- Invalid event: existing invalid-event handling; the transaction rolls back, so no marker is kept and a corrected redelivery is still applied (FR-02).

### Operations
- `DuplicateEventsSkipped` (count, sum per 5 min): no alarm; a dashboard widget only.
- `ProcessedEventInsertLatency` p99: alarm at > 20 ms for 3 of 3 five-minute periods, severity 3, notifies the inventory on-call (NFR-01).
- Purge job: deletes rows older than 14 days, daily at 03:00 UTC, in batches of OPEN(batch size the database team allows without lock contention).

### Compatibility, migration and release
Additive table, so no consumer or producer change. Release: create the table, then deploy the consumer behind flag `dedup_enabled` `[NEW]`, off by default; enable in the test stage, then production. Rollback: turn the flag off; the table is left in place and does no harm.

Security: not applicable; no new entry point, permission or data class.

## Feature Acceptance Criteria
- AC-01 (FR-01): delivering the same valid event 3 times, including 2 concurrently, produces exactly 1 committed adjustment.
- AC-02 (FR-02): an invalid event produces no adjustment and no marker, and its existing error handling is unchanged.
- AC-03 (FR-03): when the commit fails, neither marker nor adjustment exists; the redelivered event is then applied once.
- AC-04 (NFR-01): consumer p99 latency added by the marker insert stays under 20 ms at 2 million events per day.

## Open Items
- OPEN(purge batch size): blocks the purge job configuration. Owner: database team.
