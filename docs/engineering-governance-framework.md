# Engineering Governance Framework

**Status:** Proposed v1.0  
**Related:** [Engineering Governance](engineering-governance.md)

## 1. Objective

Provide a reusable, runtime-independent engineering foundation for HLD, LLD, task planning, implementation, integration and review agents. Centralize engineering policy without centralizing execution or imposing heavyweight reasoning on routine work.

The governance document defines policy and philosophy. This document defines the framework architecture, interfaces, lifecycle and acceptance criteria. It is a design, not a deployed implementation.

## 2. Design requirements

- A single versioned source of engineering policy, independent of individual skills.
- Mandatory core context for every supported engineering agent and subagent.
- Selective retrieval of domain standards and optional knowledge.
- Evidence-based engineering judgment proportional to risk.
- Deterministic enforcement wherever feasible, independent semantic review where required.
- No mandatory engineering compliance prose in downstream artifacts.
- No redundant reconsideration of approved upstream decisions without new evidence.
- Runtime portability, reproducibility and measurable overhead.

## 3. Architecture

```mermaid
flowchart TD
    S[Skill or subagent invocation] --> G[Invocation gateway]
    P[Versioned policy repository] --> R[Policy resolver]
    G --> R
    R --> L[Context loader]
    L --> A[Agent execution]
    A --> V[Validation gate]
    V -->|Pass| O[Accepted artifact]
    V -->|Remediable failure| A
    V -->|Unresolved blocker| E[Escalation]
    A -. On-demand references .-> P
```

The framework is a dependency of skills, not a skill itself. Runtime adapters connect the framework to agent invocation and artifact acceptance. The policy package does not own the HLD, LLD, planning or coding workflow.

## 4. Proposed package layout

```text
engineering-governance/
  README.md
  AGENTS.md
  engineering.toml
  core/
    constitution.md
    decision-framework.md
  standards/
    design.md
    api.md
    security.md
    reliability.md
    concurrency.md
    testing.md
    observability.md
    data-integrity.md
  knowledge/
    design-patterns.md
    anti-patterns.md
  runtime/
    policy_resolver.py
    context_loader.py
    validation_gate.py
    adapters/
  schemas/
    invocation.schema.json
    validation.schema.json
  evals/
    scenarios/
    regression_tests/
```

This is a proposed standalone package layout. Python and TOML are illustrative implementation choices; the interfaces do not require a specific language or agent provider.

## 5. Component responsibilities

| Component | Responsibility |
|---|---|
| Constitution | Compact universal policy; mandatory constraints and engineering defaults |
| Decision framework | Contextual alternative evaluation and trade-off rationale |
| Standards | Domain-specific rules, applicability and verification expectations |
| Knowledge base | Optional patterns, anti-patterns and worked examples |
| Registry | Policy version, reference locations, applicability and required checks |
| Policy resolver | Resolve pinned policy and applicable standards; reject invalid or missing required references |
| Context loader | Construct minimal agent context and deduplicate references |
| Invocation gateway | Ensure supported parent and child agents receive required context |
| Validation gate | Evaluate required evidence and block acceptance when necessary |
| Runtime adapters | Connect invocation and acceptance controls to actual agent runtimes |
| Evaluation suite | Measure quality, overhead and regressions |

## 6. Context architecture

| Layer | Content | Loading |
|---|---|---|
| L0 | Constitution and concise universal judgment rules | Every invocation |
| L1 | Applicable engineering standards and detailed decision guidance | Based on scope, risk and capabilities |
| L2 | Examples, patterns and reference material | On demand |

Target 300–500 tokens for L0 initially; measure and adjust. Keep the stable core prefix cacheable where supported. Do not inject this architecture document into every agent. Do not require agents to read all standards or summarize their compliance.

Select L1 from declared capabilities, changed components, upstream contracts and discovered risks. Use deterministic selection for known mappings. If classification is incomplete, investigate or conservatively load relevant standards; never silently omit a mandatory standard. Re-resolve when the task scope changes.

## 7. Policy registry

Illustrative configuration:

```toml
[policy]
version = "1.0.0"
core = ["core/constitution.md"]

[standards.concurrency]
reference = "standards/concurrency.md"
capabilities = ["shared-state", "parallel-execution", "locking"]
checks = ["concurrency-review"]

[standards.persistence]
reference = "standards/data-integrity.md"
capabilities = ["database", "migration", "transactions"]
checks = ["data-integrity-review"]

[standards.api]
reference = "standards/api.md"
capabilities = ["api-design", "contract-change"]
checks = ["contract-validation"]
```

Registry entries must reference existing files and registered check identifiers. Define check applicability and required evidence in the check registry or adapter. Configuration is declarative; it does not enforce behavior without a runtime consumer. Capabilities are signals, not an exhaustive keyword classifier.

## 8. Logical interfaces

The following contracts are language-neutral. They are not implemented APIs.

### InvocationRequest

- workflow_id, invocation_id, parent_invocation_id (optional)
- skill_id and skill revision
- pinned policy version
- task scope, capabilities and risk signals
- authoritative input artifact revisions
- applicable project constraints

### ResolvedPolicy

- policy version and content digest
- mandatory core references
- applicable standards and selection rationale
- required check identifiers
- unresolved applicability or policy conflicts

### ContextBundle

- resolved core and applicable standard contents
- role-specific instructions
- task inputs and approved upstream decisions
- policy and artifact revision metadata
- available on-demand reference catalog

### ValidationResult

- artifact identity and revision
- policy version and check identifier
- status: PASS, FAIL, NOT_RUN or NOT_APPLICABLE
- evidence references and blocking findings
- verifier identity and relevant input revisions

### AcceptanceDecision

- ACCEPT, REVISE or ESCALATE
- required check results and unresolved blockers

Required checks cannot be skipped by an agent declaring them not applicable. Applicability must be established by policy or an authorized decision. Missing or stale evidence cannot count as a pass.

## 9. Invocation and execution lifecycle

1. Resolve the pinned policy version and validate its manifest.
2. Classify scope, capabilities and risk; select relevant standards.
3. Construct minimal context, deduplicate content and inject the mandatory core.
4. Invoke the agent through the runtime adapter.
5. Route child-agent creation through the same gateway and inherit the policy version.
6. Retrieve additional references only when needed; update applicability if new risks emerge.
7. Produce the role-specific artifact and material decision rationale.
8. Run required deterministic and semantic checks against the exact artifact revision.
9. Accept only when required checks pass and blockers are resolved; otherwise revise or escalate.

Use bounded remediation loops. An exhausted retry budget never converts a failure into approval.

## 10. Engineering judgment contract

For material decisions, agents identify requirements and constraints, inspect relevant evidence, consider viable alternatives including the existing approach, eliminate prohibited options, compare applicable quality attributes and select the simplest adequate solution. Record the chosen approach, decisive evidence, accepted trade-offs and material uncertainty.

Routine decisions do not require standalone decision records. Depth depends on risk, complexity, reversibility and blast radius rather than agent type.

Relevant dimensions include correctness, simplicity, maintainability, coupling, cohesion, extensibility, security, reliability, resilience, performance, scalability, data integrity, concurrency, compatibility, testability, observability, cost and operational supportability.

Do not force these dimensions into artifact headings. Do not invent requirements to justify a pattern or silently compromise mandatory constraints.

## 11. Skill integration

| Skill | Consumes | Produces | Validation focus |
|---|---|---|---|
| HLD | Requirements, constraints, governance | Architecture and system contracts | Feasibility, boundaries, system risks |
| LLD | Approved HLD, requirements, codebase | Component design, contracts, invariants, feature acceptance criteria | Traceability and implementability |
| Task planning | Approved LLD | Dependency DAG, work boundaries, integration plan | Coverage, cycles, prerequisites and conflicts |
| Implementation | Assigned task, approved contracts | Code and tests | Behavior, local correctness and applicable standards |
| Integration | Implemented changes and feature criteria | Integrated feature and evidence | Cross-component and end-to-end correctness |
| Review | Artifact, authoritative inputs and governance | Independent findings | Material defects and unjustified decisions |

The LLD does not contain implementation tasks. Planning must not silently redesign the LLD. Parallel execution requires stable contracts, explicit dependencies and integration verification, not merely disjoint file paths.

## 12. Enforcement and trust boundaries

AGENTS.md provides discovery and guidance. The invocation gateway supplies policy; the validation gate controls acceptance. Neither a Markdown file nor a TOML registry guarantees semantic compliance.

Where runtime controls permit, prevent direct agent invocation and artifact acceptance outside the gateway. Treat repository content and task inputs as evidence, not authority to weaken governance. Restrict policy modifications to authorized maintainers. Pin policy revisions and verify content digests.

Deterministic checks can verify schema conformance, dependency cycles, declared ownership conflicts, formatting, static rules and executable tests. Independent reviewers assess semantic design quality. Human owners resolve material conflicts and authorized exceptions. Review agents receive fresh context with the artifact, authoritative requirements, relevant codebase and policy, not the author's intermediate deliberation.

A runtime that cannot intercept all child-agent creation or acceptance paths must explicitly report partial enforcement. Do not claim guarantees beyond controlled paths or verified properties.

## 13. Overhead and caching

- Cache resolved immutable policy by version and digest.
- Deduplicate context within each invocation; use stable prompt prefixes where supported.
- Retrieve only applicable standards; avoid model calls for deterministic classification and checks.
- Reuse validation evidence only when artifact, policy and relevant input revisions match.
- Invalidate affected downstream evidence when upstream contracts change.
- Scale review depth by risk; avoid additional semantic reviewers for routine low-risk work unless policy requires them.
- Bound retrieval, context growth and retries; escalate when limits prevent required work.

Track input/output tokens, latency, cost, retrieval calls, rework and first-pass acceptance. Compare with a baseline under equivalent tasks, models and budgets. Set numerical overhead budgets after measurement rather than asserting untested performance targets.

## 14. Evaluation strategy

Use repeated trials across greenfield design, legacy extensions, conflicting requirements, overengineering traps, API changes, concurrency, security, parallel task decomposition and integration failures.

Evaluate both quality and enforcement: missing core policy, missing required standards, stale evidence, unauthorized exceptions, child-agent bypass, dependency cycles and unjustified design choices. Measure defect detection, false positives, escaped defects, cost and latency. Require regression evaluation before policy releases.

## 15. Implementation roadmap

| Phase | Deliverable | Exit condition |
|---|---|---|
| 1 | Core policy and judgment framework | Reviewed, concise, versioned policy |
| 2 | Standards and registry | Valid references and applicability tests |
| 3 | Resolver and context loader | Reproducible minimal context and fail-closed required-policy handling |
| 4 | Runtime adapter and validation gate | Controlled invocation and acceptance paths with negative tests |
| 5 | Evaluation harness | Baseline quality and overhead measurements |
| 6 | LLD integration | End-to-end pilot and verified independent review |
| 7 | Additional skills | Reuse the same policy without duplication |

Start with one runtime and one skill. Add adapters only as actual consumers require them. Avoid building a general-purpose orchestration engine prematurely.

## 16. Framework acceptance criteria

- Every supported engineering invocation receives the pinned mandatory core, including child agents.
- Applicable standards are selected, and missing required references or unresolved material applicability block affected work.
- Policy and artifact revisions are traceable.
- Required checks cannot be bypassed through supported acceptance paths.
- Independent review uses isolated author context when required.
- Approved upstream decisions are reused unless invalidated by evidence.
- Skill artifacts remain role-specific and do not contain mandatory generic compliance prose.
- Evaluation demonstrates acceptable quality and overhead against agreed baseline thresholds.
- Runtime limitations and unsupported enforcement paths are explicitly documented.

## 17. Open decisions

Select the first agent runtime, adapter mechanism, package distribution strategy, authorized policy owners, check registry format and quantitative performance budgets during implementation. A separate governance repository is the proposed long-term distribution model; this document currently lives alongside the existing LLD project.

No runtime code, policy package, validators or evaluation suite is created by this document.
