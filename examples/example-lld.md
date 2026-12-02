# Duplicate-safe inventory adjustment (fictional)
Illustrative only; not a validated production design. Assumed HLD requires duplicate-safe adjustment using an existing transactional relational database, preserving existing inventory validation.

## Context and Scope
Modify the inventory event consumer; retain existing producer contract and validation. Each event has a stable unique identifier. No producer or architectural changes.

## Requirements and Constraints
FR-01: apply a valid event once despite repeated delivery. FR-02: preserve existing inventory validation. FR-03: failed transactions must not leave partial adjustments. Use the existing transactional database per HLD.

## Detailed Design
Introduce a processed-event relation keyed by event identifier. Within one database transaction, attempt to insert the identifier using conflict-safe insertion. If already present, acknowledge without adjustment. Otherwise validate and apply the adjustment using existing inventory rules, then commit both changes atomically. Acknowledge only after commit; retry transient transaction failures under existing consumer policy. Invalid events follow existing invalid-event handling and do not commit a marker or adjustment. Retain markers for the supported replay horizon; the actual horizon must be confirmed before a real design can be finalized. Concurrent deliveries rely on uniqueness and transaction isolation; no check-then-write race. Proposed relation and component names are illustrative, not verified repository symbols.

## Feature Acceptance Criteria
- AC-01 (FR-01): concurrent or repeated delivery of a valid event produces exactly one committed adjustment within the supported replay horizon.
- AC-02 (FR-02): invalid events produce no adjustment and retain existing invalid-event behavior.
- AC-03 (FR-03): transaction failure commits neither marker nor adjustment; successful retry commits both once.
