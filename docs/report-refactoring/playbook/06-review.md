# Phase 6: Independent review

**Agent:** `architecture-reviewer`, in a new chat · **Output:** `docs/report-refactoring/06-review.md` · **Template:** `templates/06-review.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

The review is done by an agent that did not write the documents and cannot edit anything. Start a new chat, select `architecture-reviewer` and ask it to review the design. Save its reply to `06-review.md` as is.

## What to check

Review `03-architecture.md`, `04-db-schema.md` and `05-refactoring-plan.md` against `01-as-is.md`, `02-requirements.md`, the report specifications in `reports/`, the ADRs in `docs/adr/` and the code. Look only for what affects correctness, reliability or delivery:

- FR or NFR items that no decision or slice covers;
- contradictions between documents, or between documents and code;
- failure scenarios without defined behaviour: a crash in the middle of a run, a rerun, two instances starting the same run, an unavailable external service, recalculation of a closed month, late data, month boundaries and time zones;
- risk of losing or duplicating data during migration and backfill;
- an external call inside a transaction, or a retry without idempotency;
- frontend queries without a suitable index, or whose time grows with every new month;
- slices after which the system does not work, or which cannot be rolled back;
- a report-type contract that R1 and R2 do not both fit, or an evolution scenario that silently requires changes to the shared core.

## How to report

- Skip style, naming and "could be nicer". A reviewer asked to find problems always finds some; minor findings bloat the plan.
- For each finding: where (section or `path:line`), what is wrong, the scenario it leads to, severity (blocker / important / note) and a suggestion.
- If there are no findings, say so.
- Do not fix anything. Show the blockers and stop.

## After the review

Switch to `report-architect` and ask it to resolve the blockers in the affected documents and ADRs. Re-run the review until no blockers remain.
