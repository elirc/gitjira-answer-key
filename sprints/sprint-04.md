# Sprint 04 Playbook — Kanban Board

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/04-kanban-board` · Milestone: `Sprint 04 — Kanban Board` · Version at end: `0.0.4` (no tag)

## Phase 0 — Setup
Create issues:
1. `Fractional-index ordering utility (LexoRank-lite)` — L2/L5
2. `Board view: columns + issue cards` — L1
3. `Drag & drop: reorder within and across columns (dnd-kit)` — L1
4. `PATCH /issues/:id/move endpoint` — L2
5. `Optimistic updates with rollback` — L2/L5
6. `Column management (rename, reorder, add, guarded delete)` — L1
7. `Board filter bar (client-side)` — L1

## Phase 1 — Commit sequence
1. `feat(shared): fractional-index utility` — pure functions `keyBetween(a, b)`, midpoint logic; long `// LEARN:` header comparing integer gaps / renumbering / fractional keys.
2. `test(shared): property-based tests for fractional indexing` — fast-check: 1,000 random insertions never collide, never need renumber; body introduces property testing as a concept.
3. `feat(web): board layout with columns and issue cards` — pure rendering from the sprint-3 list endpoint; card shows key, type icon, priority, avatar, points.
4. `feat(web): dnd-kit drag and drop (pointer sensor)` — within-column reorder + cross-column move, local state only; body says persistence lands two commits later on purpose (vertical slices).
5. `feat(api): PATCH /issues/:id/move` — validates target column belongs to the same project; recalculates position server-side from neighbor keys. 🎯 **planted:** no validation that the *issue* belongs to a project the caller can access when column IDs are crafted (authz gap).
6. `feat(web): persist moves with optimistic updates` — TanStack `onMutate` snapshot → apply → rollback on error. 🎯 **planted:** rollback restores the destination column's cache but not the source column's.
7. `feat(web): dev-only "fail next move" toggle` — makes the rollback path demonstrable; used to record the PR GIF.
8. `feat(api+web): column management` — rename/reorder/add; delete guarded against non-empty columns (409 with error-catalog code).
9. `feat(web): board filter bar` — assignee avatars + type toggles, client-side; body notes it's deliberately throwaway (server filtering replaces it in sprint 6 — scope honesty).
10. `feat(web): keyboard sensor and screen-reader announcements for dnd` — dnd-kit keyboard sensor, live region; `// LEARN:` on why DnD is an a11y trap and what the sensors do.
11. `test(web): board component tests` — card/column render, filter behavior.
12. `docs: ADRs 0008-0009, sprint-04 learning brief, glossary` — glossary: optimistic UI, fractional indexing, snapshot/rollback, live region.

## Phase 2 — Author self-review
- On `keyBetween`: worked example generating keys between "a0" and "a1".
- On commit 6: annotated walkthrough of the onMutate → onError → onSettled lifecycle.
- On commit 9: explicit "this code is scheduled to die in sprint 6" comment — teaching that some code is intentionally temporary.
- PR body includes two GIFs: happy-path drag; forced-failure rollback (via the toggle).

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 5):** "Move endpoint trusts the columnId. Craft a request with another project's column and the issue teleports across projects. Re-verify issue↔column↔membership in the service; add the exploit-style test." → `fix(api): enforce project-scoped authz on move` + test. Thread links back to sprint-3 authz matrix — recurring theme flagged.
- 🎯 **Finding 2 (commit 6):** "Fail a cross-column move with the dev toggle: the card vanishes from the source column. Your snapshot only covers the destination query. Snapshot both (or snapshot the whole board key)." → `fix(web): snapshot source and destination caches before optimistic move` — thread walks through the exact cache keys involved.
- Question (no change): "Why compute position server-side instead of trusting the client's key?" → Author explains trust boundary + concurrent movers; Reviewer approves reasoning.
- Praise: property tests; the fail-toggle as a review affordance; a11y sensors landing in MVP rather than "later".

## Phase 4 — Merge
Closes issues 1–7.

## Phase 5 — Wrap-up
- CHANGELOG; retro.
- Junior exercises: add per-column WIP limit badge; run the property test with 10,000 ops and read the shrunk counterexample when you break the midpoint function on purpose; reproduce Finding 2 by reverting the fix.
