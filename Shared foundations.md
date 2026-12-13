# Claude Code & GitHub Copilot: A Practical Workspace Guide

Nov 4, 2026 · @John Plummer

This tab holds what both tools share: the principles, the scenario, `AGENTS.md`, the spec and ADRs, and the review checklist. The workspace files and build steps come in two variants: GitHub Copilot (the main tool) and Claude Code (kept for reference).

## Why this guide exists

AI-built repos turn into slop when the agent decides what to build, how to structure it and what "done" means. The fix is to keep those three decisions with you, in files, and give both tools the same short rules.

The rules this guide follows:

1. **Spec before code.** A human-written `docs/spec.md` says what is in and out of scope. Agents build to it; they don't invent features.
2. **One source of truth.** Shared rules live in `AGENTS.md`. `CLAUDE.md` and `copilot-instructions.md` only add what is specific to each tool.
3. **Decisions are written down.** Every non-obvious choice gets a short ADR (Architecture Decision Record: a half-page note of what was decided, why, and what was rejected) in `docs/decisions/`. This is the "why" that slop never has.
4. **Small, reviewable steps.** One task, one branch, one PR, under \~300 changed lines. Plan first, then code.
5. **Enforce with tools, not prose.** Formatting, linting and tests run from hooks and CI. Instruction files hold judgement, not things a linter can check.
6. **No unrequested files.** No summary markdowns, no example scripts, no "utils" modules. If a file isn't in the plan, it doesn't get created.
7. **Instruction files stay short.** Under \~150 lines each. Long files get ignored and contradict themselves.

## Use case: Integration Support Agent

The scenario is a Python agent that helps an integration team triage failed Logic Apps runs and APIM errors. It runs on Microsoft Foundry and reads a support knowledge base and incident history from Cosmos DB for NoSQL through the Cosmos DB MCP Toolkit.

**What it does (v1 scope):**

- Takes a failed run ID or an APIM error correlation ID.
- Looks up similar past incidents and known-fix articles in Cosmos DB.
- Returns a triage note: likely cause, matching past incidents, suggested next step, confidence.
- Never changes production resources. Read-only tools only in v1.

**Out of scope for v1:** auto-remediation, ticket creation, a UI beyond a CLI and an HTTP endpoint behind APIM.

**Build phases** — each phase is a set of small tasks, each task a PR:

| Phase | Outcome | Done when |
| --- | --- | --- |
| 0. Spec | `docs/spec.md`, first ADRs, repo skeleton | Spec reviewed by a human |
| 1. Data | Cosmos containers, Pydantic models, seed data | Repository tests pass against the emulator |
| 2. Tools | Read-only agent tools over the data | Each tool has a unit test and a docstring |
| 3. Agent | Foundry agent wired to tools, prompt in a versioned file | Eval set of 20 cases runs end to end |
| 4. Hardening | Evals, tracing, error handling | Eval pass rate agreed and recorded in an ADR |
| 5. Deploy | Bicep, CI, APIM front door | `azd up` works from a clean clone |

Swap in your own scenario; the file contents below change only in the project-specific lines.

## Shared foundations: the files both tools read

Write `AGENTS.md`, `docs/spec.md` and the ADR template by hand before any agent touches the repo. Everything else builds on them.

### Repository layout

```
integration-support-agent/
├── AGENTS.md                      # shared rules: build, test, conventions (both tools)
├── CLAUDE.md                      # @AGENTS.md + Claude Code-only notes
├── docs/
│   ├── spec.md                    # what we are building (human-owned)
│   ├── architecture.md            # one diagram + component list
│   └── decisions/                 # ADRs: 0001-cosmos-nosql-not-mongo.md, ...
├── .claude/
│   ├── settings.json              # permissions + hooks (committed)
│   ├── skills/                    # repeatable procedures (/new-tool, /adr)
│   └── agents/                    # subagents (reviewer, test-writer)
├── .mcp.json                      # MCP servers for Claude Code
├── .github/
│   ├── copilot-instructions.md    # Copilot-only additions
│   ├── instructions/              # path-scoped rules (*.instructions.md)
│   ├── prompts/                   # reusable prompt files (*.prompt.md)
│   ├── agents/                    # Copilot custom agents (*.agent.md)
│   └── workflows/
│       ├── ci.yml
│       └── copilot-setup-steps.yml
├── .vscode/mcp.json               # MCP servers for Copilot in VS Code
├── src/isa/                       # the agent package
├── tests/
├── evals/                         # eval cases (jsonl) + runner
└── infra/                         # Bicep
```

### Who reads what

| File | Claude Code | GitHub Copilot | Loaded |
| --- | --- | --- | --- |
| `AGENTS.md` | Via `@AGENTS.md` import in `CLAUDE.md` | VS Code agent mode, CLI and cloud agent | Every session |
| `CLAUDE.md` | Yes | Cloud agent and code review also read it | Every session |
| `.github/copilot-instructions.md` | No | Yes, all surfaces | Every request |
| `.github/instructions/*.instructions.md` | No | Yes, when a file matches `applyTo` | On matching files |
| `.claude/skills/*/SKILL.md` | Yes | Copilot also discovers agent skills; check your version | Only when relevant or invoked |
| `.claude/agents/*.md` | Yes (subagents) | No | When delegated to |
| `.github/agents/*.agent.md` | No | Yes (custom agents) | When selected |
| `docs/spec.md`, `docs/decisions/` | Only when referenced | Only when referenced | On demand |

Because Copilot can read both `AGENTS.md` and `CLAUDE.md`, never put the same rule in both. Shared rules go in `AGENTS.md`; `CLAUDE.md` holds only the import and Claude-specific notes.

### AGENTS.md (shared, \~60 lines)

```markdown
# Integration Support Agent

Python 3.12 agent on Microsoft Foundry that triages failed Logic Apps runs
and APIM errors. Read docs/spec.md before starting any task. Scope is fixed
there; do not add features that are not in it.

## Commands
- Install: `uv sync`
- Test: `uv run pytest -q`
- Lint/format: `uv run ruff check --fix . && uv run ruff format .`
- Type check: `uv run pyright`
- Evals: `uv run python -m evals.run --cases evals/cases.jsonl`
- Local Cosmos: `docker compose up cosmos-emulator`

## Layout
- src/isa/models/   Pydantic models, one file per container
- src/isa/repo/     Cosmos data access, no business logic
- src/isa/tools/    Agent tools, one tool per file, read-only in v1
- src/isa/agent/    Foundry agent setup; prompt lives in agent/prompt.md
- tests/            Mirrors src/ layout

## Conventions
- Async everywhere (azure-cosmos aio client).
- Auth via DefaultAzureCredential. Never keys or connection strings in code.
- Every tool: typed signature, docstring that says when the agent should call it,
  and a unit test with a fake repository.
- Errors: raise domain errors from src/isa/errors.py; do not return error strings.
- Logging: structlog, one event per tool call, include correlation_id.

## Working rules
- Plan first. For any task touching more than 2 files, write the plan in the
  PR description before code.
- Keep PRs under ~300 changed lines. Split otherwise.
- Do not create files the task did not ask for: no summaries, no examples,
  no new top-level folders, no new dependencies without an ADR.
- If you make a choice a reviewer would ask "why?" about, add an ADR in
  docs/decisions/ using docs/decisions/0000-template.md.
- Delete dead code and scaffolding in the same PR that replaces it.
- If the spec is unclear, stop and ask. Do not guess.

## Do not touch
- infra/ without a task that says so
- evals/cases.jsonl (human-curated)
```

### docs/spec.md (human-owned, one page)

```markdown
# Spec: Integration Support Agent v1

## Problem
Triage of failed integration runs takes 20-40 min of manual searching.

## Users
Integration support engineers (L2).

## In scope
1. Input: Logic Apps run ID or APIM correlation ID.
2. Find up to 5 similar past incidents (vector + keyword).
3. Find matching known-fix articles.
4. Return a triage note (schema in src/isa/models/triage.py).

## Out of scope
Remediation, ticketing, UI, write access to any Azure resource.

## Acceptance
- 20 eval cases; >= 16 return the correct likely cause.
- p95 latency < 15 s.

## Open questions
- Which incident history source seeds Cosmos? (owner: John)
```

### docs/decisions/0000-template.md

```markdown
# NNNN: <decision in one line>
Date: YYYY-MM-DD   Status: accepted | superseded by NNNN

## Context
What forced a choice (2-4 sentences).

## Decision
What we chose.

## Alternatives rejected
- Option: why not.

## Consequences
What this makes easier or harder.
```

The ADRs are the antidote to "why does this file exist?" Six months on, a reader follows `git log` to a PR, and the PR to an ADR.

## The task loop (both variants)

Every task runs the same loop: write or pick a scoped task, get a plan, approve it, implement on a branch, let hooks and CI check it, review, merge. The tool changes by phase; the loop does not.

&#91;embedded content: task loop · plan gate, checks, two reviewers\]

The plan gate and the two review stages are where slop gets stopped; hooks and CI only catch what is mechanical.

## Keeping it legible

Slop is mostly files and code nobody asked for, with no recorded reason. Check every PR, whoever wrote it, against this list.

### PR checklist

- [ ] Every changed behaviour points to a spec line or an ADR
- [ ] Every new file is listed in the PR's "What changed" with a one-line reason
- [ ] No `*_SUMMARY.md`, `NOTES.md`, `example_*.py`, `utils.py` or new top-level folders
- [ ] No new dependency without an ADR
- [ ] Replaced code is deleted, not left beside the new version
- [ ] Comments explain why, not what. Delete comments that restate the code
- [ ] Under \~300 changed lines, or split
- [ ] Tests assert on behaviour from the spec, not on implementation details

### Patterns to reject on sight

| Pattern | Why it's slop | What to ask for instead |
| --- | --- | --- |
| Wrapper class around one SDK call | Adds a layer with no decision in it | Call the SDK in the repository |
| `try/except Exception: log and continue` | Hides failures from tests and evals | Domain error from `errors.py` |
| Config option nobody set | Speculative flexibility | Hard-code until a second value exists |
| Markdown report of what the agent did | The PR description already is that | Delete it |
| Tests that mock everything | Prove nothing | Fakes at the repository boundary |
| Same rule in `AGENTS.md` and `copilot-instructions.md` | They drift and contradict | One place only |

### Keeping instruction files healthy

- When you correct an agent twice for the same thing, add one line to the right file. When a line stops being needed, delete it.
- If a rule can be checked by a linter, test or deny rule, move it there and remove it from the instructions.
- Re-read `AGENTS.md` at each phase boundary. Prune anything about a phase that's finished.
- In Claude Code, `/doctor prompt-audit` flags conflicting or stale lines; `/memory` shows what Claude has noted on its own, so you can delete what's wrong.
- Keep each instruction file under \~150 lines; move detail into skills or path-scoped files that load only when needed.

## Which tool for which job

Use Claude Code where the task needs judgement across the repo, and the Copilot cloud agent where the task is bounded enough to write as an issue. Use both reviewers on everything.

| Job | Better fit | Why |
| --- | --- | --- |
| Turning a spec into a plan | Claude Code (plan mode) | Interactive, reads the whole repo, you approve before code |
| Cross-cutting change (data layer, agent wiring) | Claude Code | Hooks and Stop-on-failing-tests keep it honest |
| Many similar, independent tasks | Copilot cloud agent | Runs in parallel from issues; each lands as its own PR |
| Quick edits while you're in a file | Copilot in VS Code | Lowest friction; path-scoped instructions apply |
| Independent review of a diff | Claude Code reviewer subagent + Copilot code review | Two reviewers that didn't write the code |
| Infra and CI | Copilot cloud agent | Runs in GitHub's environment where the workflows run |
| Exploring unfamiliar SDKs | Either, with the Microsoft Docs MCP server | Stops the model recalling stale APIs |

The shared `AGENTS.md`, one `SKILL.md` per procedure, and the spec plus ADRs are what let you switch tools mid-project without the codebase changing style.

## Sources

- [Claude Code changelog](https://code.claude.com/docs/en/changelog) (versions to 2.1.311, Oct 2026)
- [Claude Code memory: CLAUDE.md, imports, AGENTS.md](https://code.claude.com/docs/en/memory)
- [GitHub: custom agents configuration reference](https://docs.github.com/copilot/reference/custom-agents-configuration)
- [GitHub Changelog: coding agent supports AGENTS.md](https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/)
- [Copilot CLI custom agents and skills](https://www.devleader.ca/2026/07/23/github-copilot-cli-custom-agents-and-skills)
- [awesome-copilot AGENTS.md: file types and layout](https://github.com/github/awesome-copilot/blob/main/AGENTS.md)
- [Why long CLAUDE.md files get ignored](https://dev.to/eliran_kotzero_e1781dc487/why-your-long-claudemd-gets-ignored-and-how-to-fix-it-3hog)

* [GitHub: Copilot hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference)
* [GitHub Changelog: agent-specific instructions with excludeAgent](https://github.blog/changelog/2025-11-12-copilot-code-review-and-coding-agent-now-support-agent-specific-instructions/)
