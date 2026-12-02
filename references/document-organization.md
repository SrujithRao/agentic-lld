# Document organization
Start from the [default skeleton](lld-skeleton.md). Only Feature Acceptance Criteria is a mandatory heading, but every applicable core topic from the [section catalog](section-catalog.md) needs a home. Organize context before details, contracts before consumers, and normal behavior before exceptions when useful. Keep decisions near their consequences. Choose depth by complexity, risk and ambiguity, not size.

Use prose for rationale, tables for contracts and configuration, sequence diagrams for consequential interactions, state diagrams for transitions and pseudocode for precise algorithms. No forced representations.

## Traceability
Traceability is mandatory and must be visible, so a reviewer can check it without rebuilding it.
- Cite requirement IDs inline where each is realized: PRD FR/NFR IDs when a PRD is given, otherwise the HLD's own IDs or section references.
- Every acceptance criterion names the requirement it verifies.
- The Open Items list names every in-scope requirement or HLD component that this LLD defers, and where it goes.

A separate trace matrix is optional; use one when the requirement count makes inline references hard to check.

The outline stays internal unless requested; no routine approval. Ensure all applicable content has a location without duplicating upstream material.
