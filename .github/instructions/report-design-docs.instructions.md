---
applyTo: "docs/report-refactoring/**,docs/adr/**"
---

# Writing report-refactoring design documents

- Follow the structure of the matching template in `docs/report-refactoring/templates/`.
- Back every statement about the current system with a `path:line` reference. If there is no evidence, add the question to the "Unknowns" section instead of guessing.
- Tie every design decision to a requirement ID (FR-n, NFR-n) from `02-requirements.md` and, when it is significant, to an ADR.
- Keep facts about the two known reports (R1, R2) separate from assumptions about future reports. Prefix assumptions with `ASSUMPTION:` and list open questions for the business with an owner.
- Use Mermaid for diagrams: `sequenceDiagram`, `erDiagram`, `flowchart`.
- Do not edit an ADR whose status is "Accepted". Propose a new ADR that supersedes it.
- Prefer tables for comparisons and short sentences for everything else.
