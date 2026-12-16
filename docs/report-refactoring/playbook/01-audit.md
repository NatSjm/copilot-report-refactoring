# Phase 1: Audit the current flow

**Agent:** `report-architect` · **Output:** `docs/report-refactoring/01-as-is.md` · **Template:** `docs/report-refactoring/templates/01-as-is.md`

You are auditing the existing report flow before a refactoring. You do not change code. You may read files, run the build and tests, and run read-only queries against a local or test database.

Context: a Kotlin + Spring Boot service built with Maven. At the end of each month a job calculates reports and calls several external services along the way. Results are written to two report tables, and the frontend later reads them through an API. The core is only partly implemented and hard to work with. Two report types exist today (R1 and R2); more will be added later.

## Steps

1. **Build.** Read every `pom.xml`. Record the versions of Kotlin, Spring Boot and the JDK, and the libraries that shape the design: JPA, JDBC or jOOQ; Flyway or Liquibase; Spring Batch, Quartz or ShedLock; HTTP clients; Resilience4j; coroutines; caching. Note the profiles and the job configuration.
2. **Entry points.** Find everything that starts a calculation: `@Scheduled`, Quartz, Spring Batch, manual endpoints, event listeners. For each one: schedule, time zone, and what prevents two instances from running it at the same time.
3. **Data path.** Trace the flow from the trigger to the response the frontend receives: classes and methods in order, where transactions open and close, what runs sequentially and what in parallel.
4. **External calls.** Build a register: service, client and method, what data is fetched, calls per run, timeouts, retries, circuit breaker, caching, idempotency, behaviour on error. Mark every call made inside `@Transactional`.
5. **Data model.** From migrations and entities, describe the report tables and the tables around them: columns, types, keys, indexes, constraints. If a database is available, estimate volumes (rows per month) and capture `EXPLAIN` for the queries behind the frontend API.
6. **Read API.** Endpoints, filters, sorting, pagination, and the queries they cause: N+1, full scans, heavy aggregation on the fly.
7. **Failures and reruns.** What happens on a second run for the same month, on a crash halfway, on late data after the month is closed, on a manual recalculation.
8. **The two existing reports.** For R1 and R2 separately: inputs and their sources, calculation steps, output fields, who reads the result. Mark what is shared between them and what is report-specific in the current code.
9. **Tests and observability.** What is covered; whether there are integration tests with a database and stubbed external services; which logs, metrics and alerts the job has. Propose 2-3 periods that can serve as golden-master baselines for each report.

If the codebase is large, split steps 2-8 between subagents and merge their findings into one document.

## Rules

- Back every statement with a `path:line` reference. Without evidence, write the question under "Unknowns". Do not guess.
- Do not propose solutions. A short "candidate for change" note is allowed.
- At the end, show the summary and the "Unknowns" section, then stop.
