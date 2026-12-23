# Cross-Domain Recipes

Read this only when a task spans two or more domains. In delegated mode the prompt already names the skills: use a recipe only to fill a gap, and skip steps `AGENTS.md` excludes there.

These recipes document the correct skill combination for common multi-domain tasks. When a task matches a recipe, follow it directly — do not re-derive the skill combination from scratch.

Each recipe lists: which branch files to read, which leaf skills to load, and the recommended load order.

## Recipe: New API endpoint with DB table

Domains: BACKEND + DATA  
Branch files: `skills/routing/BACKEND.md`, `skills/routing/DATA.md`

Load order:
1. `technical-context-discovery` (conventions before implementation)
2. `migration-strategy` (if changing existing production table)
3. `sql-and-database` (schema + migration)
4. Backend leaf skill: `nestjs` / `kotlin` / `rust` (endpoint implementation)
5. `api-contract` (if this endpoint is consumed by another service or client)
6. `session-learning` (when its trigger applies)

## Recipe: New user-facing feature (frontend + backend + data)

Domains: FRONTEND + BACKEND + DATA  
Branch files: all three

Load order:
1. `product-intent` (what does this deliver to the user?)
2. `technical-context-discovery`
3. `architecture-design` (if non-trivial)
4. `sql-and-database` (if schema changes)
5. Backend leaf skill
6. Frontend branch → leaf skill
7. `test-strategy` (if no strategy exists for this module)
8. `session-learning` (when its trigger applies)

## Recipe: Debugging a production regression

Domains: WORKFLOW + domain of the regressed code  
Branch files: `skills/routing/WORKFLOW.md` + relevant domain branch

Load order:
1. `debug-trace` (reproduce → isolate → trace → hypothesize → verify)
2. `technical-context-discovery` (confirm conventions before fix)
3. Domain leaf skill (for the fix itself)
4. `session-handoff` (document root cause and fix)
5. `session-learning` (record if skill content was missing or routing was slow)

## Recipe: New service going to production for the first time

Domains: BACKEND + INFRA + WORKFLOW  
Branch files: `skills/routing/BACKEND.md`, `skills/routing/INFRA.md`, `skills/routing/WORKFLOW.md`

Load order:
1. `test-strategy` (define coverage before wiring CI)
2. `observability` (logging, metrics, health endpoint — before first deploy)
3. `ci-cd` (pipeline + quality gates)
4. `docker` / `kubernetes` (container and deployment config)
5. `security-hardening` (supplement every backend review)
6. `session-handoff` + `session-learning` after deploy

## Recipe: Cross-repo contract change (API owner + consumer)

Domains: WORKFLOW + BACKEND + FRONTEND  
Branch files: all three

Load order:
1. `project-context` per repo
2. `multi-repo` (change plan with contract-owner-first ordering)
3. Owner repo: `api-contract` + backend leaf skill
4. Consumer repo: frontend branch → leaf skill
5. `session-handoff` (mandatory for multi-repo)
6. `session-learning`

## Recipe: Performance investigation

Domains: WORKFLOW + domain of the slow code  
Branch files: `skills/routing/WORKFLOW.md` + relevant domain branch

Load order:
1. `performance-profiling` (flamegraph, latency, memory — before touching code)
2. Domain leaf skill (for the fix)
3. `observability` (if metrics are missing that would have caught this earlier)
4. `session-learning`

## Recipe: ESP-IDF production firmware change (storage, OTA, connectivity, reset bugs)

Domains: EMBEDDED (+ WORKFLOW, + BACKEND when a device/backend contract changes)  
Branch files: `skills/routing/EMBEDDED.md`, `skills/routing/WORKFLOW.md`

Load order:
1. `technical-context-discovery` (IDF version, sdkconfig presets, component layout, vendored patches)
2. `c-embedded` + `freertos` + `esp-idf` (foundation: memory placement, flash/cache rules, tasks, watchdogs)
3. The task-specific embedded skill(s): `embedded-persistence` (flash writes, counters), `esp-idf-secure-ota` (partitions, signing, OTA), `embedded-connectivity` (Wi-Fi/MQTT/CAN), `embedded-lvgl` (UI), `embedded-debugging` (resets/hangs)
4. `embedded-testing` (pure/impure split, host tests, fault injection) — before writing code when logic is separable
5. `security-hardening` (any change touching keys, counters/nonces, signing, TLS, secrets in logs) and `message-queue` / `api-contract` (device↔backend contract)
6. `code-review` for changes to counters/nonces, OTA, signing or partitions
7. `session-learning` (when its trigger applies)

## Recipe: Tauri desktop feature (React + Rust)

Domains: TAURI + WORKFLOW  
Branch files: `skills/routing/TAURI.md`, `skills/routing/WORKFLOW.md`

Load order:
1. `technical-context-discovery`
2. `tauri-command-contract` (stabilize invoke/DTO/error boundary first)
3. `tauri-window-shell` (if window/titlebar UX is touched)
4. `tauri-runtime-lifecycle` (if background managers/state lifecycle are touched)
5. `tauri-plugin-integration` (if plugin wiring/permissions are touched)
6. `rust` + `react` as implementation leaves
7. `session-learning` (when its trigger applies)

## Recipe: Polished React/Next.js UI from scratch

Domains: FRONTEND + WORKFLOW  
Branch files: `skills/routing/FRONTEND.md`, `skills/routing/WORKFLOW.md`

Load order:
1. `technical-context-discovery`
2. `product-intent` (if user-facing feature)
3. `react` + `react-nextjs` (framework patterns)
4. `shadcn-tailwind` (if using shadcn/ui)
5. `ui-design-quality` (visual quality, animation, micro-interactions)
6. `frontend-implementation` (tokens, performance, semantic HTML)
7. `accessibility` (interactive component a11y)
8. `session-learning` (when its trigger applies)

## Adding a new recipe

When a multi-domain task required non-obvious skill combination that is likely to recur, add it here (not in `AGENTS.md` or a skill file). Minimum content: domains, branch files, load order. Use `session-learning` MISSING entries as input.

## Routing examples

**Example 1: `/debug` — Nuxt page shows wrong data**
`AGENTS.md` → WORKFLOW.md → `debug-trace` + `technical-context-discovery`
After Debug Report: FRONTEND.md → VUE.md → `vue` + `nuxt` (for the fix)

**Example 2: `/implement` — NestJS endpoint with new DB table**
`AGENTS.md` → BACKEND.md → `nestjs` + WORKFLOW.md → `technical-context-discovery`
Also: DATA.md → `sql-and-database` (cross-domain — two branches read)

**Example 3: `/multi-repo` — API contract change + frontend consumer update**
`AGENTS.md` → WORKFLOW.md → `multi-repo` + `project-context` (per repo)
Owner repo: BACKEND.md → `nestjs`
Consumer repo: FRONTEND.md → REACT.md → `react` + `react-nextjs`
End: `session-handoff` (mandatory)
