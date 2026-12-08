# Comment decision guide

| Category | Evidence test | Action |
| --- | --- | --- |
| Tautology | Removing it loses no information beyond nearby code | Delete if no tooling dependency |
| Excuse | Explains away a hack, missing invariant, or known failure | Draft remediation issue; preserve necessary warning until fixed |
| Stale | Contradicted by reachable code, tests, or current API | Remove or correct with evidence |
| Decision record | Captures why a meaningful tradeoff was made | Draft ADR; keep short code pointer if needed |
| Essential contract | Needed by users, tools, security, law, or maintainers | Preserve; improve clarity if warranted |
| Uncertain | Cannot substantiate classification | Leave unchanged; ask owner |

Rules: Classify based on context, not keywords like TODO/HACK. A TODO may be an actionable issue, a legal obligation, or obsolete. Never delete an annotation solely because it looks like a comment. Count repeated comments separately, and avoid inventing intent. For public interfaces, check language ecosystem documentation expectations before moving docs. Record confidence as high/medium/low.
