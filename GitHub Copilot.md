# GitHub Copilot variant

Use this variant after [Shared foundations](<./Shared foundations.md>). It works independently of [Claude Code](<./Claude Code.md>); you do not need both products or both reviewers.

This guide uses VS Code with the **Copilot harness**. Apply the workflow to your own project, or use the optional [Integration Support Agent scenario](<./Shared foundations.md#optional-illustrative-scenario-integration-support-agent>): supplied, sanitized integration error text, synthetic local incidents, and a suggested next step. No production access or writes are needed. Its Python 3.12 commands and `src/isa/` paths are illustrative conventions.

**Status:** these are reference templates, not files copied from a complete application in this repository. Check the selected harness and installed versions before adoption; no live hook, service or deployment validation is implied.

## Prerequisites and compatibility

| Area | Baseline | Verify before relying on it |
| --- | --- | --- |
| Session | VS Code, Copilot selected in **Session Target** | Record the VS Code/Copilot versions; selecting a Claude model does not select the Claude harness |
| Instructions | `AGENTS.md`, plus Copilot-specific additions if needed | Check discovery and inclusion in a new chat, then test behavior |
| Hooks | Copilot hook format; VS Code hooks are in preview | Trust/settings, event payloads, tool names, outputs and failure behavior |
| Custom agents | Optional role-specific tools and instructions | Verify supported tool names and actual available tools |
| Local harness handoffs | A separate, harness-specific feature | Do not assume `handoffs` buttons work in the Copilot harness |
| Example checks | `uv`, the project's locked dependencies, tests and CI | Run the normal checks successfully before adding an automatic gate |

See the current [instruction guide](https://code.visualstudio.com/docs/agent-customization/custom-instructions), [hooks guide](https://code.visualstudio.com/docs/agent-customization/hooks) and [custom-agent reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference). Copilot CLI and cloud sessions have their own execution environments; sharing a file location is not proof of identical behavior.

## Minimal setup

1. Start with the shared scope and verified commands in `AGENTS.md`. Use **Chat: Open Customizations** to confirm that the selected harness discovers it.
2. Choose one small task, attach relevant context and keep interactive permission review enabled while learning the setup.
3. Use built-in planning for complex work. A custom planner is optional, not a requirement for a one-file fix.
4. Review the changed files and check results yourself. Add skills, custom agents, MCP connections or hooks only for a recurring need.

### Copilot files in the repo

```
.github/
├── copilot-instructions.md        # Copilot-only working rules
├── instructions/
│   ├── python.instructions.md     # applyTo: src/**/*.py
│   └── tests.instructions.md      # applyTo: tests/**/*.py
├── hooks/
│   └── checks.json                # optional unit-test gate, after tests exist
├── skills/
│   ├── adr/SKILL.md
│   └── new-tool/SKILL.md
├── agents/
│   ├── planner.agent.md
│   └── reviewer.agent.md
└── workflows/
    └── ci.yml
.vscode/mcp.json                   # optional development-time MCP servers
AGENTS.md                          # shared rules, see Shared foundations
```

This is a menu of customizations, not a scaffold to generate in full. A Copilot-only setup does not need `CLAUDE.md`, `.claude/`, or cloud-agent setup files.

## Instruction files

`AGENTS.md` holds shared rules. Add only Copilot-specific guidance or targeted example-project conventions below. A reference to another document does not guarantee that its contents are loaded; inspect references or Agent Debug Logs and test a representative task in a fresh chat.

### .github/copilot-instructions.md

```markdown
# Copilot additions

Shared rules are in AGENTS.md. Do not repeat them here.

- Use the built-in Plan role, or the optional planner agent, when a
  reviewed plan is needed. Switching to Agent is not approval by itself.
- If you notice something unrelated, list it
  under "Noticed, not changed" instead of fixing it.
- PR description: Plan, What changed (one line per file), Why (spec section
  or ADR), How to verify.
- Procedures live in .github/skills/: use adr for agreed decisions and
  new-tool for the example's read-only application tools.
- For version-sensitive APIs, consult current official documentation
  through fetch or an appropriate documentation MCP server, if configured.
- If inspection needs live data, obtain authorization and use an
  appropriately scoped identity. Never assume a VPN or credentials exist.
- For an independent AI review, start a fresh reviewer chat or a supported
  subagent with the complete review input and verification evidence.
```

### .github/instructions/python.instructions.md

```markdown
---
applyTo: "src/**/*.py"
---
- Follow the existing interfaces and I/O style; do not add SDKs or network
  clients to read the scenario's synthetic local fixtures.
- Use Pydantic v2 for the example's data contracts; reuse existing models.
- Put behavior near its owner; extract a helper only for a real shared need.
- Log structured fields with an opaque correlation_id, not message bodies,
  names, emails or employee identifiers.
- Prefer cohesive functions. Split for clarity, not merely to hit a line count.
```

### .github/instructions/tests.instructions.md

```markdown
---
applyTo: "tests/**/*.py"
---
- pytest with pytest-asyncio. One behaviour per test; name it
  `test_<what>_<when>`.
- Unit tests never call live services. Put fakes at the repository boundary
  in tests/fakes.py.
- Tests needing live services are marked `@pytest.mark.live`. The documented
  default command excludes them; collection must not connect to a service.
  Run them only in an explicitly authorized, prepared environment.
- Test data is synthetic. Reuse approved test fixtures; never copy real data.
- Assert on specific fields, not snapshots.
```

## Optional hooks: automation with explicit limits

Hooks run through the harness rather than relying on the model to remember a step. They are **guardrails, not a sandbox**. Their effectiveness depends on loading, event coverage, script behavior and failure handling. Protecting a folder is not accomplished merely by naming it protected in an instruction.

Use [Copilot's hook contract](https://docs.github.com/en/copilot/reference/hooks-reference) for the selected runtime. The current Copilot format uses events such as `preToolUse`, `postToolUse` and `agentStop`. Compatible PascalCase aliases select a different input shape; do not interchange payloads without testing.

### .github/hooks/checks.json

This optional gate runs offline unit tests when the agent finishes a turn. Enable it only after the project has a working test baseline; it is not needed for initial planning or setup.

```json
{
  "version": 1,
  "hooks": {
    "agentStop": [
      {
        "type": "command",
        "command": "uv run --quiet pytest -q -x -m 'not live' 1>&2 || printf '%s\\n' '{\"decision\":\"block\",\"reason\":\"Offline tests failed or could not run. Inspect the hook diagnostics; report environment or baseline blockers without changing unrelated code.\"}'",
        "timeoutSec": 300
      }
    ]
  }
}
```

Test output goes to stderr; stdout is reserved for the final hook JSON. Missing `uv`, failed collection and failing tests all need diagnosis, not a generic claim that the application is broken. Check how your host exposes hook diagnostics.

The hook has no project-bootstrap exemption: leave it disabled until tests exist. It can also block a planning-only turn or an intentionally failing test-first step. The developer, not the assistant, must arrange any narrowly scoped temporary exemption and restore the gate before completion. Never quietly weaken the gate to fix an unrelated task.

Stop hooks have runtime limits and failure behavior; a finished turn is not proof of passing tests. CI and human review remain independent gates. In particular, the current reference documents different treatment of command-hook errors and timeouts; do not assume every failure denies an action.

### Verify a customization before trusting it

1. Record the harness/version, working directory, dependencies and relevant trust/hook settings.
2. Start a fresh session and confirm that the intended hook source loaded once.
3. Exercise a passing and a failing check; inspect the actual output and whether continuation is requested.
4. Test missing dependencies, malformed input and timeouts for any custom script.
5. For a protection hook, test an allowed edit, a protected edit, multiple targets and shell-based edits against synthetic files in a disposable test workspace.
6. Repeat when changing harnesses or tool names. A model change alone is not a compatibility test.

If you add a formatter, restrict it to the files a known editing tool actually changed. Do not let read-only lookups trigger autofix, or run repository-wide formatting after every edit. Surface failures in diagnostics and keep CI's format check.

A full command/file guard needs a tested implementation; this guide does not supply one. The [case study](#optional-case-study-private-azure-project) preserves its design lessons without presenting the missing scripts as a working safety boundary.

## Skills and custom agents

Skills hold procedures you repeat. Custom agents are optional configurations for recurring roles, not automatically separate conversations. Use a fresh chat or supported subagent invocation when you want a reviewer without the implementation history.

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
4. If the decision changes scope, policy or a diagram, obtain the owner's
   approval and update the affected documents with the implementation.
5. Link the ADR from the PR description.
```

### .github/skills/new-tool/SKILL.md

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

### .github/agents/planner.agent.md

```markdown
---
name: planner
description: Produces an implementation plan for a task. Does not edit files.
tools: ['read', 'search']
---
You plan; you do not implement.

For the task given:
1. Read docs/spec.md, AGENTS.md and the ADRs that apply.
2. List each file to create or change, one line each with the reason.
3. List the tests or checks that will prove it works, and identify any
   requiring a separate environment, live access or additional approval.
4. Flag anything that needs a new ADR, a new dependency, a diagram update,
   or a change to a protected file.
5. Propose reviewable steps. If a large change cannot be split coherently,
   explain why rather than splitting merely to hit a line count.

Output only the plan, in markdown.
```

After approving the plan, switch to the normal Agent role and explicitly request implementation. The [current handoff documentation](https://code.visualstudio.com/docs/agent-customization/custom-agents#_handoffs) limits custom-agent `handoffs` to the Local harness; they are not required by this Copilot-harness example.

### .github/agents/reviewer.agent.md

The example deliberately omits terminal execution. The developer supplies a complete diff and check results; the reviewer can read related files. For a feature branch, prepare the following in your terminal, replacing `main` with the intended, current PR base:

```bash
git status --short
git branch --show-current
git diff main...HEAD --stat
git diff main...HEAD
git diff --cached
git diff
git ls-files --others --exclude-standard
```

Attach the relevant untracked file contents too, after checking for secrets; a filename list is not a content review. On `main`, omit the branch comparison and review the working changes. Review the last commit only if that is the requested scope. Refresh the snapshot after further edits.

```markdown
---
name: reviewer
description: Reviews a supplied change set against the spec and repo rules
  without editing files. Use when an independent review is requested.
tools: ['read', 'search']
---
Review the supplied change set against the spec and project rules.

## Establish the review input
Require the intended base, committed/staged/unstaged diffs, relevant
untracked contents, check results and any protected-change authorization.
If necessary input is missing, report BLOCKED and identify it. Do not
claim a complete review from a partial diff.
Do not edit files or run commands. Read related code as needed.

## Checks
Report PASS with evidence, FAIL for a demonstrated problem, N/A when
inapplicable, or NOT VERIFIED when evidence is missing. Cite file and line
for findings; do not invent a finding merely to complete a checklist.
1. Every changed behaviour traces to docs/spec.md, an approved task or an ADR.
2. No committed credentials; auth follows the approved application design.
3. External-service changes, if any, meet the project's approved access
   policy. Missing required evidence is NOT VERIFIED, not a presumed pass.
4. Telemetry follows the approved data policy. Employee identifiers are
   not anonymous merely because names and email addresses are omitted.
5. Preserve `traceparent` across integration hops where applicable; the local
   fixture scenario does not require new integration infrastructure.
6. New files and abstractions have a task-related reason.
7. Dependencies and runtime versions follow the approved baseline and ADRs.
8. Architecture changes update the affected documentation or diagram.
9. Human-owned evals, application prompts and permission/hook configuration
   have explicit authorization. List each protected change as SIGN-OFF
   until the developer confirms its scope and approval. Distinguish
   developer-authored from developer-authorized assistant changes; a diff
   alone cannot prove authorship. Review dependent code together.
10. The example's application tools remain read-only.
11. Replaced code is deleted, not left beside the new version.
12. Relevant tests/checks have actual results; do not claim you ran them.

End with VERDICT: ship | fix first | blocked, and the exact review scope.
Use fix first for any FAIL. Otherwise use blocked for required evidence
missing or sign-offs outstanding. Ship requires neither; N/A is not a pass.
An AI verdict never substitutes for the developer's merge decision.
```

Verify that only the intended reading/search tools are available. If you add `execute` to let a reviewer collect its own diff, a prompt saying "read-only git only" is not an execution permission boundary. Use separate, tested restrictions or keep the developer-supplied snapshot.

## MCP, CI and the main branch ruleset

### .vscode/mcp.json

MCP is optional and is not needed to search the scenario's local fixtures. This example shows development-time documentation access only:

```json
{
  "servers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

This is the coding assistant's server, not an application runtime tool. Use a documentation source relevant to your stack; Microsoft Learn is just one example. If you need live-resource inspection in a different project, the [case study](#optional-case-study-private-azure-project) shows its separate prerequisites and permissions.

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
      - run: uv python install 3.12
      - run: uv sync --locked
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run pyright
      - run: uv run pytest -q -m "not live"
```

This example matches the shared Python 3.12 baseline and requires a committed lockfile. Review action versions and your organization's pinning policy before adopting it.

CI checks the code without live-service credentials or deployment steps; dependency downloads still need network access. The optional scenario uses synthetic fixtures. Other projects may need separately authorized integration or deployment checks; a unit-test pass does not stand in for those.

### Main branch ruleset

Set once in **Settings → Rules → Rulesets** on GitHub, targeting the default branch:

| Rule | Setting | Why |
| --- | --- | --- |
| Require a pull request before merging | On; choose approvals for the team | For a solo repository, 0 required approvals still needs your manual diff/evidence review; an AI verdict is not a GitHub approval |
| Require status checks to pass | `checks` (the job name in ci.yml) | Nothing merges with failing lint, types or unit tests |
| Block force pushes | On | History stays as reviewed |

The status check must have run before it can be selected. Confirm ruleset availability and enforcement for your GitHub plan and repository visibility. Local pre-commit/pre-push hooks can help, but are bypassable and are not equivalent to server-side branch protection.

## Who decides and who drafts

| Material | Decision owner | Assistant's role |
| --- | --- | --- |
| Scope, architecture, shared policy | You/team | Draft, identify contradictions, explain alternatives |
| Eval cases and application prompt | Human owner | Propose changes; edit only within explicit authorization |
| Permissions and protection hooks | Human policy owner | Draft separately; test before adoption, never weaken to finish another task |
| Instructions, skills and custom roles | Contributors | Draft from repeated needs; validate loading and behavior |
| CI, application code, tests and infrastructure | Task owner approves | Implement the agreed change and provide verification evidence |

## The task loop in practice

1. **Scope.** State the intended behavior and checks. Inspect existing changes and create a task branch without overwriting unrelated work.
2. **Plan when needed.** Use built-in planning or the optional planner. Approve the file scope and any policy changes before implementation.
3. **Build.** Ask Agent to implement the approved task. Use configured checks, but inspect their results rather than assuming they ran.
4. **Verify.** Run targeted checks and the required merge gates. Obtain separate authorization for live tests, evals or deployments.
5. **Review.** Inspect the full diff. If using the reviewer, give a fresh session the complete snapshot and evidence. Fix findings and resolve required NOT VERIFIED/SIGN-OFF items before accepting a ship verdict.
6. **Commit and PR.** Stage only intended files. Include the plan or agreed scope, per-file changes, rationale and actual verification results.
7. **Merge.** Meet branch rules and human approval requirements, then merge using the repository's chosen strategy.

Stay in the same chat for related corrections; start fresh for unrelated tasks. Use supported compaction for a long continuing task. Checkpoint restoration does not undo external-service operations or completed terminal commands.

### Optional illustration: one small change

Assume the scenario already has a lookup tool and tests. Use the same bounded task as the Claude Code guide:

> Add the missing not-found behavior to the existing incident lookup tool.
> Input is supplied, sanitized integration error text; search only the
> synthetic incident dataset. Follow the existing result/error contract:
> report no relevant match rather than inventing an incident or fix.
> Read the tool, its tests and repository interface first. Change only the
> tool and its tests; no new dependencies, production access or dataset writes.
> Run the targeted tests and type check, and report results and limitations.

1. Use planning if the existing result/error contract needs clarification; approve that interpretation before editing.
2. Ask Agent to make the bounded change. The optional `new-tool` skill can guide the procedure without adding unrelated files.
3. Run `uv run pytest -q tests/tools -m "not live"` and `uv run pyright`. Check both a matching fixture and no relevant match, without changing the fixture data.
4. Review the complete diff and evidence, using a fresh reviewer if useful. Preserve the full scenario's [acceptance targets](<./Shared foundations.md#docsspecmd-human-approved>); targeted tests alone do not prove they are met.

## Optional case study: private Azure project

The earlier version of this guide described a larger, local-only application. Its decisions are useful examples, **not requirements for using Copilot or extensions to the shared v1 spec**:

| Case-study choice | Why it was project-specific |
| --- | --- |
| VS Code in WSL2, VPN and dnsmasq | Worked around that developer environment's private-DNS routing; another machine may not need it |
| No cloud coding agent | The chosen cloud environment lacked a route to private resources; do not generalize this to every hosted setup |
| Python 3.14, Flex Consumption and private Foundry/ACR connectivity | Require their own current service, region, SDK and networking compatibility checks; not the shared example's Python 3.12 baseline |
| Teams, incident creation and two application agents | A larger approved scope, unlike the shared read-only triage example |
| `src/agents/shared/instructions.md` and simulator fixtures | Paths belonging to that larger application, not `src/isa/` |
| Private endpoints, disabled local auth and explicit public-route exceptions | Subscription/application policy requiring resource-specific validation and authorization |

The former references to ADR 0011/0012, specification sections 6/10, a Build Runbook, developer setup instructions and diagrams belong to that application. Those artifacts are **not supplied here**. Before using the case study, provide your own approved spec, decision records, setup instructions and versioned implementation links. Do not assume a date-based Foundry requirement or a resource property remains valid without checking current service documentation.

### Project-specific infrastructure guidance

Only a project that actually has infrastructure needs an instruction file such as `.github/instructions/infra.instructions.md`; it is not part of the local incident-lookup scenario.

```markdown
---
applyTo: "infra/**"
---
- Read the approved deployment requirements and relevant ADRs before editing.
- Use managed identity and least-privileged resource-scoped roles where
  supported. Never output credentials or weaken auth to make a test pass.
- Verify each resource's actual networking and authentication properties;
  do not assume every resource supports the same fields or private endpoints.
- Match the Python runtime to the project baseline and verify that the chosen
  hosting plan and SDKs support it before generating deployment code.
- Infrastructure changes go through reviewed Bicep/azd configuration.
  Running a deployment or changing live resources needs explicit approval.
- If the approved requirements cannot be met, stop and explain the blocker.
  Do not invent a policy exception.
```

Such a project may add Bicep compilation to CI, but compilation is not deployment validation. Keep live checks and operations separately authorized; neither is needed to follow this guide's core workflow.

### Optional live-resource MCP access

For that separate project, a `.vscode/mcp.json` server entry could look like this:

```json
{
  "servers": {
    "azure": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure/mcp@<tested-version>", "server", "start", "--read-only"]
    }
  }
}
```

Replace `<tested-version>` with an exact package version you have verified; do not run the placeholder or publish a reproducible setup using `@latest`. Node/npm, an authorized Azure identity and any required network route must already be available. Verify exposed tools and effective identity: `--read-only` does not remove write permissions from other tools or your terminal. Use least-privileged Azure access separately. This configuration is not a dependency of the synthetic-data scenario.

### Guard and formatter design lessons

That project used `guard.py`, `format.py` and a protected hooks folder. Their full implementation and test suite are not included here; the earlier formatter depended on the omitted guard helpers. Treat the following as requirements to test, not as an installed protection mechanism:

1. **Different defaults:** unknown tools need inspection by the guard; the formatter acts only on known editing tools.
2. **Normalize targets:** account for relative/absolute paths, current directory, multi-file operations and aliases.
3. **Inspect targets, not prose:** mentioning a protected path in documentation is not an edit to that path.
4. **Check all targets:** authorizing one file must not authorize another file in the same operation.
5. **Parse the actual command/tool contract:** global git options, shell syntax and harness-specific arguments need explicit handling.
6. **Prevent automation from widening scope:** format only changed, permitted files. A Ruff exclusion helps formatting, but does not prevent other writes.
7. **Test failure behavior:** missing dependencies, parsing errors and timeouts must have a documented, observable result.

Use sandboxing/OS controls where appropriate and least-privileged Azure identities independently of such a guard. The coding assistant's ordinary terminal may have more access than a read-only MCP server.

### Authorized changes to protected material

The case study used a git-ignored `unlock-shared-instructions` marker interpreted by its guard. A marker file alone grants or restricts nothing.

If adopting that design, the developer must authorize an exact target and purpose, activate the narrow exception, review the resulting diff, remove the exception and verify that protection is restored. Evals and hook configuration must remain protected while the shared application prompt is unlocked. Record whether the change was human-authored or an authorized assistant edit; require sign-off for either rather than claiming the developer necessarily typed it.

### Simulator and incident-creation extensions

A repeatable scenario skill can require an approved scenario, `inject()` and `reset()` behavior, synthetic fixtures, trace propagation, and tests that reset the state. It should propose eval additions for the human owner rather than altering the curated answers to pass.

If ticket creation is approved in the larger application's spec, test that `raise_incident` follows `preview_incident` and explicit requester confirmation. That runtime confirmation is separate from the developer's approval to edit code. Neither capability belongs in the shared read-only v1 without an approved scope change.

## Sources and maintenance

- [GitHub Copilot best practices](https://docs.github.com/en/copilot/get-started/best-practices)
- [VS Code AI best practices](https://code.visualstudio.com/docs/agents/best-practices)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [VS Code custom agents and handoffs](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [VS Code hooks and migration](https://code.visualstudio.com/docs/agent-customization/hooks)
- [Copilot hook events, payloads and failure behavior](https://docs.github.com/en/copilot/reference/hooks-reference)

Recheck the relevant contract when changing the host, harness, extension or MCP package. Record what was actually tested, not merely what a generated configuration claims.
