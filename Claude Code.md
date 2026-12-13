# Claude Code variant

Use this variant after [Shared foundations](<./Shared foundations.md>). It is a standalone alternative to [GitHub Copilot](<./GitHub Copilot.md>). Apply it to your own project, or use the optional [Integration Support Agent scenario](<./Shared foundations.md#optional-illustrative-scenario-integration-support-agent>): supplied, sanitized integration error text, synthetic local incidents, and a suggested next step. No production access or writes are needed. Its Python 3.12 commands and `src/isa/` paths are illustrative conventions.

**Status:** the snippets are reference templates, not an installed workspace or a complete application. Human ownership of scope and policy does not require manually typing every file; Claude can draft material for review.

## Prerequisites and minimal setup

1. Start with the shared scope and verified commands in `AGENTS.md`, then the `CLAUDE.md` import below. You do not need every skill, hook or subagent to begin.
2. Use a supported Claude Code terminal or extension environment and record the version you test. Choosing a Claude model in another product does not select the Claude Code harness.
3. Try one bounded task with explicit constraints and a check to run. Inspect its diff and actual check output.
4. Add specialized instructions, skills, subagents and hooks only for a recurring need or an invariant. Use plan mode for complex or risky work, not as ceremony for every trivial edit.

The [current best-practice guide](https://code.claude.com/docs/en/best-practices) recommends starting with a small amount of relevant context and verifiable results. The optional controls below make that workflow more repeatable; their configuration and failure behavior still need testing.

## At a glance

Choose the mechanism that fits the need; you do not need every configuration file.

| Need | Mechanism | File |
| --- | --- | --- |
| Non-obvious facts and guidance | Project memory | `CLAUDE.md` (imports `AGENTS.md`) |
| Guidance for one part of the codebase | Path-scoped rules | `.claude/rules/*.md` with `paths` |
| Automation at a lifecycle event | Hooks | `.claude/settings.json` |
| Denying covered tool operations | Permission rules | `.claude/settings.json` |
| A procedure you repeat | Skill (also a `/command`) | `.claude/skills/<name>/SKILL.md` |
| A focused job in a clean context | Subagent | `.claude/agents/<name>.md` |
| Access to external systems | MCP | `.mcp.json` |

Custom slash commands and skills are now the same thing: a skill folder becomes `/name`, and Claude can also load it when its description matches the task.

**Where it runs:** the terminal or Claude Code extension for interactive work. Cloud sessions and GitHub review integrations are optional, separately configured environments. Do not assume they inherit your local credentials, VPN, user hooks or filesystem.

### Claude Code files in the repo

```
CLAUDE.md                     # @AGENTS.md + Claude-only notes
.claude/
├── settings.json             # permissions + hooks (committed)
├── settings.local.json       # your overrides (git-ignored)
├── rules/                    # optional path-scoped guidance
├── skills/
│   ├── new-tool/SKILL.md
│   └── adr/SKILL.md
└── agents/
    ├── reviewer.md
    └── test-writer.md
.mcp.json
AGENTS.md                     # shared rules
```

Create only the customizations you use. Formatting/test hooks require the example's working project dependencies; the formatter below also requires `jq`.

### If you ever run both tools in one repo

- Copilot can also load repository `.claude/settings.json` hooks. Applicable hook sources can run together; check for duplicates and test the destination payload/output contract before reuse.
- Keep shared rules in `AGENTS.md`, not repeated across product-specific files. Do not assume another product implements Claude's imports, permissions or frontmatter.
- Skills share a useful format, but discovery and supported fields depend on the harness. Keep one canonical procedure where possible and verify discovery rather than merely mentioning its path.

See the [Copilot hook reference](https://docs.github.com/en/copilot/reference/hooks-reference) for cross-tool loading. Using both products is not necessary for independent review.

## CLAUDE.md, settings and MCP

### CLAUDE.md

```markdown
@AGENTS.md

## Claude Code workflow

- When the task needs a reviewed plan, use /plan or the plan permission
  mode; wait for the developer's implementation approval.
- For a fresh-context review, invoke the reviewer subagent with the complete
  diff and check results, or use the supported built-in review workflow.
- New read-only application tool: use /new-tool.
  Propose significant decisions; the developer can invoke /adr.
- Inspect the supplied synthetic fixtures and existing interfaces rather
  than guessing field names. Do not fetch live incident data for the example.
- For version-sensitive APIs, consult current official documentation
  through fetch or an appropriate documentation MCP server, if configured.
```

The import supplies the shared commands; hooks do not replace the need to know how to run a targeted check. Put personal preferences in a supported local/user file, such as git-ignored `CLAUDE.local.md`, rather than the shared policy.

Use `/context all` to inspect loaded context and test the instructions in a fresh session. For folder-specific rules, use `.claude/rules/` with a `paths` filter rather than expanding the main file. See the [memory reference](https://code.claude.com/docs/en/memory).

`/doctor prompt-audit` audits instruction problems and requires Claude Code v2.1.283 or later. Check the [commands reference](https://code.claude.com/docs/en/commands) for availability. Current `/agents` guidance is to ask Claude to create/manage subagents or edit their files; the old interactive creator applied to v2.1.197 and earlier.

### .claude/settings.json (optional, human-reviewed)

This example combines permission rules with an edited-file formatter and an offline-test Stop hook. Enable the hooks only after dependencies and tests work. The rules are not a complete filesystem or network sandbox.

```json
{
  "permissions": {
    "allow": [
      "Bash(uv run pytest:*)",
      "Bash(uv run ruff:*)",
      "Bash(uv run pyright:*)",
      "Bash(uv run python -m evals.run:*)",
      "Bash(git status)", "Bash(git diff:*)", "Bash(git log:*)"
    ],
    "deny": [
      "Read(./.env)", "Read(./.env.*)",
      "Edit(evals/cases.jsonl)",
      "Edit(src/isa/agent/prompt.md)",
      "Edit(.claude/settings.json)",
      "Bash(git push --force*)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command",
            "command": "file=$(jq -r '.tool_input.file_path // empty') || exit 1; case \"$file\" in *.py) uv run ruff check --fix -- \"$file\" 1>&2 && uv run ruff format -- \"$file\" 1>&2 ;; esac" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command",
            "command": "uv run pytest -q -x -m 'not live' 1>&2 || { printf '%s\\n' 'Offline tests failed or could not run. Inspect the diagnostics; report environment or baseline blockers without changing unrelated code.' >&2; exit 2; }" }
        ]
      }
    ]
  }
}
```

- The deny rules cover matching operations; they do not constrain every possible script or external tool. Permission rules and sandboxing have different coverage. Use least-privileged service identities as a separate control.
- The formatter handles the Python file reported by `Edit` or `Write`, not the whole repository. Shell-based edits and other tool shapes need separate handling; CI still checks formatting.
- `Stop` returns test diagnostics and exits 2 on failure. Missing dependencies and failed collection are blockers too, not proof of an application defect.
- Stop hooks run at turn completion, including planning-only turns. Leave this gate disabled during bootstrap; a developer must explicitly manage and restore any temporary exemption for an expected failing test-first stage. The assistant must not weaken its own configuration to finish.
- Runtime stop-block limits and other exceptions mean a completed turn is not proof that tests passed. Check actual results and keep CI/human approval gates.

Ordinary diagnostics go to stderr, not hidden output. Verify where the host presents them. Hook crash/timeout handling depends on configuration and event; consult the [hook reference](https://code.claude.com/docs/en/hooks) rather than assuming all failures block. For OS-level isolation, review the [sandbox and permission guidance](https://code.claude.com/docs/en/best-practices#limit-access-with-permission-rules-and-the-sandbox).

Other projects may need additional deny rules for infrastructure or live operations. Those are project-specific controls, not setup for this scenario. An authorized developer manages and restores any narrow exception; a local allow does not override a deny, and permission to edit configuration is not permission to deploy it.

### Verify the controls

In a disposable test workspace, record the host/version and exercise:

1. Discovery and a single hook execution for the intended event.
2. An ordinary allowed edit and a protected-file edit attempt.
3. Formatting one Python file without changing unrelated files.
4. Passing and failing tests with visible diagnostics.
5. Missing executables, malformed payloads and timeout behavior.
6. Restoration of any developer-authorized exception.

Do not use real secrets as test fixtures. Do not install the example simply because its JSON parses.

### .mcp.json

MCP is optional and is not needed to search the scenario's local fixtures. This example shows development-time documentation access only:

```json
{
  "mcpServers": {
    "microsoft-docs": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

This is the coding assistant's server, not an application runtime tool. Use a documentation source relevant to your stack; Microsoft Learn is just one example. Any live-data server in another project needs separately verified identity, capabilities and connectivity, not assumptions based on this local scenario.

Use `/mcp` to inspect configured servers, and enable only those needed for the task. Pin and record versions for any locally executed MCP packages. The configuration key is `mcpServers` here, rather than `servers` in VS Code's configuration.

## Skills and subagents

### .claude/skills/new-tool/SKILL.md

```markdown
---
name: new-tool
description: Add or change a read-only application tool in src/isa/tools
  with its tests. Use for the optional Integration Support Agent scenario.
---

1. Read docs/spec.md and confirm the requested behavior is in scope.
2. Read an existing tool and its repository interface; follow that pattern.
3. Add or update only the requested tool. Preserve its typed interface and
   Pydantic result/error contract. For a new tool, follow the existing async
   pattern; its docstring states what it returns and "Call this when ...".
4. Use the repository boundary to read synthetic fixtures; no live service
   calls or dataset writes.
5. Add or update the tool's tests using tests/fakes.py: cover success,
   not found and repository error as relevant to the changed behavior.
6. Register a new tool in src/isa/agent/tools.py; an existing-tool fix does
   not need a registration change.
7. Run `uv run pytest -q tests/tools -m "not live"` and `uv run pyright`.
8. Explain the spec requirement served and propose any new eval case for
   the human owner. Do not change protected material without authorization.
```

### .claude/skills/adr/SKILL.md

```markdown
---
name: adr
description: Record an architecture decision. Use when choosing between
  libraries, services, data shapes or patterns, or when asked "why".
disable-model-invocation: true
---

1. Find the next number in docs/decisions/.
2. Copy docs/decisions/0000-template.md to NNNN-<kebab-title>.md.
3. Fill it from the conversation. Context and Decision: max 4 sentences each.
   List at least one rejected alternative with the reason.
4. Obtain approval for any resulting scope or policy change, and update
   affected documentation with the implementation.
5. Link the ADR from the PR description.
```

`disable-model-invocation: true` makes this skill user-invoked. It does not prevent writing an ADR through other tools; that still follows the project's approval policy.

### .claude/agents/reviewer.md

```markdown
---
name: reviewer
description: Reviews a supplied change set against the spec and repo rules
  without editing files. Use when an independent review is requested.
tools: Read, Grep, Glob
---

Review the supplied diff and verification evidence. Require the intended
base, committed/staged/unstaged changes and relevant untracked contents.
If input is missing, report BLOCKED; do not infer a complete review.
Read related code as needed. Do not edit files or run commands.

Report PASS with evidence, FAIL for a demonstrated problem, N/A when
inapplicable, or NOT VERIFIED when evidence is missing. Cite file:line:
1. Every changed behaviour traces to docs/spec.md or an approved task.
2. New files and abstractions have a task-related reason.
3. Dependencies follow project policy and relevant ADRs.
4. Each new tool has a docstring with "Call this when" and a test.
5. No committed credentials; auth and telemetry follow project policy.
6. Replaced code and unused scaffolding are removed.
7. Consequential decisions have an explanation or ADR.
8. The example's application tools remain read-only.
9. Required checks have results; do not claim to have run them yourself.
10. Human-owned evals, prompts and permission/hook configuration have
    explicit authorization. List pending approvals as SIGN-OFF; distinguish
    human-authored changes from authorized assistant edits.

End with VERDICT: ship | fix first | blocked and the exact review scope.
Use fix first for any FAIL; otherwise blocked for required evidence or
sign-offs still missing. Ship requires neither. Human approval is separate.
```

Invoke it as a fresh subagent, supplying the spec, full diff and check results rather than the implementation conversation. A persona saying "you did not write this" does not itself create independent context.

Prepare the review snapshot in your terminal. These examples assume the intended PR base is `main`; replace it as needed:

```bash
git status --short
git branch --show-current
git diff main...HEAD --stat
git diff main...HEAD
git diff --cached
git diff
git ls-files --others --exclude-standard
```

Provide relevant untracked contents after checking for secrets. On `main`, omit the branch comparison; review a past commit only when that is the requested scope. Refresh the snapshot after changes. Keeping Bash out of this role avoids pretending that a prompt is a command allowlist.

### .claude/agents/test-writer.md

```markdown
---
name: test-writer
description: Writes tests from an approved spec and supplied interfaces
  before implementation. Use when a test-first approach is appropriate.
tools: Read, Grep, Glob, Write, Edit
---

Use docs/spec.md and the supplied signatures, not the implementation.
Write only the agreed test files. Cover observable behavior and edge cases.
Report which tests need to be run; do not claim a red or green result.
```

The parent session or developer runs the targeted tests and confirms that they fail because behavior is missing, not merely because of an import/setup error. Then implement and rerun. The test-writer's path scope is an instruction, not a filesystem boundary; inspect its diff.

## Who decides and who drafts

People own scope, policy, credentials and acceptance. Claude may draft both prose and implementation, but generation is not approval or verification.

| Material | Human responsibility | Claude's role |
| --- | --- | --- |
| Spec, shared rules and ADRs | Approve decisions and real alternatives | Draft and identify contradictions |
| Application prompt and eval cases | Approve content and any protected edit | Suggest changes; edit only within authorization |
| Permissions and hooks | Approve coverage, exceptions and tested behavior | Draft separately; never weaken to complete another task |
| `CLAUDE.md`, skills and subagents | Keep them focused and verify loading | Draft from actual recurring needs; `/init` can help bootstrap |
| MCP configuration | Approve systems, identity and capabilities | Draft configuration; inspect with `/mcp` |
| Code, CI and infrastructure | Approve task scope and live operations | Implement and report actual verification evidence |

## Optional illustration: one small change

Use the [common task loop](<./Shared foundations.md#the-task-loop-both-variants>) with any project. For this illustration, assume the scenario already has a lookup tool and tests. Use the same bounded task as the Copilot guide:

> Add the missing not-found behavior to the existing incident lookup tool.
> Input is supplied, sanitized integration error text; search only the
> synthetic incident dataset. Follow the existing result/error contract:
> report no relevant match rather than inventing an incident or fix.
> Read the tool, its tests and repository interface first. Change only the
> tool and its tests; no new dependencies, production access or dataset writes.
> Run the targeted tests and type check, and report results and limitations.

1. Use `/plan` or the plan permission mode if the existing result/error contract needs clarification; approve that interpretation before editing.
2. Ask Claude to make the bounded change. `/new-tool` can guide the procedure; a test-writer subagent is optional, not a reason to expand the task.
3. Run `uv run pytest -q tests/tools -m "not live"` and `uv run pyright`. Check both a matching fixture and no relevant match, without changing the fixture data. If using test-first development, verify the initial failure and subsequent passing result.
4. Review the complete diff and evidence, using a fresh reviewer if useful. Preserve the full scenario's [acceptance targets](<./Shared foundations.md#docsspecmd-human-approved>); targeted tests alone do not prove they are met.

There is no database provisioning, hosted-agent wiring or deployment stage in this illustration. Parallel or cloud sessions remain optional tool capabilities, not requirements for this task.

## Context, maintenance and recovery

Keep related iteration in the same session. For unrelated tasks, start fresh; for a long continuing task, use supported compaction and retain the scope, decisions and check results. Enable only relevant MCP servers and add subagents when their independent context or tool scope justifies the extra work.

When a session goes off track, stop and inspect the diff before redirecting or restoring a checkpoint. Rewinding files/chat does not reverse completed shell commands or external service changes. Use Git and the service's recovery mechanism for those effects.

Recheck instruction loading, commands, hook schemas and permissions when upgrading Claude Code or moving between terminal, extension and cloud environments. Prune instructions that merely repeat what the code or linter already says.

## Sources

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Commands and version requirements](https://code.claude.com/docs/en/commands)
- [Memory, imports and scoped rules](https://code.claude.com/docs/en/memory)
- [Hook events and failure behavior](https://code.claude.com/docs/en/hooks)
- [Permission rules and their coverage](https://code.claude.com/docs/en/permissions)
- [Subagent configuration and context](https://code.claude.com/docs/en/sub-agents)
- [Cloud environment differences](https://code.claude.com/docs/en/cloud-environments)
