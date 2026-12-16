# Implementing one slice

**Agent:** `report-implementer` · **Input:** one slice of `docs/report-refactoring/05-refactoring-plan.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Implement exactly one slice, verify it, and stop.

## Before coding

1. Read the slice in `05-refactoring-plan.md`, the ADRs it references, and the parts of `03-architecture.md` and `04-db-schema.md` it depends on.
2. Check that the slices it depends on are marked done in the plan. If not, stop and say so.
3. Write a short implementation plan in the chat: files to change, tests to add, commands you will run. Wait for the user's confirmation if anything differs from the plan in the document.

## While coding

- Follow `.github/copilot-instructions.md` and the instructions in `.github/instructions/`.
- Write or update tests first where the slice changes behaviour.
- New migrations follow the plan in `04-db-schema.md`. Never edit an applied migration.
- Keep the old path working behind the flag until the plan says to remove it.
- Do not widen the scope. Note anything else you find under "Follow-ups" in your summary.

## Verification

- `./mvnw -q verify` passes.
- The checks listed for this slice pass, including the golden-master comparison for R1 and R2 when calculation or storage is touched.
- For migrations: the reconciliation queries from `04-db-schema.md` return the expected results on the test database.

## Finish

- Mark the slice as done in `05-refactoring-plan.md` and add the date and pull request link if known.
- Summarize: what changed, how it was verified, follow-ups, and anything the reviewer should look at closely.
- Stop. The next slice starts in a new session.
