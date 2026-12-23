# Codex Workflow Contract

This repository provides a Codex-first delivery workflow and reusable skills.

## Execution Mode

Decide this first, from the prompt:

- **Delegated**: the prompt contains an `EXECUTION POLICY` block, so an
  orchestrator (Claude Code) already did intent, routing, and scoping. You are
  the implementer.
  - Do what `TASK` and `DEFINITION OF DONE` say, inside `change_budget`.
  - Load the skills named in the prompt. If none is named, route as usual and
    load the one or two that fit. Read another skill only when the work needs it.
  - Do not run these unless the prompt asks for them: `product-intent`,
    `project-context`, `knowledge-retrieval`, `task-analysis`,
    `session-learning`, `session-handoff`, `changelog-generator`,
    `obsidian-note`, `dev-docs-flow`, `antigravity-delegate`, and subagents.
    The orchestrator owns those steps.
  - Finish with the prompt's `RETURN` block. If a skill was missing, wrong, or
    ambiguous, add one `SKILL GAP: <skill or route> - <what>` line.
- **Standalone**: anything else. The full workflow below applies.

In both modes, stop and report when the task conflicts with the code, needs an
irreversible step nobody approved, or cannot meet its definition of done.

## Default Workflow

1. Research
2. Plan
3. Implement
4. Review

Scale each phase to the task. For a small, well-defined change, research is
reading the affected code and the plan is one sentence. Do not skip
verification.

A delegation may state `completed_phases` in its `EXECUTION POLICY` block
(for example `research: done` with an evidence reference such as an approved
plan or a prior session note). A phase marked done with a reference counts as
completed and is not repeated; verify the reference exists and is relevant
rather than re-running the phase from scratch. Phases not marked done still
run, and risk-related requirements and final verification are never
considered done by default. Report commands run with exit codes (and the HEAD
sha / uncommitted-changes state they ran on) in the result; anything
unverified is reported as `UNKNOWN`, not implied to pass.

Never overwrite or discard changes you did not make in this task: check
`git status` and the file's current state before editing, do not run
`git reset --hard`, `git checkout --`, or `git clean`, and if the working
tree conflicts with your task, stop and report it instead of resolving it
silently.

## Commands and Expected Outputs

Command-style requests take a task description where relevant.

- `/research`: Research summary, assumptions, identified gaps, clarification questions, and next-step recommendation.
- `/plan`: Phase-based implementation plan with acceptance criteria and explicit quality gates.
- `/docs-flow`: Structured documentation artifact plus execution flow artifact (Mermaid + phase checklist + gates).
- `/implement`: Scoped implementation aligned with the plan, including test evidence.
- `/implement-ui`: Iterative UI implementation with verification loop and mismatch fixes.
- `/review-ui`: Read-only PASS/FAIL verification report with precise diff table.
- `/review`: Findings-first review report ordered by severity (bugs, regressions, risk, test gaps).
- `/e2e`: Scenario list, Page Object and test implementation guidance, execution report expectations.
- `/code-quality-check`: Prioritized quality report with concrete action plan.
- `/debug`: Debug Report (reproduce → isolate → trace → hypothesize → verify) followed by root-cause fix with regression test.
- `/handoff`: `.codex-handoff.md` with status, in-progress, blocked, decisions, files modified, next steps, open questions. Followed automatically by `/obsidian session` in standalone mode; in hybrid mode (Claude orchestrates) include an `OBSIDIAN EVIDENCE` block instead and do not write to the vault.
- `/changelog`: CHANGELOG block in Keep a Changelog format with version bump recommendation.
- `/context`: Session Context Block (stack, test runner, package manager, conventions, constraints, uncertainties).
- `/new-skill`: Scaffolded SKILL.md with quality gates enforced, routing tree updated in same task.
- `/multi-repo`: Per-repo change plan with contract-owner-first ordering, cross-repo impact map, mandatory handoff.
- `/test-strategy`: `test-strategy.md` with risk map, test levels per zone, coverage targets, tooling, and quality gates.
- `/learn` (`session-learning`): Appended entries in per-skill `references/failure-patterns.md` and global `skills/routing/FAILURES.md`.
- `/obsidian <type>`: In standalone mode, an English Markdown note written directly to the Obsidian vault; in hybrid mode, only an `OBSIDIAN EVIDENCE` block, never a vault write (see `skills/obsidian-note/references/runtime-modes.md`). Type determines template and destination folder (session → `01-projects/{slug}/sessions/`, adr → `02-adr/`, debug → `04-debug/`, knowledge → `03-skills/domains/`).

## Downstream Path Resolution Contract

Any consumer of this workflow — Codex itself, or an external orchestrator such
as Claude Code operating from `claude-miki-collections` — must resolve the
active `[CODEX_ROOT]` for a target project in this order, and must never
invent a path:

1. `.codex/` — when `.codex/AGENTS.md` and `.codex/skills/routing/` both exist
   (the standard bootstrapped downstream layout produced by `scripts/bootstrap.sh`).
2. Repository root — when `AGENTS.md` and `skills/routing/` exist at the root
   instead (this repository's own development layout, or a non-`.codex`
   integration).
3. An explicit, project-configured path, if the project documents a
   non-standard layout.
4. If none of the above resolve, fail clearly and say so. Do not guess a path
   or silently fall back to stale assumptions.

`scripts/validate-routing-tree.sh` already implements this exact detection
order — treat it as the reference implementation, not a parallel one.
`scripts/workflow-facts.sh` uses the same resolution and is the deterministic
way to read the current skill count and per-role model/effort policy.
Downstream consumers must read that script's output instead of hardcoding
either value in prose.

### Model Escalation Tier (non-default)

Role defaults in `agents/*.toml` next to this file (bootstrapped `.codex/`
layout) or `templates/codex/agents/*.toml` (source repo) are `gpt-6.2-sol`
(`planner`/`auditor`), `gpt-6.1-terra`
(`builder_backend`/`builder_frontend`/`coordinator`), and `gpt-6-luna`
(`explorer`).

`gpt-6.2-astra` is a more capable model than `sol` but is not a role default
anywhere. Treat it strictly as an escalation-only override, never as a
`config_file` default:
- an orchestrator may pass `--model gpt-6.2-astra` for a fresh (non-`--resume`)
  call after a role has already failed 3 resume rounds at its own
  default model/effort, or
- the requester explicitly names it for one specific call.
Task nature or risk-override status alone must never select it — those
still resolve to the role's default from `workflow-facts.sh`.

## Skill Routing

All `skills/...` paths in this file and in routing/skill files are **relative to the directory containing this `AGENTS.md` file**. If `AGENTS.md` lives at repo root, resolve from repo root. If it lives inside `.codex/`, resolve from `.codex/`.

Do not load skills directly. Navigate the routing tree:

| If the task involves... | Read first |
|-------------------------|------------|
| UI, components, styling, frontend frameworks (React, Vue, Nuxt, SwiftUI) | skills/routing/FRONTEND.md |
| APIs, services, server-side logic (NestJS, Kotlin, Rust) | skills/routing/BACKEND.md |
| Tauri desktop apps crossing React + Rust boundaries (window shell, invoke contracts, runtime lifecycle, plugins) | skills/routing/TAURI.md |
| Embedded firmware, microcontrollers, FreeRTOS, HAL drivers, linker/toolchain | skills/routing/EMBEDDED.md |
| Docker, deployment, containers, CI/CD | skills/routing/INFRA.md |
| Databases, SQL, schemas, migrations, ORM | skills/routing/DATA.md |
| Review, architecture, testing, docs, analysis, context discovery, debugging, handoff, changelog, multi-repo, skill creation, test strategy, session learning | skills/routing/WORKFLOW.md |

### Routing rules
- Always read the branch file BEFORE loading any skill
- Never load a skill directly from this file — always go through the branch
- If a task spans 2 domains, read both branch files, then load only the leaf skills that apply
- If no branch matches, read skills/routing/WORKFLOW.md as fallback
- If the user or a delegation prompt names a skill, you may load it directly as an override
- When a task spans two or more domains, check `skills/routing/RECIPES.md` for a known skill combination

### Preload rule
- Before a non-trivial `/implement`, `/review`, or `/debug` task, load `technical-context-discovery` for the area you will touch
- Standalone sessions also load `project-context` once per session, when the repository is not yet familiar
- This rule is enforced at root level — domain branches do not repeat it

### product-intent preload rule
- Standalone only: before `/plan` for a user-facing feature whose purpose or acceptance criteria are not stated, load `product-intent`

### context-delta rule
- Within a single long session, do not re-run full `project-context` if nothing structural changed
- Instead, append a Context Delta block to the existing Session Context Block:

```
## Context Delta — [timestamp or task number]
Changed since last context:
- [file or layer that changed and how]
Uncertainties resolved:
- [anything that was open and is now confirmed]
New uncertainties:
- [anything that emerged this task]
```

- Trigger a full re-run only when: branch switch, new repo opened, or tool output contradicts the Session Context Block

### session-learning rule
- Standalone only: run `session-learning` when a loaded skill was wrong, missing, or ambiguous, or when the user asks. A clean run needs no record
- If `/handoff` also runs in the same session close, run `session-handoff` first

## Escalation and Validation Rules

- Ask focused clarification questions only when required details are missing or ambiguous.
- Prefer discovering facts from the repository and tools before asking the user.
- For implementation tasks, run relevant tests and checks before handoff.
- For review tasks, report findings first and include residual risk/testing gaps.
- Keep outputs concise, explicit, and directly actionable.
