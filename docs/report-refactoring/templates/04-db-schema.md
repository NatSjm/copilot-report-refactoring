# Target database schema

## Queries the schema serves

| # | Query | Kind (write / read / operations) | Frequency | Volume |
|---|---|---|---|---|

## ER diagram

<!-- Mermaid erDiagram. Mark shared-core tables and per-report tables. -->

## Tables

<!-- For each table: DDL, purpose, keys, constraints, who writes it, who reads it, shared or per-report. -->

## Result storage for future report types

| Option | What adding R3 requires | Effect on queries | Type safety | Decision |
|---|---|---|---|---|
| Typed tables per report type | | | | |
| Shared table with JSONB payload | | | | |
| Hybrid | | | | |

## Indexes

| Index | Serves queries # | Reason |
|---|---|---|

## Plans for the heaviest queries

## Versions and publication

## Volumes, growth, partitioning, retention

## Migration plan

| Step | Migration | Works with the previous app version? | Rollback |
|---|---|---|---|

## Backfill

## Reconciliation queries
