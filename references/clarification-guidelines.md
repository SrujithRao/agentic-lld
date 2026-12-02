# Clarification and assumptions
For each material gap, investigate the HLD, supplementary documents and repository first. Without a PRD, also check which requirements the design depends on but the HLD does not state (volumes, latency, retention, consumers, failure expectations).

For each gap the evidence does not close, evaluate the consequences if a guess is wrong: HLD alignment, functional behavior, NFRs, security, data integrity, compatibility, reversibility, rework and acceptance. Then:
- High or uncertain impact: ask a question.
- Bounded, low impact: propose an assumption, with its consequence if wrong, for the author to confirm or correct.
- Contradicts an explicit HLD decision: never, regardless of risk. Escalate.

Send questions and proposed assumptions together in one grouped message before drafting. Ask specific, contextual questions, explain the impact of each, group related ones and offer evidence-based options when helpful. Never send a generic questionnaire or reopen settled decisions.

Record confirmed answers and confirmed assumptions faithfully; they are inputs for the independent reviewer. An assumption the author did not confirm is not an assumption: it stays `OPEN(<question>)` in the LLD and appears in the Open Items list. Delegated technical choices (the author says "your call") are decisions, not invented requirements; record them as decided. Do not deliver while an implementation-critical item is unanswered; report it as a blocker instead.
