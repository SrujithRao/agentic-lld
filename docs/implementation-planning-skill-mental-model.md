# Implementation Planning Skill — Mental Model

**Status:** Discussion baseline; not a skill design or implementation specification.

## 1. Purpose

The implementation planning skill bridges specifications and engineering execution in the [teamwide agentic SDLC framework](teamwide-agentic-sdlc-framework.md).

It consumes the available requirements, HLD, LLD and other relevant approved specifications, together with applicable engineering standards, and translates a large feature into meaningful deliverable increments (stories) and the execution work (subtasks) required to realize them.

The objective is not to generate the largest or most detailed task list. It is to make delivery understandable to humans, executable by agents, and verifiable through working results.

## 2. The fundamental mental model

> A story is the unit of delivery, human review and acceptance. A subtask is the unit of agent execution and Kanban tracking. Verification is the evidence that the story has actually been delivered.

| Level | Role | Primary audience |
| --- | --- | --- |
| Feature | The overall outcome described by requirements and design | Humans and agents |
| Story | A bounded, meaningful, verifiable capability within the feature | Humans and agents |
| Subtask | An actionable piece of implementation work belonging to a story | Agents |
| Implementation verification | Evidence that the delivered capability meets its agreed success criteria | Humans and agents |

Humans should focus on what the agent is delivering and whether it works, rather than reviewing the agent's individual implementation activities.

## 3. Story decomposition is deliverable-driven

A story is a small unit of a larger feature that produces a meaningful deliverable of its own.

A good story:

- Has a clear goal and bounded scope.
- Delivers a working functional or technical capability, not merely completed engineering activities.
- Has explicit, objective success criteria.
- Can be verified and demonstrated with appropriate evidence.
- Defines how its capability fits into the larger feature and interacts with other stories.
- Is small enough to understand, review and implement as a coherent increment.
- Is traceable to the relevant specifications.

Prefer vertical slices of capability over splitting work by technical layers, files, classes, or engineering activities. Database changes, API implementation and tests often belong to the same story when together they deliver one capability.

Foundational technical stories are reasonable when the foundation itself is a meaningful, verifiable deliverable (for example, a provisioned service with demonstrated connectivity). Do not impose a user-facing feature format on backend, infrastructure, migration or other technical work.

Independent deliverability does not mean that every story has zero dependencies or must be independently deployable to production. Prerequisites and integration contracts should be visible; a story can demonstrate its own behavior against an existing capability, an appropriate test environment, or a clearly identified test double. The plan must also account for real integration verification when the relevant capabilities become available.

## 4. The story is a human-readable delivery contract

A human should be able to understand and assess a story without reading its implementation subtasks or rereading the entire HLD and LLD.

A story should communicate, in concise natural language:

- **Goal:** What are we trying to achieve, and why?
- **Scope and boundaries:** What is included, what is excluded, and what dependencies matter?
- **Deliverable:** What working capability will exist when this story is completed?
- **Acceptance / success criteria:** What observable conditions must be true to consider the story successful?
- **Verification and demonstration:** How will the agent prove the capability works, including its relevant interactions with other capabilities?
- **Specification references:** Which upstream requirements and design decisions define or constrain the work?
- **Material gaps or risks:** Is anything missing, unresolved or assumed that affects the human's ability to approve the story?

These describe the information a reviewer needs, not a prescribed story template or mandatory set of headings. Use references rather than duplicating design content. Acceptance criteria must be meaningful and measurable or otherwise objectively verifiable; do not invent thresholds absent from the specifications.

The human should be able to answer: Do I understand the goal? Do I agree with what will be delivered? Is the scope sufficient? Are the success criteria appropriate? Am I missing anything material?

## 5. Subtasks are agent-owned, but visible

Subtasks decompose a story's deliverable into actionable implementation work. They are represented as independently trackable child work items on the Kanban board under their parent story.

- Subtasks are designed for agent execution, not mandatory human review or approval.
- Their status, dependencies and progress are visible through the Kanban board.
- The agent may refine, split, add, remove, reorder or parallelize subtasks when appropriate, as long as the approved story and applicable design constraints remain intact.
- Every subtask should contribute to the story's deliverable or its necessary verification; the combined subtasks must cover the story's success criteria.
- An actionable subtask provides enough context for execution, including relevant code/design references and expected completion conditions as needed.
- Changes to approved scope, success criteria or material design decisions must be surfaced for human resolution rather than hidden in subtask changes.

Visibility does not imply an approval requirement. Humans may inspect the child items if useful, but the process must not depend on them reviewing or managing each subtask.

## 6. Human accountability and implementation verification

There are two primary human-facing review points for this planning and delivery model:

1. **Story review:** Does the proposed deliverable, scope and definition of success reflect the intended outcome?
2. **Implementation verification:** Does the implemented capability actually satisfy the agreed success criteria?

A demonstration is a useful way to make verification understandable. Depending on the capability, evidence can include a live workflow, API behavior, simulation, integration tests, observable infrastructure behavior, or measured performance and operational output. Show the result and its relevant interaction with other stories, not just a list of completed tasks.

The verification should map back to the approved success criteria and identify any failure, limitation, unverified criterion or mocked dependency honestly. An isolated demonstration is not proof of full-system integration.

**Completing every subtask is not sufficient to accept a story.** Acceptance depends on evidence that the story's deliverable works as agreed. The broader SDLC's mandatory code review, testing, security, release and production verification gates remain applicable; this model does not replace or waive them.

## 7. Plan-level completeness

The skill must reason across all available specifications, not just translate individual LLD sections into tasks. The combined stories should account for the intended feature, including functional requirements, relevant nonfunctional requirements and integration behavior.

- Identify missing or conflicting information rather than silently inventing design decisions.
- Make necessary story prerequisites and sequencing visible, while retaining opportunities for parallel work.
- Avoid duplicated scope, gaps between stories and unowned cross-cutting requirements.
- Surface material uncertainties for human input; do not use ambiguity as permission to redesign an approved solution.
- Keep the shared engineering governance applicable to planning and subsequent implementation. Do not duplicate standards in every story.

## 8. From specifications to working outcomes

```text
Available specifications (requirements / HLD / LLD / relevant constraints)
                              |
                   Implementation planning
                              |
                 Deliverable-oriented stories
                     |                   |
               Human review       Agent-owned subtasks
                                  (Kanban child items)
                                         |
                                  Implementation
                                         |
                          Verification against story
                            success criteria / demo
                                         |
                                  Human acceptance
```

This is a conceptual responsibility model, not a prescribed runtime orchestration or mandatory order for every activity.

## 9. Deliberately left open

This document records the mental model only. The eventual skill design should determine:

- Exact story and subtask artifact schemas and templates.
- How specifications are discovered, reconciled, and revisioned.
- How story granularity and decomposition quality are evaluated.
- Exact interaction and approval mechanics, including when detailed subtasks are generated relative to story approval.
- Kanban integration, task lifecycle and orchestration mechanics.
- Mechanisms for traceability, verification evidence, plan updates, and execution handoffs.
- How the skill consumes the shared engineering standards and integrates with other SDLC skills.

These are design questions, not decisions established by this discussion.

The central principle to preserve is that **humans approve and evaluate deliverables; agents own and track the work needed to produce them.**
