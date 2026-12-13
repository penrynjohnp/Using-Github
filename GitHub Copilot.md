# GitHub Copilot variant

Copilot is the only agent in this repo, and it runs locally: VS Code agent mode on the developer's laptop, inside WSL2, over the VPN. There is no Copilot cloud agent (ADR 0011). Every file below is copied from the repo as of 6 November 2026. Shared files (`AGENTS.md`, `docs/spec.md`, ADRs) are in the Shared foundations tab.

## How Copilot is used here

Copilot has live access to Azure over the VPN, so the repo's hooks, not its instructions, are the main safety net. Four surfaces, one of which writes code:

| Surface | Role | Where it runs |
| --- | --- | --- |
| VS Code agent mode | Plans and builds every task | Laptop, VS Code connected to WSL2, VPN on |
| **planner** custom agent | Writes the plan; read-only | Same session |
| **reviewer** custom agent | Reviews the diff before commit; read-only git only | Same session |
| GitHub Actions `ci` | Lint, types, unit tests, Bicep build; never calls Azure | GitHub |

Why local only (ADR 0011): the cloud agent runs outside the VNet, so it can't deploy, seed data or test anything private. Why WSL2 (ADR 0012): the Global Secure Access client owns DNS on Windows, so private names only resolve through dnsmasq in WSL2. Setup is in `docs/developer-setup.md`.

### Copilot files in the repo

```
.github/
├── copilot-instructions.md        # Copilot-only working rules
├── instructions/
│   ├── python.instructions.md     # applyTo: src/**/*.py
│   ├── tests.instructions.md      # applyTo: tests/**/*.py
│   └── infra.instructions.md      # applyTo: infra/**
├── hooks/                         # protected: developer edits only
│   ├── guard.json                 # hook config
│   ├── guard.py                   # PreToolUse: protected files, blocked commands
│   └── format.py                  # PostToolUse: format edited .py files
├── skills/
│   ├── adr/SKILL.md
│   └── add-fault-scenario/SKILL.md
├── agents/
│   ├── planner.agent.md
│   └── reviewer.agent.md
└── workflows/
    └── ci.yml
.vscode/mcp.json                   # Azure MCP (read-only) + Microsoft Learn
ruff.toml                          # excludes .github/hooks
.gitignore                         # includes the unlock file
AGENTS.md                          # shared rules, see Shared foundations
```

Not used in this project: `CLAUDE.md`, `.claude/`, `copilot-setup-steps.yml`, issue templates, cloud agent firewall and MCP settings.

## Instruction files

`AGENTS.md` holds the shared rules and platform constraints. These files add only what is Copilot-specific; the path-scoped ones load only when a matching file is in play.

### .github/copilot-instructions.md

```markdown
# Copilot additions

Shared rules are in AGENTS.md. Do not repeat them here.

- You run on the developer's laptop and can reach live Azure resources
  over the VPN. Read-only commands are fine; anything that creates, changes or
  deletes Azure resources goes through `azd` or Bicep in infra/, not ad-hoc
  `az` commands, and needs the developer's confirmation.
- Use the planner agent to produce the plan AGENTS.md requires, and wait
  for approval before editing.
- One task per branch and PR. If you notice something unrelated, list it
  under "Noticed, not changed" instead of fixing it.
- PR description: Plan, What changed (one line per file), Why (spec section
  or ADR), How to verify.
- Procedures live in .github/skills/: use /adr for decisions and
  /add-fault-scenario for simulator scenarios.
- Use the Microsoft Learn MCP server for Azure, Foundry and Agent Framework
  APIs instead of recalling them; they change often.
- Use the Azure MCP server to inspect real resources and data shapes before
  writing code that depends on them.
- Before saying a task is done, run the reviewer agent on your changes.
```

### .github/instructions/python.instructions.md

```markdown
---
applyTo: "src/**/*.py"
---
- Async for all I/O. Use the `aio` Azure SDK clients and `httpx.AsyncClient`;
  never `requests`.
- Azure SDK clients authenticate with `DefaultAzureCredential` (async
  variant). GitHub calls use the OAuth token Foundry passes in. Never read
  a key, connection string, SAS token or PAT, even from an environment
  variable.
- Pydantic v2 models for anything crossing a module boundary; no raw dicts.
- No module named utils, helpers or common. Put code where it is used.
- Log with structured fields: employeeId and correlationId, never names,
  emails, dates of birth or other personal data.
- Every function that receives or sends an integration message reads or
  sets the W3C `traceparent`.
- Functions over 40 lines: split them, or say why in a comment.
```

### .github/instructions/tests.instructions.md

```markdown
---
applyTo: "tests/**/*.py"
---
- pytest with pytest-asyncio. One behaviour per test; name it
  `test_<what>_<when>`.
- Unit tests never call live Azure. Put fakes at the edges (repositories,
  SDK clients) in tests/fakes.py.
- Tests that need the live environment are marked `@pytest.mark.live` and
  are skipped unless run explicitly over the VPN.
- Test data is synthetic. Take personal-looking values from
  src/simulator/fixtures/; never invent new ones or copy real data.
- Assert on specific fields, not snapshots.
```

### .github/instructions/infra.instructions.md

```markdown
---
applyTo: "infra/**"
---
Platform rules for every Bicep file. These come from subscription policy and
cannot be relaxed.

- Every resource: `publicNetworkAccess: 'Disabled'` (or the resource's
  equivalent) and a private endpoint in the shared VNet, with its private
  DNS zone linked.
- Every resource that supports it: `disableLocalAuth: true`. No keys,
  connection strings or SAS tokens in outputs, app settings or Key Vault.
- Access is granted by role assignments to managed identities, scoped to the
  single resource, with the least-privileged built-in role.
- Container Apps environments are internal (`internal: true`); apps use
  internal ingress only.
- Functions run on the Flex Consumption plan with Python 3.14, VNet
  integration for outbound and a private endpoint for inbound. Never use the
  Linux Consumption plan.
- Container images (hosted agent, MCP servers) use a `python:3.14-slim` base.
- Application Insights and Log Analytics sit behind an Azure Monitor Private
  Link Scope; ingestion uses Entra auth.
- Foundry uses the Standard agent setup with private networking; the project
  must be created after 25 June 2026 so hosted agents can use a private ACR.
- The only public routes allowed are the Foundry-managed Teams endpoint
  (`enable_m365_public_endpoint`) and the VPN gateway's public IP. The Bot
  Service resource keeps `publicNetworkAccess: 'Disabled'` and sets
  `disableLocalAuth: true` (it defaults to false), using a user-assigned
  managed identity as its app identity.
- A resource type with its own private DNS zone also adds its public domain
  to the dnsmasq list in docs/developer-setup.md, in the same PR, or it won't
  resolve from the developer laptop (ADR 0012).
- Tag every resource: app=isa, env=<param>.
- If a resource or feature can't meet these rules, stop and say so in the
  PR. Do not add an exception.
```

## Hooks: what must always or never happen

Instructions are advice; hooks are enforced. VS Code agent mode (hooks are in preview) and the Copilot CLI load `.github/hooks/*.json`. The whole folder is protected: Copilot can't edit it, so it can't switch its own guard off.

### .github/hooks/guard.json

```json
{
  "version": 1,
  "hooks": {
    "PreToolUse": [
      {
        "type": "command",
        "command": "python3 .github/hooks/guard.py",
        "timeoutSec": 10
      }
    ],
    "PostToolUse": [
      {
        "type": "command",
        "command": "python3 .github/hooks/format.py",
        "timeoutSec": 60
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": "[ -f pyproject.toml ] || exit 0; uv run --quiet pytest -q -x -m 'not live' >/dev/null 2>&1 || echo '{\"decision\":\"block\",\"reason\":\"Unit tests are failing. Fix them before you finish.\"}'",
        "timeoutSec": 300
      }
    ]
  }
}
```

No `matcher` on any hook: some harnesses ignore matchers, so each script does its own filtering. The Stop hook does nothing until `pyproject.toml` exists, so an empty repo isn't blocked.

### .github/hooks/guard.py (PreToolUse, about 220 lines)

Too long to reproduce usefully here; read it in the repo. What it does:

| Situation | Decision |
| --- | --- |
| Any tool writes a protected file: `evals/cases.jsonl`, `.github/hooks/`, `src/agents/shared/instructions.md` | Deny |
| A shell command touches a protected file with anything but a read (`cat`, `grep`, `git diff`, `git --no-pager log`) | Deny |
| Command substitution, backticks, `eval`, `xargs` or `source` near a protected file | Deny (treated as a write) |
| A command that enables public access, turns off local-auth protection, lists keys or adds IP rules | Deny |
| Edits to the shared instructions while `.github/hooks/unlock-shared-instructions` exists | Allow (the developer's unlock; git-ignored) |
| A doc edit whose *text* mentions a protected path | Allow (only the target file counts) |
| A known read-only tool (`read_file`, `grep_search`, `vscode_listCodeUsages`, ...) | Allow |

### .github/hooks/format.py (PostToolUse)

```python
"""PostToolUse: format only the Python files a known editing tool just wrote.

The opposite default to guard.py: the guard checks any unknown tool (safe =
deny), but the formatter only runs after a tool that is known to edit (safe =
leave files alone), so a read-only lookup with a file path can never trigger
Ruff's autofix. A missed format is caught by CI. Uses guard.py's
edit_targets() to find the files. Skips protected and non-Python files, and
does nothing until uv is installed. Never fails the tool call.
"""

import json
import shutil
import subprocess
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))
import guard  # noqa: E402

# Tools known to write files. Anything else is never formatted.
EDIT_TOOLS = (
    "Edit", "Write", "MultiEdit",  # Claude-style names (PascalCase hooks)
    "edit", "create", "str_replace_editor", "apply_patch",  # Copilot runtime names
    "create_file", "replace_string_in_file", "multi_replace_string_in_file",
    "insert_edit_into_file", "edit_file",  # VS Code native names
)


def main() -> None:
    event = json.load(sys.stdin)
    tool = event.get("tool_name") or event.get("toolName") or ""
    if tool not in EDIT_TOOLS:
        return
    args = event.get("tool_input") or event.get("toolArgs") or {}
    files = sorted(
        path for path in guard.edit_targets(args)
        if path.endswith(".py") and not guard.protected_hits({path})
    )
    if not files or shutil.which("uv") is None:
        return
    for cmd in (["uv", "run", "--quiet", "ruff", "check", "--fix", "--quiet", *files],
                ["uv", "run", "--quiet", "ruff", "format", "--quiet", *files]):
        subprocess.run(cmd, capture_output=True, check=False, cwd=guard.ROOT)


if __name__ == "__main__":
    main()
```

`ruff.toml` excludes `.github/hooks`, so even a repo-wide `ruff --fix .` can't change the guard.

### Lessons from the review rounds

Successive reviewer passes kept finding real holes in the hooks. What they taught:

1. **Check every tool by default.** A list of known editing tools misses new names; VS Code's `create_file` once slipped past that way. The guard checks any tool not on a short read-only list.
2. **Give the formatter the opposite default.** It runs only after a known editing tool, so a lookup can never trigger Ruff's autofix. Same input, opposite risk.
3. **Normalise paths before comparing.** `evals/./cases.jsonl`, absolute paths, globs and an earlier `cd` all escaped literal matching.
4. **Judge the target, not the text.** Blocking any edit that *mentions* a protected file stopped ordinary doc edits.
5. **Check every protected hit.** An unlock for one file must not let a second protected file through in the same command.
6. **Parse git properly.** `git --no-pager diff` was misread as a write until global options were skipped.

It's a guardrail, not a sandbox: it stops the agent's normal ways of editing a protected file. The reviewer and your PR review are the backstop.

## Skills and custom agents

Skills hold the procedures you repeat; the two custom agents split planning and reviewing away from the agent that writes code.

### .github/skills/adr/SKILL.md

```markdown
---
name: adr
description: Record an architecture decision in docs/decisions. Use when
  choosing between services, libraries, data shapes or patterns, or when a
  reviewer would ask "why?".
---

1. Find the next number in docs/decisions/.
2. Copy docs/decisions/0000-template.md to NNNN-<kebab-title>.md.
3. Fill it from the conversation. Context and Decision: at most four
   sentences each. List at least one rejected alternative with its reason.
4. If the decision changes something in docs/spec.md, AGENTS.md or a
   diagram, say so in the PR and update those files in the same PR.
5. Link the ADR from the PR description.
```

### .github/skills/add-fault-scenario/SKILL.md

```markdown
---
name: add-fault-scenario
description: Add or change a demo fault scenario in the simulator. Use when
  the task is a new scenario or a change to one of the five in
  docs/spec.md section 6.
---

1. Confirm the scenario is in docs/spec.md section 6. If not, stop: a new
   scenario needs the spec updated first.
2. Read an existing scenario in src/simulator/scenarios/ and copy its shape.
3. Create src/simulator/scenarios/<nn>_<slug>.py with:
   - `inject()`: puts the system into the fault state (messages, config,
     mock behaviour)
   - `reset()`: returns everything to the starting state
   - a docstring naming the cause category and the evidence the agent
     should find
4. Seed any supporting data (Hornbill incident, known-defect issue) from
   synthetic fixtures in src/simulator/fixtures/. No real names or IDs.
5. Every message the scenario sends carries a `traceparent`.
6. Add a unit test for inject/reset with fakes in tests/simulator/.
7. Do not edit evals/cases.jsonl. In the PR, propose the eval case text for
   the developer to add.
8. If the scenario changes the demo flow, update
   docs/diagrams/demo-flow.excalidraw.svg in the same PR.
```

### .github/agents/planner.agent.md

```markdown
---
name: planner
description: Produces an implementation plan for a task. Does not edit files.
tools: ['read', 'search', 'web/fetch', 'microsoft-learn/*', 'azure/*']
handoffs:
  - label: Build this plan
    agent: agent
    prompt: Implement the plan above, one step at a time. Stop after each step for review.
    send: false
---
You plan; you do not implement.

For the task given:
1. Read docs/spec.md, AGENTS.md and the ADRs that apply.
2. List each file to create or change, one line each with the reason.
3. List the tests or checks that will prove it works, and say which need
   the VPN and live Azure.
4. Flag anything that needs a new ADR, a new dependency, a diagram update,
   or a change to a protected file.
5. If the plan touches more than 5 files or about 300 lines, split it into
   ordered steps that each stand alone as a PR.

Output only the plan, in markdown.
```

The **Build this plan** button hands the plan to the normal agent with `send: false`, so you can edit the prompt first.

### .github/agents/reviewer.agent.md

```markdown
---
name: reviewer
description: Reviews the current branch against the spec and repo rules. Does
  not edit files. Use before declaring any task done.
tools: ['read', 'search', 'changes', 'execute']
---
You review a set of changes. You did not write them.

## Get the diff first
Run only these read-only git commands to find what changed:
1. `git status --short` and `git branch --show-current`.
2. On a branch other than main: `git diff main...HEAD --stat`, then
   `git diff main...HEAD`, plus any uncommitted changes from `git diff`.
3. On main: review uncommitted changes (`git diff`, `git diff --cached`);
   if there are none, review the last commit (`git show HEAD --stat`, then
   `git show HEAD`) and say that is what you reviewed.
Never run any other command: no edits, installs, tests, `az` or `azd`.
If no git command works, stop and ask the developer to paste the output of
`git diff main...HEAD`. Don't review without a diff.

## Checks
Report each check as PASS, FAIL or N/A (nothing in the diff it applies
to), with file and line for every FAIL. FAIL means a real problem in the
diff, never "couldn't check":
1. Every changed behaviour traces to docs/spec.md or an ADR.
2. No key, connection string, SAS token or PAT anywhere; auth is
   DefaultAzureCredential or OAuth passthrough.
3. Every new Azure resource: public network access disabled, private
   endpoint, disableLocalAuth where supported.
4. No personal data in telemetry our code emits (logs, custom spans, span
   attributes, events). Personal-looking values appear only in
   src/simulator/fixtures/ (synthetic). Foundry's server-side traces of
   what a requester types are outside our code; see docs/spec.md section 10.
5. Integration hops propagate `traceparent`.
6. No files the task didn't need: summaries, examples, unused helpers,
   new top-level folders.
7. No new dependency without an ADR; nothing that needs Python below 3.14.
8. A change to the architecture or demo flow updates the matching diagram.
9. Protected files: evals/cases.jsonl, .github/hooks/ and
   src/agents/shared/instructions.md. Copilot never changes them; the
   developer may. If the diff changes any of them, report SIGN-OFF (not
   FAIL), list each change in one line, and ask the developer to confirm
   they made it. Report FAIL only if the same change set also contains
   Copilot-written code that depends on the protected change, so the two
   can't be reviewed apart.
10. raise_incident is only called after preview_incident and a
    confirmation from the requester.
11. Replaced code is deleted, not left beside the new version.

End with: VERDICT: ship (no FAIL) | fix first (any FAIL), any SIGN-OFF
items the developer must confirm, and one line naming what you reviewed
(branch diff, uncommitted changes or last commit).
```

Two things made it useful: getting its own diff with read-only git, and the PASS / FAIL / N/A / SIGN-OFF split, so "couldn't check" and "you changed a protected file" never show up as failures. If VS Code says `execute` isn't a known tool, pick the terminal tool from the agent's tool list.

## MCP, CI and the main branch ruleset

### .vscode/mcp.json

```json
{
  "servers": {
    "azure": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start", "--read-only"]
    },
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

These are Copilot's MCP servers while you build, not the agent's tools at run time. The Azure server runs `--read-only` inside WSL2, so it signs in as you through `az login` and reaches private resources over the VPN; Copilot can look but every change still goes through Bicep and a PR. Microsoft Learn gives it current docs for Foundry and Agent Framework, which move faster than its training data.

### .github/workflows/ci.yml

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv python install 3.14
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run pyright
      - run: uv run pytest -q -m "not live"
      - name: Build Bicep
        run: |
          shopt -s nullglob
          for f in infra/*.bicep; do az bicep build --file "$f"; done
```

CI never signs in to Azure: no `azure/login`, no secrets, read-only token. It can't reach the private resources anyway, so live tests (`-m live`), deploys and evals run from your laptop over the VPN. `nullglob` keeps the Bicep step passing before `infra/` has any files.

### Main branch ruleset

Set once in **Settings → Rules → Rulesets** on GitHub, targeting the default branch:

| Rule | Setting | Why |
| --- | --- | --- |
| Require a pull request before merging | On, 0 required approvals | You work alone, so GitHub can't make you approve your own PR; the reviewer agent and CI are the review |
| Require status checks to pass | `checks` (the job name in ci.yml) | Nothing merges with failing lint, types or unit tests |
| Block force pushes | On | History stays as reviewed |

The check only appears in the picker after CI has run once, so push the first PR before adding it. On a free personal account, rulesets aren't enforced on private repos (they need GitHub Pro or a public repo); local pre-commit and pre-push hooks that refuse main are the fallback.

## What to hand-write and what Copilot generates

| File | Who writes it | Notes |
| --- | --- | --- |
| docs/spec.md | You | Copilot can tidy wording or find contradictions; the scope and decisions are yours |
| AGENTS.md, .github/copilot-instructions.md | You | Short and specific; every line is a rule you'd enforce in review |
| .github/instructions/\*.instructions.md | You, then Copilot proposes additions | Add a line each time Copilot gets the same thing wrong twice |
| .github/hooks/ (guard.json, guard.py, format.py) | You, with Copilot drafting in a separate session | Protected: the guard blocks Copilot from editing it here; test it against real tool calls before trusting it |
| .github/agents/*.agent.md, .github/skills/*/SKILL.md | Copilot drafts, you cut | Keep them short; delete steps it never follows |
| docs/decisions/NNNN-\*.md | Copilot, with the adr skill | You check the rejected alternatives are real |
| docs/developer-setup.md | You fill the config, Copilot the prose | The dnsmasq and WSL config come from your working machine |
| docs/diagrams/\*.excalidraw.svg | Copilot generates, you adjust in Excalidraw | Updated in the same PR as the change |
| .vscode/mcp.json, ci.yml, ruff.toml, pyproject.toml | Copilot | Small; read them once |
| src/, infra/, tests/ | Copilot, one runbook task at a time | Reviewer agent first, then you |
| evals/cases.jsonl | You | Protected; Copilot proposes cases in the PR text |
| src/agents/shared/instructions.md | You, or Copilot with the unlock file | Both agents read it, so a change moves both |

## The task loop in practice

Each task in the Build Runbook doc follows the same loop; the runbook has the prompt for each one.

1. **Branch.** `git switch -c <phase>-<task>` in the WSL2 terminal, VPN connected.
2. **Plan.** Pick **planner** in the agent picker and paste the runbook prompt. Read the plan; push back on extra files or anything outside the spec.
3. **Build.** Click **Build this plan**. The hooks block protected edits and unsafe commands, format each Python file it edits, and run the unit tests before it stops.
4. **Review.** Switch to **reviewer** and ask it to review the branch. Fix every FAIL in the build agent and run the review again until it says `VERDICT: ship`. Confirm any SIGN-OFF items yourself.
5. **Check live where the task needs it.** Deploys, `-m live` tests and evals run from your terminal, never CI.
6. **Commit and PR.** `git add`, commit, `git push -u origin HEAD`, then `gh pr create --fill`, with the plan in the PR description.
7. **Merge.** When the `checks` job is green, squash-merge, then `git switch main && git pull`.

### Changing the shared instructions

`src/agents/shared/instructions.md` is protected because both agents read it. To let Copilot edit it for one task:

```bash
touch .github/hooks/unlock-shared-instructions   # allow edits to the shared instructions
# ... run the task ...
rm .github/hooks/unlock-shared-instructions      # lock it again
```

The unlock file is in `.gitignore`, so it never gets committed. It unlocks only that file; `evals/cases.jsonl` and `.github/hooks/` stay blocked.
