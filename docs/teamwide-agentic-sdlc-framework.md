# Teamwide Agentic SDLC Framework

Status: Proposed v1.0

## Purpose and scope

Establish a teamwide software delivery process for human engineers, agents and mixed teams, from requirements discovery through production verification and operational feedback. This is the overarching framework; the [Engineering Governance Framework](engineering-governance-framework.md) is a reusable subsystem, and LLD is only one capability. No individual skill, repository, language or model owns the lifecycle.

Governance is universal, knowledge contextual, reasoning proportional and validation incremental. Optimize delivery outcomes rather than the volume of generated artifacts.

## Architecture

The framework separates shared engineering governance, lifecycle definitions, specialized skills, artifact contracts, orchestration, quality gates, team configuration and continuous improvement. Governance is independently versioned. Skills consume it through runtime adapters and may be used independently or within a workflow. The lifecycle owns transitions and dependencies; skills own execution of assigned activities. Team configuration specifies owners, approval authority, repository conventions, environments and risk policies.

## Lifecycle

| Stage | Authoritative inputs | Outputs | Exit evidence |
|---|---|---|---|
| Requirements discovery | Business problem, stakeholder input, existing behavior | BRD/PRD or equivalent, scope, FR/NFR, success criteria | Stakeholder agreement, resolved material ambiguities |
| HLD | Requirements, architecture, constraints | System boundaries, contracts, architecture decisions | Feasibility, requirement coverage, risk review |
| LLD | Approved HLD, requirements, codebase | Component contracts, behavior, invariants, feature acceptance criteria | Independent design review, implementability |
| Story creation | Requirements and design | Deliverable increments, story acceptance criteria | Business value, coverage and dependency alignment |
| Task decomposition | Stories and approved LLD | Task DAG, ownership, prerequisites, integration plan | Complete coverage, acyclic dependencies, stable interfaces |
| Implementation | Assigned tasks and contracts | Code, unit tests, migration/configuration changes as applicable | Local verification and traceability |
| Code review | Diff, design, task criteria, governance | Findings and review decision | Blocking findings resolved, required approvals |
| Testing | Integrated changes and feature criteria | Integration, regression, security/performance evidence as applicable | Required tests pass, unresolved risks escalated |
| Deployment | Verified release, environment and rollout policy | Deployed revision, rollout and rollback records | Authorized release and readiness checks |
| Post-deployment verification | Deployed revision, success criteria, telemetry | Production smoke tests, metric and alarm assessment | Production acceptance or remediation/rollback |
| Operational feedback | Incidents, telemetry, customer feedback | Follow-up requirements, process and policy improvements | Assigned ownership and tracked outcomes |

This is a logical dependency model, not a mandatory waterfall. Stories may be drafted during discovery and refined as design matures. Testing starts with acceptance criteria and continues through implementation and deployment. Design and requirements can iterate. Low-risk changes may combine stages or use lightweight artifacts when team policy permits; required safety and correctness checks remain mandatory.

## Artifact contracts and traceability

Maintain stable identifiers and revisions for requirements, design decisions, stories, tasks, changes, test evidence and deployment records. Each artifact records authoritative upstream references, owner, status and relevant acceptance criteria. Trace requirements to feature behavior, stories and tasks, implementation changes, verification evidence and deployed revision. Do not duplicate upstream content unnecessarily.

HLD defines architecture; LLD defines implementable design contracts without implementation tasks; stories express deliverable value; tasks express execution boundaries. Planning cannot silently alter approved design. New evidence that invalidates an upstream decision triggers an explicit revision and invalidates affected downstream evidence.

## Workflow and orchestration

Use a dependency graph with states DRAFT, READY, IN_PROGRESS, VALIDATING, ACCEPTED, BLOCKED and SUPERSEDED. Transitions are controlled by stage-specific prerequisites, evidence and approval rules. Agents may execute independent ready nodes in parallel. A coordinator resolves ownership, shared contract dependencies and integration order. File separation alone is insufficient for safe parallelism. Use isolated workspaces where supported, integrate changes against current contracts and revalidate affected behavior.

The runtime must pin governance and artifact revisions, inject mandatory core context into supported agent invocations, select relevant standards, and enforce required gates on controlled paths. Human and agent contributors use the same acceptance contracts. Human owners retain authority for business scope, material risk acceptance and release decisions according to team policy.

## Risk and tailoring

Classify changes by blast radius, complexity, reversibility, data/security impact and uncertainty. Routine changes may use compact requirements, design notes and targeted checks. Significant changes require explicit architecture/design reasoning and independent review. High-risk releases require appropriate migration, recovery, rollout and production verification plans. Unknown material risks require investigation. A stage can be combined or omitted only under documented applicability rules, not because an agent chooses to skip it.

## Quality gates

Use deterministic checks for schemas, dependency cycles, static analysis, tests and revision matching. Use independent semantic reviewers for material design and code judgments; provide authoritative inputs and artifacts without author deliberation. Required checks must be PASS with current evidence, or have an authorized applicability determination. Missing, stale or failed evidence blocks acceptance. Bound remediation loops and escalate unresolved blockers. Model compliance and semantic correctness are probabilistic; runtime guarantees apply only to controlled paths and machine-verifiable properties.

## Release and production verification

Define rollout strategy, monitoring signals, baseline, acceptance thresholds, observation window, rollback conditions and owners before release when applicable. Verify the actual deployed revision. Run safe production smoke tests and assess relevant errors, latency, availability, business metrics and alarms. Do not claim production success without evidence. If thresholds fail, stop rollout or follow authorized rollback/remediation procedures. Irreversible migrations require an explicit recovery strategy rather than assuming rollback is possible. Close the feature only when required production evidence is accepted or an authorized owner records a justified exception.

## Team configuration

A versioned team profile should define roles and ownership, artifact locations, skill registry, stage applicability, risk classification, approval matrix, required checks, environments, deployment permissions, observability sources and escalation paths. Keep team-specific rules separate from universal governance. Integrate existing issue trackers, source control, CI/CD and monitoring through adapters rather than replacing them. Do not grant agents deployment or approval authority implicitly.

## Overhead controls

Inject only compact universal policy by default; load applicable standards selectively and knowledge on demand. Reuse approved decisions and valid evidence. Use deterministic orchestration rather than LLM calls for state transitions and graph checks. Avoid generic compliance reports and unnecessary documents. Measure lead time, tokens, latency, cost, rework, first-pass acceptance, escaped defects and production outcomes against comparable baselines. Set budgets after measurement.

## Adoption roadmap

1. Establish shared governance and team profile.
2. Define artifact contracts, lifecycle states and applicability rules.
3. Pilot requirements-to-design and design-to-planning handoffs.
4. Integrate parallel implementation, review and CI verification.
5. Integrate authorized release and post-deployment verification.
6. Evaluate end-to-end delivery outcomes and expand to additional teams.

## Acceptance criteria

- Any development skill can consume the shared governance independently of LLD.
- Human and agent contributors share traceable artifact and acceptance contracts.
- Lifecycle supports discovery through production verification, including iteration and parallel work.
- Required gates cannot be bypassed on supported paths; unsupported paths are documented.
- Changes to upstream contracts invalidate affected downstream evidence.
- Production acceptance is based on deployed revision and actual verification evidence.
- Risk-based tailoring avoids unnecessary overhead while preserving mandatory constraints.
- Team-specific policy is configurable without duplicating universal governance.
- Quality and overhead are evaluated before broader rollout.

## Open decisions

Select initial team, runtime, issue tracker, CI/CD and monitoring adapters, artifact schemas, approval owners, stage applicability rules and measurable budgets. The current repository is a documentation location only; a separate shared framework repository is a proposed distribution model. No runtime, skills, integrations or deployment permissions are implemented by this document.
