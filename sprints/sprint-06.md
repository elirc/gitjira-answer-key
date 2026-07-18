# Sprint 06 Playbook — Search, Filtering & JQL-lite

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/06-search-jql` · Milestone: `Sprint 06 — Search & JQL` · Version at end: `v0.2.0`

## Phase 0 — Setup
Create issues:
1. `Server-side filtering (replaces sprint-4 client filter bar)` — L2
2. `Postgres full-text search (tsvector + GIN)` — L2/L5
3. `JQL-lite: tokenizer, parser, Prisma compiler` — L2/L5
4. `Saved filters per user` — L1
5. `Global quick-search (Cmd+K)` — L1
6. `Query performance: EXPLAIN ANALYZE study` — L5

## Phase 1 — Commit sequence
1. `feat(api): server-side issue filtering` — status/assignee/type/priority/labels/sprint params; deletes the sprint-4 client filter logic (`// LEARN:` on deleting code as progress).
2. `feat(db): tsvector column with trigger and GIN index` — migration with raw SQL; body walks through the trigger line by line.
3. `feat(api): free-text search via full-text query` — 🎯 **planted:** search input interpolated into `to_tsquery` raw SQL fragment (works, but injectable pattern).
4. `feat(shared): JQL-lite tokenizer` — hand-written, table-driven tests in the same commit; `// LEARN:` header defining token/lexeme/grammar plainly.
5. `feat(shared): JQL-lite recursive-descent parser to AST` — grammar in a block comment (EBNF). 🎯 **planted:** `AND`/`OR` parsed left-to-right with equal precedence (wrong precedence).
6. `feat(api): compile JQL AST to prisma where clauses` — field whitelist, `me` resolution, unknown-field errors via error catalog.
7. `test(shared): parser table tests + fuzz test` — random garbage never throws unhandled; body explains fuzzing in three sentences.
8. `feat(web): filter bar v2 — query builder + raw JQL toggle` — round-trips: builder edits regenerate JQL text and vice versa.
9. `feat(api+web): saved filters per user` —
10. `feat(web): global Cmd+K quick-search` — keyboard navigable; debounced input; `// LEARN:` on debounce vs throttle with timelines.
11. `feat(web): cancel stale search requests with AbortSignal` — via TanStack Query signal; body shows the out-of-order-responses bug this prevents.
12. `perf(db): composite indexes from EXPLAIN ANALYZE study` — the study itself (before/after plans, timings) lands in the learning brief; commit adds the winning indexes.
13. `docs: ADRs 0012-0013, sprint-06 brief (with EXPLAIN study), glossary` — glossary: AST, GIN, tsvector, debounce, fuzzing, seq scan.

## Phase 2 — Author self-review
- On the grammar comment: how to read EBNF; trace `type = bug AND assignee = me` through tokenizer → AST → Prisma object (all three shown).
- On the trigger migration: why a trigger over app-side sync (and the cost).
- On the EXPLAIN study: how to run it yourself; what "Seq Scan" vs "Index Scan" means in the output.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 5):** "`a = 1 OR b = 2 AND c = 3` — your parser groups it as `(a OR b) AND c`. Convention is AND binds tighter. Fix precedence in the grammar, and add the disambiguation tests *first* so we see them fail." → `fix(shared): AND binds tighter than OR` + failing-then-passing test pair (two commits, deliberately: `test:` then `fix:` — juniors watch red→green in history).
- 🎯 **Finding 2 (commit 3):** "The search term is interpolated into raw SQL. It's `to_tsquery` so damage is limited, but the *pattern* is the vulnerability — use `plainto_tsquery` with a parameter binding. Add the test with a malicious-looking input." → `fix(api): parameterize full-text query input` + test. Thread names SQL injection explicitly and links OWASP (sprint 13 foreshadowing).
- Question (no change): "Why not Elasticsearch?" → Author cites ADR 0013 (operational cost outweighs benefit at this scale; Postgres FTS covers the requirement); Reviewer agrees.
- Praise: fuzz test; deleting the client filter bar rather than leaving both paths.

## Phase 4 — Merge
Closes issues 1–6.

## Phase 5 — Wrap-up
- Tag `v0.2.0` with release notes + study section.
- Retro entry.
- Junior exercises: add parentheses support to the grammar tests-first; find the remaining query that misses an index and prove the fix with EXPLAIN; add `updated >= -7d` relative-date syntax.
