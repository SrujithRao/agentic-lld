# Unified Engineering Design Skill — Proposal and Architecture Framework

**Status:** Proposed; revised interaction architecture (mandatory collaboration); not an implemented skill.

**Scope:** Team-wide HLD, LLD and combined design authoring.

**Relationship to existing proposals:** This proposal supersedes the separate HLD and LLD authoring-skill layout illustrated in [Engineering Governance](engineering-governance.md) and [Engineering Governance Organization](engineering-governance-organization.md). It extends the design stages in the [Teamwide Agentic SDLC Framework](teamwide-agentic-sdlc-framework.md) to support a unified design capability. The [Engineering Governance Framework](engineering-governance-framework.md) and [Engineering Dimensions](engineering-dimensions-proposal.md) remain shared foundations; their policies are not duplicated or restricted to design.

## 1. Objective and success criteria

AI-assisted software development requires specifications precise enough for implementation agents, without increasing human review effort through unnecessary detail. The design skill must combine engineering correctness, independent engineering judgment, human decision ownership, reviewability and implementability. It is an interactive engineering design partner, not an autonomous design generator.

**Independent investigation. Collaborative design. Selective documentation. Precise specifications.**

Success criteria for the skill itself, to be measured in a pilot:

- Produce HLD, LLD and combined designs with a single authoring entry point and shared reasoning guidance.
- Identify applicable governance requirements and material feature-specific concerns beyond the predefined dimensions.
- Produce a standalone, verifiable Success Criteria section in every formal design.
- Reduce unnecessary prose and human review effort without increasing consequential implementation ambiguity or missed design defects.
- Independently resolve discoverable information and formulate evidence-based recommendations; collaboratively confirm scope, success criteria and consequential design decisions before formal document generation.
- Preserve human decision ownership without requiring approval for every routine technical detail; adapt discussion depth to complexity, uncertainty and risk.
- Preserve approved upstream contracts and make unresolved blockers visible before implementation readiness.
- Avoid loading irrelevant standards or reference material; measure context usage and latency against a comparable baseline.

Quantitative improvement targets must be agreed after establishing a baseline; none are assumed here.

Non-goals: implement the feature, generate implementation task lists inside design documents, reproduce engineering standards, produce reasoning transcripts or decision registers, replace the team's approval workflow, or provide a fully autonomous design-generation mode.

## 2. Proposed architecture

Use one modular Engineering Design skill, not two independently maintained HLD and LLD skills. HLD and LLD are different abstraction levels of the same engineering problem. Shared discovery, reasoning, governance integration and output quality expectations should be maintained once.

| Decision | Proposed approach |
|---|---|
| Authoring capability | One unified engineering-design skill |
| Design mode | Auto (default), HLD, LLD, combined |
| Interaction | Always collaborative; depth adapts to complexity, uncertainty and risk; no autonomous mode |
| Governance | Shared versioned dependency across SDLC |
| Engineering knowledge | Dynamic discovery beyond predefined dimensions |
| Templates | Adaptive common skeleton with conditional coverage |
| Success criteria | Mandatory standalone heading |
| Decision-making process | Excluded from design documents |
| Decision register | Not required |
| Specification depth | Eliminate consequential implementation ambiguity while preserving implementation freedom |
| Validation | Independent semantic review plus applicable deterministic checks |
| Approval | Explicit human design alignment before document generation; final human approval under the SDLC workflow |
| Efficiency | Progressive disclosure and risk-proportionate analysis |

Independent HLD and LLD skills could isolate context and specialize behavior, but introduce coordination and duplicated guidance. The unified approach is a hypothesis to validate empirically, not a proven performance advantage.

```mermaid
flowchart TD
    G[Shared engineering governance] --> D
    R[Requirements and upstream designs] --> D
    C[Codebase and system context] --> D
    D[Independent context discovery] --> S[Collaboratively align on problem and success criteria]
    S --> E[Independent engineering analysis and dimension discovery]
    E --> H[Interactive design exploration and recommendations]
    H --> I{Human confirms consequential choices and design direction?}
    I -->|Revise or investigate| E
    I -->|Awaiting human input| B[Await alignment or blocked]
    I -->|Yes| A[Select design depth and adaptive outline]
    A --> O[Compose design]
    O --> M{Design mode}
    M --> HL[HLD]
    M --> LL[LLD]
    M --> CO[Combined]
    HL --> V[Independent validation]
    LL --> V
    CO --> V
    V -->|Remediable findings| E
    V -->|Blocking findings| B
    V -->|Pass| P[Human approval per workflow]
    P -->|Architecture approved; detail needed| LL2[Invoke same skill in LLD mode]
    LL2 --> D
    P -->|Implementation-ready design approved| N[Downstream SDLC skills]
```

## 3. Logical package structure

The layout below uses the existing governance organization's proposed team-development distribution. It is not a claim about the repository's current runtime structure.

```text
team-development/
  governance/                       # Existing shared dependency
  skills/
    engineering-design/
      SKILL.md
      references/
        design-philosophy.md
        engineering-reasoning.md
        interaction-policy.md
        design-depth.md
        documentation-quality.md
        design-validation.md
      templates/
        design-skeleton.md
        section-applicability.md
      evals/
        scenarios/
        rubrics/
        regression-tests/
    requirements/
    story/
    task-planning/
    implementation/
    testing/
    pre-cr/
    code-review/
    deploy-verification/
    acceptance/
  workflows/
  validators/
```

| Module | Responsibility |
|---|---|
| SKILL.md | Entry point, mandatory behavior, execution workflow, output contract, reference-loading rules |
| design-philosophy.md | Role-specific design principles and skill boundaries |
| engineering-reasoning.md | Investigation, dynamic dimensions, solution exploration, evidence and judgment |
| interaction-policy.md | Mandatory collaboration, decision ownership, proportional interaction, clarification and escalation |
| design-depth.md | HLD, LLD and combined mode selection; abstraction and specification sufficiency |
| documentation-quality.md | Information density, readability, layered presentation and anti-slop rules |
| design-validation.md | Independent assessment, verification and remediation |
| design-skeleton.md | Minimum documentation contract |
| section-applicability.md | Conditional coverage and feature-specific outline construction |
| evals/ | Representative scenarios, quality rubrics and regression protection |

Consolidate small or overlapping reference files rather than creating unnecessary abstractions. No standalone decision-management module or decision-register template is required.

## 4. Governance integration and engineering intelligence

Consume the existing shared governance contract: resolve the workflow-pinned policy version, load the mandatory constitution and compact dimension index, identify applicable standards using the existing registry, and retrieve detailed standards and knowledge only when relevant. Reevaluate applicability as the design changes. Missing required governance resources block affected acceptance.

The design philosophy is role-specific guidance, not a second constitution. Mandatory policies must be satisfied or escalated through authorized governance channels. Advisory principles are balanced through evidence-based judgment.

Dynamic dimension discovery considers four sources: shared standards, feature requirements, existing system evidence, and domain-specific engineering knowledge. The dimension index is a starting point, not a limit. Investigate unfamiliar material concerns using authoritative sources.

| Feature characteristic | Additional concerns to discover |
|---|---|
| Distributed processing | Idempotency, ordering, backpressure, partial failures |
| Optimization | Feasibility, determinism, numerical stability, solution quality |
| Caching | Invalidation, consistency, stampede prevention |
| Data pipelines | Freshness, lineage, replay, completeness |
| Public APIs | Contract evolution, consumer impact, compatibility |
| Concurrent processing | Race conditions, resource contention, atomicity |
| Financial calculations | Precision, auditability, reconciliation |

Examples are illustrative, not exhaustive. Dimensions guide engineering analysis; they are not headings to reproduce in a design or a compliance report. Consider credible alternatives, existing reuse opportunities, failure scenarios, constraints and trade-offs internally. Prefer the simplest adequate design, not the most sophisticated pattern. Apply standards to recommendations and respectfully challenge the user's proposed approach when evidence indicates a flaw, unnecessary complexity or a material trade-off. Human agreement does not waive mandatory policy.

## 5. Execution framework

1. Understand the requested outcome, scope, requirements and explicit design mode.
2. Resolve shared governance and independently investigate relevant code, architecture, dependencies, established patterns, tests and approved designs.
3. Collaboratively align on the problem, scope, requirements, constraints and feature success criteria before selecting a solution. Investigate discoverable gaps first.
4. Independently discover applicable engineering dimensions, retrieve necessary standards and investigate domain-specific concerns beyond them.
5. Explore feasible solutions, material risks and assumptions. Formulate evidence-based recommendations and credible alternatives where they exist.
6. Interactively discuss consequential design choices with the engineer. Explain implications, trade-offs and recommendations, invite challenges and refine the design based on human decisions. Resolve new material questions as they arise rather than conducting a single upfront interview.
7. Determine the appropriate design depth and agree on HLD, LLD or combined output. Respect an explicitly requested mode.
8. Confirm human alignment on the proposed solution and its consequential architectural and behavioral contracts. Do not generate the formal design document until this checkpoint is satisfied.
9. Construct a feature-specific outline from the minimum skeleton, applicability rules and discovered concerns; compose the agreed design with precise contracts and minimal necessary rationale.
10. Independently validate against requirements, governance, system evidence, success criteria and quality expectations.
11. Remediate routine findings within agreed boundaries; return to interactive design exploration for findings requiring material changes. Present the validated document for final human approval.

The process is iterative. New evidence, requirements or risks can trigger reassessment of prior choices and require renewed alignment. Continue independent investigation of unblocked work, but do not silently resolve consequential decisions or treat an unanswered question as approval. If the human is unavailable, present the current findings or a clearly labeled discussion outline and outstanding questions; do not generate a formal HLD or LLD as a substitute for collaboration. Do not claim checks, decisions or approvals that were not performed or obtained.

## 6. Design depth and modes

Design mode determines document abstraction and coverage, not human involvement. All design modes require collaborative interaction; there is no separate interaction-mode setting or fully autonomous option. Actual invocation syntax depends on the runtime.

| Mode | Selection and output |
|---|---|
| Auto | Recommend depth using complexity, blast radius, reversibility, uncertainty, cross-team dependencies and implementation ambiguity; confirm with the engineer as part of design alignment |
| HLD | System boundaries, architecture, significant interfaces and system-level strategies; may precede separate detailed design approval |
| LLD | Component responsibilities, precise behavioral contracts, invariants and consequential implementation constraints; respect approved upstream design |
| Combined | Coherent architecture and detailed specifications in one document, without repetition |

When architecture requires independent approval, recommend HLD followed by LLD using the same skill. When no consequential design is required, recommend skipping formal design only if workflow policy permits. Do not silently downgrade an explicitly requested mode.

| Topic | HLD emphasis | LLD emphasis |
|---|---|---|
| Architecture | Boundaries, ownership, dependencies | Component responsibilities and interactions |
| Data flow | Cross-system interactions | Processing semantics and state transitions |
| Storage | Technology and storage strategy | Schemas, keys, access patterns and consistency |
| Interfaces | Integration boundaries | Precise contracts and error semantics |
| Reliability | Failure isolation and recovery strategy | Retries, idempotency, recovery and fallback behavior |
| Performance | Scaling and capacity strategy | Concurrency, resource limits and batching |
| Security | Trust boundaries | Authorization behavior and access controls |
| Testing | System-level validation | Testable behaviors and invariants |
| Deployment | Rollout strategy | Change-specific migration and rollback mechanics |

Classify by decision significance and abstraction, not fixed topics. A partition key may be architecture-level when it determines system scalability. A combined document should communicate each relevant fact once.

## 7. Mandatory collaborative interaction policy

**Independent investigation. Collaborative design. Independent document composition after alignment.**

The skill is an interactive engineering design partner. Collaboration is mandatory in every design mode; only its depth changes. There is no adaptive-versus-autonomous configuration, no opt-out from human alignment, and no unattended formal design-generation path.

The agent independently investigates authoritative sources, applies engineering standards, discovers relevant dimensions, evaluates approaches and formulates recommendations. The human engineer owns consequential design decisions. The agent owns routine technical decisions within agreed boundaries. It must not simply accept a user's proposed approach: challenge it respectfully when engineering evidence suggests a better solution, and follow the authorized governance exception process for mandatory policy conflicts.

### Responsibilities and decision authority

| Responsibility | Ownership |
|---|---|
| Requirements, scope, constraints and success criteria | Human and agent collaboratively |
| Codebase, architecture and standards investigation | Agent independently |
| Dimension discovery, solution exploration and recommendations | Agent independently |
| Consequential architectural and behavioral choices | Human, guided by agent |
| Routine technical choices | Agent, within agreed design boundaries |
| Formal design document generation | Agent, after explicit human alignment |
| Independent validation | Reviewer agent where supported |
| Final approval | Human under the SDLC workflow |

| Situation | Expected action |
|---|---|
| Discoverable fact | Investigate authoritative sources before asking |
| Routine choice within agreed boundaries | Decide independently |
| Reversible low-impact assumption | Proceed and disclose when relevant; reassess if impact grows |
| Consequential design choice, even if agent is confident | Present recommendation and obtain human agreement |
| Undefined business semantics or success target | Clarify collaboratively |
| New dependency, changed contract, consistency guarantee or material risk | Discuss and resolve with authorized human decision-maker |
| Mandatory governance conflict | Follow exception policy; block affected acceptance |

Classify significance using impact, uncertainty, reversibility, cost of rework, consumer impact and delegated authority, not whether the document is HLD or LLD. A user can confirm related consequential choices together, but silence, a generic request to design a feature or an agent's confidence is not approval.

### Proportional interaction

| Feature complexity | Expected discussion |
|---|---|
| Simple | Briefly confirm proposed approach, scope and success criteria |
| Moderate | Discuss significant design choices and behavioral contracts |
| Complex | Iteratively explore architecture, alternatives, trade-offs and component-level decisions |
| High-risk | Detailed collaboration and explicit agreement on consequential choices, with additional approvals as policy requires |

Do not force a fixed number of questions or rounds. Group related decisions when helpful. Each discussion should present relevant evidence, applicable engineering considerations, viable alternatives where useful, the recommendation and its implications. Invite the engineer to challenge, refine or approve the direction. Do not invent alternatives or ask users to perform engineering analysis the agent can do independently.

### Mandatory checkpoints

1. Align on the problem, requirements, scope, constraints and success criteria.
2. Resolve consequential choices interactively throughout design exploration.
3. Confirm the agreed design direction before generating a formal HLD, LLD or combined design.
4. Obtain final human approval following validation; return to discussion if validation requires a material design change.

For simple work, the first three checkpoints can be satisfied together in one concise interaction. Existing explicit approvals may be reused when they remain applicable; do not reopen settled decisions without new evidence.

If human input is unavailable, continue safe investigation and summarize findings, recommendations and outstanding questions in conversation. Do not silently commit to a consequential decision, generate a formal design before alignment, or mark the work implementation-ready. No standalone decision register or mandatory discussion transcript is required.

### Transparency without documentation bloat

Use conversation for concise decision rationale, alternatives, engineering trade-offs and user challenges. Use the formal document for the agreed solution, precise contracts, success criteria, constraints and material risks. Do not reproduce the decision-making process in the document.

Core collaboration requirements and the pre-document alignment checkpoint MUST be present directly in SKILL.md; optional guidance cannot weaken them. Where supported, the SDLC runtime should enforce required alignment and approval state rather than relying on agent self-attestation.

## 8. Adaptive skeleton

The skeleton is a minimum documentation contract, not a blueprint for engineering reasoning. Reason about the problem first; consult the skeleton and applicability rules when constructing the outline. Independently validate coverage afterward.

### Mandatory content

| Section | Purpose |
|---|---|
| Context and problem statement | Motivation and current limitations |
| Goals and non-goals | Scope and boundaries |
| **Success Criteria** | Measurable or verifiable expected outcomes |
| Requirements and constraints | Obligations and limitations |
| Proposed design | Selected solution at the requested abstraction |
| Validation strategy | How correctness and success will be verified |
| Risks and open questions | Material risks and unresolved issues |

Success Criteria MUST be a standalone section. Other mandatory information may be merged, renamed or referenced where appropriate without losing required coverage. Do not invent risks simply to fill a heading; state no known material open items briefly if useful.

### Conditionally mandatory coverage

| Trigger | Required coverage |
|---|---|
| System-level changes | Architecture, boundaries and dependencies |
| Component changes | Responsibilities, behavior and integration |
| New or modified interfaces | Contracts and compatibility |
| Persistent data changes | Data models, consistency and migration |
| Complex processing logic | Behavioral contracts and invariants |
| Asynchronous or concurrent processing | Delivery semantics, idempotency, ordering, thread safety as applicable |
| Material failures | Failure behavior, recovery and fallback |
| Trust boundary or sensitive data changes | Security and privacy |
| Resource or latency impact | Performance and capacity |
| Operational impact | Observability and operational readiness |
| Production rollout risk | Deployment, rollback and migration as applicable |
| Existing consumers or data affected | Compatibility and transition strategy |

The agent MUST introduce additional feature-specific coverage when required even if the template or standards do not mention it. Do not create empty or generic sections merely to demonstrate that a dimension was considered. Mandatory coverage may be satisfied through precise references to existing authoritative specifications.

## 9. Feature success criteria contract

Every formal HLD, LLD or combined design MUST contain a standalone Success Criteria section. Establish and agree on criteria with the engineer before solution exploration; refine them collaboratively as facts emerge.

Criteria must be specific, measurable or behaviorally verifiable, relevant, grounded in requirements or authorized constraints, traceable, and tied to an identifiable verification method. Stable identifiers such as SC-001 are useful for downstream traceability. An LLD should reference inherited criteria and define any component-specific criteria without duplicating definitions unnecessarily.

Illustrative optimization-engine criteria:

| ID | Outcome | Verification |
|---|---|---|
| SC-001 | Preserve required solution feasibility | Regression suite |
| SC-002 | Meet the agreed P99 latency target | Representative benchmark |
| SC-003 | Preserve solution quality within approved tolerance | Objective-value comparison |
| SC-004 | No unauthorized consumer contract changes | Contract tests |

Do not invent numerical thresholds; label proposals and unresolved targets explicitly. Keep success criteria distinct from goals and validation strategy. Downstream story acceptance criteria, task planning, pre-CR checks and production verification should trace to the relevant success criteria.

## 10. Separation of engineering analysis and documentation

The skill must perform comprehensive analysis and discuss consequential recommendations with the engineer before design alignment, but document selectively. Exclude the decision-making process, exhaustive alternative comparisons, dimension assessments, routine rationale and reasoning transcripts from HLD and LLD documents. No mandatory decision register or separate reasoning artifact.

Include only information that helps reviewers understand or challenge the solution, helps implementers preserve required behavior, establishes constraints or contracts, or helps validate or operate the solution. Concise inline justification is appropriate only when necessary to understand or challenge a consequential choice. Material risks and accepted constraints must remain visible even when detailed deliberation is excluded.

Layer documentation for two audiences without creating duplicate sources:

- Solution overview: problem, scope, success criteria, selected solution, important constraints and risks; primary human review surface.
- Technical specifications: component behavior, interfaces, schemas, invariants, state transitions, failure semantics, validation expectations; implementation and targeted human review.
- Supporting artifacts: complex API schemas, state machines, diagrams or data models only when they add value; link from the design.

Human reviewers must still review consequential specifications. Appendices do not bypass approval.

### Appropriate LLD detail

An LLD must eliminate consequential implementation ambiguity without eliminating implementation freedom. Specify what must happen, what must never happen, externally observable contracts, critical algorithms or abstractions when necessary, and failure behavior. Do not prescribe routine private methods, loops, filenames or coding steps unless needed to satisfy a consequential constraint.

Example: for a dataset refresh, specify complete-version visibility, duplicate-event behavior, malformed-input rejection, preservation of the last successful dataset, safe retries and freshness monitoring where required. If versioned activation is selected, specify its contract; do not reproduce the full comparison of alternative refresh techniques. This is an illustrative contract, not a mandated architecture.

### Anti-slop rules

- No arbitrary page limits or mandatory verbosity.
- No generic best-practice prose, empty conditional sections or duplicated information.
- No routine decision justifications or fabricated alternatives.
- No unsupported assumptions, invented targets or speculative abstractions.
- No implementation task breakdown in the design.
- No omission of consequential detail just to reduce length.
- No hidden governance violations or unresolved blockers.

Optimize information density, correctness and review effort, not word count alone.

## 11. Progressive disclosure

Keep SKILL.md compact while retaining non-negotiable instructions and explicit loading conditions.

| Resource | When needed |
|---|---|
| SKILL.md | Every invocation |
| Governance constitution and dimension index | Every supported engineering invocation |
| Detailed standards and domain knowledge | Applicable scope, capabilities and risk; reevaluate as needed |
| Design philosophy | Initiation; keep compact |
| Engineering reasoning | Discovery and solution analysis |
| Interaction policy | Throughout discovery, alignment and design discussion; keep mandatory collaboration rules in SKILL.md |
| Design depth | Mode and specification-depth selection |
| Skeleton and applicability | Outline composition |
| Documentation quality | Composition and refinement |
| Design validation | Independent review |

Resolve shared dependencies by version through the runtime contract; do not assume hardcoded relative paths work universally. Avoid recursively loading the package, duplicating standards or requiring a separate orchestration step per reference. Measure overhead in evals.

## 12. Independent validation and acceptance

A fresh-context reviewer, where supported, receives the design, authoritative requirements, relevant upstream design, codebase evidence and the same pinned governance. The reviewer independently assesses applicability and does not receive the author's intermediate reasoning. If independent review is unavailable, disclose the limitation; do not misrepresent self-review as independent approval.

| Gate | Acceptance questions |
|---|---|
| Engineering quality | Correct, feasible, simple, appropriately scoped and compliant? |
| Specification quality | Consequential contracts, behavior, constraints and failure semantics defined? |
| Documentation quality | Appropriate abstraction, concise, high information density, no duplication or reasoning transcript? |
| SDLC readiness | Success criteria verifiable, upstream contracts preserved, human design alignment established and blocking ambiguities resolved for the intended stage? |

Use deterministic checks for mechanically verifiable requirements and independent semantic review for judgment-dependent concerns. Address findings within agreed boundaries, return consequential changes to human discussion, or mark the affected artifact blocked. Pre-document design alignment is mandatory and distinct from final artifact approval. Human approval and required gates belong to the SDLC workflow; instructions and model reviews alone cannot guarantee correctness or compliance. HLD approval is architectural approval, not automatically implementation authorization.

Downstream skills consume approved design contracts and success criteria rather than reconstructing decisions. If new evidence invalidates the design, revise and reapprove the affected portions under workflow policy.

## 13. Evaluation framework

Treat the skill as a maintained engineering product. Evaluate the unified approach against a baseline of separate skills or existing designs with identical inputs and reviewer criteria.

| Measure | Purpose |
|---|---|
| Design defects and severity | Engineering correctness |
| Applicable concerns missed | Dynamic engineering intelligence |
| Human review time and feedback | Reviewability |
| Downstream clarification and unauthorized deviation rates | Implementability |
| Unnecessary or duplicated content | Documentation quality |
| Abstraction errors | HLD/LLD boundary quality |
| Unnecessary interruptions and repeated questions | Interaction efficiency |
| Consequential decisions resolved with human agreement; premature formal documents | Collaboration and human decision ownership |
| Mandatory standards violations | Governance |
| Tokens, latency and cost | Efficiency |
| Traceable and verifiable success criteria | End-to-end verification |

Include simple component changes, distributed processing, new services, migrations, concurrency, optimization and complex cross-service changes. Include adversarial cases: missing requirements, conflicts with approved designs, unavailable governance, misleading code comments, irrelevant template sections, significant concerns absent from the dimension index, absent human alignment, requests to skip collaboration, user suggestions conflicting with standards, and validation findings requiring new consequential decisions. Evaluate whether simple features avoid needless discussion while complex features receive sufficient collaboration. Establish thresholds from the pilot and maintain regression scenarios.

## 14. Integration and implementation sequence

1. Baseline this proposal with team reviewers.
2. Reconcile earlier governance and SDLC examples that show separate HLD and LLD authoring skills; retain HLD and LLD as logical design stages.
3. Implement the compact SKILL.md, shared governance dependency and modular references.
4. Implement the adaptive skeleton, conditional applicability guidance and validation rubric.
5. Integrate runtime-dependent invocation, mandatory interactive alignment, independent review and final workflow approval gates.
6. Pilot, compare against the baseline, refine and review before team-wide adoption.

This proposal intentionally leaves exact runtime syntax, package resolution, verification mechanisms and quantitative targets to implementation and pilot evaluation. It does not install a skill or alter existing policies.

**Accelerate engineering thinking, not replace it. Investigate independently, design collaboratively, and document the agreed solution precisely.**
