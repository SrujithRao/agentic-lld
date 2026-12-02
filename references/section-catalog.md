# Required coverage and candidate content
Evaluate relevance; do not fill a template. Include only information that affects requirements, implementation, correctness, operations or verification. Merge overlapping material.

## Required coverage
Every LLD addresses each core topic below or records it as not applicable with a one-line reason in the delivery note. A topic is never dropped silently.

| Core topic | Not applicable only when |
|---|---|
| Scope and HLD trace | Never |
| Requirements in scope | Never |
| Components and interfaces | Never |
| Data model | The design stores or changes no data |
| Failure handling | Never; every design has failure paths |
| Idempotency and concurrency | No retries, duplicates or concurrent writers are possible |
| Operations: metrics and alarms | The change adds no runtime behavior |
| Compatibility, migration and release | Nothing existing changes and there is no consumer |
| Security | No new entry point, data, permission or secret |
| Feature Acceptance Criteria | Never |

## Candidate content
| Domain | Candidate content and applicability |
|---|---|
| Context | Scope, requirements, constraints; current implementation when modifying or replacing existing behavior; proposed behavior for new or changed features |
| Components | Responsibilities, module or class design when consequential, interface and API contracts, dependency integration, execution flow |
| Data and processing | Schema, access patterns, algorithms, state, concurrency, idempotency, consistency |
| Infrastructure | Resources, infrastructure as code, permissions, network, environment configuration, pipelines, capacity and quotas when changed or consequential |
| Operational behavior | Errors, retries, timeouts, recovery, security and privacy mechanisms, metrics and alarms, performance mechanisms, material cost impacts |
| Compatibility and release | Consumer compatibility, migration, feature flags, rollout and rollback semantics |
| Verification | Verification strategy and relevant unit, integration, infrastructure, performance and regression considerations; standalone Feature Acceptance Criteria always |

Do not create headings solely for engineering quality attributes or generic design principles. Actual security, scaling or reliability mechanisms may warrant sections when technically relevant. Material decisions and confirmed assumptions belong near the affected design. No tasks or work plans.
