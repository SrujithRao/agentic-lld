---
name: agentic-lld
description: Generate a repository-aware low-level design from an approved HLD, with adaptive technical depth, verifiable feature acceptance criteria, and mandatory independent context-isolated validation. Use when asked to design a feature or produce an LLD from an HLD.
---
# Agentic LLD

## Governing rules (apply throughout)
- HLD is mandatory and authoritative for architecture and scope. Do not challenge, reinterpret or override explicit decisions. Escalate material ambiguity, conflict or infeasibility without redesigning the HLD.
- Evidence first. Distinguish observed facts, requirements, decisions, inferences, assumptions and gaps. Never invent existing components or requirements.
- Assume when impact is acceptable; clarify when risk is unacceptable or uncertain; never contradict the HLD. Assess consequences if wrong, including correctness, NFRs, security, compatibility, acceptance and rework. Document material assumptions only.
- Engineering excellence is an internal design objective, not a document section. Consider all applicable quality attributes, evaluate alternatives, maximize their practical combination and minimize avoidable compromises. Never sacrifice mandatory requirements. See [engineering principles](references/engineering-principles.md) and [pattern catalog](references/design-pattern-catalog.md).
- The LLD defines the solution, not the work plan or source implementation. No tasks, task references, work breakdown, assignments, development sequencing or execution plans in the LLD. Technical runtime dependencies and deployment semantics are allowed. Internally ensure downstream planning is possible without inventing consequential decisions.
- Retain content only if it clarifies requirements, communicates a consequential decision, enables correct implementation, prevents plausible errors, enables verification or communicates material risk. No filler, generic principles, duplicate upstream text, speculative features or forced diagrams.
- Independent fresh-context subagent validation is mandatory. The author cannot approve its own design. If isolation is unavailable, report the blocker separately; never label the draft validated.

## Six-layer workflow
### 1. Input analysis and environment discovery
Require the HLD; PRD, BRD and related documents are optional. Start in the package containing the HLD. Discover relevant service, infrastructure, pipeline, configuration, data, test and operational context; expand to dependent packages only as needed. Ask for pointers when relevant sources cannot be discovered or accessed. For greenfield work establish the intended environment. Record source references, requirements, architecture, existing behavior, gaps and conflicts internally. Exit when relevant available evidence is examined and gaps identified. See [environment discovery](references/environment-discovery.md).

### 2. Context understanding and gap resolution
Evaluate scope, FRs, NFRs, contracts, failure behavior, operational needs and acceptance expectations. Discover implied concerns without inventing guarantees. Resolve from evidence first, make bounded assumptions or delegated decisions when appropriate, and ask targeted questions for material uncertainty or unacceptable/unknown impact. Do not reopen explicit HLD decisions. Exit only when implementation-critical gaps are resolved; retain material nonblocking uncertainties. See [clarification](references/clarification-guidelines.md).

### 3. Section applicability
Evaluate all non-negotiable information: scope, FR/NFR traceability, implementation context, detailed design, consequential decisions, correctness constraints, failure/edge behavior, feature acceptance, material assumptions/uncertainties. Include conditional information only when applicable; do not manufacture content. Use the non-exhaustive [section catalog](references/section-catalog.md), adding feature-specific concerns as needed. Engineering quality attributes are internal considerations, not candidate headings. Output an internal applicability record.

### 4. Outline construction
Default headings: Context and Scope; Requirements and Constraints; Detailed Design; Feature Acceptance Criteria. Only Feature Acceptance Criteria is a mandatory standalone heading. Merge, rename, split, reorder or add headings autonomously when beneficial. Organize by information dependencies, choose representations and depth by risk and complexity, map requirements to design and acceptance. No routine outline approval; ask only if explicitly requested or return to layer 2 for material ambiguity. Output internal outline; verify coverage and absence of redundancy. See [organization](references/document-organization.md).

### 5. LLD generation
Design before documenting. Resolve consequential technical decisions using engineering excellence, repository evidence and approved constraints. Define component responsibilities, contracts, data and resource semantics, interactions, correctness, failures and applicable operational behavior. Use precise signatures or pseudocode only where needed; do not write complete implementation. Leave routine coding choices open. Define observable feature acceptance criteria, without invented thresholds. Adapt outline if necessary; return to earlier layers for gaps. Output draft LLD, not internal records. See [acceptance](references/feature-acceptance.md) and [content quality](references/content-quality.md).

### 6. Independent validation
Invoke at least one fresh-context subagent using [review protocol](references/validation-rubric.md) and [reviewer prompt](references/reviewer-prompt.md). Scale reviewer count to risk, covering all six validation dimensions. Give only authoritative inputs, current LLD, repository access and governing rules; exclude author history, intermediate reasoning, self-assessments and previous reviewer conclusions. Reviewer reports findings and verdict, never edits. Author corrects within authority, escalates blockers and invokes fresh independent revalidation after material corrections. Continue while actionable material findings remain and progress is possible. Deliver only after independent pass with no critical or major findings; otherwise report draft status and blockers separately. Do not append review artifacts to the LLD. Passing means ready for human review, not implemented or approved.
