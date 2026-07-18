# Sprint 05 Playbook — Issue Detail, Comments & MVP Release

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/05-issue-detail` · Milestone: `Sprint 05 — Issue Detail & MVP` · Version at end: **`v0.1.0` (first tag + GitHub Release)**

## Phase 0 — Setup
Create issues:
1. `URL-addressable issue detail panel (?selected=GJ-42)` — L1/L2
2. `Rich-text description editing (TipTap, JSON at rest)` — L2
3. `Comments: add, edit own, delete own` — L1
4. `ActivityEvent recording via service-layer hook` — L2
5. `Inline field editing on the panel` — L1
6. `Sub-tasks with parent progress` — L1
7. `Production-feel pass: empty/loading/error states, 404` — L3
8. `Release engineering: changelog, v0.1.0, demo docs` — L4

## Phase 1 — Commit sequence
1. `feat(web): issue detail side panel driven by ?selected= URL state` — `// LEARN:` on URL as state container (deep links, back button, refresh survival).
2. `feat(db): migration — Comment, ActivityEvent, Issue.parentId` —
3. `feat(api): comments CRUD with own-content authz` — edit/delete restricted to author (admin override noted as TODO → sprint 13).
4. `feat(web): comment thread UI with relative timestamps` —
5. `feat(api): activity hook in the issue service` — status/assignee/priority changes write `ActivityEvent` rows; `// LEARN:` + ADR 0011 on why service layer, not DB triggers.
6. `feat(web): rich-text description editor (tiptap)` — JSON at rest; edit/save/cancel. 🎯 **planted:** closing the panel with unsaved edits silently discards them (no dirty-state guard).
7. `feat(web): inline field editing on the panel` — status/assignee/priority/points reusing sprint-4 mutations; activity trail visibly grows as you edit — the payoff demo.
8. `feat(api+web): sub-tasks with parent progress bar` — guard: sub-tasks can't have children (max depth 1), enforced in service + test.
8b. `feat(api): attachment stub — upload metadata + download endpoint` — minimal Attachment model + endpoints (local disk storage); download checks authentication only 🎯 (quietly seeds the sprint-13 IDOR; not listed as a finding this sprint — it survives reviews until the pentest pass).
9. `feat(web): empty states, skeletons, error boundaries, 404 page` — sweep across all screens; checklist in commit body.
10. `test(api): comments authz and activity recording tests` —
11. `test(web): detail panel deep-link and dirty-guard tests` — written *after* the review fix lands? No — committed here covering deep-linking; the dirty-guard test arrives with the Phase 3 fix (juniors see test-with-fix pairing).
12. `chore: changelog tooling (conventional-changelog) and version scripts` —
13. `docs: demo script (docs/DEMO.md), ADRs 0010-0011, sprint-05 brief, glossary` — glossary: dirty state, error boundary, semver, deep link.

## Phase 2 — Author self-review
- On URL state: demo the flow — copy link with panel open, paste in incognito, land on the same issue.
- On TipTap JSON: show the stored JSON for a sample doc; note the sanitization question and defer it explicitly to sprint 13 (tracked in an issue — deferral must be visible, not silent).
- On the activity hook: where sprint 8 (sockets) and 9 (notifications) will attach to this exact seam.
- PR body: full MVP demo GIF following docs/DEMO.md.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 6):** "Type a paragraph into the description, click the backdrop — everything's gone, no warning. Add a dirty-state guard (confirm dialog on close/navigation) and a test." → `fix(web): guard unsaved description edits on panel close` + the test promised in commit 11's body. Thread discusses `beforeunload` limits.
- 🎯 **Finding 2 (commit 8):** "Progress bar divides by zero when the last sub-task is deleted — NaN% renders. Guard and test the empty case." → `fix(web): handle zero sub-tasks in progress calculation`. Small on purpose: juniors see that trivial-looking edge cases are legitimate review findings.
- Question (no change): "Comments as plain text but descriptions as rich text — inconsistent?" → Author defends scope (rich comments = cost without MVP value; backlog issue filed); Reviewer agrees. Scope-control lesson.
- Praise: the deferral-as-issue pattern; error boundaries placed per-route rather than one global.

## Phase 4 — Merge
Closes issues 1–8.

## Phase 5 — Wrap-up (release sprint — extended)
1. `docs: changelog for v0.1.0` on main via the release flow; bump to 0.1.0.
2. Tag `v0.1.0`; GitHub Release with generated notes **plus** hand-written "What to study in this release" section linking the five sprint briefs.
3. Retro entry covering all of Phase 1 (MVP): what a walking-skeleton-first strategy bought us.
4. Junior exercises: emoji reactions on comments end-to-end; find the seeded deep-link bug (refresh with `?selected=` on a filtered board loses the filter — fix it); write v0.1.0 release notes yourself, then diff against the published ones.
