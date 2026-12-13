# Claude Code variant

Use this variant after [Shared foundations](<./Shared foundations.md>). It is a standalone alternative to [GitHub Copilot](<./GitHub Copilot.md>), using the same read-only Integration Support Agent example (`src/isa/`, Python 3.12).

**Status:** the snippets are reference templates, not an installed workspace or a verified Azure deployment. Human ownership of scope and policy does not require manually typing every file; Claude can draft material for review.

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
- If the cosmos MCP server is configured and access is authorized, inspect
  actual data shapes rather than guessing. Use its read-only identity.
- For version-sensitive Azure APIs, consult current official documentation
  through fetch or the configured microsoft-docs MCP server.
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
      "Edit(infra/**)",
      "Edit(.claude/settings.json)",
      "Bash(az * delete*)", "Bash(azd down*)",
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

```json
{
  "mcpServers": {
    "cosmos": {
      "type": "http",
      "url": "${COSMOS_MCP_URL}"
    },
    "microsoft-docs": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

This is optional development-time access, not the application agent's runtime tool configuration. Point `COSMOS_MCP_URL` at an authorized endpoint with a read-only identity and verify its authentication, tool capabilities and network route. Omit that server if none is available; the placeholder is not a provisioned service.

Use `/mcp` to inspect configured servers, and enable only those needed for the task. Pin and record versions for any locally executed MCP packages. The configuration key is `mcpServers` here, rather than `servers` in VS Code's configuration.

## Skills and subagents

### .claude/skills/new-tool/SKILL.md

```markdown
---
name: new-tool
description: Add a new read-only agent tool to src/isa/tools with its test.
  Use when the task is to add or change an agent tool.
---

1. Read docs/spec.md and confirm the tool is in scope. If not, stop.
2. Read one existing tool in src/isa/tools/ and copy its shape exactly.
3. Create src/isa/tools/<tool_name>.py:
   - async function, fully typed, Pydantic return model
   - docstring line 1: what it returns
   - docstring line 2: "Call this when ..." (the agent reads this)
   - uses a repository from src/isa/repo/, never the Cosmos client directly
4. Create tests/tools/test_<tool_name>.py using tests/fakes.py.
   Cover: happy path, not found, repository error.
5. Register the tool in src/isa/agent/tools.py. Nothing else changes.
6. Run `uv run pytest -q tests/tools -m "not live"` and `uv run pyright`.
7. In the PR body: one paragraph on why the tool is needed, citing the
   spec line it serves.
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

## Building it, phase by phase

These phases apply only to the shared worked example. Use the [common task loop](<./Shared foundations.md#the-task-loop-both-variants>) for other work. Parallel or cloud sessions are optional; each needs isolated changes and its own verified environment.

### Phase 0: spec and skeleton

1. Approve `docs/spec.md` and the human-owned policy in `AGENTS.md`.
2. Enter plan mode with `/plan` or Shift+Tab: "Read docs/spec.md and AGENTS.md. Propose the minimal package skeleton for src/isa and tests. List every file and why. No code yet."
3. Cut anything you can't justify, approve, let it create the skeleton.
4. Use `/adr` for the actual decisions, such as Cosmos for NoSQL and Python with uv. Do not invent rejected alternatives merely to fill the template.

### Phase 1: data layer

1. With authorized synthetic data and a configured server: "Inspect representative documents with the cosmos MCP server. Propose Pydantic models in src/isa/models. Plan only." Otherwise request a sanitized schema/sample; do not guess.
2. Approve, then "Implement the models and a repository per container in src/isa/repo, with tests against the emulator."
3. Run the targeted tests and type checks. If hooks are enabled, inspect their results rather than treating turn completion as proof.
4. For an independent review, supply the reviewer subagent with the complete snapshot. Fix findings, resolve blockers and sign-offs, and review the PR yourself.

### Phase 2: tools

1. Use test-first development where helpful; verify the initial failure and subsequent passing result.
2. Run `/new-tool find_similar_incidents`, then other scoped tool tasks. Parallelize only independent work with separate branches/worktrees and accessible dependencies.
3. Review each complete diff and its evidence. Challenge changes outside the plan rather than accepting an automated verdict.

### Phase 3: agent wiring

1. Approve `src/isa/agent/prompt.md` and the 20 human-curated eval cases. Proposals may be drafted by Claude; protected edits need explicit authorization.
2. Plan mode: "Wire a Foundry agent using the prompt file and the registered tools. Consult current official SDK documentation, using microsoft-docs if configured."
3. "Run the evals and summarise failures by cause." Review proposed prompt changes without changing expected answers merely to improve the score.

### Phase 4: hardening

Review the accumulated implementation against the spec, including errors, tracing and unnecessary code. Meet the existing targets: at least 16 correct likely causes out of 20 cases and p95 latency below 15 seconds under the documented measurement conditions. Changing those targets requires an approved spec change.

### Phase 5: deploy

An authorized developer manages any narrowly scoped exception needed to edit infrastructure; a local allow rule does not override a deny. Review and restore the intended policy afterward. Configuring Bicep or CI does not authorize a live deployment. Deployment readiness requires an actual authorized `azd up` check from a prepared clean clone and the relevant service/network checks, not just template compilation.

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
