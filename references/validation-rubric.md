# Independent validation protocol
Author cannot validate or approve its own LLD. Spawn fresh-context reviewer(s), without inherited author history or previous findings. Supply current LLD, HLD, applicable supplementary requirements, confirmed user clarifications, repository pointers/access, governing rules and rubrics. Reviewer investigates evidence independently; no author reasoning or intermediate records. Use one or more reviewers according to risk, covering all dimensions. If isolation cannot be established, report validation blocked separately.

1. Requirements: coverage, traceability, HLD adherence, no invented guarantees, acceptable assumptions.
2. Technical correctness: contracts, interactions, repository accuracy, invariants, edge/failure behavior, compatibility.
3. Engineering excellence: apply design-quality-rubric.md; evaluate actual design and trade-offs.
4. Implementation readiness: internally assess whether downstream work can be derived without consequential new design decisions; no tasks or task discussion in LLD. Do not output a task plan.
5. Acceptance: standalone section, observable criteria, coverage, no invented targets.
6. Content: relevance, precision, appropriate depth, no duplication, generic principles, full code or planning content.

Findings: location, severity, deficiency, impact, evidence, expected resolution. Critical = mandatory violation/fundamental correctness; major = material design gap or ambiguity; minor = limited issue; suggestion = optional improvement. Reviewer returns pass/fail/blocked and findings, never edits. Critical/major block pass. Author fixes autonomously within authority; clarify unsafe gaps; escalate infeasibility. After material corrections, use fresh reviewer(s) without previous conclusions; check whole document and affected dependencies. Stop on pass or inability to make meaningful progress; disclose blockers. Keep findings outside LLD. Pass means ready for human review, not implementation verified or approved.
