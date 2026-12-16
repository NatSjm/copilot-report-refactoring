# Report specifications

One file per report type, named `R<n>-<slug>.md` and based on [`../templates/report-spec.md`](../templates/report-spec.md).

- `R1-<slug>.md` and `R2-<slug>.md` are written by the `report-architect` agent in phase 2, from the code and the interview.
- For every new report, the business fills in a copy of the template. Then ask `report-architect` to run [`../playbook/08-add-report-type.md`](../playbook/08-add-report-type.md) for that file.
- The "Acceptance examples" section becomes the golden-master tests for the report, so ask for real numbers.
