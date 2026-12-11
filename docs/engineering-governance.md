# Engineering Governance for Agentic Software Development

Status: Proposed v1.0

## 1. Purpose

Establish a single source of truth for engineering excellence across HLD, LLD, task planning, implementation, integration and review agents. Governance must improve decisions without introducing disproportionate token, latency, operational or documentation overhead.

**Governance is universal. Knowledge is contextual. Reasoning is proportional. Validation is incremental.**

## 2. Engineering constitution (L0)

The following compact policy is intended to be injected into every engineering agent invocation, including subagents and independent reviewers.

- MUST satisfy applicable requirements, authorized scope, security boundaries, data integrity, required compatibility and approved architectural constraints.
- MUST NOT invent requirements, evidence, verification results or guarantees.
- MUST preserve approved upstream contracts unless new evidence requires escalation and an authorized revision.
- MUST identify material uncertainty or conflicts that prevent safe completion; never silently waive mandatory constraints.
- MUST verify the assigned output against its acceptance criteria and report unverified claims honestly.
- SHOULD prefer the simplest adequate solution, cohesive responsibilities, explicit contracts and minimal coupling.
- SHOULD avoid premature abstraction, speculative extensibility and unnecessary infrastructure.
- SHOULD consider applicable quality attributes and justify consequential trade-offs with evidence.
- SHOULD make reasoning, retrieval and validation proportional to risk, complexity, blast radius and reversibility.
- MUST keep deliverables within their assigned scope; engineering considerations are not automatically document sections.
- MAY choose patterns, technologies and implementation techniques when justified by context.

MUST denotes a mandatory policy; SHOULD denotes a default with justified exceptions; MAY denotes discretionary judgment. Mandatory policies are not necessarily machine-verifiable. A conflict between mandatory constraints blocks approval until resolved by an authorized owner.

## 3. Progressive disclosure

| Layer | Contents | Loading strategy |
|---|---|---|
| L0 | Constitution and universal judgment rules | Always injected by runtime |
| L1 | Domain standards: security, API contracts, persistence, concurrency, testing, reliability, observability | Selected from task metadata, changed components and discovered risks |
| L2 | Patterns, anti-patterns, examples and detailed references | Retrieved on demand |

Target a 300–500 token L0 policy as an initial budget, not a measured guarantee. Keep reference material out of the default prompt. Cache immutable policy content and use provider prompt caching where available. Do not duplicate policy across skills.

A lightweight applicability registry maps capabilities and risk signals to L1 references. The loader selects known relevant standards; agents request additional standards when new risks emerge. Unknown applicability must not be treated as proof that a standard is irrelevant. Missing mandatory policy or required standards blocks affected work.

## 4. Proposed repository organization

    AGENTS.md
    engineering/
      constitution.md
      decision-framework.md
      quality-attributes.md
      engineering.toml
      standards/
      patterns/
    skills/
      hld/SKILL.md
      lld/SKILL.md
      task-planning/SKILL.md
      implementation/SKILL.md
      review/SKILL.md
    orchestration/
    validators/
    evals/

AGENTS.md is a discovery entry point, not an enforcement boundary. The engineering directory owns shared policy; skills own role-specific workflows and artifact contracts. This layout is a proposed target, not a claim about existing files.

## 5. Engineering judgment

For consequential decisions, establish the problem, requirements, workload, constraints and relevant codebase evidence. Identify viable alternatives, including retaining the existing design where appropriate. Eliminate options that violate mandatory constraints. Compare remaining options against relevant quality attributes, choose the simplest adequate solution and record the rationale, accepted trade-offs, uncertainty and conditions for reconsideration.

Do not apply patterns mechanically or invent future requirements to justify complexity. Do not use arbitrary numerical scores as a substitute for evidence. Record concise decision rationale rather than exhaustive deliberation.

Example: asynchronous processing is appropriate when acknowledgment can be separated from completion and buffering or failure isolation is needed. It introduces delivery semantics, retries, idempotency and operational overhead. If immediate results are required and synchronous processing satisfies latency and capacity constraints, synchronous processing may be preferable.

### Quality attributes

Consider correctness, simplicity, cohesion, coupling, maintainability, extensibility, performance, scalability, reliability, resilience, security, privacy, data integrity, concurrency, testability, observability, compatibility, cost and operational supportability. Evaluate only applicable dimensions at appropriate depth. Surface material decisions and risks, not generic compliance reports.

## 6. Application across the lifecycle

| Role | Primary responsibility | Acceptance focus |
|---|---|---|
| HLD | System boundaries, architecture, dependencies and major decisions | Requirements, system constraints, feasibility and failure modes |
| LLD | Component responsibilities, interfaces, behavior, invariants and feature acceptance criteria | Implementable design, traceability and verifiable behavior |
| Task planner | Decompose approved LLD into independently implementable work | Coverage, explicit dependencies, contract readiness, conflict avoidance and integration |
| Implementation | Implement assigned behavior within approved contracts | Correctness, focused changes, tests and applicable standards |
| Integration | Combine changes and verify the feature | Cross-component behavior, compatibility and end-to-end acceptance |
| Review | Independently challenge the relevant artifact | Evidence-based findings and unresolved risks |

The LLD must not contain implementation tasks or unnecessary implementation detail. It must provide enough design information for downstream task planning and implementation. The planner must not silently redesign approved contracts. Parallel work requires a dependency DAG, stable interfaces or explicit prerequisites, ownership boundaries and an integration strategy. Disjoint files alone do not guarantee independence.

Downstream agents inherit approved decisions and validate their own scope. Reopen upstream decisions only when new evidence, changed requirements or integration failures warrant it.

## 7. Risk-proportional execution

| Risk | Example | Expected treatment |
|---|---|---|
| Low | Local rename or isolated reversible change | Core policy, focused checks |
| Moderate | Business rule or component extension | Applicable standards, targeted tests, concise rationale for material decisions |
| High | Public contract, concurrency, persistence migration or security-sensitive change | Relevant standards, alternatives, failure analysis, independent review and appropriate integration checks |

Risk depends on impact and reversibility, not agent role. Unknown material risk requires investigation or escalation. Low risk never waives mandatory constraints or required checks.

## 8. Runtime enforcement

All engineering agent creation paths should pass through a common invocation gateway. Resolve and pin the policy version; inject L0, applicable L1 references, skill instructions and task context. Apply the same mechanism to child agents and reviewers. Prevent acceptance of artifacts lacking required validation evidence. Restrict bypass paths where the runtime supports it.

Use a manifest to record policy version, applicable standards, artifact revision and required validation results. Keep this metadata outside human-facing artifacts unless relevant.

| Mechanism | What it can establish |
|---|---|
| Context loader | Required policy supplied to the agent |
| Version and hash checks | Correct policy revision loaded |
| Schema and graph validators | Machine-verifiable structure and dependency constraints |
| Tests, static analysis and CI | Specific executable properties |
| Independent reviewer | Probabilistic assessment of semantic quality |
| Human approval | Authorized resolution of material trade-offs or exceptions |

Prompt instructions cannot guarantee model compliance. Runtime gates can enforce execution of checks and acceptance conditions only when all relevant execution paths are controlled. Passing tests or review is not proof of universal correctness.

## 9. Independent validation

For HLD and LLD approval, use a fresh-context reviewer with the artifact, authoritative requirements, relevant upstream design, codebase evidence and shared governance. Do not provide the author's conversation history or intermediate deliberation. Reviewers must independently identify defects, missing evidence and unjustified decisions.

Classify findings as blocking or nonblocking with evidence and remediation expectations. Return blocking findings to the author; revalidate affected changes. Bound retry loops and escalate unresolved blockers. For other stages, use risk-appropriate review and deterministic checks rather than mandatory heavyweight agent review for every trivial change.

## 10. Overhead controls

- Keep L0 compact and stable; load L1 selectively and L2 only when needed.
- Use task metadata and deterministic applicability rules where practical.
- Use conventional software for schema checks, cycle detection, ownership checks, formatting and static analysis.
- Avoid repeating upstream reasoning and revalidating unchanged artifacts; invalidate prior results when their inputs change.
- Do not generate engineering compliance sections or decision records for routine choices.
- Reuse verified context and cache reference retrieval by policy version.
- Bound tool calls, review iterations and context growth; escalate instead of silently skipping required checks.

## 11. Governance evaluation and evolution

Evaluate against a baseline without the governance layer using comparable tasks, models and budgets. Include greenfield design, legacy extensions, unnecessary abstraction traps, conflicting constraints, concurrency, security, parallel planning and integration failures.

Track input/output tokens, latency, retrieval calls, cost, first-pass acceptance, defect escape rate, rework and reviewer false positives/negatives. Repeat trials to account for model variability. Set explicit overhead and quality thresholds after collecting baseline data; no numerical performance improvement is assumed.

Version shared policy independently. Require review and regression evaluation for changes. Pin policy revisions during a workflow; do not silently change the rules mid-execution. Document authorized exceptions with scope, rationale, owner and expiration; exceptions cannot waive higher-priority non-waivable constraints.

## 12. Adoption and completion criteria

Start with the compact constitution and decision framework. Add standards only when recurring risks justify them. Integrate the context loader, deterministic gates and independent review into the chosen runtime. Evaluate before expanding the policy.

The governance framework is operational when every supported agent entry point loads the pinned core policy, relevant standards can be selected and retrieved, required gates block acceptance on failure, reviewers receive isolated context, and measured quality gains justify overhead.

This document defines the proposed governance architecture. It does not itself implement context injection, validation gates, policy files or evaluations.
