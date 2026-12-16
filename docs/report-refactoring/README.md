# Report-flow refactoring with GitHub Copilot

This folder holds the process for designing and planning the refactoring of the monthly report-generation flow: playbooks, a decision checklist, templates, and the design documents Copilot writes along the way. Everything is plain Markdown that Copilot reads from the repository. There are no plugins, agent skills, prompt files or MCP servers.

## What is where

| Path | Purpose |
|---|---|
| `.github/copilot-instructions.md` | Project context and rules added to every Copilot request. Fill in the placeholders. |
| `.github/instructions/*.instructions.md` | Rules applied by path: design documents, report-flow Kotlin code, database migrations. |
| `.github/agents/report-architect.agent.md` | Agent for design phases 1-5 and for adding new report types. |
| `.github/agents/architecture-reviewer.agent.md` | Read-only reviewer for phase 6 and for implementation slices. |
| `.github/agents/report-implementer.agent.md` | Agent that implements one slice of the plan. |
| `.github/workflows/copilot-setup-steps.yml` | Optional. JDK and Maven for Copilot cloud agent on GitHub.com. |
| [`playbook/`](playbook/) | Step-by-step instructions for each phase. |
| [`reference/design-checklist.md`](reference/design-checklist.md) | Decisions the architecture must make, and common mistakes. |
| [`templates/`](templates/) | Structure of documents 01-06 and of a report specification. |
| [`reports/`](reports/) | One specification per report type. |
| [`../adr/`](../adr/) | Architecture decision records. |

## Workflow

| Phase | Agent | Playbook | Output | Decision at the end |
|---|---|---|---|---|
| 1. Audit | `report-architect` | [01-audit](playbook/01-audit.md) | `01-as-is.md` | — |
| 2. Interview | `report-architect` | [02-interview](playbook/02-interview.md) | `02-requirements.md`, `reports/R1-*.md`, `reports/R2-*.md` | you answer the questions |
| 3. Architecture | `report-architect` | [03-architecture](playbook/03-architecture.md) | `03-architecture.md`, ADR drafts | you choose an option |
| 4. Database schema | `report-architect` | [04-db-schema](playbook/04-db-schema.md) | `04-db-schema.md`, `migrations-draft/` | you approve the schema |
| 5. Plan | `report-architect` | [05-refactoring-plan](playbook/05-refactoring-plan.md) | `05-refactoring-plan.md` | you approve the plan |
| 6. Review | `architecture-reviewer`, new chat | [06-review](playbook/06-review.md) | `06-review.md` | blockers go back to phases 3-5 |
| Slices | `report-implementer` | [07-implement-slice](playbook/07-implement-slice.md) | code, tests, plan status | pull request review |
| New report type | `report-architect` | [08-add-report-type](playbook/08-add-report-type.md) | assessment, new slices, ADR if needed | you approve |

## How to run a phase

- **IntelliJ IDEA and other JetBrains IDEs:** open Copilot Chat, select `report-architect` in the agent picker, and type `Phase 1`.
- **VS Code:** open Copilot Chat, select `report-architect` in the agents dropdown, and type `Phase 1`.
- **GitHub.com, Copilot cloud agent:** best for implementation slices. Create an issue such as "Implement slice 3 of docs/report-refactoring/05-refactoring-plan.md", assign it to Copilot and choose the `report-implementer` agent. For reliable builds, merge `copilot-setup-steps.yml` to the default branch first.
- **Any other assistant:** paste the text of a playbook into the chat and attach the documents it lists.

Start every phase in a new chat. The agent reads the earlier documents, not the chat history.

## Working with only two known reports

Today only R1 and R2 are known in detail; requirements for further reports will come from the business later. The process handles that as follows.

- Phase 2 records R1 and R2 precisely and keeps everything about future reports as confirmed facts, `ASSUMPTION:` lines, or open questions with an owner.
- Phase 3 separates a shared core (run lifecycle, locking, snapshots, versions, publication, reads, observability) from a small report-type contract derived from R1 and R2. It rejects generic machinery that no requirement asks for.
- Each option is tested against evolution scenarios (a new data source, another period, ten times more rows, approval before publication, recalculation of a closed month, a new consumer). Its cost to add a third report is shown explicitly.
- Phase 5 moves R1 to the new core first, then R2 only through the contract. If R2 needs changes to the shared core, the contract is fixed before R3 arrives.
- When the business delivers a new report, it fills in [`templates/report-spec.md`](templates/report-spec.md), and `report-architect` runs [playbook 08](playbook/08-add-report-type.md).

## Before phase 1

1. Fill in the placeholders in `.github/copilot-instructions.md`.
2. Adjust the `applyTo` globs in `.github/instructions/` to your packages and migration folder.
3. Give the agent read-only access to a test database, or an anonymized dump of one month. Without real volumes, indexes and partitioning are guesswork.
4. Work on a separate branch.

## Rules of thumb

- One phase per chat; documents carry the context between phases.
- Use the strongest available model for phases 3-5, where mistakes cost the most.
- Record decisions in ADRs, so a later session does not reopen them.
- Never give the agent access to production databases or services. Stub external services in tests.
- Run the review in a new chat with `architecture-reviewer`, which cannot edit files.

## Notes for Copilot Business and Enterprise

- Whether custom agents and Copilot cloud agent are available depends on the Copilot policies your enterprise or organization admins set.
- In JetBrains IDEs, features that are still in preview need the "Editor preview features" policy to be enabled by an admin.
- To share the agents with every repository, an organization owner can put the agent files in the `agents/` folder of the organization's `.github` or `.github-private` repository.
- Copilot code review on GitHub.com also uses `copilot-instructions.md` and path-specific instructions, so the migration rules are checked in pull requests.

## Why there are no prompt files, skills or plugins

Plugins and agent skills are not allowed in this environment. Prompt files were left out too: the new Copilot harness in VS Code does not load them and recommends converting them to skills. Custom agents and instruction files work in VS Code, JetBrains IDEs, Visual Studio, GitHub.com and Copilot CLI. That is why the phase instructions are plain Markdown playbooks that the agents read.

## Status

- [ ] Placeholders in `.github/copilot-instructions.md` filled in
- [ ] Phase 1: `01-as-is.md`
- [ ] Phase 2: `02-requirements.md`, `reports/R1-*.md`, `reports/R2-*.md`
- [ ] Phase 3: `03-architecture.md`, ADRs accepted
- [ ] Phase 4: `04-db-schema.md`
- [ ] Phase 5: `05-refactoring-plan.md`
- [ ] Phase 6: `06-review.md` without blockers

## References

- [Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [Support for different types of custom instructions](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- [Adding repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [Customizing the development environment for Copilot cloud agent](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)
- [About custom agents](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-custom-agents)
- [VS Code: migrate customizations to the Copilot harness](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)
