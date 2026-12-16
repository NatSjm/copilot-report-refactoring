# Phase 2: Requirements interview

**Agent:** `report-architect` · **Outputs:** `docs/report-refactoring/02-requirements.md`, `docs/report-refactoring/reports/R1-<slug>.md`, `docs/report-refactoring/reports/R2-<slug>.md` · **Templates:** `templates/02-requirements.md`, `templates/report-spec.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Read `01-as-is.md`. Interview the user and write the requirements for the new flow.

Only two report types are known in detail. Requirements for further reports will come from the business later. The interview therefore has two goals: pin down R1 and R2 precisely, and learn what the business can already say about the shape of future reports, without inventing it.

## Interview rules

- Ask in batches of 3-5 questions, one topic at a time. Ask the next batch only after the user answers.
- Where possible, offer answer options and mark the one you recommend, with a one-line reason.
- Do not ask what the code or `01-as-is.md` already answers.
- Look for forks that change the architecture and dig into them. Skip the obvious.
- If an answer contradicts the code or an earlier answer, say so.
- If the user does not know an answer, record it as an open question with an owner (often "business").

## Topics

1. **R1 and R2 in detail.** Purpose, consumers, inputs and their sources, calculation rules, output fields, grouping and totals, filters, sorting, export formats, sample outputs that can serve as acceptance examples.
2. **Period.** What "a month" means (time zone, the moment it closes), when the calculation runs, the deadline for a finished report, whether a draft is needed before the month closes.
3. **Input data.** Which services, their limits and reliability, batch endpoints, whether we need a stored snapshot of inputs for reproducibility and audit.
4. **Recalculation and versions.** Can a closed month be recalculated; do we keep versions; who publishes a result; what the frontend shows during a recalculation; how late corrections are handled.
5. **Failures.** Is partial success acceptable; who reruns and how; who is notified and when.
6. **Volumes.** Entities and rows per month for each report, growth over 2-3 years, current and target calculation time, read load.
7. **Operations.** Number of instances, where the job runs, monitoring and alerts, manual support operations.
8. **Constraints.** What must not change (the frontend API, tables that other teams or BI read), deadlines, which libraries may be added.
9. **Data and access.** Personal data, who may see which report, retention.
10. **Future reports.** How many new report types are expected and when; which kinds are likely; who will provide requirements and in what form. Then walk through the variation points: will future reports need new external sources, other periods (week, quarter, on demand), other granularity, much larger volumes, approval before publication, new consumers such as exports or BI? Record each answer as a requirement, an `ASSUMPTION:` or an open question.

## Outputs

- `02-requirements.md` using the template: goals and non-goals, FR-n, NFR-n with numbers, failure scenarios, constraints, the future-reports section with assumptions and evolution scenarios, open questions with owners.
- One specification per known report in `reports/`, using `templates/report-spec.md`. Name the files `R1-<slug>.md` and `R2-<slug>.md`.

Show the documents and stop.
