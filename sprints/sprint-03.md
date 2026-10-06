# Sprint 03 Playbook — Projects & Issue CRUD

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/03-projects-issues` · Milestone: `Sprint 03 — Projects & Issues` · Version at end: `0.0.3` (no tag)

## Phase 0 — Setup
Create issues:
1. `Migration: Issue + WorkflowColumn with seeded default columns` — L2
2. `Project API: CRUD + membership management` — L2
3. `Issue keys (GJ-101): per-project transactional counter` — L2/L5
4. `Issue API: CRUD, filters, cursor pagination` — L2
5. `Standard API error contract` — L3
6. `Web: projects list, issue table, create/edit modals, TanStack Query adoption` — L1
7. `Authorization tests: cross-project access must fail` — L3

## Phase 1 — Commit sequence
1. `feat(db): migration — Issue, WorkflowColumn, project issue counter` — compound unique `(projectId, number)`; `// LEARN:` on why the display key `GJ-101` is derived, not stored twice.
2. `feat(api): project CRUD endpoints` — creation seeds default To Do / In Progress / Done columns in the same transaction.
3. `feat(api): project membership management` — add/remove members with roles; row-level authz checks in the service layer, `// LEARN:` on authn vs authz.
4. `feat(api): issue creation with per-project key allocation` — 🎯 **planted:** counter is read-then-increment without a transaction (race window).
5. `feat(api): standard error contract + error catalog` — `{ error: { code, message, details } }`; refactors sprint-2 endpoints onto it.
6. `feat(api): issue list with filters and cursor pagination` — type/assignee/status filters; `// LEARN:` comparing cursor vs offset with a concrete drift example.
7. `feat(api): issue get/patch/delete` — PATCH semantics documented (partial update, ignore-unknown vs reject-unknown decision in body).
8. `test(api): issue CRUD integration tests` —
9. `test(api): authorization matrix tests` — member of project A vs project B across every endpoint; table-driven.
10. `feat(web): adopt tanstack query with query-key convention` — `packages/shared` exports key factories; `// LEARN:` on query keys as a public API.
11. `feat(web): projects list page + create project modal` —
12. `feat(web): issue table view with filters and pagination` — 🎯 **planted:** issue list request omits `select` projection and returns full description bodies for a table that shows titles (over-fetching).
13. `feat(web): create/edit issue modal` — shared zod schema again.
14. `chore: extend seed with realistic issue data` —
15. `docs: ADRs 0006-0007, sprint-03 learning brief, glossary` — glossary: cursor, N+1, idempotent, IDOR (teaser for sprint 13).

## Phase 2 — Author self-review
- On the counter commit: "This looks fine, right?" — a genuine-toned comment that the Reviewer's finding later answers (sets up the lesson).
- On error contract: how the catalog keeps codes stable while messages evolve.
- On query keys: invalidation map — which mutations invalidate which keys, as a table.
- On pagination: how to demo cursor stability (create an issue mid-pagination).

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 4):** "Two concurrent issue creations can allocate the same key — read-then-increment isn't atomic. Wrap in `prisma.$transaction` with an atomic `UPDATE ... RETURNING`, and add the concurrency test (Promise.all × 20 creates, assert 20 unique keys)." → `fix(api): allocate issue keys atomically` + test. Thread includes the classic race-condition timeline diagram.
- 🎯 **Finding 2 (commit 12):** "The table fetches full rich-text descriptions it never renders. Add a list projection (`select`) — check the payload size before/after in devtools." → `perf(api): slim issue list payload with select projection` — before/after bytes posted in thread. (Foreshadows sprint 12.)
- Question (no change): "Reject unknown fields in PATCH instead of ignoring?" → Author pushes back (Postel's law vs strictness), Reviewer counters, they agree to *reject* — but as a follow-up recorded in issue backlog, teaching scope control. Thread resolved.
- Praise: table-driven authz tests; error catalog.

## Phase 4 — Merge
Closes issues 1–7.

## Phase 5 — Wrap-up
- CHANGELOG; retro.
- Junior exercises: add a `labels` array filter end-to-end; reproduce the key-allocation race by reverting the fix locally and running the concurrency test; write the DELETE authz test before reading the implementation.

## As built: PR #27 (verified 2026-10-06)

Checked against `gh pr view 27 -R elirc/gitjira` (commits, review threads) and tag `sprint-03`. The plan above is kept as written. These are the differences:

- **12 commits, not 15.** Project CRUD, membership and issue creation landed together as `feat(api): add project and issue CRUD with nested routing`. The authz matrix shipped inside `test(api): add issue CRUD and cross-project authorization matrix`. There are no separate pagination, PATCH or seed commits. One commit was unplanned: `fix(shared): keep create-time defaults out of the PATCH schema`.
- **Finding 1** landed as a red→green pair, not one `fix(api)` commit: `test(api): prove the issue-key race with concurrent creates (red)`, then `perf(api): allocate issue keys atomically (green)`.
- **Finding 2** shipped as `perf(api): slim the issue list payload with a select projection`. The review comment sits on `apps/api/src/services/issue.service.js` (the API list query), not on a web commit.
- **PATCH unknown-fields question:** the outcome was *not* "reject". The Author defended Zod's strip-unknown default and proposed a per-endpoint `.strict()` audit, filed as issue #28. The Reviewer agreed.
- Closed issues #20–#26 (seven, as planned). Tagged `sprint-03` (0.0.3 in the product CHANGELOG), with no `v` tag.
- The planned "bug issue + fix PR" artifact appeared once, right after this sprint: issue #29 → PR #30 `fix: validate and clamp issue-list ?limit`. It is the only such PR in the project.
