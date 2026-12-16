---
applyTo: "**/report*/**/*.kt,**/*Report*.kt"
---

<!-- Adjust applyTo to the packages of your report flow, for example "src/main/kotlin/com/acme/reporting/**/*.kt,src/test/kotlin/com/acme/reporting/**/*.kt". -->

# Report flow: Kotlin and Spring rules

## Transactions and external calls

- Keep transactions short, for example one chunk of results per transaction. Never call an external service while a transaction is open.
- Every HTTP client has explicit connect and response timeouts.
- Retry only idempotent requests, with exponential backoff, jitter and a retry budget. Respect `429` and `Retry-After`.
- Limit parallel calls to each external service (for example a coroutine `Semaphore` or `limitedParallelism`) and stay within its rate limits.

## Calculations

- A report calculation is a deterministic function of its input snapshot and parameters. No clock, network or database access inside it.
- Money and quantities: `BigDecimal` with an explicit scale and `RoundingMode`. Round once, at the end, in one place.
- Derive month boundaries from the business time zone, never from the server default.

## Persistence and publication

- Writes are idempotent. A repeated run or chunk must not create duplicates (natural keys plus unique constraints or upserts).
- A published report version is immutable. A recalculation creates a new version, and publishing switches the current version atomically.

## Adding report types

- Once the report-type contract is accepted in an ADR, add new report types only through that contract, without changing the shared run, versioning or publication code. If that seems impossible, stop and propose a new ADR.

## Tests

- Changes to calculation logic require golden-master tests on real periods.
- Integration tests use a real database (Testcontainers) and stubbed external services (for example WireMock).
- Test month boundaries: the last day of the month, 29 February, daylight-saving changes, records at exactly midnight.
