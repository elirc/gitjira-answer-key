# Sprint 07 Playbook — Backlog, Sprints & Agile Planning

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/07-agile-planning` · Milestone: `Sprint 07 — Agile Planning` · Version at end: `v0.3.0`

## Phase 0 — Setup
Create issues:
1. `Migration: Sprint table; issues gain sprintId` — L2
2. `Sprint lifecycle state machine (PLANNED→ACTIVE→COMPLETED)` — L2/L5
3. `Backlog view with drag-to-sprint planning` — L1
4. `Epics as grouping construct + board swimlanes` — L2
5. `Sprint completion flow (unfinished-work handling)` — L2
6. `Sprint report v1 (committed vs completed)` — L1

## Phase 1 — Commit sequence
1. `feat(db): migration — Sprint table, Issue.sprintId, partial unique index` — the partial unique index (`WHERE state = 'ACTIVE'`) enforcing one active sprint per project; `// LEARN:` on constraints in the DB vs checks in code (both, and why).
2. `feat(api): sprint domain module with explicit state machine` — transitions as data (`{from, to, guard}` table); no HTTP in this commit. `// LEARN:` on state machines vs boolean-flag soup.
3. `test(api): transition guard unit tests` — every legal and illegal transition; the sprint's showcase of testing business logic without HTTP.
4. `feat(api): sprint CRUD + transition endpoints` — thin controllers over the domain module.
5. `feat(web): backlog view — ranked list, drag between backlog and sprint` — reuses sprint-4 fractional indexing (`// LEARN:` callback to it); bulk-select and move.
6. `feat(api): start-sprint guards` — requires ≥1 issue; 🎯 **planted:** the "one active sprint" check is done in JS only — the partial unique index from commit 1 was defined but the service catches nothing if two requests race (no handling of the constraint violation → raw 500).
7. `feat(api+web): complete-sprint flow` — prompts destination for unfinished issues (next sprint / backlog). 🎯 **planted:** the bulk move of unfinished issues iterates with individual updates, no transaction — a crash mid-loop strands issues.
8. `feat(web): sprint-scoped board` — board shows active sprint issues when one is active; header shows sprint name, goal, days remaining.
9. `feat(api+web): epics — grouping, board swimlanes, progress` — epic progress = done points / total points; swimlane toggle.
10. `feat(web): sprint report v1` — committed vs completed points, scope-change list (issues added after start, detected via ActivityEvent — sprint-5 seam pays off again).
11. `feat(web): inline estimate editing in backlog` —
12. `docs: ADRs 0014-0015, sprint-07 brief, glossary` — glossary: state machine, guard, invariant, partial index, velocity.

## Phase 2 — Author self-review
- On the transition table: how adding a state later means adding rows, not rewriting ifs.
- On the partial unique index: show the SQL; explain why `WHERE state = 'ACTIVE'` makes uniqueness conditional.
- On the scope-change detection: walk the ActivityEvent query.
- PR GIF: plan → start → work board → complete → report.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 6):** "Race two start-sprint requests and one returns a raw 500 from the unique violation. The DB constraint is the real guard — the service must catch the violation and translate it to a catalog error (409 SPRINT_ALREADY_ACTIVE). Add the concurrent test." → `fix(api): translate active-sprint constraint violation to domain error` + Promise.all race test. Thread: "check-then-act is a lie under concurrency; constraints are truth" — ties back to sprint 3's counter race (recurring theme called out).
- 🎯 **Finding 2 (commit 7):** "Kill the process halfway through complete-sprint and half the unfinished issues moved, half didn't, and the sprint is COMPLETED. Wrap transition + bulk move in one transaction; add the test that fails injection-style mid-batch." → `fix(api): make sprint completion atomic` + test.
- Question (no change): "Should epics be a separate table instead of an issue type?" → Author defends Jira-fidelity + simpler joins now, notes the migration path if epics grow fields; Reviewer accepts, backlog note filed.
- Praise: domain module with zero HTTP imports; transition table testability.

## Phase 4 — Merge
Closes issues 1–6.

## Phase 5 — Wrap-up
- Tag `v0.3.0`; retro.
- Junior exercises: propose a `CANCELLED` state in a mini-ADR before coding it; write completion-edge tests (0 done, all done); revert Finding 2's fix and watch the mid-batch test fail.

## As built: PR #66 (verified 2026-10-06)

Checked against `gh pr view 66 -R elirc/gitjira`, its review threads, tag `sprint-07`, and current `main`. The plan above is kept as written. These are the differences:

- **10 commits, 4 of them housekeeping:** `chore: lint and format sprint files`, two `style:` prettier passes, and `fix(db): reorder the sprints migration to sort after init`. The guard unit tests (`apps/api/test/sprint-state-machine.test.js`) shipped inside `feat(api): sprint lifecycle as an explicit state machine`.
- **Not built, in this sprint or later:**
  - epics, swimlanes and epic progress (planned commit 9);
  - the sprint-scoped board header (8);
  - scope-change detection in the report (10). `sprintReport` returns committed vs completed points only;
  - inline estimate editing (11);
  - drag between backlog and sprint (5). The backlog uses a `<select>` per issue.
- **Both 🎯 findings** were raised as 🔴 review comments on `apps/api/src/services/sprint.service.js` and fixed together in one commit, `fix(api): catch the active-sprint race and make completion atomic`. `P2002` maps to the generic `conflict()` (code `CONFLICT`, message "Another sprint is already active in this project"), not to `SPRINT_ALREADY_ACTIVE`. Completion became one `$transaction` with a single `updateMany`. The test asserts that no issues are stranded; there is no injection-style mid-batch test.
- The "epics as a separate table?" question does not appear in the PR conversation.
- Closed #60–#65 (six, as planned). Tagged `v0.3.0`.
- **Later change:** `4dba9ab` (2026-09-30) reworked completion and assignment again. Changes: serializable transactions with bounded retry, an `ACTIVE`-guarded completion, destination validation, and an `updatedAt` stale-write token. See the product repo's `astraupskill/` course.
