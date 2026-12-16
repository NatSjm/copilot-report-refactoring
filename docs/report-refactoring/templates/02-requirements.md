# Requirements: report flow

## Goals

## Non-goals

## Functional requirements

- FR-1: <...>

## Non-functional requirements

<!-- With numbers. Examples below; replace them. -->

- NFR-1: The monthly run for all report types finishes within <N> minutes for <M> entities.
- NFR-2: p95 response time of the report API is at most <N> ms for a page of <M> rows.
- NFR-3: A report for month M is published by <day and time> in <time zone>.

## Known reports

| ID | Name | Consumers | Specification |
|---|---|---|---|
| R1 | | | `reports/R1-<slug>.md` |
| R2 | | | `reports/R2-<slug>.md` |

## Failure scenarios

| Scenario | Expected behaviour |
|---|---|
| An external service is unavailable during the run | |
| The run crashes halfway | |
| Two instances start the same run | |
| Late data arrives after the month is closed | |

## Constraints and assumptions

## Future reports

<!-- Facts the business has confirmed, assumptions (prefix ASSUMPTION:), and open questions. Never invent requirements. -->

- Expected number and timing of new report types:
- Who provides requirements, and in which form:
- ASSUMPTION: <...>

### Evolution scenarios

| # | Scenario | Likelihood (business view) | Notes |
|---|---|---|---|
| E1 | A new report uses only existing inputs | | |
| E2 | A new report needs a new external service | | |
| E3 | A new report has another period (week, quarter, on demand) | | |
| E4 | A new report has ten times more rows than R1 | | |
| E5 | A report needs approval before publication | | |
| E6 | A closed month is recalculated after corrections | | |
| E7 | A new consumer: file export or BI | | |

## Open questions

| Question | Owner | Due |
|---|---|---|
