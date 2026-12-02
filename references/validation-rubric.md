# Independent validation protocol
The author cannot validate or approve its own LLD. Spawn fresh-context reviewer(s) without inherited author history or previous findings. Supply the current LLD, the HLD, any supplementary documents (the PRD when given), confirmed user clarifications and assumptions, repository access, the governing rules and these rubrics. The reviewer investigates evidence independently; no author reasoning or intermediate records. Use one or more reviewers according to risk, covering all dimensions. If isolation cannot be established, report validation as blocked, separately from the LLD.

1. HLD adherence (never skipped): the LLD contradicts no HLD decision (components, data stores, ownership, external dependencies, failure strategy) and adds no architecture the HLD does not name. Every in-scope HLD component is designed or listed as deferred.
2. Requirements: every in-scope requirement (PRD FR/NFR IDs when given, otherwise HLD requirements) is traced to a section and an acceptance criterion, or listed as deferred. No invented guarantees. Every assumption used was confirmed by the author; the rest are `OPEN(...)`.
3. Altitude: per [HLD/LLD boundary](hld-lld-boundary.md), no re-argued approach, copied HLD rationale, tasks, work sequencing or complete code.
4. Technical correctness: contracts, interactions, invariants, edge and failure behavior, compatibility. Every `[FACT]` reference exists in the repository; spot-check `[INFERRED]` patterns.
5. Concreteness and coverage: every core topic in the [section catalog](section-catalog.md) is covered or marked not applicable with a valid reason. Every operational statement carries a value or `OPEN(...)`, per [concrete values](concrete-values.md).
6. Engineering quality: apply [design-quality-rubric](design-quality-rubric.md); evaluate the actual design and trade-offs.
7. Implementation readiness: an engineer can build from the LLD without making a consequential new design decision. Do not output a task plan.
8. Acceptance: standalone section, observable criteria, each tied to a requirement, no invented targets.
9. Content: relevance, precision, appropriate depth, no duplication, no generic principles.

Findings: location, severity, deficiency, impact, evidence, expected resolution. Critical = HLD contradiction, mandatory-rule violation or fundamental correctness error; major = material design gap, untraced requirement, missing core topic, unconfirmed assumption presented as fact, or a vague operational statement; minor = limited issue; suggestion = optional improvement. The reviewer returns pass, fail or blocked with findings, and never edits. Critical and major findings block a pass.

The author fixes findings within authority, asks the author about unsafe gaps, and escalates infeasibility. A finding that needs an HLD decision changed is always escalated to the author, never fixed in the LLD. After material corrections, use fresh reviewer(s) without previous conclusions, checking the whole document. Stop on pass or when no meaningful progress is possible; disclose blockers. Keep findings outside the LLD. Pass means ready for human review, not implemented or approved.
