# Default skeleton
A starting point, not a form. Keep the order unless another order reads better. Drop a heading when nothing applies, but record the core topic as not applicable in the delivery note. Feature Acceptance Criteria is always present.

```markdown
# <Component or feature>: Low-Level Design

**HLD:** <link> · **PRD:** <link, or "none"> · **Scope:** <the HLD components this LLD covers; sibling LLDs for the rest>

## Context and Scope
<What this LLD implements and the HLD sections it realizes. Current behavior when changing existing code. Out of scope.>

## Requirements and Constraints
<Requirement IDs in scope, from the PRD when given, otherwise from the HLD. Constraints from the HLD, policies and code. Confirmed assumptions.>

## Detailed Design
### Components and interfaces
<Per component: responsibility, location [FACT]/[NEW], interface, dependencies.>
### Data model
<Keys, indexes, access patterns, example record, retention.>
### Interactions
<Sequence diagram for each consequential flow, failure paths included.>
### Failure handling and idempotency
<Per dependency and per message: values from concrete-values.md.>
### Operations
<Metrics, alarms, logging, dashboards.>
### Compatibility, migration and release
<Consumer compatibility, migration or backfill, deployment order, switch, rollback.>
### Security
<Authentication and authorization checks and where they run, data classification, secrets.>

## Feature Acceptance Criteria
- AC-01 (<requirement ID>): <observable condition and expected result>

## Open Items
- OPEN(<question>): <what it blocks>. Owner: <name>.
- Deferred: <requirement ID or component>, to <sibling LLD or later phase>.
```
