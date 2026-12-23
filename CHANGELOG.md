# Changelog

## [Unreleased]

### Added
- Added ESP-IDF–centred embedded skills, all routed through `skills/routing/EMBEDDED.md`: `esp-idf` (component model, sdkconfig layering and dev-vs-release diffing, memory placement, flash/cache-disabled rules, watchdogs, error handling), `esp-idf-secure-ota` (partitions, secure boot v2, flash encryption, signed/encrypted OTA, rollback/anti-rollback, companion-chip updates, release pipeline), `embedded-persistence` (atomic saves, storage worker, schema migration, wear budgets, monotonic counters/nonces, wipe semantics), `embedded-connectivity` (Wi-Fi/co-processor links, MQTT fragmentation/ownership/idempotency/LWT, CAN/ISO-TP, secure device links), `embedded-lvgl` (threading model, buffers/tearing, screen lifecycle, input and idle), `embedded-debugging` (reset-cause triage, hang-instead-of-reset, breadcrumbs, isolation matrix, hypothesis log) and `embedded-testing` (pure/impure split, sanitized host harness with stubs and fake peripherals, fixtures, fault injection, HIL smoke set).
- Added the "ESP-IDF production firmware change" cross-domain recipe to `AGENTS.md`.
- Imported Apple-authored Xcode skills as native-branch skills routed through `skills/routing/NATIVE.md`: `swiftui-specialist`, `swiftui-whats-new-27`, `building-document-based-swiftui-applications`, `app-intents-specialist`, `app-intents-whats-new-27`, `uikit-app-modernization`, and `modernize-tests`.

### Fixed
- `c-embedded`, `freertos`, `embedded-toolchain` and `stm32-hal` referenced the non-existent `esp32-idf` and `iot-connectivity` skills; they now point at the new skills.
- `c-embedded`: removed the incorrect claim that `counter++` is atomic on Cortex-M, stopped presenting `volatile` as ISR synchronization (added `<stdatomic.h>` guidance, SPSC ring buffer, wrap-safe time comparison, integer-promotion/overflow rules, DMA/cache and packed-struct hazards, build hardening), corrected stack-overflow detection guidance (the task watchdog does not detect it) and made the release-mode `ASSERT` stop evaluating its argument.
- `freertos`: stack depth units for ESP-IDF (bytes), task notifications and stream/message buffers, deadlock review procedure, queue ownership/overflow policy, event-group semantics, and a nuanced `portMAX_DELAY` rule instead of a blanket ban.
- `embedded-toolchain`: added size/reproducibility tracking and release hygiene, plus extra linker-error rows.
- `stm32-hal`: UART ISR example now passes `woken` and yields.
- `AGENTS.md` and `debug-trace`: `/handoff`, `/obsidian` and debug notes no longer imply a vault write in hybrid mode; Codex returns an `OBSIDIAN EVIDENCE` block instead.
- `AGENTS.md`: the role-default path now covers both the bootstrapped (`agents/*.toml`) and source (`templates/codex/agents/*.toml`) layouts.
- `session-handoff`: the session-note mapping used Polish headings that did not match the English template.

### Changed

- `AGENTS.md`: added an Execution Mode section. A prompt with an `EXECUTION POLICY` block runs as a delegated implementation: no intent, session, vault, learning, or subagent steps unless asked, and skill problems come back as a `SKILL GAP` line. Standalone sessions keep the full workflow.
- `AGENTS.md`: moved cross-domain recipes and routing examples to `skills/routing/RECIPES.md` (read on demand) and repository-maintenance spawn orders to `docs/multi-agent-workflows.md` (not shipped downstream); merged the two command lists.
- `session-learning`, `product-intent`, `project-context`, `session-handoff` and `security-hardening` run when their trigger applies instead of after or before every task; context discovery reads one routing branch instead of the whole tree.
- `obsidian-note`: all note content is now written in English.
- Updated role defaults in `templates/codex/agents/*.toml`: `planner`/`auditor` from `gpt-6-sol` to `gpt-6.2-sol`, and `builder_backend`/`builder_frontend`/`coordinator` from `gpt-5.6-terra` (retires 2026-12-23) to `gpt-6.1-terra`. `explorer` stays on `gpt-6-luna`.
- Moved the escalation-only model in `AGENTS.md` from `gpt-6-astra` to `gpt-6.2-astra`, and dropped the cost and benchmark figures that described the older models.
- `swiftui` now defers to `swiftui-specialist` on framework-level correctness, and notes the SDK 27 `@State` macro and `NavigationView` soft-deprecation.
- `swift-localization` gained anti-patterns for missing `bundle: #bundle`, `.left`/`.right`, uncommented interpolations, and `String` vs `LocalizedStringResource`.
- Extended `NATIVE.md` entry criteria, decision table, and combination rules for the new skills; `WORKFLOW.md` `/test` row points Swift testing to NATIVE.

## [1.11.0] - 2026-09-22

### Changed
- Moved `planner`/`auditor` role defaults from `gpt-5.6-sol` to `gpt-6-sol`, and `explorer` from `gpt-5.6-luna` to `gpt-6-luna`, in `templates/codex/agents/*.toml` — both are 50% cheaper per-token than their `gpt-5.6` predecessors while scoring higher on AutomationBench/FrontierCode at equal or lower cost per task, so they moved into the role defaults instead of sitting behind an escalation gate. `builder_backend`/`builder_frontend`/`coordinator` stayed on `gpt-5.6-terra` (no `gpt-6-terra` exists, and there is no comparable cost/benchmark data yet).
- Updated `AGENTS.md`'s Model Escalation Tier section: `gpt-6-astra` remains escalation-only (never a role default), now measured against the new `gpt-6-sol` ceiling instead of `gpt-5.6-sol` — roughly 4x its cost per task rather than the prior order-of-magnitude gap.

## [1.10.0] - 2026-09-05

### Added
- Documented a `gpt-6-astra` model escalation tier in `AGENTS.md` (non-default, above `sol`): usable only as a round-3 resume-failure escalation or on an explicit request, never as a role default, given its cost relative to `gpt-5.6-sol`.

### Fixed
- Corrected `AGENTS.md`'s Downstream Path Resolution Contract to reference the sibling orchestrator repo by its actual name, `claude-miki-collections` (was `claude-skills-collections`).

## [1.9.0] - 2026-08-22

### Added
- Added the `knowledge-retrieval` skill: bounded, justified context-pack retrieval from the Obsidian vault before planning/implementation, routed through `skills/routing/WORKFLOW.md`. Degrades to keyword/frontmatter-based ranking without embeddings/vector infrastructure; designed for a future BM25 + embeddings + RRF backend without changing its calling interface.
- Added a `Downstream Path Resolution Contract` section to `AGENTS.md` defining the canonical `[CODEX_ROOT]` resolution order for any consumer (Codex itself or an external orchestrator).
- Added `scripts/workflow-facts.sh` — a deterministic, on-demand source for the current skill count and per-agent-role model/effort policy, so downstream documentation can read live values instead of hardcoding them.
- Extended `obsidian-note`'s schema: six new durable atomic note types (`concept`, `pattern`, `playbook`, `comparison`, `experiment`, `system`) with extended frontmatter (`status`, `scope`, `confidence`, `source`, `last_verified`, `technologies`, `agent_priority`, `supersedes`), new vault folders (`05-systems/`, `06-experiments/`, `07-sources/`, `08-reviews/`, `03-skills/{concepts,patterns,playbooks,comparisons,MOC}/`), a quickstart and copy-ready configuration example, and new reference docs: `runtime-modes.md` (explicit hybrid vs. standalone vault-writer ownership and the `OBSIDIAN EVIDENCE` handoff format), `note-identity.md` (deterministic paths + duplicate-write prevention), `note-types.md`, `knowledge-distillation.md` (human-reviewed candidate pipeline for durable knowledge), and `context-file.md` (compact per-project `_context.md`).
- Added `skills/session-learning/references/run-log-schema.md` documenting the machine-readable run-log event schema an orchestrator may persist per delegation, and how `session-learning` grounds itself in it when available.
- Added the `ui-design-quality` skill and routing guidance for typography, color, spacing, animation, and micro-interactions in polished frontend work.
- Added a feedback-loop construction menu to `debug-trace` to help select the tightest reproducible verification loop before diagnosis.
- Added `CONTEXT.md` guidance to `project-context` so projects can supply their domain vocabulary as a source of truth.
- Added the `wayfinder-map` Obsidian note type for mapping open decisions in large or uncertain initiatives before detailed decomposition is possible.
- Added the `resolving-merge-conflicts` workflow skill for intent-traced merge and rebase conflict resolution.
- Added writing-quality guidance to `skill-creator` for focused descriptions, single sources of truth, checkable completion criteria, and progressive disclosure.
- Added the `express` backend skill and routing guidance for Express.js APIs, middleware, validation, error handling, and testing.
- Added `CONSTITUTION.md` guidance to `project-context` so projects can supply binding engineering principles alongside `CONTEXT.md` domain vocabulary.

### Changed
- Replaced the active `gemini-delegate` workflow skill with `antigravity-delegate`, documenting Antigravity CLI delegation through the `agy` command.
- Updated workflow routing and README references so new delegation tasks resolve through `skills/antigravity-delegate/SKILL.md`.
- Translated Obsidian note templates to English for consistent use across the collection.
- Removed private-project-specific examples from `nestjs`, `performance-profiling`, and `feature-flags` skill content, and from `session-learning`/`nestjs` failure-pattern logs, ahead of this collection's open-source release.
- Updated downstream agent templates to use the `gpt-5.6` `terra`, `luna`, and `sol` model variants for their assigned roles.
- Updated forced downstream bootstraps to reset managed skills, agent-template, and script directories, and made repository-filtered synchronization include nested targets.

## [1.8.0] - 2026-05-23

### Added
- Added the `gemini-delegate` workflow skill for bounded Gemini CLI support with large-context research, advisory reviews, second opinions, and long-log summaries.

### Changed
- Updated workflow routing so Gemini delegation tasks resolve through `skills/gemini-delegate/SKILL.md` while Codex remains responsible for implementation, security-sensitive work, and final review.
- Documented `gemini-delegate` in `README.md`, including the fallback expectation when Gemini CLI is unavailable.

## [1.7.0] - 2026-04-27

### Added
- Added `scripts/discover-codex-projects.sh` to discover downstream projects that use the bootstrapped Codex workflow.
- Added `scripts/sync-skills.sh` to synchronize shared Codex workflow files, skills, config, and agent templates across multiple downstream projects from a local target list.
- Added `codex-targets.example.txt` as a template for local downstream project lists.

### Changed
- Updated `scripts/bootstrap.sh` so downstream bootstrap copies validation scripts without copying central sync/discovery tooling.
- Documented the multi-project skill sync workflow and target discovery commands in `README.md`.
- Ignored local `codex-targets.txt` target lists so each machine can keep its own downstream project inventory.

## [1.6.0] - 2026-04-24

### Changed
- Updated shared multi-agent template models from `gpt-5.3-codex` to `gpt-5.5`.
- Updated routing validation to treat documented cross-branch shared skills as intentional ownership instead of warnings.

## [1.5.0] - 2026-04-11

### Added
- Added the `obsidian-note` workflow skill for writing session, ADR, debug, and knowledge notes directly to the Obsidian vault.

### Changed
- Added `/obsidian <session|adr|debug|knowledge>` command support in the workflow contract and expected outputs.
- Updated workflow routing to direct Obsidian note tasks through `skills/obsidian-note/SKILL.md`.
- Updated `session-handoff` and `debug-trace` to require/trigger Obsidian notes for non-trivial handoffs and debug sessions.

## [1.4.0] - 2026-04-03

### Added
- Added new cross-branch router `skills/routing/TAURI.md` for tasks spanning React + Rust boundaries in Tauri desktop apps.
- Added new Tauri skills: `tauri-command-contract`, `tauri-plugin-integration`, and `tauri-runtime-lifecycle`.
- Added `tauri-window-shell` reference pack for Tauri v2 at `skills/tauri-window-shell/references/tauri-v2.md`.
- Added a new Tauri cross-domain recipe to `AGENTS.md` for consistent load order and pairing rules.

### Changed
- Updated routing files (`AGENTS.md`, `skills/routing/FRONTEND.md`, `skills/routing/BACKEND.md`, `skills/routing/REACT.md`, `skills/routing/WORKFLOW.md`) to route Tauri work through the new branch.
- Expanded `skills/rust/SKILL.md` with command-to-service decomposition, large-module split patterns, async worker lifecycle guidance, and runtime-focused test matrix.
- Expanded `skills/nestjs/SKILL.md` with module DI wiring guardrails and a reusable DI smoke test pattern.
- Updated `skills/session-learning/SKILL.md` with stricter path guardrails and clearer tooling/environment signal classification examples.
- Updated `README.md` to document TAURI routing, new skills, and workflow command coverage.

## [1.3.1] - 2026-03-27

### Added
- Expanded anti-pattern coverage in skill docs for `react`, `vue`, `python`, `rust`, `security-hardening`, `observability`, `freertos`, and `nestjs`.
- Added `skills/session-learning/references/failure-patterns.md` with session-learning record for this update batch.

### Changed
- Updated `skills/session-learning/SKILL.md` with repository-aware path handling (`[SKILLS_ROOT]`) and explicit tooling/environment signal guidance.
- Appended global learning rollup entries in `skills/routing/FAILURES.md` to reflect recent skill-system improvements.

## [1.3.0] - 2026-03-27

### Added
- Added new workflow skills: `test-strategy` and `session-learning`.
- Added `skills/routing/FAILURES.md` for failure-oriented skill routing.
- Added repository-level `LICENSE` and `ROADMAP.md`.

### Changed
- Updated `AGENTS.md` and `skills/routing/WORKFLOW.md` to include new workflow routing for added skills.
- Updated `README.md` project naming and repository overview text.

## [1.2.0] - 2026-03-18

### Added
- Added new workflow and platform skills for Python, API governance, reliability, and delivery (`python`, `python-fastapi`, `python-ai-ml`, `python-testing`, `api-contract`, `security-hardening`, `ci-cd`, `error-handling`, `observability`, `migration-strategy`, `product-intent`, `unit-testing`, `performance-profiling`, `monorepo-tooling`, `feature-flags`, `graphql`, `accessibility`).
- Added data and integration skills (`data-modeling`, `message-queue`, `websocket-realtime`) plus `i18n` and `kubernetes`.
- Added embedded domain support with a dedicated routing branch `skills/routing/EMBEDDED.md` and new skills (`c-embedded`, `embedded-toolchain`, `freertos`, `stm32-hal`).

### Changed
- Expanded routing coverage in `skills/routing/*` to include Python, AI pipelines, data/infrastructure skills, and embedded workflows.
- Updated shared template agent model in `templates/codex/agents/explorer.toml` to `gpt-5.3-codex`.
- Updated `AGENTS.md`, `README.md`, and `scripts/validate-routing-tree.sh` to reflect new routing/skill coverage and validation expectations.
- Refined skill docs in `skills/nestjs/SKILL.md`, `skills/code-review/SKILL.md`, `skills/frontend-implementation/SKILL.md`, and `skills/session-handoff/SKILL.md`.

### Removed
- Removed deprecated per-skill agent configs for `code-review`, `frontend-implementation`, and `nestjs` (`skills/*/agents/openai.yaml`).

## [1.1.0] - 2026-03-11

### Added
- Added routing-tree based skill navigation with new branch routers under `skills/routing/` (FRONTEND, BACKEND, INFRA, DATA, WORKFLOW, REACT, VUE, NATIVE, GENERIC_UI).
- Added new workflow skills: `debug-trace`, `session-handoff`, `changelog-generator`, `project-context`, `multi-repo`, and `skill-creator`.
- Added a dedicated `docker` skill and integrated it into routing and command handling.
- Added `scripts/validate-routing-tree.sh` to validate routing references, skill reachability, and skill frontmatter quality gates.
- Added shared Codex multi-agent templates under `templates/codex/`, including `config.toml` and `agents/*.toml`.
- Added bootstrap support for copying `.codex/config.toml` and `.codex/agents/*.toml` into downstream projects.
- Added multi-agent workflow guidance and examples in `AGENTS.md`.

### Changed
- Updated `scripts/bootstrap.sh` to bootstrap `.codex/AGENTS.md`, `.codex/skills/`, and `.codex/scripts/` (including executable script copy behavior), then improved overwrite/skip handling for copied `.codex` assets.
- Updated `AGENTS.md` and `README.md` with expanded command coverage, routing-first workflow documentation, and refreshed repository structure details.
- Performed README cleanup in follow-up commits to remove outdated sections and keep docs aligned with the Codex-first workflow.

## [1.0.0] - 2026-02-28

### Added
- Initial release of the Codex-first repository structure with core workflow documentation and base skill set.
- Initial frontend skill pack for Vue ecosystem (`vue`, `nuxt`, `pinia`, `vuetify-primevue`) and follow-up language/platform skills (`rust`, `swift-localization`, `docker`).

### Changed
- Established initial routing-first direction for skills, later expanded in subsequent releases.
