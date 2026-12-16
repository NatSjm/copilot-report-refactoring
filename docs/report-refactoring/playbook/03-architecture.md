# Phase 3: Architecture options and ADRs

**Agent:** `report-architect` · **Outputs:** `docs/report-refactoring/03-architecture.md`, ADR drafts `docs/adr/NNNN-<slug>.md` · **Templates:** `templates/03-architecture.md`, `docs/adr/0000-adr-template.md` · **Checklist:** `reference/design-checklist.md`

Paths without a `docs/` or `.github/` prefix are relative to `docs/report-refactoring/`.

Read `01-as-is.md`, `02-requirements.md` and the report specifications in `reports/`. Design the target architecture of the report flow and write it to `03-architecture.md`. Record the key decisions as ADR drafts.

## 1. Drivers

List the 5-7 requirements that shape the design most, with their FR/NFR IDs and numbers.

## 2. Shared core and variation points

Only two report types are known, so the design must separate what every report needs from what differs per report, and keep the differing part small.

- **Shared core** (expected to stay stable whatever the next reports look like): run lifecycle, scheduling and locking, input snapshots, versioning and publication, the read API envelope, observability, operations.
- **Variation points** (the report-type contract): which inputs a report collects, its calculation, its result storage, its read model and filters, its period type. Derive the contract from R1 and R2 only.
- Two examples are thin evidence for an abstraction. Keep the contract minimal. Prefer a little duplication over a generic framework: no rule engine, no metadata-driven DSL, no entity-attribute-value tables, unless a requirement demands it.

## 3. Options

Propose 2-3 genuinely different options. Each option must answer sections 1-11 of the checklist: job orchestration, run model, input collection, calculation, result storage, publication and versions, reads, transactions, observability, operations, period and time. The answers are not given in advance: choose from the requirements and explain the choice.

For each option provide:

- a 5-7 line description and a component diagram (Mermaid);
- a sequence diagram of the monthly run, including an external service failing halfway;
- the report-type contract: its interface, what a new report type has to provide, and what it never touches;
- pros, cons and risks;
- the cost of moving from the current state: what we reuse, what we rewrite, which new dependencies we add.

## 4. Evolution scenarios

Check every option against the scenarios in `02-requirements.md`, plus these if they are not already listed:

1. A new report uses only inputs that already exist.
2. A new report needs a new external service.
3. A new report has a different period: week, quarter or on demand.
4. A new report has ten times more rows than R1.
5. A report needs approval before publication.
6. A closed month must be recalculated after late corrections.
7. A new consumer appears: file export or BI.

For each scenario and option: what changes (files, migrations, configuration), whether the shared core changes, and the effort (S/M/L). A scenario that forces a change to the shared core is a warning sign: either the contract is missing a variation point, or the scenario should be explicitly out of scope.

## 5. Comparison and recommendation

- A matrix of options against drivers and evolution scenarios: a score and a one-line reason in each cell.
- The recommendation, what it sacrifices, and what we deliberately do not build now.
- How to add a new report type in the recommended option: steps and files.
- A table "failure → system behaviour → recovery".
- ADR drafts with status "Proposed" for every key decision, including one ADR for the report-type contract.

## Rules

- Build on `01` and `02` and cite FR/NFR IDs. Prefer evolving the current code over rewriting it.
- Add no new infrastructure (message broker, separate data store, separate service) unless a requirement justifies it; if you propose it, justify it with numbers.
- Check every new library against the Spring Boot and Kotlin versions in `pom.xml`.
- Stop after the document: the user chooses the option. After the choice, set the matching ADRs to "Accepted" and the rejected alternatives to "Rejected".
