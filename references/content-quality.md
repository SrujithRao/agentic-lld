# Content quality and exclusions
Every passage must clarify a requirement, communicate a consequential decision, enable correct implementation, prevent plausible mistakes, enable verification or communicate material uncertainty. Remove generic benefits, boilerplate, repetitive summaries, empty sections and copied HLD prose; link to the HLD section instead.

## Evidence labels
Label every reference to code, configuration, tables or resources:
- `[FACT]`: verified to exist, by reading the file or searching the repository.
- `[INFERRED]`: designed from a named existing pattern, which is cited.
- `[NEW]`: does not exist yet and is created by this design.

Never label anything `[FACT]` without having checked it. If a referenced item cannot be found, it is `[NEW]` or a gap to raise.

## Open items
Unknown values and unconfirmed assumptions are written inline as `OPEN(<question>)` and repeated in the Open Items list with what each blocks. Never replace an unknown with a plausible-looking value.

## Precision
Define concrete contracts, behavior, invariants and failure semantics, with values per [concrete values](concrete-values.md). Avoid vague terms such as scalable or graceful without a mechanism. Use precise signatures or pseudocode only when needed.

## Exclusions
Complete source implementations, trivial private helpers, exhaustive file edits, implementation tasks, and any discussion of task creation, task dependencies or work sequencing. Runtime and deployment ordering are technical design, not work planning. Keep internal reasoning and validation records out of the LLD.
