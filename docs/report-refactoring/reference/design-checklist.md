# Design checklist for the monthly report flow

These are the questions the architecture must answer, not ready-made answers. The right choice depends on `02-requirements.md`. Items in parentheses are examples, not recommendations.

## Contents

1. Job orchestration
2. Run model
3. Input collection
4. Calculation
5. Result storage
6. Publication and versions
7. Reads
8. Transactions and writes
9. Observability
10. Operations
11. Period and time
12. Migration from the current tables
13. Extensibility for report types we do not know yet
14. Common mistakes

## 1. Job orchestration

- What starts a calculation (`@Scheduled` with a distributed lock, Spring Batch, Quartz, a job queue in the database), and why that fits our volumes.
- How we guarantee one active run per (report type, period) with several instances: a unique constraint in the database, a lock, or both.
- If the lock has a timeout (for example ShedLock), the timeout is well above the longest expected run, or the lock is extended while the run is alive.
- Whether we need to resume from the point of failure (chunks, stored steps), or whether recalculating the whole period is simpler.

## 2. Run model

- A run entity: report type, period, version, status, steps, counters, error, who started it, version of the calculation logic.
- Statuses and allowed transitions (for example created → collecting → calculating → writing → published, or failed, or cancelled).
- The unit of work: a whole report, a customer, or a partition of data. It decides parallelism and what a retry repeats.
- What a rerun does: resumes, repeats only failed units, or creates a new version. Recorded in an ADR.
- Manual reruns and recalculations go through the same path as scheduled runs, not through separate scripts.

## 3. Input collection

- Is collection separated from calculation? A stored input snapshot gives reproducibility, recalculation without calling services again, and an audit trail. The cost is storage and write time.
- Bounded parallelism that respects each partner's limits (in Kotlin: coroutines with a `Semaphore` or `limitedParallelism`, or virtual threads). The application's shared thread pools are never blocked.
- Explicit connect and response timeouts for every client.
- Retries only for idempotent requests: backoff with jitter, a total retry budget, respect for `429` and `Retry-After`.
- A circuit breaker for dependencies that fail for long periods, and a decision on what to do while it is open: wait, publish a partial result, or fail the run.
- Batch endpoints instead of N single calls when the service offers them.
- Reference data cached for the duration of one run.

## 4. Calculation

- A calculation is a deterministic function of the snapshot and parameters. It does not read the clock, the network or the database.
- The report-type contract: an interface (for example collect, calculate, persist) and a registry of implementations. A new report type is a new implementation, a migration and a registration, with no changes to the core.
- Money: `BigDecimal` with an explicit scale and rounding rule. Rounding happens in one place, at the end.
- The version of the calculation logic is stored with each result.

## 5. Result storage

- Report rows: typed tables per report type, a shared table with a JSONB payload, or a hybrid (columns for filter and sort keys, JSONB for details).
- Criteria: filtering and sorting in the database, how the report format evolves, volumes, and who else reads the tables (BI, other services).
- Partitioning by period, when volumes are large or whole periods must be deleted or archived.
- Retention for draft and failed versions.

## 6. Publication and versions

- A published version is immutable. A recalculation creates a new version.
- Publishing switches the "current version" atomically, in one transaction.
- During a recalculation the frontend keeps seeing the previous published version.
- Who may publish or roll back a version, and how that shows in the audit trail.

## 7. Reads

- The API returns only finished data. Nothing is calculated on a user's request.
- Keyset pagination for large reports, and indexes for the real filters and sort orders.
- Immutable versions cache well: `ETag` or `Cache-Control` keyed by the version ID.
- Large exports run asynchronously (job → file → link), not as one synchronous request.
- A cheap status endpoint: is the report for a period ready, and which version is current.
- API shape across report types: typed endpoints per report, or one envelope with a per-type payload. Decide how the frontend contract is versioned when a report changes.

## 8. Transactions and writes

- Short transactions per chunk, batch inserts, chunk size chosen by measurement.
- No external call inside a database transaction.
- Unique constraints prevent duplicates when a chunk is repeated (upsert by natural key).
- If other systems must learn that a report is ready, use an outbox written in the same transaction as the publication.

## 9. Observability

- A `runId` in every log line of a run (MDC).
- Metrics: duration of each step, calls and errors per external service, rows written.
- Alerts: report for a period not published by its deadline; run failed; error rate of an external service above a threshold.

## 10. Operations

- Admin operations: rerun, recalculate a period, cancel, inspect the steps and errors of a run.
- Backfill of past periods with the same code as the scheduled run.
- A runbook for "the report is not ready by the deadline".

## 11. Period and time

- The period is explicit: a month plus the business time zone. Boundaries are [start of month, start of next month) in that zone, converted to UTC.
- The job schedule uses the same zone as the business period (cron with an explicit zone), and its run time is checked against daylight-saving changes.
- The moment when data for a month is considered complete (cutoff): right after midnight, or N hours or days later.
- Tests for boundaries: last day of the month, 29 February, daylight-saving changes, records at exactly midnight.

## 12. Migration from the current tables

- Expand, then dual-write or a compatibility layer, then backfill, then switch reads, then contract.
- Reconciliation of old and new data for every period: row counts and checksums of the key figures.
- Old tables are dropped in a separate step, after confirming that nobody reads them any more.

## 13. Extensibility for report types we do not know yet

- Which parts are shared by every report (run lifecycle, locking, snapshots, versions, publication, read envelope, observability) and which vary per report (inputs, calculation, storage, read model, period type). The variation points are written down in one ADR.
- The contract is derived from R1 and R2 only. With two examples, prefer a small contract plus some duplication over a generic framework.
- No speculative machinery without a requirement: no rule engine, no metadata-driven report builder, no entity-attribute-value tables.
- Evolution scenarios from `02-requirements.md` are checked against the design, with the cost of each and whether the shared core must change.
- R2 is migrated to the new core only through the contract, as proof that the extension point works.
- There is a documented procedure for adding a report (`playbook/08-add-report-type.md`) and a specification template the business can fill in (`templates/report-spec.md`).

## 14. Common mistakes

- External calls inside one large transaction for the whole report.
- Calculating on the fly when the frontend asks.
- Overwriting a published report in place.
- A rerun that appends duplicates.
- `@Scheduled` on several instances without a lock.
- Month boundaries taken from the server time zone instead of the business one.
- `float` or `double` for money.
- Retrying non-idempotent requests.
- Tests that use only mocks, never a real database.
- A "universal" report engine designed from two examples.
