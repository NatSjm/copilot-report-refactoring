# R<n>: <report name>

<!--
One file per report type in docs/report-refactoring/reports/, named R<n>-<slug>.md.
R1 and R2 are written in phase 2. For a new report, the business fills in this template
and the report-architect agent then runs playbook/08-add-report-type.md.
Leave a section empty rather than guessing; empty sections become questions.
-->

## Purpose

<!-- Which decision or process this report supports. -->

## Consumers

<!-- Who reads it (screen in the frontend, export, BI, another service) and how often. -->

## Period and schedule

<!-- Period type (month, week, quarter, on demand), time zone, when it is calculated, deadline for publication. -->

## Inputs

| Data | Source (service, table) | Fields used | Volume per period |
|---|---|---|---|

## Calculation rules

<!-- Step by step, including rounding, currencies, exclusions and edge cases. -->

## Output

| Field | Type and precision | Meaning |
|---|---|---|

<!-- Grouping, totals and sort order. -->

## Filters, sorting and export

## Recalculation and corrections

<!-- Can a closed period be recalculated? What happens to the published version? Who approves? -->

## Access

<!-- Who may see the report; personal data in it; retention. -->

## Acceptance examples

<!-- At least one period: input data and the expected output. These become golden-master tests. -->

## Assessment

<!-- Filled in by report-architect (playbook 08): fit with the report-type contract, gaps, proposed ADRs, new slices. -->
