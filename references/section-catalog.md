# Non-exhaustive candidate content
Evaluate relevance, do not fill a template. Include only information that affects requirements, implementation, correctness, operations or verification. Omit irrelevant sections entirely; merge overlapping material.

| Domain | Candidate content and applicability |
|---|---|
| Context | Scope, requirements, constraints; current implementation when modifying/replacing existing behavior; proposed behavior for new or changed features |
| Components | Responsibilities, module/class design when consequential, interface/API contracts, dependency integration, execution flow |
| Data and processing | Schema, access patterns, algorithms, state, concurrency, idempotency, consistency when relevant to behavior |
| Infrastructure | Resources, IaC, IAM, network, environment configuration, pipelines, capacity/quotas when changed or consequential |
| Operational behavior | Errors, retries, timeouts, recovery, security/privacy mechanisms, metrics/alarms, performance mechanisms, material cost impacts |
| Compatibility and release | Consumer compatibility, migration, feature flags, rollout and rollback semantics when needed |
| Verification | Verification strategy and relevant unit/integration/infrastructure/performance/regression considerations; standalone Feature Acceptance Criteria always |

Do not create headings solely for engineering quality attributes or generic design principles. Actual security, scaling or reliability mechanisms may warrant sections when technically relevant. Material decisions and assumptions belong near affected design or in a cohesive section if useful. No tasks or work plans.
