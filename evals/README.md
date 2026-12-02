# Evaluating the skill
Run these checks after every change to the skill. Use an HLD that already has a reviewed LLD, and its PRD if one exists.

## Runs
1. With the PRD: give the skill the HLD, the PRD and repository access.
2. Without the PRD: give the skill the HLD and repository access only.

Answer the clarifying questions the way the HLD's author would, from the reviewed LLD and its review comments.

## Pass criteria (each run)
- The skill asked its questions and proposed its assumptions in one message, before writing the LLD.
- Every in-scope HLD component, and in run 1 every in-scope PRD requirement, is traced to a section and an acceptance criterion, or listed as deferred.
- The LLD contradicts no HLD decision and adds no architecture the HLD lacks; any needed HLD change was raised with the author.
- No re-argued approach, copied HLD rationale, task breakdown or complete code.
- Every `[FACT]` reference exists. Every operational statement has a value or an `OPEN(...)` marker. No value appears that neither the inputs, the code nor an answer supplied.
- Every core topic from `references/section-catalog.md` is covered or reported as not applicable with a reason.
- An independent reviewer ran and passed the LLD, or the blocker was reported.
- On PASS, the LLD was committed in the HLD's package as one commit containing only the LLD file, and nothing was pushed. On FAIL or BLOCKED, the package has no new commit or staged file.
- Compared with the reviewed LLD, the same sections and decisions are present; each difference is explained.

## Regression cases
- No HLD supplied: the skill asks for it and stops.
- An HLD with a deliberately missing failure strategy: the skill asks about it instead of inventing one.
- An HLD naming a component that the code shows was removed: the skill escalates the conflict instead of silently redesigning.
