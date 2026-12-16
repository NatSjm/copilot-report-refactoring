# As-is: report flow

<!-- Every statement about the current system carries a path:line reference. Unknown things go to "Unknowns". -->

## Summary

<!-- 5-10 lines: what the flow does today and its main problems. -->

## Versions and libraries

| Item | Version or choice | Evidence |
|---|---|---|
| Kotlin | | |
| Spring Boot | | |
| JDK | | |
| Data access | | |
| Migrations | | |
| Job framework | | |
| HTTP clients | | |

## Flow diagram

<!-- Mermaid sequenceDiagram: trigger → job → external services → calculation → writes → API → frontend. -->

## Entry points

| Trigger | Schedule and time zone | Protection against parallel runs | Evidence |
|---|---|---|---|

## Components

| Class or module | Responsibility | Problems | Evidence |
|---|---|---|---|

## External calls

| Service | Client and method | Data fetched | Calls per run | Timeouts | Retries / circuit breaker | Inside a transaction? | On error | Evidence |
|---|---|---|---|---|---|---|---|---|

## Data model

<!-- Mermaid erDiagram of the report tables and their neighbours. -->

| Table | Rows per month | Indexes | Written by | Read by | Evidence |
|---|---|---|---|---|---|

## Transactions and concurrency

## Failures, reruns and recalculations

## Read API and performance

| Endpoint | Filters and sorting | Pagination | Queries it causes | Problems | Evidence |
|---|---|---|---|---|---|

## The two existing reports

| Aspect | R1 | R2 | Shared in code? |
|---|---|---|---|
| Inputs and sources | | | |
| Calculation steps | | | |
| Output fields | | | |
| Consumers | | | |

## Tests and observability

<!-- Coverage, integration tests, logs, metrics, alerts. Proposed golden-master periods for R1 and R2. -->

## Problems

| Problem | Evidence (path:line) | Consequence | Severity |
|---|---|---|---|

## Unknowns

- <Question> — who can answer.
