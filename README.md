# Agentic LLD
A reusable agent skill for generating low-level designs from approved high-level designs. It uses six layers: input discovery, gap resolution, applicability, outline construction, design generation and independent validation.

## Use
Copy this repository directory into your agent's skills directory (for Claude Code, for example, `.claude/skills/agentic-lld/` in a project). Provide the HLD path and access to relevant packages. Ask the agent to use `agentic-lld` to generate an LLD. The HLD is required; other documents are optional. A runtime capable of fresh-context subagents is required to claim independent validation. The skill is instruction-based, not an executable validator; runtime behavior and isolation must be verified in your environment.

## Principles
Evidence before assumptions; acceptable-impact assumptions only; never contradict HLD. Engineering quality is demonstrated through design, not advertised. LLD defines the solution, not tasks or complete code. The author never approves its own quality.

See [SKILL.md](SKILL.md), [references](references/) and the [fictional example](examples/example-lld.md). No organization-specific code or confidential data is included.
