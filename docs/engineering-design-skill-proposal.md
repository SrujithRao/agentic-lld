# Unified Engineering Design Skill — Proposal and Architecture Framework

**Status:** Proposed; revised collaborative design, clarification evidence, mode-specific skeletons and delivery contract; not an implemented skill.

**Scope:** Team-wide HLD, LLD and combined design authoring.

**Relationship to existing proposals:** This proposal supersedes the separate HLD and LLD authoring-skill layout illustrated in [Engineering Governance](engineering-governance.md) and [Engineering Governance Organization](engineering-governance-organization.md). It extends the design stages in the [Teamwide Agentic SDLC Framework](teamwide-agentic-sdlc-framework.md) to support a unified design capability. The [Engineering Governance Framework](engineering-governance-framework.md) and [Engineering Dimensions](engineering-dimensions-proposal.md) remain shared foundations; their policies are not duplicated or restricted to design.

## 1. Objective and success criteria

AI-assisted software development requires specifications precise enough for implementation agents, without increasing human review effort through unnecessary detail. The design skill must combine engineering correctness, independent engineering judgment, human decision ownership, reviewability and implementability. It is an interactive engineering design partner, not an autonomous design generator.

**Independent investigation. Collaborative design. Selective documentation. Precise specifications.**

Success criteria for the skill itself, to be measured in a pilot:

- Produce HLD, LLD and combined designs with a single authoring entry point and shared reasoning guidance.
- Identify applicable governance requirements and material feature-specific concerns beyond the predefined dimensions; present applicable, inapplicable and uncertain dimensions with concise reasons for human alignment before authoring.
- Produce a standalone, verifiable Success Criteria section in every formal design.
- Reduce unnecessary prose and human review effort without increasing consequential implementation ambiguity or missed design defects.
- Independently resolve discoverable information and formulate evidence-based recommendations; obtain explicit human answers for every genuinely open design decision and unverified design-affecting assumption before formal document generation.
- Retain lightweight, source-linked clarification and alignment evidence outside the design document for independent review.
- Preserve human decision ownership without requiring approval for every routine technical detail; adapt discussion depth to complexity, uncertainty and risk.
- Preserve approved upstream contracts, avoid duplicating inherited HLD content, and make unresolved blockers visible before implementation readiness.
- Validate fixed mode-specific headings and stable success-criteria references; deliver the artifact to the designated worktree and preserve drafts after failed review.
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
| Engineering knowledge | Dynamic discovery beyond predefined dimensions; human alignment on applicability |
| Templates | Fixed mode-specific outer skeletons and mandatory headings; adaptive conditional and feature-specific subsections |
| Success criteria | Mandatory standalone heading; reuse AC-NN convention and inherited IDs |
| Decision-making process | Excluded from design documents |
| Decision register | Not required; separate lightweight clarification evidence is required |
| Specification depth | Eliminate consequential implementation ambiguity while preserving implementation freedom |
| Validation | Independent semantic review plus applicable deterministic checks |
| Approval | Explicit human alignment on dimensions, open decisions and design before document generation; final human approval under the SDLC workflow |
| Delivery | Project-aware worktree, artifact path and commit policy; retain failed-review drafts |
| Efficiency | Progressive disclosure and risk-proportionate analysis |

Independent HLD and LLD skills could isolate context and specialize behavior, but introduce coordination and duplicated guidance. The unified approach is a hypothesis to validate empirically, not a proven performance advantage.

```mermaid
flowchart TD
    G[Shared engineering governance] --> D
    R[Requirements and upstream designs] --> D
    C[Codebase and system context] --> D
    D[Independent context discovery] --> S[Collaboratively align on problem and success criteria]
    S --> E[Independent engineering analysis and dimension discovery]
    E --> X[Present dimension applicability and obtain alignment]
    X --> H[Discuss open design questions and recommendations]
    H --> I{All open design choices confirmed and direction aligned?}
    I -->|Revise or investigate| E
    I -->|Awaiting human input| B[Await alignment or blocked]
    I -->|Yes| A[Select mode-specific skeleton and adaptive subsections]
    A --> O[Compose design in designated worktree]
    X -. Confirmed applicability .-> Q[Clarification and alignment evidence]
    H -. Confirmed answers .-> Q
    I -. Alignment confirmation .-> Q
    O --> M{Design mode}
    M --> HL[HLD]
    M --> LL[LLD]
    M --> CO[Combined]
    HL --> V[Independent validation]
    LL --> V
    CO --> V
    Q --> V
    V -->|Remediable findings| F[Preserve draft and remediate]
    F -->|New open design question| E
    F -->|Correction within confirmed design| O
    V -->|Blocking findings| K[Preserve draft and mark review failed or blocked]
    V -->|Pass| P[Human approval per workflow]
    P -->|Architecture approved; detail needed| LL2[Invoke same skill in LLD mode]
    LL2 --> D
    P -->|Implementation-ready design approved| Y[Deliver per project commit policy]
    Y --> N[Downstream SDLC skills]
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
        hld-skeleton.md
        lld-skeleton.md
        combined-skeleton.md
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
| SKILL.md | Entry point, mandatory behavior, execution workflow, alignment and delivery contracts, reference-loading rules |
| design-philosophy.md | Role-specific design principles and skill boundaries |
| engineering-reasoning.md | Investigation, dynamic dimensions, solution exploration, evidence and judgment |
| interaction-policy.md | Mandatory collaboration, dimension alignment, decision ownership, clarification record and escalation |
| design-depth.md | HLD, LLD and combined mode selection; abstraction and specification sufficiency |
| documentation-quality.md | Information density, readability, layered presentation and anti-slop rules |
| design-validation.md | Independent assessment, structural checks, alignment evidence, remediation and failed-draft preservation |
| hld-skeleton.md | Fixed HLD headings and adaptive subsections |
| lld-skeleton.md | Fixed LLD headings and HLD inheritance rules |
| combined-skeleton.md | Fixed Part A and Part B boundaries; shared content appears once |
| section-applicability.md | Conditional coverage and feature-specific outline construction |
| evals/ | Representative scenarios, quality rubrics and regression protection |

Consolidate small or overlapping reference files rather than creating unnecessary abstractions. No standalone decision-management module or decision-register template is required. Clarification evidence and delivery rules belong to the existing modules and workflow state; do not create additional mandatory design-document sections for them.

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

### Dimension applicability alignment

Before formal authoring, present a compact applicability assessment in the interactive conversation: each dimension in the shared index and each additional discovered concern must be classified as applicable, not applicable, or unresolved, with a concise feature-specific reason. Group related non-applicable items if their rationale is shared, but make every classification identifiable. Cite relevant standard IDs or system evidence where helpful. Invite the engineer to challenge, add or revise dimensions; mandatory applicability cannot be waived by agreement. Resolve uncertainties and confirm the resulting scope. Reassess affected dimensions when the design changes and obtain renewed alignment when applicability changes. Keep the assessment outside the HLD/LLD; retain only the confirmed applicability scope and evidence reference in workflow state.

## 5. Execution framework

1. Understand the requested outcome, scope, requirements and explicit design mode.
2. Resolve shared governance and independently investigate relevant code, architecture, dependencies, established patterns, tests and approved designs.
3. Collaboratively align on the problem, scope, requirements, constraints and feature success criteria before selecting a solution. Investigate discoverable gaps first.
4. Independently discover engineering dimensions and retrieve applicable standards and domain-specific knowledge. Present the applicable, non-applicable and unresolved dimensions with concise reasons; obtain human alignment on applicability.
5. Explore feasible solutions, material risks and unknowns. Formulate evidence-based recommendations and credible alternatives where they exist.
6. Discuss every genuinely open design decision and design-affecting unverified assumption with the engineer, providing a recommendation. Capture confirmed answers in lightweight clarification evidence. Follow already-approved constraints and established conventions without needless questions.
7. Agree on HLD, LLD or combined output. Revisit dimension applicability, success criteria and earlier answers when new evidence changes them.
8. Confirm the agreed design direction and all open design questions are resolved, with no outstanding alignment blockers. Record explicit confirmation; do not generate a formal design before this checkpoint.
9. Use the fixed mode-specific skeleton and adaptive subsections to compose the agreed design in the designated project worktree. Do not duplicate upstream HLD content.
10. Independently validate the artifact against requirements, governance, system evidence, fixed headings, criteria, and source-linked clarification and alignment evidence.
11. Preserve the draft on failed review. Correct issues within the agreed design; return to interaction for any new open design question or design change. Revalidate and present for final human approval.
12. Deliver the artifact according to the project path, worktree and commit policy. Mark only an appropriately validated and approved design as ready for downstream work.

The process is iterative, with no fixed clarification-round limit. New evidence can require renewed dimension, decision or design alignment. Continue safe independent investigation of unblocked work; unanswered questions and silence never constitute approval. If the engineer is unavailable before alignment, retain investigation findings and outstanding questions in conversation or workflow state, not a formal HLD/LLD based on guessed choices. A draft already generated after alignment must be retained if subsequent validation fails. Do not claim checks, decisions or approvals that were not performed or obtained.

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

The agent independently investigates authoritative sources, applies engineering standards, discovers relevant dimensions, evaluates approaches and formulates recommendations. The engineer owns every genuinely open design decision, not merely decisions the agent labels high risk. The agent follows verified facts, established conventions and previously approved design boundaries without asking redundant questions. Routine coding details that do not belong in the design are left to implementation. Challenge user proposals respectfully when engineering evidence suggests a better solution; mandatory policy conflicts follow the authorized exception process.

### Responsibilities and decision authority

| Responsibility | Ownership |
|---|---|
| Requirements, scope, constraints and success criteria | Human and agent collaboratively |
| Codebase, architecture and standards investigation | Agent independently |
| Dimension discovery and applicability recommendation | Agent independently |
| Dimension applicability alignment | Human and agent collaboratively |
| Solution exploration and evidence-based recommendations | Agent independently |
| Every genuinely open architectural or behavioral design question | Human, guided by agent |
| Verified existing constraints and established conventions | Agent follows authoritative evidence |
| Routine coding detail outside design scope | Downstream implementation |
| Formal design document generation | Agent, after explicit human alignment |
| Independent validation | Reviewer agent where supported |
| Final approval | Human under the SDLC workflow |

| Situation | Expected action |
|---|---|
| Discoverable fact | Investigate authoritative sources before asking |
| Existing approved decision or established applicable convention | Follow it; do not reopen without new evidence |
| Unverified assumption affecting the design, even if low-impact or reversible | Present recommendation and ask before adoption |
| Genuinely open design choice, even if agent is confident | Present recommendation and obtain explicit human agreement |
| Missing requirement, business semantics or success target | Clarify collaboratively |
| New dependency, changed contract, consistency guarantee or material risk | Discuss and resolve with authorized human decision-maker |
| Routine coding detail outside design scope | Leave to implementation |
| Mandatory governance conflict | Follow exception policy; block affected acceptance |

Do not use low risk, reversibility or routine labeling as a reason to silently settle an open design question. Distinguish open choices that affect the design from facts and established conventions that can be verified. Silence, generic instructions to design a feature, or agent confidence are not approval.

### Proportional interaction

| Feature complexity | Expected discussion |
|---|---|
| Simple | Briefly confirm scope, criteria, dimension applicability and proposed approach; resolve any open questions |
| Moderate | Discuss applicable dimensions, open design choices and behavioral contracts |
| Complex | Iteratively explore architecture, alternatives, trade-offs and component-level decisions |
| High-risk | Detailed collaboration and explicit agreement, with additional approvals as policy requires |

Do not force a fixed number of questions or rounds. Group related decisions when helpful, and ask further questions whenever new information creates an open design choice. Present the relevant evidence, applicable standards, viable alternatives where useful, the recommended answer and its implications. Invite the engineer to challenge, refine or approve it. Do not invent alternatives or ask users for discoverable facts.

### Mandatory checkpoints

1. Align on the problem, requirements, scope, constraints and success criteria.
2. Present and confirm dimension applicability, including inapplicable and unresolved concerns.
3. Resolve every open design choice and unverified design-affecting assumption interactively.
4. Confirm the agreed design direction and selected mode before generating a formal design.
5. Obtain final human approval following validation; return to discussion if review requires a new design choice.

For simple work, the first four checkpoints may be satisfied in one concise interaction if all required information and confirmations are explicit. Reuse existing approvals when they remain applicable. No one-round restriction applies. If human input is unavailable, continue safe investigation and present findings and pending questions; do not generate a formal design before alignment.

### Clarification and alignment evidence

Maintain a minimal clarification record as workflow state or supporting review metadata, not a design document section, separate engineering decision register or reasoning transcript. The record MUST be available to the independent reviewer. Capture:

- Confirmed scope, constraints, success criteria and their stable identifiers, or references to authoritative sources.
- Confirmed dimension applicability, including any exclusions and their concise reasons, or a reference to the confirmed assessment.
- Each open design question, its confirmed answer, and a reference to the actual human confirmation (message, approved requirement or authorized review event).
- Outstanding questions or blockers; never mark unanswered items confirmed.
- Explicit design-direction and mode confirmation, with a reference to the confirmed design summary or revision, and the evidence revision used for authoring.

Example: "Is stale data acceptable? — Up to 24 hours — confirmation message reference." Retain only the outcome and provenance needed for review; do not persist exhaustive alternatives, rationale or deliberation. The record may be implemented using existing workflow/session state rather than requiring a new committed file. The runtime must make confirmation evidence accessible and attributable; an author assertion of approval without evidence is insufficient. If confirmation evidence is missing or stale, the alignment gate cannot pass. Update affected entries and obtain renewed confirmation when design choices change.

Core collaboration and pre-document alignment rules MUST be present directly in SKILL.md. Use conversation for engineering recommendations and discussion, and the formal document for the agreed solution and precise specifications. Where supported, enforce alignment and approval state through the workflow rather than relying on agent self-attestation.

## 8. Fixed mode-specific skeletons with adaptive content

The skeleton is a minimum documentation contract, not a blueprint for engineering reasoning. Reason about the feature first. Keep mandatory outer headings stable for deterministic validation while permitting conditional and dynamically discovered subsections beneath them. Do not merge, rename or omit mandatory headings. The skeleton must not limit engineering coverage.

### HLD-only skeleton

Mandatory headings, in order:

1. Context and Problem Statement
2. Goals and Non-Goals
3. Success Criteria
4. Requirements and Constraints
5. Proposed Architecture
6. Validation Strategy
7. Risks and Open Questions

### LLD-only skeleton

Mandatory headings, in order:

1. Design Context
2. Success Criteria
3. Detailed Design
4. Validation Strategy
5. Risks and Open Questions

If an approved HLD exists, Design Context contains a precise reference to that HLD (version or commit when available), the LLD's component/change scope and any authorized refinements. Do not repeat HLD context, goals, requirements, system architecture or approved decisions. Reference inherited requirements and criteria where relevant; document only new or refined constraints, behaviors and specifications. If the LLD has no upstream HLD, include the minimum context, goals, requirements, constraints and existing architectural boundaries required to make it independently understandable under Design Context. Escalate unresolved architecture rather than silently inventing it.

### Combined skeleton

Use fixed outer headings Part A — High-Level Design and Part B — Low-Level Design. The mandatory headings are nested under the corresponding part:

| Part A — High-Level Design | Part B — Low-Level Design |
|---|---|
| Context and Problem Statement | Success Criteria |
| Goals and Non-Goals | Detailed Design |
| Success Criteria | Validation Strategy |
| Requirements and Constraints | Risks and Open Questions |
| Proposed Architecture | |
| Validation Strategy | |
| Risks and Open Questions | |

Part A defines shared context, requirements and architecture once. Part B references Part A and adds component-level criteria, behavioral contracts and validation; do not repeat Part A text or redefine criteria. The validation and risks headings address their respective abstraction levels. Where no additional material risk is known, state that briefly rather than inventing one.

These exact headings are proposed for the unified skill and must be reconciled with the existing lld-writer contract before implementation. The three templates share one conceptual framework, one heading contract per mode and one applicability guide; they must not duplicate standards or engineering reasoning instructions.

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

The agent MUST introduce additional feature-specific coverage when required even if the templates or standards do not mention it. Conditional and discovered sections may be added, renamed, reorganized or integrated into the relevant mandatory section. Do not create empty conditional sections to demonstrate that a dimension was considered. Mandatory headings remain fixed; their content may reference authoritative inherited specifications where appropriate. Deterministic heading checks establish structural conformance only; independent semantic review assesses coverage and sufficiency.

## 9. Feature success criteria contract

Every formal HLD, LLD or combined design MUST contain a standalone Success Criteria section. Establish and agree on criteria with the engineer before solution exploration; refine them collaboratively as facts emerge.

Criteria must be specific, measurable or behaviorally verifiable, relevant, grounded in requirements or authorized constraints, traceable, and tied to an identifiable verification method. Use the existing AC-NN identifier convention (for example, AC-01) for stable downstream traceability, subject to verification against the existing lld-writer contract before implementation. Do not introduce a parallel SC namespace. Preserve inherited identifiers and definitions; allocate unique new IDs according to the project convention for additional criteria. An LLD references inherited criteria and defines component-specific criteria without duplicating or redefining them. In combined mode, Part B references Part A criteria and adds only new criteria.

Illustrative optimization-engine criteria:

| ID | Outcome | Verification |
|---|---|---|
| AC-01 | Preserve required solution feasibility | Regression suite |
| AC-02 | Meet the agreed P99 latency target | Representative benchmark |
| AC-03 | Preserve solution quality within approved tolerance | Objective-value comparison |
| AC-04 | No unauthorized consumer contract changes | Contract tests |

Do not invent numerical thresholds; label proposals and unresolved targets explicitly. Keep success criteria distinct from goals and validation strategy. Downstream story acceptance criteria, task planning, pre-CR checks and production verification should trace to the relevant success criteria.

## 10. Separation of engineering analysis and documentation

The skill must perform comprehensive analysis and discuss consequential recommendations with the engineer before design alignment, but document selectively. Exclude the decision-making process, exhaustive alternative comparisons, dimension assessments, routine rationale and reasoning transcripts from HLD and LLD documents. No mandatory decision register or separate reasoning artifact. The minimal clarification and alignment evidence defined in section 7 is required review metadata, not an engineering reasoning artifact and not part of the design document.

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
| Selected mode-specific skeleton and applicability guide | Outline composition; load only the selected mode |
| Documentation quality | Composition and refinement |
| Design validation | Independent review |

Resolve shared dependencies by version through the runtime contract; do not assume hardcoded relative paths work universally. Avoid recursively loading the package, duplicating standards or requiring a separate orchestration step per reference. Measure overhead in evals.

## 12. Independent validation and acceptance

A fresh-context reviewer, where supported, receives the design, authoritative requirements, relevant upstream design, codebase evidence, the same pinned governance and the source-linked clarification and alignment evidence defined in section 7. The reviewer independently assesses applicability, compares the proposed design and criteria with confirmed human answers, and checks for unconfirmed design choices or stale approvals. The reviewer does not receive the author's intermediate reasoning. Missing or inaccessible alignment evidence blocks the alignment gate; do not infer agreement from the document or author assertions. If independent review is unavailable, disclose the limitation; do not misrepresent self-review as independent approval.

| Gate | Acceptance questions |
|---|---|
| Engineering quality | Correct, feasible, simple, appropriately scoped and compliant? |
| Specification quality | Consequential contracts, behavior, constraints and failure semantics defined? |
| Documentation quality | Fixed mode-specific headings present, appropriate abstraction, concise, no duplicated HLD content or reasoning transcript? |
| Human alignment | Confirmed dimensions, answers to every open design question, and explicit direction/mode approval supported by current evidence; no contradictory or unconfirmed design choices? |
| SDLC readiness | Success criteria verifiable with stable AC identifiers, upstream contracts preserved and blocking ambiguities resolved for the intended stage? |

Use deterministic checks for mechanically verifiable requirements (including mandatory headings and Part A/Part B structure, unique criteria identifiers and resolvable inherited references where supported) and independent semantic review for judgment-dependent concerns. Address corrections within confirmed boundaries, return every newly opened design decision to human discussion, or mark the affected artifact blocked. Preserve the generated draft if review fails. Pre-document design alignment is mandatory and distinct from final artifact approval. Human approval and required gates belong to the SDLC workflow; instructions and model reviews alone cannot guarantee correctness or compliance. HLD approval is architectural approval, not automatically implementation authorization.

Downstream skills consume approved design contracts and success criteria rather than reconstructing decisions. If new evidence invalidates the design, revise and reapprove the affected portions under workflow policy.

### Artifact delivery contract

Resolve the designated project worktree, target branch, document path, filename and commit policy from the invocation, project profile or existing repository conventions. Confirm unresolved delivery choices rather than guessing. Do not hardcode project-specific paths or create, switch, overwrite or commit unrelated worktrees/files without authorization. Write the formal design only after alignment; retain the actual file in the designated worktree when review fails, with review state and blocking findings available in workflow metadata. Report its path and review status; do not delete the draft, silently discard findings, or represent it as approved. Remediate and revalidate; if the fix requires a new design choice, return to discussion first.

After successful validation, present the artifact for final human approval. Commit the design to the designated branch/worktree at the point authorized by project workflow policy (including draft commits only if explicitly permitted, clearly labeled and blocked from downstream acceptance). Do not bypass required approvals or claim a commit that was not made. Return the artifact path, branch/worktree, review and approval status, and commit SHA when committed. A draft or failed-review commit is not implementation authorization. Exact project paths and commit timing must be resolved from the actual lld-writer/project contract before integration.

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
| All open design questions resolved with human evidence; premature formal documents | Collaboration and human decision ownership |
| Applicable/non-applicable dimensions visible and confirmed | Dimension alignment |
| Reviewer can verify confirmations without author reasoning | Clarification evidence |
| Required headings, criteria ID compatibility and HLD inheritance | Structural and downstream compatibility |
| Correct worktree/path/commit and retained failed-review drafts | Artifact delivery |
| Mandatory standards violations | Governance |
| Tokens, latency and cost | Efficiency |
| Traceable and verifiable success criteria | End-to-end verification |

Include simple component changes, distributed processing, new services, migrations, concurrency, optimization and complex cross-service changes. Include adversarial cases: missing requirements, conflicts with approved designs, unavailable governance, misleading code comments, irrelevant template sections, significant concerns absent from the dimension index, absent human alignment, requests to skip collaboration, user suggestions conflicting with standards, unconfirmed low-risk assumptions, missing clarification evidence, absent dimension alignment, LLD duplication of HLD, incompatible criteria IDs, invalid heading structure, failed review with draft retention, incorrect worktree/commit targets, and validation findings requiring newly opened design decisions. Evaluate whether simple features avoid needless discussion while complex features receive sufficient collaboration. Establish thresholds from the pilot and maintain regression scenarios.

## 14. Integration and implementation sequence

1. Baseline this proposal with team reviewers.
2. Reconcile earlier governance and SDLC examples that show separate HLD and LLD authoring skills; retain HLD and LLD as logical design stages.
3. Implement the compact SKILL.md, shared governance dependency and modular references.
4. Verify the existing lld-writer heading, AC-NN identifier and delivery contracts; implement the three fixed mode-specific skeletons, conditional applicability guidance and structural/semantic validation rubric.
5. Integrate runtime-dependent invocation, mandatory dimension and decision alignment, source-linked clarification evidence, independent review, project-aware artifact delivery and final workflow approval gates.
6. Pilot, compare against the baseline, refine and review before team-wide adoption.

This proposal intentionally leaves exact runtime syntax, package resolution, verification mechanisms and quantitative targets to implementation and pilot evaluation. The existing lld-writer source was not located in accessible repository search; exact heading names, AC-NN formatting, worktree/commit conventions and evidence-storage integration must be verified against that contract before implementation. The proposal resolves the visible conflict requirements conceptually; it does not claim compatibility testing or cover obscured feedback. It does not install a skill or alter existing policies.

**Accelerate engineering thinking, not replace it. Investigate independently, design collaboratively, and document the agreed solution precisely.**
