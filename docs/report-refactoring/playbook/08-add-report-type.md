# Adding a new report type

**Agent:** `report-architect` · **Input:** a specification from the business in `docs/report-refactoring/reports/R<n>-<slug>.md`, based on `templates/report-spec.md` · **Outputs:** an assessment section in that specification, new slices appended to `05-refactoring-plan.md`, and an ADR if the contract must change

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Use this playbook when the business delivers requirements for a report beyond R1 and R2.

## Step 1: Check the specification

- Compare the specification with `templates/report-spec.md`. List missing or ambiguous items as questions for the business, each with an owner.
- Ask for acceptance examples: input data and the expected output for at least one period.
- Stop and show the questions if anything blocks the design. Continue only with the answers.

## Step 2: Fit against the report-type contract

Read the accepted ADRs, especially the report-type contract. For each variation point (inputs, calculation, result storage, read model and filters, period type), state whether the new report fits the existing contract as is.

- **Fits:** describe what the new report provides at each variation point.
- **Does not fit:** describe the gap, propose the smallest change to the contract, and draft a new ADR that supersedes the old one. Changes to the shared core require the user's approval before any planning.

## Step 3: Data and integrations

- New external services: limits, timeouts, retries, idempotency, and whether a batch endpoint exists.
- New tables or result storage, following `04-db-schema.md`, including indexes for the new report's queries and the expected volumes.
- Effect on the monthly run: duration, load on external services, ordering against other reports.

## Step 4: Slices

Append slices for the new report to `05-refactoring-plan.md`, in the same format as the others: migrations, collection, calculation with golden-master tests built from the acceptance examples, read API, a flag, and rollback.

## Step 5: Stop

Show the assessment, any proposed ADR and the new slices. Implementation starts only after the user approves.
