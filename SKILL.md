---
name: agentic-lld
description: Write a low-level design (LLD, detailed design) from an approved HLD, with the PRD optional. Asks clarifying questions first, checks the code, and gets an independent review. Use for "write the LLD", "low-level design", "detailed design from this HLD".
---
# Agentic LLD

## Governing rules (apply throughout)
- HLD is mandatory and authoritative for architecture and scope. Do not challenge, reinterpret or override explicit decisions. Escalate material ambiguity, conflict or infeasibility to the author without redesigning the HLD. PRD, BRD and other documents are optional; use them when given.
- Stay at LLD altitude. The HLD decides what is built and why; the LLD decides how it is built. Apply the [HLD/LLD boundary](references/hld-lld-boundary.md) to every passage.
- Evidence first. Distinguish observed facts, requirements, decisions, inferences, assumptions and gaps. Never invent existing components, requirements or values. Label every reference to code as `[FACT]`, `[INFERRED]` or `[NEW]` (see [content quality](references/content-quality.md)).
- Never assume silently. Resolve gaps from evidence first. Anything still open is either asked as a question or proposed to the author as an explicit assumption for confirmation. Whatever is still unconfirmed at the end is marked `OPEN(<question>)` in the LLD. See [clarification](references/clarification-guidelines.md).
- Be concrete. Every failure, retry, timeout, capacity, alarm and rollout statement carries a value or an `OPEN(...)` marker. See [concrete values](references/concrete-values.md).
- Engineering quality is an internal design objective, not a document section. Evaluate alternatives for consequential choices and minimize avoidable compromises without sacrificing mandatory requirements. See [engineering principles](references/engineering-principles.md).
- The LLD defines the solution, not the work plan or source implementation. No tasks, task references, work breakdown, assignments, development sequencing or execution plans. Technical runtime dependencies and deployment semantics are allowed.
- Retain content only if it clarifies a requirement, communicates a consequential decision, enables correct implementation, prevents plausible errors, enables verification or communicates material risk. No filler, generic principles, duplicated upstream text, speculative features or forced diagrams.
- Independent fresh-context subagent validation is mandatory. The author cannot approve its own design. If isolation is unavailable, report the blocker separately; never label the draft validated.

## Six-layer workflow
### 1. Input analysis and environment discovery
Require the HLD; ask for it if missing and stop until it is given. Note whether a PRD or other documents were supplied. Start in the package containing the HLD. Discover relevant service, infrastructure, pipeline, configuration, data, test and operational context; expand to dependent packages only as needed. Ask for pointers when relevant sources cannot be discovered or accessed. For greenfield work establish the intended environment. Record sources, requirement IDs, architecture, existing behavior, gaps and conflicts internally. Exit when relevant available evidence is examined and gaps are identified. See [environment discovery](references/environment-discovery.md).

### 2. Context understanding and gap resolution
Evaluate scope, FRs, NFRs, contracts, failure behavior, operational needs and acceptance expectations. Without a PRD, take requirements from the HLD and ask about requirements it does not state but the design depends on. Resolve gaps from evidence first. Then send the author ONE grouped message, before drafting, holding: the targeted questions for material gaps, and the assumptions you propose for the rest, each with its consequence if wrong. Wait for the answers. Do not reopen explicit HLD decisions. Exit when implementation-critical gaps are answered or confirmed; carry the rest as `OPEN(...)`. See [clarification](references/clarification-guidelines.md).

### 3. Section applicability
Walk the required coverage list in the [section catalog](references/section-catalog.md). Every core topic is either covered or recorded as not applicable with a one-line reason; nothing is dropped silently. Include conditional content only when it applies; do not manufacture content. Engineering quality attributes are internal considerations, not headings. Output an internal applicability record.

### 4. Outline construction
Start from the [default skeleton](references/lld-skeleton.md). Feature Acceptance Criteria is the only mandatory standalone heading; merge, rename, split, reorder or drop the others when it helps the reader, as long as every applicable core topic keeps a home. Organize by information dependencies, choose representations and depth by risk and complexity, and map each requirement to design and acceptance. No routine outline approval; ask only if the author requests it, or return to layer 2 for material ambiguity. See [organization](references/document-organization.md).

### 5. LLD generation
Design before documenting. Resolve consequential technical decisions using repository evidence and approved constraints. Define component responsibilities, contracts, data and resource semantics, interactions, correctness, failures and applicable operational behavior, with concrete values. Use precise signatures or pseudocode only where needed; do not write complete implementation. Leave routine coding choices open. Trace each section to the requirement IDs it realizes (PRD FR/NFR IDs when a PRD is given, HLD references otherwise) and list deferred items. Label code references. Define observable feature acceptance criteria without invented thresholds. Adapt the outline if necessary; return to earlier layers for new gaps. See [acceptance](references/feature-acceptance.md) and [content quality](references/content-quality.md).

### 6. Independent validation and delivery
Invoke at least one fresh-context subagent using the [review protocol](references/validation-rubric.md) and [reviewer prompt](references/reviewer-prompt.md). Scale reviewer count to risk, covering all validation dimensions; the HLD-adherence check is never skipped. Give only authoritative inputs, confirmed clarifications, the current LLD, repository access and governing rules; exclude author history, intermediate reasoning, self-assessments and previous reviewer conclusions. The reviewer reports findings and a verdict and never edits. Correct within authority, escalate blockers, and invoke fresh revalidation after material corrections. Any finding that needs an HLD decision changed goes to the author; never change the decision in the LLD.

Keep the draft outside the HLD's package while it is being reviewed. Commit nothing until the reviewer returns PASS with no critical or major findings; otherwise report draft status and blockers separately, and leave the package untouched. See [delivery](references/delivery.md).

On PASS, write the LLD as markdown into the same package as the HLD, in the HLD's directory (for example `lld.md`, or `lld-<component>.md` when the HLD has several LLDs), unless the author named another location in that package. Commit it there as one commit that contains only the LLD file. Do not push and do not open a code review unless the author asked. Then give the author a short note, kept outside the LLD: the file path and commit ID, the open items, the not-applicable topics with reasons, and the validation verdict. Passing means ready for human review, not implemented or approved.
