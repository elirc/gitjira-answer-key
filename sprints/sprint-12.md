# Sprint 12 Playbook — Performance

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/12-performance` · Milestone: `Sprint 12 — Performance` · Version at end: `v0.8.0`

Rule of the sprint, stated in the PR body up front: **no optimization commits without a measurement commit before them.** The commit order enforces measure → fix → prove.

## Phase 0 — Setup
Create issues:
1. `Scale seed: 50 projects / 20k issues / 100k events + baseline metrics` — L5
2. `Backend hot paths: N+1s, indexes, projections, payload slimming` — L3
3. `Redis read-through cache for hot reads` — L2/L5
4. `Frontend: code splitting, virtualization, memo audit` — L3
5. `Web Vitals reporting + perf budgets in CI` — L4
6. `Load test + results` — L5

## Phase 1 — Commit sequence
1. `chore: scale seed script (50 projects, 20k issues, 100k events)` — deterministic faker seed so numbers reproduce.
2. `docs: baseline performance measurements` — Lighthouse scores, autocannon p50/p95/p99 per endpoint, React Profiler flamegraphs, bundle treemap — committed as the brief's "before" section. Body: "you can't claim a win without a before."
3. `perf(api): eliminate N+1 in board payload` — found via Prisma query logs at scale; before/after query counts in body. (One more N+1 is deliberately left unfixed and unlisted — the junior exercise.)
4. `perf(db): composite indexes for the two slowest measured queries` — EXPLAIN plans before/after in the brief.
5. `perf(api): response projections + board payload slimming` — extends the sprint-3 lesson repo-wide; payload bytes before/after.
6. `feat(api): redis read-through cache for project members and columns` — explicit invalidation on the mutating services; `// LEARN:` on the two hard things; cache-stampede note (single-flight). 🎯 **planted:** removing a member does not invalidate the members cache — the removed user's data still renders for up to TTL.
7. `perf(api): etag/304 on list endpoints` — conditional requests; devtools screenshot in PR.
8. `perf(web): route-level code splitting` — React.lazy per route; bundle treemap before/after committed to the brief.
9. `perf(web): virtualize backlog and notification lists` — TanStack Virtual; profiler captures before/after.
10. `perf(web): memoization audit — two wins and one documented non-win` — the non-win (memoizing a cheap component: measured, no difference, reverted) stays in history as its own commit pair; `// LEARN:` on measuring before memoizing.
11. `perf(web): board at 1k cards — virtualized columns` — drag stays smooth; frame-rate capture in PR.
12. `feat(web): web-vitals reporting to a collection endpoint` — LCP/INP/CLS beaconed; stored simply.
13. `ci: perf budgets — bundle-size ratchet + lighthouse ci` — budgets fail the build; thresholds justified in ADR 0025.
14. `docs: load test results, ADRs 0024-0025, sprint-12 brief, glossary` — glossary: p95, N+1, stampede, TTL, treemap, INP.

## Phase 2 — Author self-review
- On every perf commit: the before/after numbers inline (the discipline itself is the lesson).
- On the non-win commit: why it's kept in history instead of dropped.
- On percentiles: why the p95 moved but the average barely did on the board endpoint.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding (commit 6):** "Remove a member, then hit the board as that user within the TTL — they still see cached member data, and permission checks that read this cache are now stale-authz. Cache invalidation must be wired to *every* mutation of the cached entity — add removal invalidation, plus a test that mutates then reads through the cache. Also: list every read of this cache that feeds an authz decision." → `fix(api): invalidate member cache on removal` + test + an audit comment in-thread. Security-adjacent perf bug flagged as sprint-13 foreshadowing.
- Question (pushback wins): Reviewer floats CDN + SSR for LCP. Author: static hosting + code splitting already hit the budget; SSR is an architecture change out of sprint scope — files a "revisit if LCP regresses" note. Resolved.
- Praise: the non-win commit ("the most senior commit in the PR"); deterministic seed; budgets-as-ratchet.

## Phase 4 — Merge
Closes issues 1–6.

## Phase 5 — Wrap-up
- Tag `v0.8.0`; retro.
- Junior exercises: find the seeded N+1 (Prisma logs at scale will show it); virtualize any remaining long list and prove it with the profiler; add a heavy library, watch the budget fail CI, then tree-shake your way back under.
