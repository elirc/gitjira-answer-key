# Sprint 11 Playbook — Testing Depth & E2E

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/11-testing` · Milestone: `Sprint 11 — Testing Strategy` · Version at end: `v0.7.0`

## Phase 0 — Setup
Create issues:
1. `docs/TESTING.md — the testing strategy` — L3/L5
2. `packages/test-factories + per-test DB isolation` — L3
3. `Playwright E2E: top-10 user journeys` — L3
4. `MSW for web component tests` — L3
5. `Contract tests: shared schemas vs live API responses` — L3
6. `Flake hunt: find and fix 2 real flaky tests` — L3/L5
7. `Coverage gates per package + CI matrix` — L4

## Phase 1 — Commit sequence
1. `docs: testing strategy (TESTING.md)` — lands FIRST, before any code: which layer tests what, and what each layer must NOT test; cost-per-layer table. Body: "strategy before tooling, or tooling becomes the strategy."
2. `feat(test-factories): factory functions for every model` — `buildUser(overrides)`, `createProjectWithIssues(db, {...})`; `// LEARN:` on factories vs fixtures (drift, intent-revealing overrides).
3. `refactor(api): per-test isolation via transaction rollback` — each test in a rolled-back transaction; ADR 0022 covers rollback vs truncate vs db-per-worker tradeoffs; suite time before/after in the body.
4. `test(e2e): playwright harness — auth storage state, test data seeding` — formalizes the sprint-8 minimal setup; per-journey seeded data.
5. `test(e2e): journeys 1-5 (auth, project setup, issue crud, board dnd, detail+comments)` —
6. `test(e2e): journeys 6-10 (jql search, sprint lifecycle, realtime multi-context, notifications, permissions-when-they-exist placeholder)` — 🎯 **planted:** the realtime journey waits with `page.waitForTimeout(2000)` before asserting the second context sees the move.
7. `refactor(web): replace ad-hoc fetch mocks with msw` — kill hand-rolled mocks; `// LEARN:` on intercepting at the network boundary so component code paths stay real.
8. `test(api): contract tests — responses must satisfy shared zod schemas` — every integration test response is parsed by its schema; drift now fails loudly.
9. `fix(test): flake hunt #1 — unawaited promise in board test` — found via `--repeat-each=20`; body shows the diagnosis from the failure artifacts.
10. `fix(test): flake hunt #2 — clock-dependent relative-timestamp test` — fake timers; `// LEARN:` on the flake taxonomy (await hygiene, clocks, network, ordering).
11. `ci: parallel matrix — lint/typecheck/unit/integration/e2e; artifacts on failure` — Playwright traces + videos uploaded on failure; total-time budget check (<10min) as a job.
12. `ci: coverage gates per package` — domain 90%, api 80%, web 65%; ADR 0023 explains the honesty of unequal gates.
13. `docs: ADRs 0022-0023, sprint-11 brief, glossary` — glossary: flake, trace, factory, contract test, storage state, determinism.

## Phase 2 — Author self-review
- On TESTING.md: the one-screen decision tree — "where does this test go?"
- On rollback isolation: the gotcha (code under test opening its own transaction) and how it's handled.
- On a Playwright trace: annotated screenshots of reading one — juniors' first trace walkthrough.
- PR body: suite-time table (before/after isolation refactor; serial vs matrix CI).

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding (commit 6):** "`waitForTimeout(2000)` is a flake time-bomb and 2 wasted seconds per run — on a slow runner it fails, on a fast one it sleeps. Playwright auto-waits on locator assertions: `await expect(otherContext.card).toHaveAttribute(...)` polls until timeout. Fix all three occurrences; run `--repeat-each=20` in CI once to prove stability." → `fix(e2e): replace fixed sleeps with locator-based waits` + a CI run link showing 20× green. Thread generalizes: *never* wait for time, wait for state.
- Question (no change): "Why no visual-regression testing?" → Author: cost/flake budget vs payoff pre-design-system; deferred to sprint 14 consideration, issue filed. Resolved.
- Praise: strategy doc landing first; contract tests closing the schema-drift hole; unequal coverage gates as honesty.

## Phase 4 — Merge
Closes issues 1–7.

## Phase 5 — Wrap-up
- Tag `v0.7.0`; retro.
- Junior exercises: write the E2E for an uncovered journey and prove it flake-free across 20 runs; diagnose the provided broken-trace exercise (a trace file is committed under `docs/exercises/`) before reading its answer; run a Stryker mutation-testing spike on the JQL parser and report which mutants survived.
