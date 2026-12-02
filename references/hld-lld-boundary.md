# HLD/LLD boundary
The HLD answers "are we building the right thing?": the approach, the components, the one-way-door decisions and why they were made. The LLD answers "are we building it right?": the wiring an engineer needs to implement and verify that approach. One HLD can produce several LLDs, one per component or workstream.

## The altitude test
Put a detail in the LLD only if it matters after the approach is agreed and an engineer is about to build it. If a reviewer needs the detail to judge whether the approach is sound, it belongs in the HLD. If the HLD lacks it, escalate to the author; do not add it to the LLD as a new decision.

| Topic | HLD (link to it, don't repeat) | LLD (state it) |
|---|---|---|
| Components | Which components exist and why | Responsibilities, interfaces, ownership boundaries, package locations |
| Data | "A key-value store for X, because..." | Key schema, indexes, access patterns, example record, retention |
| APIs | Which component exposes which capability | Request and response shapes, validation, error codes, idempotency |
| Failures | "Key failure modes and the strategy" | Per dependency: timeout, retries and backoff, dead-letter handling, behavior when it fails |
| Diagrams | System context, architecture | Sequence, state and per-step data-flow diagrams |
| Operations | "We will monitor latency" | Metric name, statistic, threshold, period, severity, owner |
| Cost | Order of magnitude | Per-resource drivers and assumptions, when material |
| Release | Launch approach | Deployment order, flag or switch names, rollback steps and triggers |

## Worked example
- HLD: "Use the existing relational database for processed-event markers, because it already gives transactional writes with the adjustment."
- LLD: "Table `processed_event(event_id PK, processed_at)`, insert with conflict-do-nothing in the same transaction as the adjustment, retained 14 days, purged daily."

The same fact at two altitudes. The HLD names the decision and its reason. The LLD names what an engineer types.

## Never in the LLD
- Re-arguing or restating the HLD's approach, alternatives or rationale. Link to the HLD section instead.
- New architecture: a component, data store, owner or external dependency the HLD does not name.
- Tasks, task breakdowns, estimates, assignments or development sequencing.
- Complete source code or exhaustive file-by-file edits.
