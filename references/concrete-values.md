# Concrete values
Vague operational statements are the most common LLD defect. Whenever the design touches one of these topics, state the values below, citing the source of each value (HLD, PRD, code, a measured metric or a confirmed answer). When the value is unknown, write `OPEN(<question>)`. Never invent a number.

| Topic | State |
|---|---|
| Dependency call | Timeout (ms) and where it comes from, max attempts, backoff base and cap, jitter, which layer retries |
| Overload | Throttle or rate limit, queue depth limit, what is rejected or shed |
| Queue or stream | Visibility or ack timeout, max receives, dead-letter destination and who handles it, ordering guarantee |
| Idempotency | Key, where it is stored, how long it is kept, what a duplicate returns |
| Data | Retention, TTL, expected item size and volume, hot-key handling |
| Capacity | Expected peak load and the arithmetic behind any sizing |
| Alarm | Metric name, statistic, threshold, datapoints and period, severity, who is notified |
| Rollout | Steps or percentages, wait time per step, the metric that gates each step, rollback trigger |
| Rollback | Ordered steps, the switch or flag that disables the change, whether each step's data change is reversible |

## Words that need a value or a mechanism
"gracefully", "handled", "appropriate", "reasonable", "as needed", "configurable", "best effort", "standard retries", "scalable", "TBD" without a question. Each one is replaced by a value, a named mechanism, or an `OPEN(...)` marker.
