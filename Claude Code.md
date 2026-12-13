# Claude Code variant

Kept for reference: the same project built with Claude Code as the only agent. Shared files (`AGENTS.md`, `docs/spec.md`, ADRs) are in the Shared foundations tab.

## At a glance

Claude Code's building blocks each map to one job, so each lives in a different file.

| Need | Mechanism | File |
| --- | --- | --- |
| Facts and rules every session needs | Memory | `CLAUDE.md` (imports `AGENTS.md`) |
| Things that must always happen | Hooks | `.claude/settings.json` |
| Things that must never happen | Permission deny rules | `.claude/settings.json` |
| A procedure you repeat | Skill (also a `/command`) | `.claude/skills/<name>/SKILL.md` |
| A focused job in a clean context | Subagent | `.claude/agents/<name>.md` |
| Access to external systems | MCP | `.mcp.json` |

Custom slash commands and skills are now the same thing: a skill folder becomes `/name`, and Claude can also load it when its description matches the task.

**Where it runs:** the terminal or the VS Code extension for interactive work; cloud sessions for long or parallel tasks you check on later; Code Review on GitHub PRs (`@claude review`).

### Claude Code files in the repo

```
CLAUDE.md                     # @AGENTS.md + Claude-only notes
.claude/
├── settings.json             # permissions + hooks (committed)
├── settings.local.json       # your overrides (git-ignored)
├── skills/
│   ├── new-tool/SKILL.md
│   └── adr/SKILL.md
└── agents/
    ├── reviewer.md
    └── test-writer.md
.mcp.json
AGENTS.md                     # shared, see Shared foundations
```

### If you ever run both tools in one repo

- Copilot CLI also reads hooks from `.claude/settings.json`, so keep hooks in one place or they run twice.
- Copilot's cloud agent and code review read `CLAUDE.md`, so keep it to the `@AGENTS.md` import plus Claude-only notes.
- Skills use the same `SKILL.md` format in both tools. Keep one copy and point the other tool's agent or instructions at it.

## CLAUDE.md, settings and MCP

### CLAUDE.md

```markdown
@AGENTS.md

## Claude Code only

- Start every task in plan mode. Show the plan, wait for approval.
- Use the reviewer subagent before saying a task is done.
- New agent tool: run /new-tool. New design decision: run /adr.
- Use the cosmos MCP server to inspect real container shapes; never
  guess field names. It is read-only.
- Use the microsoft-docs MCP server for Azure SDK APIs instead of
  recalling them.
- Personal notes (not committed): @~/.claude/isa-notes.md
```

That is the whole file. Formatting and tests aren't in it because hooks run them; build commands aren't in it because `AGENTS.md` has them. `/doctor prompt-audit` reports conflicting or stale lines across `CLAUDE.md`, `AGENTS.md`, rules and skills without changing anything.

### .claude/settings.json (committed)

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
            "command": "uv run ruff check --fix --quiet . && uv run ruff format --quiet ." }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command",
            "command": "uv run pytest -q -x >/dev/null 2>&1 || { echo 'Tests failing: fix before finishing' >&2; exit 2; }" }
        ]
      }
    ]
  }
}
```

- The `deny` list turns `AGENTS.md`'s "do not touch" into something enforced, including the settings file itself.
- `PostToolUse` formats after every edit, so formatting never appears in review.
- `Stop` exits 2 while tests fail, which sends Claude back to fix them instead of ending the turn. Remove it during exploratory spikes.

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

Point `COSMOS_MCP_URL` at your deployed Cosmos DB MCP Toolkit endpoint, with a read-only identity. Note the key is `mcpServers` here, `servers` in VS Code's `mcp.json`.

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
6. Run `uv run pytest -q tests/tools` and `uv run pyright`.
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
4. Link the ADR from the PR description.
```

`disable-model-invocation: true` means only you run `/adr`; Claude won't write ADRs on a whim.

### .claude/agents/reviewer.md

```markdown
---
name: reviewer
description: Reviews a finished change against the spec and repo rules.
  Use before declaring any task done.
tools: Read, Grep, Glob, Bash(git diff:*)
model: sonnet
---

You review the current branch's diff against main. You did not write it.

Check, and report each as PASS or FAIL with file:line:
1. Every changed behaviour traces to a line in docs/spec.md.
2. No files created that the task did not need (summaries, examples,
   unused helpers, new top-level folders).
3. No new dependency without an ADR in docs/decisions/.
4. Each new tool has a docstring with "Call this when" and a test.
5. No secrets, keys or connection strings.
6. Dead code or scaffolding left behind.
7. Anything a reader would ask "why?" about that has no ADR.

End with: VERDICT: ship | fix first. Do not edit files.
```

The reviewer runs in its own context with read-only tools, so it judges the diff without the reasoning that produced it.

### .claude/agents/test-writer.md

```markdown
---
name: test-writer
description: Writes tests from the spec and function signatures before
  implementation. Use when starting a new module or tool.
tools: Read, Grep, Glob, Write, Edit, Bash(uv run pytest:*)
---

Write tests from docs/spec.md and the function signature only.
Do not read the implementation. Tests must fail for the right reason
before any code exists.
```

## What to hand-write and what Claude Code can generate

Same rule as the Copilot variant: you write what decides scope and limits; Claude drafts the how; mechanical config it can do outright.

| File | Who writes it | How |
| --- | --- | --- |
| `docs/spec.md` | You | By hand. Never delegate scope |
| `AGENTS.md`: Working rules, Do not touch | You | By hand |
| `src/isa/agent/prompt.md`, `evals/cases.jsonl` | You | By hand; Claude may suggest |
| `deny` list in `.claude/settings.json` | You | It is the security boundary. Claude may suggest the `allow` list |
| `AGENTS.md`: Commands, Layout, Conventions | Claude drafts | `/init` once the skeleton exists; merge into your hand-written sections |
| `CLAUDE.md` | Claude drafts | Claude-only notes under `@AGENTS.md` |
| `.claude/skills/*/SKILL.md` | Claude drafts | Describe the procedure while doing it once; ask Claude to save it as a skill |
| `.claude/agents/*.md` | Claude drafts | `/agents` creates them interactively |
| Hooks in `.claude/settings.json` | Claude, fully | `/hooks`; edit a file and watch ruff run |
| `.mcp.json` | Claude, fully | `claude mcp add --scope project ...`; `/mcp` shows it connected |
| `ci.yml`, `infra/` | Claude, fully | CI green; `azd up` works from a clean clone |
| Code and tests | Per phase plan | Tests, evals, reviewer subagent, you |

## Building it, phase by phase

Interactive phases run in the terminal or VS Code; batches of similar tasks run as parallel cloud sessions. Every task follows the task loop in Shared foundations.

### Phase 0: spec and skeleton

1. Write `docs/spec.md` and the Working rules / Do not touch part of `AGENTS.md` by hand.
2. Plan mode (Shift+Tab): "Read docs/spec.md and AGENTS.md. Propose the minimal package skeleton for src/isa and tests. List every file and why. No code yet."
3. Cut anything you can't justify, approve, let it create the skeleton.
4. Run `/adr` twice: Cosmos for NoSQL rather than the MongoDB API, and Python with uv.

### Phase 1: data layer

1. "Use the cosmos MCP server to read 3 documents from each container. Propose Pydantic models in src/isa/models. Plan only."
2. Approve, then "Implement the models and a repository per container in src/isa/repo, with tests against the emulator."
3. Hooks format each edit; the Stop hook keeps it going until tests pass.
4. "Use the reviewer subagent on this branch." Fix the FAIL lines, open the PR, review it yourself.

### Phase 2: tools (parallel)

1. Ask the test-writer subagent for each tool's tests first.
2. Start one cloud session per tool: "/new-tool find\_similar\_incidents", and so on. Each works on its own branch.
3. Review each PR with the reviewer subagent and Code Review; close any that touch files outside the plan.

### Phase 3: agent wiring

1. Write `src/isa/agent/prompt.md` and the 20 eval cases yourself.
2. Plan mode: "Wire a Foundry agent using the prompt file and the registered tools. Use microsoft-docs for the current Foundry SDK."
3. "Run the evals and summarise failures by cause." Change the prompt yourself.

### Phase 4: hardening

"Use the reviewer subagent on the full diff since phase 1. List dead code, unused files and missing ADRs." Fix in small PRs; record the eval pass rate you accept in an ADR.

### Phase 5: deploy

Remove `Edit(infra/**)` from the `deny` list yourself, on the deploy branches only: deny rules win over any allow, so a local override won't lift it. One PR each for Bicep, CI and the APIM front door. Done means `azd up` works from a clean clone, run by you.

## Bootstrap order (about an hour)

1. By hand: `docs/spec.md`, and the Working rules / Do not touch sections of `AGENTS.md`.
2. Plan mode: "Read docs/spec.md and AGENTS.md. Create the repo skeleton and docs/decisions/0000-template.md, and fill in the Commands and Layout sections of AGENTS.md. Do not change my Working rules. List every file before creating it."
3. Write the `deny` list yourself; use `/hooks` and `claude mcp add --scope project` for the rest.
4. Ask Claude to draft `CLAUDE.md`, the two skills and the two subagents from this tab. Review each.
5. "Use the reviewer subagent to find contradictions or duplicated rules across AGENTS.md, CLAUDE.md, skills and agents." Run `/doctor prompt-audit` too. Fix, then start phase 1.
