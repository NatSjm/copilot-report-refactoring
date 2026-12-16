# Phase 5: Refactoring plan

**Agent:** `report-architect` · **Output:** `docs/report-refactoring/05-refactoring-plan.md` · **Template:** `templates/05-refactoring-plan.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Read documents `01`-`04`, the report specifications and the accepted ADRs. Write a plan that moves the system from the current flow to the target one in small, safe slices.

## Principles

- **Safety net first.** Golden-master tests freeze the current outputs of R1 and R2 on 2-3 real periods each. Integration tests run against a real database (Testcontainers) with stubbed external services (for example WireMock). Calculation logic is not touched before these exist.
- **Small slices.** Each slice is one pull request. After every slice the system works and both reports match their baselines. No big-bang rewrite and no long-lived branches.
- **Strangler.** The new flow grows next to the old one. A configuration flag per report type switches between them. Old code is removed in the last slices.
- **Schema by the plan in `04-db-schema.md`.** Migrations and code in every slice work with the previous application version.
- **Order by risk:** tests and observability, then the run entity and protection against double starts, then input collection, then calculation, then storage and publication, then reads, then removal of old code. Deviate only when the requirements demand it, and explain why.

## Prove the extension point with R2

- Move R1 to the new core first.
- Then move R2 only through the report-type contract. If R2 needs changes to the shared core, the contract is wrong: fix it, and record the fix in an ADR, before the business delivers R3.
- Include a final slice that dry-runs `playbook/08-add-report-type.md` on an imaginary small report, to confirm the procedure is complete.

## For every slice

- Goal, linked FR/NFR IDs and ADRs.
- Files and modules to change, new components.
- Database migrations, if any.
- How to verify: specific tests and `./mvnw` commands, comparison with the baselines, metrics.
- The flag or switch, and how to roll back.
- Size (S/M/L) and dependencies on other slices.
- Definition of done.

## At the end of the document

- A table of slices: number, name, dependencies, risk, size.
- Steps that need manual work or a maintenance window (backfill, switching reads).
- Risks of the plan and the early signals that would reveal them.

Show the plan and stop. Implementation happens one slice per session with the `report-implementer` agent.
