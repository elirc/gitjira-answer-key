# Sprint 10 Playbook — TypeScript Migration

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/10-typescript` · Milestone: `Sprint 10 — TS Migration` · Version at end: `v0.6.0`

This sprint's PR is the largest by diff but the commits are the strictest in ordering — the order *is* the migration playbook, and `docs/sprints/sprint-10.md` doubles as a reusable guide.

## Phase 0 — Setup
Create issues:
1. `TS toolchain with allowJs (zero-migration baseline)` — L4
2. `Migrate packages/shared (schemas → inferred types)` — L2
3. `Migrate apps/api (domain → services → controllers → routes)` — L4
4. `Migrate apps/web (utils → hooks → components)` — L4
5. `Flip strict:true + any-count CI ratchet` — L4/L5
6. `Fix and regression-test latent bugs surfaced by types` — L3

## Phase 1 — Commit sequence
1. `chore: typescript toolchain with allowJs — everything still js` — tsconfig per workspace + project references; CI gains a typecheck job that passes with zero migrated files. Body: "the safest first commit of a migration changes no behavior."
2. `refactor(shared): migrate zod schemas to ts with inferred exports` — `z.infer` types exported; body explains single-source-of-truth (schema → runtime validation AND static types).
3. `refactor(shared): migrate jql parser and fractional-index utils` — property/fuzz tests unchanged and green — the safety net argument, called out.
4. `refactor(api): migrate domain modules (sprint state machine first)` — transition table becomes typed; illegal transitions now unrepresentable.
5. `refactor(api): migrate services — prisma types replace hand-rolled shapes` — **latent bug #1 surfaced:** a service passed `issue.id` where a `projectId` was expected (both `string`); branded-id types introduced. Fix + regression test in this commit, `// LEARN:` on primitive obsession.
6. `refactor(api): migrate controllers and routes` — typed request handlers; zod inference meets express types.
7. `refactor(web): migrate utils and hooks` — typed query-key factories; typed socket event handlers (the sprint-8 shared schemas pay off).
8. `refactor(web): migrate components leaf-to-root` — **latent bug #2 surfaced:** activity feed renderer assumed a payload field that only exists for `issue.moved` events — exactly the discriminated-union lesson. 🎯 **planted:** the fix here uses `as IssueMovedPayload` casts instead of narrowing.
9. `refactor(shared): activity payloads as discriminated union` — `kind` as discriminant; exhaustive switch with `never` check. `// LEARN:` on exhaustiveness as a compiler-enforced TODO list.
10. `chore: flip strict true; fix final fallout` —
11. `ci: any-count ratchet — count may only decrease` — script counts `: any` + `as any`, compares against a checked-in baseline; PR annotation shows the metric.
12. `test: regression tests for bugs the compiler caught` — each latent bug gets a runtime test too; body: "types found it; tests keep it found."
13. `docs: ADRs 0020-0021, migration playbook brief, glossary` — glossary: inference, narrowing, discriminated union, branded type, ratchet, strangler fig.

## Phase 2 — Author self-review
- On commit order: why shared→api→web and leaf→root (dependency direction; migrate the depended-upon first).
- On branded ids: the two-line trick and the class of bug it kills.
- On the ratchet: why a ratchet beats a "no any" rule (progress without stopping the world).
- PR body: table of latent bugs found, each linking commit + test.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding (commit 8):** "`as IssueMovedPayload` tells the compiler to trust you — the next payload change makes this a silent runtime bug again, which is exactly what we're migrating to prevent. You built the discriminated union in commit 9; use it — narrow on `kind`, delete every cast in the feed renderer." → `refactor(web): replace payload casts with discriminated-union narrowing`. Thread: `as` is a loan the compiler calls in later; grep-audit posted showing remaining casts in the repo with justification for each survivor.
- Question (pushback wins): Reviewer asks for tRPC to replace the hand-typed client. Author declines via ADR 0021 (teaching value of visible HTTP; codegen hides the seam juniors need to see) and files a "revisit post-v1" note. Resolved without change.
- Praise: zero-behavior first commit; red CI never appearing mid-migration (allowJs strategy); the bug table.

## Phase 4 — Merge
Closes issues 1–6.

## Phase 5 — Wrap-up
- Tag `v0.6.0`; retro (dedicated section: "what the compiler found that review missed").
- Junior exercises: migrate the one deliberately-left JS file following the playbook; convert another payload family to a discriminated union; find one more `as` cast and remove it with narrowing.
