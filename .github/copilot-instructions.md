# Copilot instructions

<!--
Fill in every <placeholder>. Keep this file short: Copilot adds it to every request in this repository.
If your repository already has this file, append the sections below to it instead of replacing it.
-->

## Project

- Service: <name>. It calculates monthly reports and serves them to the frontend.
- Stack: Kotlin <version>, Spring Boot <version>, JDK <version>, Maven (<single module | modules: ...>).
- Database: <PostgreSQL N>. Migrations: <Flyway | Liquibase> in `<path>`. Data access: <JPA | JDBC | jOOQ>.
- Report job: <@Scheduled | Quartz | Spring Batch> in `<path>`, schedule `<cron>`, time zone <TZ>.
- External services called by the job: <service> via <RestClient | WebClient | Feign> for <data>; <...>.

## Build and verify

- Build and all tests: `./mvnw -q verify`
- One test: `./mvnw -pl <module> -am -Dtest=<Class>#<method> -Dsurefire.failIfNoSpecifiedTests=false test`
- Integration tests: <Testcontainers | Maven profile | how to start the database>.
- Run the report job locally for one period: <command or endpoint>.
- Read-only access to a local or test database: <how to connect>. Never production.

## Domain

- Period: a calendar month in <TZ>. A month is considered closed <when>.
- Known report types: R1 <name> (read by <consumer>) and R2 <name> (read by <consumer>). Specifications: `docs/report-refactoring/reports/`.
- More report types will come from the business later. Their requirements are not known yet.
- <Terms that people confuse, one line each.>

## Rules for all code in this repository

- Never call an external service inside a database transaction.
- In report calculations, use BigDecimal with an explicit scale and rounding mode for money and quantities, never Double or Float.
- Never edit a migration that may already be applied; add a new one.
- Do not change report calculation logic unless the golden-master tests pass.
- Do not access production databases or production services.

## Report-flow refactoring

- The process is described in `docs/report-refactoring/README.md`.
- Use the `report-architect` agent for design phases, `architecture-reviewer` for reviews and `report-implementer` for implementation slices.
- Design documents live in `docs/report-refactoring/`, architecture decisions in `docs/adr/`. Accepted ADRs are binding.
