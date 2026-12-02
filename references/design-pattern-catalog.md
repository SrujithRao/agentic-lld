# Candidate patterns (internal, non-exhaustive)
Patterns are options, not requirements. Compare against simpler alternatives and existing conventions. Stay within HLD boundaries.

| Problem | Candidate | Caution |
|---|---|---|
| Interchangeable algorithms | Strategy | Avoid speculative variants |
| Incompatible interfaces | Adapter | Avoid redundant wrappers |
| Complex construction | Builder | Prefer simple constructors when adequate |
| Composable stages | Pipeline / chain | Define ordering and failure behavior |
| State-dependent behavior | State machine | Specify transitions and invariants |
| Persistence boundary | Repository/accessor | Preserve needed storage semantics |
| Distributed workflow | Saga | Compensation is not atomic rollback |
| Cascading failures | Circuit breaker | Define recovery and fallback semantics |
| Atomic state and event intent | Transactional outbox | Delivery may still duplicate; handle accordingly |
| Repeated messages | Idempotent consumer | Define key, atomicity and retention |
| Reusable infrastructure | Construct composition | Avoid unnecessary abstraction and coupling |
| Traffic spikes | Queue/backpressure | Consider latency, capacity and overload |

Select by actual problem, constraints, failure modes and quality trade-offs; never include a pattern merely to demonstrate knowledge.
