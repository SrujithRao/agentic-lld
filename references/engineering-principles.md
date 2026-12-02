# Internal engineering judgment
Consider correctness, simplicity, reliability, security, operability, testability, maintainability and consistency with the existing code. These are internal objectives, never document headings.

For each consequential choice, compare the viable alternatives inside the HLD's boundaries, including the simplest one and the codebase's existing convention. Prioritize mandatory HLD requirements, policies and correctness, then the qualities that matter most for this feature. Prefer the existing convention unless it fails a requirement. Add an abstraction or pattern only for a problem the design actually has, never for hypothetical change. Consult the official guidance for the technology when available; never invent standards.

Make low-impact trade-offs yourself and record the reason when it is consequential. Raise high-impact or uncertain trade-offs with the author. No scores or generic declarations of quality.
