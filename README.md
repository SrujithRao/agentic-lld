# Agentic LLD
A reusable agent skill for writing low-level designs from approved high-level designs. It uses six layers: input discovery, gap resolution, applicability, outline construction, design generation, and independent validation with delivery.

## Use
Copy this repository directory into your agent's skills directory (for Claude Code, for example, `.claude/skills/agentic-lld/` in a project). Provide the HLD path and access to relevant packages, and the PRD if you have one. Ask the agent to use `agentic-lld` to write an LLD. The HLD is required; the PRD and other documents are optional. Expect one round of clarifying questions and proposed assumptions before the draft. A runtime capable of fresh-context subagents is required to claim independent validation. Once the independent reviewer passes it, the LLD is written into the HLD's package and committed there as its own commit; nothing is pushed unless you ask. The skill is instruction-based, not an executable validator; runtime behavior and isolation must be verified in your environment.

## Principles
Evidence before assumptions; no silent assumptions, and nothing invented; never contradict the HLD. The LLD stays at its altitude: how to build what the HLD decided. Engineering quality is demonstrated through design, not advertised. The LLD defines the solution, not tasks or complete code. The author never approves its own quality.

## Layout
- [SKILL.md](SKILL.md): governing rules and the six-layer workflow.
- [references](references/): the HLD/LLD boundary, clarification, required coverage, default skeleton, concrete values, content quality, organization, validation, the reviewer prompt and delivery.
- [examples/example-lld.md](examples/example-lld.md): a fictional example.
- [evals](evals/README.md): how to test the skill after a change.

No organization-specific code or confidential data is included.
