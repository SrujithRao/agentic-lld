# Delivery
The LLD lands in the package that holds the HLD, so the two are versioned and reviewed together. It is committed only after the independent reviewer confirms it.

## Before the reviewer passes
- Write drafts to a working location outside the HLD's package, such as the agent's scratch directory.
- Give each reviewer the draft from there. Never commit or stage a draft in the package.
- If validation ends in FAIL or BLOCKED, the package stays untouched. Report the draft's location, the findings and the blockers to the author.

## On PASS
1. Confirm the HLD's package is a version-controlled working copy. If it is not, write the file there and report that it could not be committed.
2. Write the LLD into the HLD's directory, or the location in that package the author named. Name it `lld.md`, or `lld-<component>.md` when the HLD has several LLDs. If a file with that name exists, do not overwrite it; ask the author.
3. Stage only the LLD file. Leave every other change in the working copy, staged or not, as it is.
4. Commit with a message naming the HLD and the LLD's scope, for example `Add LLD for <component> (implements <HLD path>)`.
5. Do not push, publish or open a code review unless the author asked for it.
6. Report the file path, the commit ID, the open items, the not-applicable topics with reasons, and the validation verdict.

## After a revision
When the author asks for changes after delivery, revise the draft, run a fresh independent review, and commit the revision on PASS as a new commit with the same rules.
