# AI-assisted development with GitHub Copilot and Claude Code

Practical, reusable guides for working with AI coding assistants while keeping people in control of scope, architectural decisions and acceptance.

The aim is to produce small, understandable changes with evidence that they work, rather than relying on generated code or an assistant's success statement alone.

## Start here

Read the shared foundations first, then choose the guide for your tool.

| Guide | What it covers |
| --- | --- |
| [Shared foundations](<./Shared foundations.md>) | Common principles, an optional illustrative scenario, specifications, architecture decision records, verification and the review workflow |
| [GitHub Copilot](<./GitHub Copilot.md>) | A standalone VS Code/Copilot workflow using project instructions, optional skills and custom agents, hooks, MCP and CI |
| [Claude Code](<./Claude Code.md>) | A standalone Claude Code workflow using project memory, permissions, optional hooks, skills and subagents |

The two tool guides are alternatives. You do not need both products, both sets of configuration, or every optional customization.

## What you will learn

- Define a bounded task and observable acceptance criteria.
- Keep shared instructions focused and record consequential decisions.
- Choose when a skill, planning role, reviewer, hook or MCP connection is useful.
- Verify changes with relevant tests, tooling and human review.
- Distinguish instructions from enforced permissions and other controls.
- Manage context, recover from mistakes and avoid unrequested scope growth.

## Optional illustrative scenario

The Integration Support Agent scenario is deliberately small: given a supplied, sanitized integration error, find relevant incidents in a synthetic dataset and suggest a next step. It is **read-only**, with no production access or writes. It does not fetch failure details from a run or correlation ID.

Both tool guides illustrate the same bounded task: handle an incident lookup with no relevant match. Skip the scenario or substitute your own project without changing the general workflow. The [private-Azure case study](<./GitHub Copilot.md#optional-case-study-private-azure-project>) is separate project-specific context, not setup required by the scenario.

## How to use the guides

1. **Start small.** Try one task with relevant context and an existing check before adding automation.
2. **Adapt deliberately.** Distinguish general best practices, tool-specific behavior and your own project policies. Do not copy the example's architecture or constraints without reviewing them.
3. **Verify your setup.** Record the host, harness and versions you use, and test instruction loading, tool availability and any hooks before relying on them.
4. **Keep references current.** Each guide links to official documentation. Recheck the relevant behavior when upgrading tools or changing execution environments.

## Repository scope

This is a documentation repository, not a ready-to-deploy application or an installed agent configuration. Application paths and configuration files shown inside the guides are templates for your own project, not a request to generate every file.

Syntax checks and isolated command checks do not certify behavior in a real agent harness or Azure deployment. Validate adopted examples in your own authorized environment, including their permissions, dependencies, connectivity and failure behavior.

## Repository layout

This README is the index for the repository's reader-facing documentation. Add each new top-level guide to the `Start here` table in the same change.

For every new folder of reader-facing documents, add a `README.md` with a title, a short purpose paragraph, a reading-order sentence, and a `| Guide | What it covers |` table. Link the folder README from this index rather than listing every file in the folder.

The directory trees shown in the guides are examples for your project, not folders in this repository; they do not need READMEs here.

Use relative Markdown links. Put link destinations containing spaces in angle brackets, as in `[Shared foundations](<./Shared foundations.md>)`.
