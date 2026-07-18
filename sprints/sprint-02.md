# Sprint 02 Playbook — Data Layer & Authentication

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/02-data-auth` · Milestone: `Sprint 02 — Data & Auth` · Version at end: `0.0.2` (no tag)

## Phase 0 — Setup
Create issues:
1. `Wire Prisma + Postgres; initial migration (User, Project, ProjectMember, RefreshToken)` — L2
2. `Auth API: register, login, refresh rotation, logout` — L2/L3
3. `Shared Zod schemas for auth payloads` — L2
4. `Web auth: forms, context, protected routes, 401 auto-refresh` — L1
5. `Integration test harness + auth flow tests` — L3
6. `Seed script with demo data` — L4

## Phase 1 — Commit sequence
1. `chore(api): add prisma with postgres datasource` — env handling (`.env.example`), body explains why the schema file is the source of truth.
2. `feat(db): initial migration — User, Project, ProjectMember, RefreshToken` — `// LEARN:` on the join table with a role column, and on `RefreshToken.tokenHash` (never store tokens raw).
3. `feat(shared): zod schemas for register/login payloads` — body explains the shared-package strategy: one schema, validated on both sides.
4. `feat(api): validation middleware driven by zod schemas` — generic middleware, `// LEARN:` on failing at the boundary with the sprint-3-bound error shape.
5. `feat(api): POST /auth/register with bcrypt hashing` — ADR-referenced cost factor. 🎯 **planted:** the response object includes `passwordHash`.
6. `feat(api): POST /auth/login issuing access + refresh tokens` — 15m JWT + refresh in cookie. 🎯 **planted:** cookie set without `httpOnly`/`sameSite`/`secure` flags.
7. `feat(api): refresh rotation with replay detection` — old token revoked on use; reuse of a revoked token revokes the whole family. `// LEARN:` block explaining the attack this stops.
8. `feat(api): logout, requireAuth middleware, GET /auth/me` —
9. `test(api): supertest harness with dockerized test db` — separate test database, migration-per-run; body explains test isolation choice (deepened in sprint 11).
10. `test(api): auth flow integration tests` — register→login→refresh→reuse-rejection→logout. The reuse-rejection test is written test-first in the commit body narrative.
11. `feat(web): auth context, token storage, protected routes` — access token in memory only; `// LEARN:` on why not localStorage (XSS).
12. `feat(web): register and login pages (react-hook-form + zod)` — same shared schemas.
13. `feat(web): auto-refresh on 401 via fetch interceptor` — single-flight refresh (concurrent 401s share one refresh call), diagrammed in a comment.
14. `chore: seed script with demo users and projects` —
15. `test(web): login form validation and submit tests` — Testing Library; `// LEARN:` on testing behavior, not implementation.
16. `docs: ADRs 0004-0005, sprint-02 learning brief, glossary entries` — glossary: JWT, rotation, replay, salt/cost factor, interceptor.

## Phase 2 — Author self-review
- On migration SQL: walk through what Prisma generated; point at the FK cascade decisions.
- On refresh rotation: sequence diagram (mermaid in comment) of the happy path and the replay path.
- On the interceptor: why single-flight matters (thundering-herd refresh).
- Testing note in PR body: how to run the test DB locally.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 5):** "Register returns the `passwordHash` field. Serialization must be explicit — add a `toPublicUser` mapper and a test asserting sensitive fields never appear in any auth response." → `fix(api): strip sensitive fields via explicit user serializer` + test.
- 🎯 **Finding 2 (commit 6):** "The refresh cookie is readable by JS and sent cross-site. `httpOnly`, `sameSite=lax`, `secure` in prod, and scope its `path` to the refresh route." → `fix(api): harden refresh cookie attributes` — thread includes a mini-lesson on each attribute.
- Question (no change): "Why 15-minute access tokens and not 5?" → Author defends tradeoff (refresh traffic vs exposure window), cites ADR 0004; resolved without change.
- Praise: replay-detection test written before implementation; in-memory token storage.

## Phase 4 — Merge
Merge closes issues 1–6.

## Phase 5 — Wrap-up
- CHANGELOG; retro entry.
- Junior exercises (in learning brief): add `passwordConfirm` to the register schema both sides; write a failing token-reuse test variant; identify the 3 endpoints that will need rate limiting (answer revealed in sprint 13).
