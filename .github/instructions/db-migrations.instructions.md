---
applyTo: "**/db/migration/**,**/db/changelog/**"
---

<!-- Adjust applyTo to your Flyway or Liquibase location. -->

# Database migrations

- Never modify a migration that may already be applied anywhere. Add a new migration.
- Change shapes with expand, then migrate or backfill, then contract. Every step must work with the previous application version still running.
- Backfills run in batches, can resume after a failure and are verified with reconciliation queries (row counts and checksums per period).
- Avoid long locks. In PostgreSQL, create indexes with `CREATE INDEX CONCURRENTLY` outside a transaction, and add constraints as `NOT VALID` followed by `VALIDATE CONSTRAINT`.
- Money and quantities use `NUMERIC` with explicit precision and scale.
- Every table has a primary key. Uniqueness that protects idempotency is enforced by a `UNIQUE` constraint, not only in code.
- Drop old tables or columns only in a later, separate migration, after confirming that nothing reads them (application, BI, other services).
