# Engineering Dimensions — Teamwide SDLC Proposal

Status: Proposed for discussion with engineering agents. Not an approved policy.

## Approach

A dimension identifies an aspect of engineering quality to consider; a standard defines an expectation to satisfy when applicable; engineering judgment determines the appropriate solution. For example, concurrency is a dimension, preventing unsafe shared-state mutation is a standard, and choosing optimistic versus pessimistic locking is a judgment call.

Dimensions govern all development activities, from requirements discovery through production verification. They are not mandatory artifact headings or compliance reports.

The original 16 dimensions are a strong technical foundation but primarily emphasize design, implementation and operations. Broaden them to cover requirements, planning, traceability and safety explicitly.

Reference perspectives: IEEE SWEBOK V4 (software engineering discipline), ISO/IEC 25010:2023 (product quality model), and AWS Well-Architected (architecture and operational quality). These are complementary, not exhaustive. The following taxonomy is a proposal, not a direct reproduction or formal conformance mapping.

## Proposed dimensions

| ID | Dimension | Considerations |
|---|---|---|
| ENG-01 | Requirements and business alignment | Completeness, ambiguity, scope, business value |
| ENG-02 | Interfaces and contracts | Boundaries, ownership, interoperability, dependencies |
| ENG-03 | Functional correctness | Business rules, invariants, edge cases |
| ENG-04 | Reliability and recovery | Availability, fault tolerance, degradation, recovery |
| ENG-05 | Concurrency and consistency | Race conditions, atomicity, ordering, idempotency |
| ENG-06 | Data integrity and lineage | Validation, provenance, retention, lifecycle |
| ENG-07 | Performance | Latency, throughput, CPU, memory, I/O |
| ENG-08 | Scalability and resource efficiency | Capacity, growth, cost, sustainability |
| ENG-09 | Observability | Metrics, logging, tracing, diagnosability |
| ENG-10 | Operability | Ownership, alarms, runbooks, incident response |
| ENG-11 | Security, privacy and compliance | Access control, secrets, trust boundaries, regulatory constraints |
| ENG-12 | Change safety | Rollout, rollback, migrations, compatibility, retirement |
| ENG-13 | Build and configuration | Reproducibility, dependency management, supply chain |
| ENG-14 | Environment management | Isolation, parity, configuration drift |
| ENG-15 | Testability and verification | Test coverage, acceptance criteria, verification evidence |
| ENG-16 | Maintainability and evolvability | Simplicity, cohesion, coupling, extensibility, technical debt |
| ENG-17 | Usability and accessibility | Consumer experience, clarity, accessibility, actionable outputs |
| ENG-18 | Traceability | Requirements → design → implementation → verification → deployment |
| ENG-19 | Execution and integration | Task dependencies, parallelizability, integration readiness |
| ENG-20 | Safety and impact | Harmful outcomes, business impact, safeguards, blast radius |

## Rationale for changes

- Separate lifecycle traceability from data lineage: proving that a requirement was implemented and verified differs from establishing which inputs and code version produced an output.
- Separate safety from correctness: a system may satisfy its specification while producing harmful business outcomes if the specification is incomplete.
- Explicitly include design principles under maintainability and evolvability, without restricting their applicability to that dimension.
- Include execution and integration because parallel agents need stable contracts, explicit dependencies and integration readiness.
- Include requirements alignment because technically excellent software can still solve the wrong problem.

## Dimension definition contract

Each detailed dimension should define its objective, applicability signals, guiding questions, mandatory standards, preferred principles, trade-off guidance, verification methods and anti-patterns. Examples are illustrative rather than exhaustive.

### Example: ENG-16 — Maintainability and evolvability

**Objective:** Produce software that is easy to understand, modify, extend, test and maintain without unnecessary complexity.

**Guiding questions:** Does the solution introduce unnecessary coupling? Are responsibilities appropriately separated? Can existing components be reused without compromising their responsibilities? Does an abstraction solve an actual problem? How localized would future changes be?

**Preferred principles:** SOLID, DRY, KISS, YAGNI, composition over inheritance, high cohesion and low coupling.

**Trade-off guidance:** Do not introduce an abstraction merely to satisfy a design principle. Prefer a simpler concrete implementation when no meaningful variation or extension requirement exists. Accept additional complexity only when supported by requirements, architectural constraints or credible engineering benefits.

**Verification:** Examine dependency boundaries, responsibility allocation, change isolation and unnecessary abstractions.

## Applicability across the SDLC

Illustrative default emphasis: P = primary focus, C = contextual, I = usually indirect. Actual applicability depends on the change, not just the stage. Indirect does not mean exempt. Planning includes stories and tasks; deployment includes post-deployment verification.

| Dimension | Requirements | HLD | LLD | Planning | Code | Review | Test | Deploy |
|---|---|---|---|---|---|---|---|---|
| ENG-01 | P | P | P | P | C | C | P | C |
| ENG-02 | C | P | P | P | P | P | P | C |
| ENG-03 | P | P | P | C | P | P | P | P |
| ENG-04 | C | P | P | C | P | P | P | P |
| ENG-05 | C | P | P | P | P | P | P | C |
| ENG-06 | C | P | P | C | P | P | P | P |
| ENG-07 | P | P | P | C | P | P | P | P |
| ENG-08 | C | P | P | I | C | C | P | P |
| ENG-09 | C | P | P | C | P | P | C | P |
| ENG-10 | C | P | P | C | C | C | C | P |
| ENG-11 | P | P | P | C | P | P | P | P |
| ENG-12 | C | P | P | P | P | P | P | P |
| ENG-13 | I | C | C | C | P | P | P | P |
| ENG-14 | I | C | C | C | C | C | P | P |
| ENG-15 | P | C | P | P | P | P | P | P |
| ENG-16 | I | P | P | C | P | P | C | I |
| ENG-17 | P | C | P | C | P | P | P | C |
| ENG-18 | P | P | P | P | P | P | P | P |
| ENG-19 | I | C | C | P | P | C | C | C |
| ENG-20 | P | P | P | C | P | P | P | P |

An implementation agent working on a critical distributed transaction may require deeper concurrency reasoning than an HLD agent. Risk, complexity, uncertainty and reversibility determine depth.

## Packaging and overhead

    engineering-governance/
      constitution.md
      dimensions.md
      decision-framework.md
      dimensions/
        ENG-01-requirements.md
        ENG-02-contracts.md
        ...
        ENG-16-maintainability.md
        ENG-20-safety.md

Inject the constitution and compact dimension index into every supported engineering invocation. The index should provide one-line objectives and applicability signals. Load detailed dimension files selectively. Avoid redundant upstream reasoning and use deterministic checks where possible. Measure overhead and quality before finalizing budgets.

## Universal agent instruction

Consider all engineering dimensions relevant to the assigned work.

Apply mandatory standards wherever applicable. Treat preferred principles as engineering defaults rather than absolute rules.

Evaluate engineering dimensions holistically. Where dimensions or principles conflict, exercise evidence-based judgment and select the most appropriate trade-off given the requirements, existing architecture, constraints and risk.

Do not maximize individual dimensions at the expense of overall engineering quality.

Scale the depth of analysis and verification according to complexity, impact, uncertainty and reversibility.

Do not limit engineering considerations to the explicitly enumerated dimensions when additional concerns are relevant.

Engineering dimensions are governing considerations, not mandatory sections in the resulting artifact. Surface only material decisions, risks, deviations and verification evidence.

Never silently compromise a mandatory engineering standard.

## Enforcement boundaries

| Expectation | Mechanism |
|---|---|
| Agent receives dimension index | Runtime context injection |
| Applicable standards are loaded | Policy resolver and applicability checks |
| Mandatory machine-verifiable rules pass | Automated validators |
| Consequential trade-offs are justified | Independent review |
| Every engineering judgment is correct | Cannot be guaranteed |

Do not require a 20-dimension compliance report. Dimensions govern consideration, standards govern expectations, and the decision framework governs judgment.

## Next steps and review questions

Finalize the taxonomy before defining individual standards. Challenge omissions, overlaps, granularity, applicability across every SDLC stage and the cost of loading the index. Evaluate whether safety, traceability and execution should remain independent dimensions. Define guiding questions and verification expectations only after agreement.

This proposal does not modify existing governance policy or implement enforcement. The taxonomy and emphasis matrix are illustrative and have not been validated through agent evaluations.

Related: [Teamwide Agentic SDLC Framework](teamwide-agentic-sdlc-framework.md), [Engineering Governance Framework](engineering-governance-framework.md), [Engineering Governance](engineering-governance.md).
