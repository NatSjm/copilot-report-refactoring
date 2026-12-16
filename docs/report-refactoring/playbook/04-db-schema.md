# Phase 4: Database schema and migrations

**Agent:** `report-architect` · **Outputs:** `docs/report-refactoring/04-db-schema.md`, draft migrations in `docs/report-refactoring/migrations-draft/` · **Template:** `templates/04-db-schema.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Read documents `01`-`03`, the report specifications and the accepted ADRs. Design the target schema for the chosen option and the path from the two current report tables to it.

## Step 1: Queries the schema must serve

- Writes: creating a run, storing the input snapshot, writing results in chunks, publishing a version.
- Reads: every frontend screen or endpoint, with filters, sorting, pagination and expected response size.
- Operations: finding failed runs, recalculating a period, cleaning up and archiving old data.

## Step 2: Design

1. **Tables.** DDL for our database and migration tool (see `pom.xml`). For each table: purpose, keys, constraints (NOT NULL, CHECK, UNIQUE, FK), who writes it, who reads it.
2. **Shared versus per-report tables.** Separate the tables of the shared core (runs, steps, versions, publication, input snapshots) from report results. Adding a new report type must not require changes to shared tables.
3. **Result storage for unknown future shapes.** For R1 and R2, compare typed tables per report type, one shared table with a JSONB payload, and a hybrid (typed columns for filter and sort keys, JSONB for details). Decide by the queries from step 1. For each option, state what adding R3 would require: a new migration, changes to shared tables, the effect on query performance and on type safety.
4. **Idempotency.** Natural keys (report type, period, version, and scope if needed) and unique constraints that prevent duplicates when a run or chunk is repeated.
5. **Versions.** How several versions of one period are stored, how the published one is marked, how the switch happens atomically.
6. **Runs.** Run and step tables (status, timestamps, error, counters) and the allowed status transitions.
7. **Indexes** for every query from step 1. For the three heaviest queries, show the expected `EXPLAIN` at the volumes from the requirements.
8. **Volumes and growth.** Rows per month and size after 3 years; whether to partition by period; retention and archiving.
9. **Types.** Money and quantities as NUMERIC with explicit precision and scale, never float. What is stored in UTC and what as the business date of the period. Currencies and rounding.
10. **Audit.** Who started a run and when, on which inputs (the snapshot or its hash), with which version of the calculation logic.

## Step 3: Migration plan

- Expand, then dual-write or a compatibility layer, then backfill, then switch reads, then contract. Each step is a separate migration that works with the previous application version.
- Backfill of historical data from the current tables: SQL or code, batch size, how to resume after an interruption.
- Reconciliation queries: row counts and checksums per period and report type, old schema against new.
- Lock risks and how to avoid them in our database (in PostgreSQL: `CREATE INDEX CONCURRENTLY` outside a transaction, constraints added as `NOT VALID` and validated later).
- For each step: rollback or roll-forward only, and why.

## Rules

- Never change applied migrations.
- Tie every decision to a query from step 1 or to a requirement.
- If real volumes are missing, ask the user or measure them in a test database.
- Draft migrations go to `migrations-draft/`, not to `src/`, until the user approves them.
- Show the schema and the migration plan, then stop.
