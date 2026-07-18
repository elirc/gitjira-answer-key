# Sprint 01 Playbook — Foundation & Walking Skeleton

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/01-foundation` · Milestone: `Sprint 01 — Foundation` · Version at end: `0.0.1` (no tag)

## Phase 0 — Setup
Create issues:
1. `Scaffold npm-workspaces monorepo (apps/web, apps/api, packages/shared)` — L4
2. `API walking skeleton: health endpoint through layered structure` — L2
3. `Web app shell with routing` — L1
4. `Tooling: lint, format, commit hooks, commitlint` — L4
5. `CI pipeline on GitHub Actions` — L4
6. `Project docs: README, CONTRIBUTING` — L4

> Note: this is the only sprint where repo settings are configured live: branch protection on `main` (CI required + 1 review), labels, PR template. Do this before opening the PR so the junior sees the guardrails exist from PR #1.

## Phase 1 — Commit sequence
1. `chore: initialize npm workspaces monorepo` — root package.json, workspace folders, .gitignore, .nvmrc. Body explains hoisting and workspace linking.
2. `chore: add editorconfig, prettier, and eslint flat config` — `// LEARN:` in eslint config on why flat config and what each rule family catches.
3. `chore: add husky, lint-staged, and commitlint` — body explains what runs at which git hook and why fast pre-commit checks matter.
4. `feat(api): scaffold express app with layered structure` — `routes/ → controllers/ → services/` with a README-in-folder explaining each layer's single responsibility. `// LEARN:` on why controllers stay thin.
5. `feat(api): add /api/health endpoint through all three layers` — deliberately "over-engineered" for a health check; body says so and explains it exists to model the pattern.
6. `feat(api): add pino request logging and centralized error handler` — 🎯 **planted:** the error handler doesn't catch rejected promises from async route handlers (no async wrapper).
7. `feat(web): scaffold react app shell with vite` — top nav, sidebar, board placeholder.
8. `feat(web): add react-router with three routes` — `/`, `/projects`, `/login` stub. `// LEARN:` on client-side routing vs server routing.
9. `feat(web): add fetch wrapper and render api health in footer` — first cross-app integration; body explains the CORS setup it required.
10. `chore: add docker-compose for postgres and redis` — unused until sprint 2; body explains why infra lands before the code that needs it.
11. `ci: add github actions workflow (install, lint, test, build)` — 🎯 **planted:** workflow uses `npm install` instead of `npm ci` and has no dependency caching.
12. `docs: add README quickstart and CONTRIBUTING workflow guide` — CONTRIBUTING encodes SPEC §4 rules.
13. `docs: add ADRs 0001-0003 and sprint-01 learning brief` — briefs include the junior exercises.

*(Draft PR opened after commit 3.)*

## Phase 2 — Author self-review (required inline comments)
- On the layered API structure: why three layers for one endpoint (investment, not ceremony).
- On the fetch wrapper: where auth headers will slot in during sprint 2.
- On docker-compose: how to verify it (`docker compose up -d`, `docker ps`).
- On the PR as a whole: how to read a big PR commit-by-commit instead of as one diff.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 6):** "Throw inside an async route handler and the process gets an unhandled rejection — the error handler never sees it. Add an async wrapper (or `express-async-errors`) and a test proving a rejected handler returns a 500 JSON body." → Author fixes: `fix(api): route async errors into the central error handler` + regression test.
- 🎯 **Finding 2 (commit 11):** "`npm install` in CI can drift from the lockfile; use `npm ci`, and cache `~/.npm` — watch the pipeline time drop." → Author fixes: `ci: use npm ci with dependency caching`, posts before/after CI timings in the thread.
- Question (no change): "Why Express and not Fastify?" → Author pushes back citing ADR 0002 (teaching value of ubiquity over raw perf); Reviewer accepts, thread resolved without code change.
- Praise: commit granularity; folder-level READMEs.

## Phase 4 — Merge
Merge commit `Merge pull request #1 — Sprint 01: Foundation & Walking Skeleton`, closes issues 1–6.

## Phase 5 — Wrap-up
- CHANGELOG entry; no tag yet.
- Retro entry in `docs/RETRO.md`.
- Junior exercises live in `docs/sprints/sprint-01.md`: add `/api/version` through all layers; break lint and watch CI fail; add `/settings` stub route.
