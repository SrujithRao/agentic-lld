# Engineering Governance Organization

**Status:** Proposed — organization and skill integration design

**Related:** [Engineering Governance](engineering-governance.md), [Engineering Governance Framework](engineering-governance-framework.md), [Engineering Dimensions](engineering-dimensions-proposal.md), [Teamwide Agentic SDLC Framework](teamwide-agentic-sdlc-framework.md).

## 1. Objective

Organize engineering governance as a reusable, versioned dependency for every development skill, from requirements gathering through HLD, LLD, story and task planning, implementation, testing, pre-CR validation, code review, deployment verification and acceptance.

Governance must shape engineering judgment without creating repetitive compliance prose, excessive context loading, or a separate orchestration step for every skill.

**Core principles govern how agents make decisions. Dimensions identify what they must consider. Standards define the expectations they must satisfy. Skills define how they perform their assigned work. Workflows define when that work occurs.**

## 2. Governance layers

| Layer | Responsibility | Loading strategy |
|---|---|---|
| L0: Core principles (constitution) | Universal constraints and engineering judgment defaults | Every supported engineering invocation |
| L0: Dimension index | Compact inventory of quality concerns and applicability signals | Every supported engineering invocation |
| L1: Engineering standards | Domain-specific expectations, trade-offs and verification | Based on scope, capabilities and risk |
| L2: Knowledge | Detailed patterns, anti-patterns and examples | On demand |

The core principles are the existing governance constitution, not a second policy file. The dimension index is a navigation aid, not a checklist to reproduce in artifacts. Standards may address multiple dimensions; a dimension may reference multiple standards. Do not duplicate authoritative rules to make the taxonomy fit.

## 3. Core principles

Core principles are universal engineering expectations, independent of lifecycle stage, project, programming language and agent runtime. They establish the decision-making philosophy for every engineering skill.

| Principle | Expected behavior |
|---|---|
| Requirements-driven | Tie material decisions to requirements, acceptance criteria or authorized constraints. Do not invent requirements. |
| Simplicity | Prefer the simplest adequate solution, not the solution with the fewest lines of code. |
| Correctness first | Preserve required behavior, invariants and data integrity; do not trade mandatory correctness away for speed. |
| Evidence-based decisions | Inspect authoritative artifacts, existing architecture, code and relevant measurements. Distinguish evidence from assumptions. |
| Engineering excellence | Consider the full set of relevant dimensions and improve overall quality within constraints. |
| Pragmatism | Avoid speculative extensibility, unnecessary infrastructure and abstractions without a meaningful purpose. |
| Trade-off reasoning | Compare viable alternatives for consequential decisions and explain the decisive evidence and accepted trade-offs. |
| Architectural consistency | Respect approved contracts and existing patterns unless evidence warrants an authorized change. |
| Scope discipline | Avoid unrelated changes and preserve the altitude and responsibility of the assigned artifact. |
| Verification | Validate outcomes against acceptance criteria and applicable standards; never claim unperformed checks passed. |
| Security by default | Respect authorization, privacy, credential protection and other non-waivable security constraints. |
| Proportionality | Scale reasoning, retrieval and verification to complexity, risk, uncertainty and reversibility. |

These are explanatory principles for the existing constitution; the runtime constitution should remain compact. Where a principle contains a mandatory obligation, the normative policy must express that obligation explicitly.

### Normative strength

- **MUST / MUST NOT (invariants and mandatory standards):** required when applicable. A non-waivable invariant cannot be overridden by a skill or project. A conflict blocks affected acceptance pending authorized resolution.
- **SHOULD / SHOULD NOT (principles and preferred practices):** expected defaults. Departures require proportionate, evidence-based justification when material.
- **MAY (discretionary techniques):** available when appropriate; no obligation to use them.

Not every best practice is mandatory. SOLID, DRY, KISS, YAGNI, composition over inheritance, and similar guidance inform maintainability decisions; they are not reasons to introduce unnecessary abstractions.

Mandatory does not mean automatically enforceable. Policy classification and verification mechanism are separate concerns.

## 4. Dimensions and standards

A dimension is a quality consideration, not a rule. A standard is a concrete normative expectation associated with one or more dimensions. A technique is one possible way to satisfy that expectation.

| Dimension | Example standard | Judgment call |
|---|---|---|
| ENG-05 Concurrency and consistency | MUST prevent unsafe shared-state mutation where concurrent access is possible. | Optimistic locking, pessimistic locking, immutable state or serialized execution. |
| ENG-16 Maintainability and evolvability | SHOULD keep responsibilities cohesive and dependencies explicit. | Concrete implementation versus an abstraction; composition versus inheritance. |
| ENG-04 Reliability and recovery | MUST define handling of material dependency failures where they can affect required behavior. | Retry, degrade, fail fast or recover asynchronously. |
| ENG-15 Testability and verification | MUST establish evidence for applicable acceptance criteria. | Unit, integration, contract, end-to-end or operational checks. |

These are illustrative standards, not newly approved policy. Preserve the existing ENG-01 through ENG-20 taxonomy in the dimensions proposal; finalize that taxonomy and review specific rules before treating them as approved.

Each detailed standard should have a stable ID, associated dimension IDs, objective, applicability and exclusions, normative strength, expectation, verification method, and concise trade-off guidance. Examples and patterns belong in optional knowledge when they become lengthy. Keep authoritative rule text in one location.

### Holistic evaluation

A design should not maximize every dimension independently. For a feature processing 1,000 requests a day, synchronous processing might be the best fit if latency, correctness and reliability requirements are satisfied. A queue or distributed event architecture could improve buffering or failure isolation but would introduce delivery semantics, operational complexity and eventual consistency. The dimensions guide comparison; core principles guide the selection of the simplest adequate solution. Workload alone does not determine the architecture.

## 5. Proposed package organization

```text
team-development/
  governance/
    README.md
    core/
      constitution.md
      decision-framework.md
      dimensions.md
    engineering.toml
    standards/
      contracts.md
      correctness.md
      reliability.md
      concurrency.md
      data-integrity.md
      performance.md
      security.md
      maintainability.md
      testing.md
      observability.md
      ...                         # Cover remaining approved dimensions
    knowledge/
      patterns/
      anti-patterns/
      examples/
  skills/
    requirements/SKILL.md
    hld/SKILL.md
    lld/SKILL.md
    story/SKILL.md
    task-planning/SKILL.md
    implementation/SKILL.md
    testing/SKILL.md
    pre-cr/SKILL.md
    code-review/SKILL.md
    deploy-verification/SKILL.md
    acceptance/SKILL.md
  workflows/
    development.yaml
  validators/
  evals/
```

This is a logical distribution layout, not the existing repository tree. The governance package can also be distributed independently, provided skills can resolve a pinned version of it. A directory listing is not a runtime integration contract.

The existing framework proposes TOML for the registry; retain it here to avoid a second source of applicability configuration. YAML would also work, but only one registry format should be authoritative. Registry syntax and package resolution are implementation decisions, not policy requirements.

## 6. How every skill references governance

Every development skill declares the same logical governance dependency. Use a short standard contract in each SKILL.md; do not copy the constitution or standards into the skill.

Illustrative SKILL.md section:

```markdown
## Engineering governance

Resolve the shared engineering-governance dependency at the
workflow's pinned policy version.

Consume the mandatory constitution and compact dimension index.
Use the policy registry to identify applicable standards based on
scope, affected contracts, capabilities, and risk. Load required
standards; investigate unresolved applicability and reevaluate
when the scope changes.

Apply the standards throughout execution and validation.
Resolve material trade-offs using the decision framework.
Keep engineering dimensions out of mandatory artifact headings.
Do not silently waive mandatory standards.

If required governance resources or verification are unavailable,
report the blocker and do not mark the affected work accepted.
```

The logical dependency must resolve to the actual installed package through a runtime adapter or verified configuration. Do not assume a relative path from SKILL.md works in every installation. Avoid hardcoded machine paths, model-specific conventions and separate copies of the policy.

A skill-only integration provides guidance when the skill is invoked; it cannot guarantee invocation or compliance. For stronger enforcement, the runtime gateway described in the governance framework supplies the pinned mandatory context and governs supported parent and child invocations. A standalone governance skill is not required. Updating every project's CLAUDE.md or AGENTS.md is not a prerequisite for this proposed integration.

## 7. Applicability and progressive disclosure

Use a compact registry to map capabilities and risk signals to standard references and checks. Example only:

```toml
[policy]
version = "1.0.0"
core = ["core/constitution.md", "core/dimensions.md"]

[standards.concurrency]
reference = "standards/concurrency.md"
dimensions = ["ENG-05"]
capabilities = ["shared-state", "parallel-execution", "locking"]
checks = ["concurrency-review"]

[standards.persistence]
reference = "standards/data-integrity.md"
dimensions = ["ENG-06"]
capabilities = ["database", "migration", "transactions"]
checks = ["data-integrity-review"]
```

Capability signals are not exhaustive keyword rules. Every invocation receives the core policy and considers the dimension index. Known capability mappings should be resolved deterministically where possible; agents investigate unfamiliar risks and request additional standards. A missing match does not establish non-applicability. The agent must not use self-declared non-applicability to bypass a required check.

Universal correctness, authorization and security obligations remain mandatory regardless of what optional detail is loaded.

## 8. Execution lifecycle

```mermaid
flowchart TD
  S[Development skill invoked] --> P[Resolve pinned governance]
  P --> C[Load constitution and dimension index]
  C --> A[Resolve applicability]
  A --> L[Load required standards]
  L --> X[Execute skill with engineering judgment]
  X --> V[Risk-appropriate validation]
  X -. New risks discovered .-> A
  V -->|Pass| O[Accept artifact]
  V -->|Remediable failure| X
  V -->|Unresolved blocker| E[Escalate]
```

The independent reviewer consumes the same pinned governance but determines applicability and findings independently from the artifact, requirements, upstream contracts and codebase evidence. For HLD and LLD, use fresh reviewer context without the author's intermediate reasoning. For other activities, scale independent review to risk and policy requirements.

The author should not approve its own artifact where independent approval is mandatory. A successful reviewer assessment is still probabilistic, not proof of correctness.

## 9. Enforcement and overhead

| Mechanism | What it establishes |
|---|---|
| Skill governance contract | Explicit instruction to consume governance |
| Versioned registry and context loader | Required policy resources resolved and supplied in controlled paths |
| Deterministic checks, tests and CI | Specific measurable rules and properties |
| Independent semantic review | Evidence-based assessment of design and judgment |
| Acceptance gate | Required evidence is present, current and passing before supported progression |
| Authorized owner | Resolution of conflicts and permitted exceptions |

Instructions alone cannot guarantee compliance. A runtime can enforce loading, checks and acceptance conditions only within paths it controls. Missing mandatory resources, stale evidence and unresolved blockers must not be converted into passes. Do not claim enforcement for unsupported entry points.

Keep L0 compact and stable (the existing 300–500 token constitution target is an initial budget, not a guarantee). Measure the dimension index separately. Cache immutable policy by version and digest; load L1 selectively, L2 on demand; reuse valid evidence and avoid reconsidering approved decisions without new facts. Use deterministic checks for measurable properties rather than additional model calls where possible. Track latency, tokens, rework and defect detection against a comparable baseline.

Engineering considerations belong in actual decisions, designs, code and tests, not a twenty-dimension compliance report. Record material decisions, exceptions, risks and evidence only where useful. An LLD remains a design artifact, not an implementation task list.

## 10. Ownership and next steps

Governance maintainers own the constitution, dimension taxonomy, standards and registry. Skill maintainers own role-specific instructions and output contracts. Workflow maintainers own sequencing and acceptance gates. Project profiles provide project-specific context and verification steps, but cannot silently weaken mandatory shared policy.

Pin governance revisions for a workflow. Changes require review and regression evaluation. Define the owner, scope and expiry of authorized exceptions; non-waivable constraints remain non-waivable.

Implementation sequence: finalize the dimension taxonomy; consolidate the compact constitution; define stable standard IDs and applicability; add the common skill dependency contract; validate package resolution and runtime gates; pilot on representative low- and high-risk development tasks before broader rollout.

This document refines package organization and skill references in the existing governance proposals. It does not create the actual policy files, change existing skills, implement the resolver, or establish runtime enforcement. Those remain separate implementation work.
