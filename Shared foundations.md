# Shared foundations for AI-assisted development

Start here, then choose either [GitHub Copilot](<./GitHub Copilot.md>) or [Claude Code](<./Claude Code.md>). Each variant stands alone; using both products is optional.

This is a reusable working guide, not a complete application repository. Paths inside examples describe files in your own project. You can skip the illustrative scenario and use the [common task loop](#the-task-loop-both-variants) with your own code. The examples have not been validated in an installed agent harness.

Three kinds of guidance are kept distinct:

| Kind | Meaning | Example |
| --- | --- | --- |
| General practice | A broadly useful way of working | Give the agent an observable result to verify |
| Tool-specific behavior | Depends on the product, harness and version | How an instruction file or hook is loaded |
| Project policy | A choice your team must approve and maintain | Human-owned eval data or a required review gate |

The [official guidance](#sources) supports the core practices below. It does not prescribe this example's architecture, exact line limits, or a custom agent for every task.

## Why this guide exists

AI-built repos become difficult to maintain when scope, structure and "done" are left implicit. Keep people accountable for those decisions, record the important ones, and give the coding assistant enough context to implement and verify them.

The rules this guide follows:

1. **Agree scope before code.** For substantial work, a human-approved `docs/spec.md` says what is in and out. An assistant may draft it; a person decides. A small fix can use acceptance criteria in the task instead.
2. **One source of truth.** Shared rules live in `AGENTS.md`. `CLAUDE.md` and `copilot-instructions.md` only add what is specific to each tool.
3. **Important decisions are written down.** An ADR (Architecture Decision Record) explains a consequential choice, its alternatives and consequences. Do not create one for every routine implementation detail.
4. **Small, reviewable steps.** One task per change. Use a reviewed plan for complex or risky work; a brief agreed approach is enough for a small fix. Around 300 changed lines is a review heuristic, not a reason to split a coherent change artificially.
5. **Check with tools, not assurances.** Use formatters, linters and tests directly and in CI; add hooks where automatic enforcement is useful. Instruction files hold judgement, not substitutes for checks.
6. **No speculative additions.** New files, dependencies and abstractions need a task-related reason. Agree scope changes before making them; do not generate reports or scaffolding merely to describe the work.
7. **Instruction files stay focused.** Record non-obvious constraints and verified commands. Move specialized procedures into skills or scoped instructions. Around 150 lines is this guide's editing target, not a product limit or a guarantee of compliance.

## Start with the minimum useful workflow

Choose one bounded task in a repository you understand. State the goal, relevant files, constraints and how to verify success. Let the assistant inspect before editing, review its proposed approach when needed, then inspect the diff and check results before committing.

For example:

> Add the missing not-found behavior to the existing incident lookup tool.
> Input is supplied, sanitized integration error text; search only the
> synthetic incident dataset. Follow the existing result/error contract:
> report no relevant match rather than inventing an incident or fix.
> Read the tool, its tests and repository interface first. Change only the
> tool and its tests; no new dependencies, production access or dataset writes.
> Run the targeted tests and type check, and report results and limitations.

Start with project instructions and existing checks. Add a skill for a recurring procedure, a custom role for a recurring job, or a hook for an invariant only when it solves a concrete problem.

**Terminology:** the *coding assistant* edits the repository; the *application agent* is the software being built. Planner and reviewer are development roles. A developer's approval to change code is different from an application's end-user confirmation to perform an action.

## Optional illustrative scenario: Integration Support Agent

Given a supplied, sanitized integration error, find relevant incidents in a synthetic dataset and suggest a next step. This small scenario makes scope, instructions, tests and review concrete; it is not an application architecture or deployment tutorial.

**Example conventions, not tool requirements:** the snippets retain Python 3.12 and the `src/isa/` paths so they remain consistent. Substitute your project's language, layout and test commands as needed. No cloud account, database service, MCP server or deployment is needed for this scenario.

**What it does (v1 scope):**

- Accepts sanitized error text supplied with the task, not an ID requiring a live lookup.
- Reads relevant past incidents and known-fix information from synthetic local fixtures.
- Returns a triage note: likely cause, matching past incidents, suggested next step, confidence.
- Does not access production systems or write to the dataset or external systems.

**Out of scope for v1:** production access, retrieving live failure details, remediation, ticket creation, dataset writes, UI and deployment.

For example, a supplied error could say "Delivery failed: destination timeout." A synthetic incident describes the same symptom and a suggested check. The result cites that fixture as supporting evidence, not proof of the current failure's cause. When nothing relevant matches, it says so rather than inventing a fix.

Both tool guides use the not-found task above to demonstrate the same development loop. The [private-Azure case study](<./GitHub Copilot.md#optional-case-study-private-azure-project>) is separate optional context; its infrastructure and broader application scope are not part of this scenario.

## Shared foundations: the files both tools read

Own the decisions in `AGENTS.md`, `docs/spec.md` and ADRs. You may ask an assistant to draft or revise them, but approve changes to scope and policy explicitly. Create only the files the current task needs.

### Illustrative repository layout

```
integration-support-agent/
├── AGENTS.md                      # shared rules: build, test, conventions (both tools)
├── docs/
│   ├── spec.md                    # what we are building (human-owned)
│   └── decisions/                 # significant decisions and their rationale
├── .github/workflows/ci.yml       # checks, independent of the coding assistant
├── src/isa/                       # the agent package
├── tests/                         # includes synthetic fixtures and fakes
└── evals/                         # eval cases (jsonl) + runner
```

Add the selected variant's instruction files and only the customizations you use. The tree is a target layout, not a request to generate every folder at bootstrap.

### Ownership and loading

| Material | Owner | How it reaches the coding assistant |
| --- | --- | --- |
| `AGENTS.md` | Project contributors | Copilot supports it as project instructions; Claude uses the explicit import shown in its variant |
| Tool-specific instructions | Project contributors | Follow the selected harness's discovery and scoping rules |
| `docs/spec.md`, ADRs | Human decision owner; assistant may draft | Reference them explicitly and verify that the relevant content was read |
| Skills and custom roles | Project contributors | Invoke or select them when the task needs them |
| Personal preferences | Individual developer | Use the product's supported user-scoped location |

A link, file name or installed extension is not proof that instructions loaded or were followed. Test a representative task in a new session and inspect references/tool activity. Changing the language model does not change the harness or its configuration format. Each variant links its current loading reference.

### AGENTS.md (illustrative scenario policy)

```markdown
# Integration Support Agent

Example baseline: Python 3.12 incident lookup using supplied, sanitized
integration error text and synthetic local fixtures. No production access
or writes. Read docs/spec.md before starting a task; do not add features
that are not in it.

## Commands
- Install: `uv sync`
- Offline tests: `uv run pytest -q -m "not live"`
- Targeted tests: `uv run pytest -q tests/tools -m "not live"`
- Lint: `uv run ruff check .`
- Format check: `uv run ruff format --check .`
- Fix formatting only in the files changed for the task.
- Type check: `uv run pyright`
- Evals: `uv run python -m evals.run --cases evals/cases.jsonl`

## Layout
- src/isa/models/   Existing input/result contracts
- src/isa/repo/     Read-only synthetic dataset access
- src/isa/tools/    Incident lookup behavior
- src/isa/agent/    Triage instructions in agent/prompt.md
- tests/            Mirrors src/ layout; synthetic fixtures and fakes

## Conventions
- Follow the existing interfaces; no new SDKs or network clients for this task.
- Never commit credentials.
- Every tool: typed signature, docstring that says when the agent should call it,
  and a unit test with a fake repository.
- Errors: raise domain errors from src/isa/errors.py; do not return error strings.
- Logging: structlog, one event per tool call, include an opaque correlation_id.
  No message bodies or personal identifiers in routine telemetry.

## Working rules
- For nontrivial or risky work, agree the plan and affected files before
  editing. Put it in the task discussion or draft PR if one exists.
- Prefer small PRs; explain why a change over ~300 lines belongs together.
- Do not create files the task did not ask for: no summaries, no examples,
  no new top-level folders, no new dependencies without an ADR.
- For consequential choices not already explained, add an ADR in
  docs/decisions/ using docs/decisions/0000-template.md.
- Delete dead code and scaffolding in the same PR that replaces it.
- If the spec is unclear, stop and ask. Do not guess.

## Human approval required
- evals/cases.jsonl and src/isa/agent/prompt.md are human-owned.
  Propose changes first; edit only with explicit authorization.
- Never weaken permission or hook configuration to complete another task.
```

These templates assume the named project dependencies, tests and eval runner exist; they are not supplied in this repository. For the bounded task, assume an existing lookup tool and synthetic fixtures, not a new application to scaffold. The commands retain `-m "not live"` for consistency with the hook/CI examples; this scenario needs no live tests. In projects that have them, register the marker and keep live setup out of ordinary test collection; a marker alone is not a network boundary.

### docs/spec.md (human-approved)

```markdown
# Spec: Integration Support Agent v1

## Problem
Triage of failed integration runs takes 20-40 min of manual searching.

## Users
Integration support engineers (L2).

## In scope
1. Input: supplied, sanitized integration error text.
2. Find up to 5 relevant incidents in a synthetic local dataset.
3. Use matching known-fix information from those synthetic records.
4. Return a triage note with likely cause, supporting matches, suggested
   next step and confidence, following the existing result contract.
5. Report no relevant match when the dataset does not support a suggestion.

## Out of scope
Production access, fetching failure details from run/correlation IDs,
remediation, ticketing, dataset or external writes, UI and deployment.

## Acceptance
- 20 eval cases; >= 16 return the correct likely cause.
- p95 latency < 15 s.

## Open questions
- Which synthetic fixtures and expected causes are approved for evaluation?
  (owner: project maintainer)
```

Before using the acceptance targets, record the expected cause for each human-curated case, scoring rules, model/configuration and dataset version. Measure end-to-end latency at a declared concurrency, including or excluding cold starts explicitly; record the sample size, repetitions and p95 calculation. The 20 correctness cases alone are not a robust latency benchmark.

Include empty results, ambiguous evidence, timeouts and permission failures in the agreed test/eval coverage. Record failures rather than returning success-shaped answers. Changing the acceptance targets needs a spec change approved by its owner, not just a new ADR.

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

For substantial work, use this loop with either tool:

```mermaid
flowchart LR
    A[Scope and explore] --> B[Agree plan]
    B --> C[Implement on a branch]
    C --> D[Run relevant checks]
    D --> E[Review diff and evidence]
    E --> F[Human approval and merge]
    E -->|Changes needed| C
```

For a small fix, the plan can be a short statement in the task. A separate AI review is optional; when independence matters, use a fresh review session or subagent rather than merely changing roles in the same conversation. Neither an AI verdict nor a green check substitutes for the required human approvals.

### What each check proves

| Check | Where | Evidence |
| --- | --- | --- |
| Lint, format, types | Local and CI | Command, exit status and useful diagnostics |
| Unit tests with fakes | Local and CI, no live services | Targeted behavior passes without live credentials |
| Emulator/integration tests | Prepared local environment | Actual repository/SDK behavior under stated emulator limitations |
| Live tests | Explicitly authorized environment | Identity, connectivity and service behavior; never implied by unit tests |
| Application evals | Declared model/data environment | Correctness score and latency results against the spec |

Use the smallest relevant check during iteration, then the agreed merge gates. If a check cannot run, report **NOT VERIFIED** and the reason. Do not silently replace it with a different check.

## Keeping it legible

Slop is mostly files and code nobody asked for, with no recorded reason. Check every PR, whoever wrote it, against this list.

### PR checklist

- [ ] Every changed behaviour points to the spec, an approved task or an ADR
- [ ] Every new file is listed in the PR's "What changed" with a one-line reason
- [ ] No reports, scaffolding, helpers or dependencies without a task-related reason
- [ ] New dependencies are approved; consequential choices have an ADR
- [ ] Replaced code is deleted, not left beside the new version
- [ ] Comments explain why, not what. Delete comments that restate the code
- [ ] The change is small enough to review, or its size is justified
- [ ] Tests assert on behaviour from the spec, not on implementation details
- [ ] Review includes committed, staged, unstaged and relevant untracked content
- [ ] Required checks have evidence; unverified checks and outstanding sign-offs block shipment

### Patterns to reject on sight

| Pattern | Why it's slop | What to ask for instead |
| --- | --- | --- |
| Wrapper class with no distinct responsibility | Adds a layer without a useful boundary | Reuse the existing repository boundary unless an adapter is justified |
| `try/except Exception: log and continue` | Hides failures from tests and evals | Domain error from `errors.py` |
| Config option with no requirement | Speculative flexibility | Use a fixed value unless configuration has a demonstrated purpose |
| Unrequested report of what the agent did | Duplicates the PR description | Keep the explanation with the change |
| Tests that mock the behavior being tested | Miss actual behavior | Fakes at external boundaries, plus appropriate integration coverage |
| Same rule in `AGENTS.md` and `copilot-instructions.md` | They drift and contradict | One place only |

### Keeping instruction files healthy

- When you correct an agent twice for the same thing, add one line to the right file. When a line stops being needed, delete it.
- If a rule can be checked by a linter, test or deny rule, move it there and remove it from the instructions.
- Re-read `AGENTS.md` at each phase boundary. Prune anything about a phase that's finished.
- Use the selected tool's instruction diagnostics; its variant explains the relevant commands and limitations.
- Move detail into skills or path-scoped files when it does not belong in every task. Check actual loading and behavior rather than relying on a line count.

## Choose the lightest suitable workflow

Either variant can plan, implement and review. Choose the interaction and execution environment according to the task, available permissions and connectivity, not a blanket ranking of products.

| Job | Approach | Why |
| --- | --- | --- |
| Small, well-understood edit | Direct request or editor assistance | Avoid unnecessary setup and delegation |
| Unclear or cross-cutting change | Explore and plan before implementation | Resolve scope and approach while changes are still cheap |
| Recurring procedure | Skill | Keep detailed instructions out of every conversation |
| Independent review | Fresh session or subagent, with a complete diff | Separate review from the implementation conversation |
| Independent parallel tasks | Separate branches/worktrees or prepared remote sessions | Avoid overlapping writes; account for additional context and cost |
| Private-resource work | An authorized environment with the necessary connectivity | Cloud execution does not automatically inherit a local VPN or identity |

### Context and recovery

Stay in the same conversation while iterating on the same task. Start fresh for unrelated work; use supported compaction when a continuing task has accumulated stale exploration. Carry forward the scope, decisions and verification evidence, not every discarded approach.

Inspect existing changes before starting and do not overwrite unrelated work. If the assistant goes off track, stop, inspect what happened and redirect with a smaller task. Chat checkpoints may restore files and conversation, but they do not undo completed commands, deployments or changes to external services. Those need Git or service-specific recovery.

Shared instructions and decisions let you switch tools without changing the project's rules. They do not make the tools' permissions, hooks or context semantics interchangeable.

## Sources

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [GitHub Copilot best practices](https://docs.github.com/en/copilot/get-started/best-practices)
- [VS Code AI best practices](https://code.visualstudio.com/docs/agents/best-practices)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Claude Code memory: CLAUDE.md, imports, AGENTS.md](https://code.claude.com/docs/en/memory)

Product behavior changes. Before adopting a variant, record the host/harness and versions you actually test. A documentation review is not runtime certification.
