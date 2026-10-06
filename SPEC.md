# GitJira — A Jira Clone Built to Upskill Junior Engineers

**Version:** 1.0 (planning spec)

> **As-built note (2026-10-06):** this is the plan, kept as written. Checked against elirc/gitjira at `v1.0.0` and current `main`:
> - **Stack differences:** Node 22 (`.nvmrc` 22.16.0), not Node 20. There is no Zustand and no Tailwind; styling is CSS custom-property tokens in `packages/ui/src/tokens.css` plus a small `@gitjira/ui` package. Sprint 10 was an incremental `checkJs` + JSDoc migration (ADR 0020), not a JS→TS rewrite. Rich-text descriptions were deferred (ADR 0010), so there is no TipTap. Turborepo was never added. dnd-kit, TanStack Query, React 18, Express, Prisma, Socket.IO, BullMQ, Zod, Vitest and Playwright all match.
> - **Process differences:** sprint PRs have 5–18 commits, not 8–20 (see `sprints/README.md`). Only one bug-issue + fix-PR pair exists (#29 → #30). From Sprint 10 on, each PR closes a single issue (usually the stakeholder request) rather than child issues. Branch protection ("CI green + 1 review") is not configured on the private repo; the GitHub API reports it unavailable on the current plan.
> - **Scope cut:** several per-sprint features below were never built (for example email/digest delivery, epics/swimlanes, password reset, admin audit log). Each verified playbook's "As built" section lists the gaps for its sprint.

**Purpose:** A production-grade Jira clone built across 15 sprints, where every sprint is a GitHub Pull Request packed with educational artifacts. The codebase is the curriculum: a junior SWE who studies (or builds) all 15 PRs should come out operating at a mid/senior level.

---

## 1. Product Vision

Clone the core product surface of Jira Software:

- **Projects** with configurable workflows
- **Issues** (Epic → Story → Task → Sub-task → Bug) with priorities, labels, assignees, story points
- **Kanban board** with drag-and-drop across workflow columns
- **Backlog & Sprint management** (create sprint, plan, start, complete, velocity)
- **Issue detail view** with comments, activity history, attachments
- **Search & filtering** with a JQL-lite query capability
- **Real-time collaboration** (live board updates, presence)
- **Notifications** (in-app + email-shaped, via background jobs)
- **Role-based permissions** (Admin / Member / Viewer per project)
- **Reports** (burndown, velocity — stretch)

Out of scope (permanently): Jira automation rules, marketplace/plugins, multi-tenant billing, Confluence-style docs.

---

## 2. The Upskilling Model

**Delivery model:** the AI generates everything — all code, commits, PRs, and *both sides* of every review conversation (an Author persona and a senior Reviewer persona). The junior does not build the product; they observe and study the resulting GitHub history, then complete per-sprint exercises on their own branches. The per-sprint execution order lives in [`sprints/`](sprints/README.md) (shared choreography: [`sprints/WORKFLOW.md`](sprints/WORKFLOW.md)); those playbooks are the answer key and include deliberately planted review findings (🎯) that the Reviewer persona catches in each PR.

### 2.1 Why one sprint = one PR

Each sprint lands as a single reviewed PR against `main`. The PR is the unit of teaching:

- Juniors learn to read real diffs, not tutorials.
- Every PR models what "senior-quality" submission looks like: scoped, tested, documented, reviewable.
- The PR conversation (review comments, requested changes, resolutions) is preserved as a learning artifact.

### 2.2 Educational artifacts (required in every sprint PR)

| Artifact | Location | Purpose |
|---|---|---|
| **PR description** | PR body | Context, scope, screenshots/GIFs, testing notes, rollback plan — the template juniors should copy forever |
| **Learning brief** | `docs/sprints/sprint-NN.md` | What this sprint teaches, why these choices were made, links to deeper reading |
| **ADRs** | `docs/adr/NNNN-title.md` | Architecture Decision Records for every non-obvious choice (1–3 per sprint) |
| **Teaching comments** | Inline in code, prefixed `// LEARN:` | Explain the *why* behind patterns a junior wouldn't know. Distinct from normal comments; grep-able |
| **Self-review comments** | PR inline comments | Author-annotated walkthrough of the diff — model how seniors pre-review their own PRs |
| **Review checklist** | PR body checklist | Sprint-specific "what a reviewer should verify" list |
| **Exercises** | `docs/sprints/sprint-NN.md` § Exercises | 2–4 "now you try" tasks a junior can do on a branch (with hidden-hint spoilers) |
| **Glossary additions** | `docs/GLOSSARY.md` | New terms introduced this sprint (idempotency, optimistic UI, N+1, etc.) |
| **Sprint snapshot** | `docs/state/sprint-NN.md` + pinned `snapshot` issue | Versioned "state of the world": capabilities, architecture diagram, metrics, debt register, study order, checkpoint questions |
| **Bug issue + fix PR** | GitHub issue (label `bug`) + small follow-up PR | From sprint 3 on: a properly written bug report (repro, expected/actual, severity) with a debugging-narrative thread and a surgical fix PR |
| **Stakeholder decomposition** | Sprint's opening issue thread | Vague product ask → clarifying questions → decomposition into well-formed child issues (user story, AC, out-of-scope, estimate) |

### 2.3 Skill-level rubric mapping

Each sprint tags the competencies it targets, drawn from a junior→senior ladder:

- **L1 Code**: syntax, framework fluency, debugging
- **L2 Design**: module boundaries, API design, data modeling
- **L3 Quality**: testing strategy, error handling, observability
- **L4 Delivery**: git hygiene, CI/CD, incremental rollout, migrations
- **L5 Judgment**: tradeoff analysis, scope control, performance/security reasoning

Sprints 1–5 emphasize L1–L2; sprints 6–15 progressively push into L3–L5.

---

## 3. Tech Stack

JS-first, industry-mainstream, deliberately chosen so skills transfer directly to jobs:

| Layer | Choice | Rationale |
|---|---|---|
| Frontend | **React 18 + Vite** | Dominant hiring market; Vite keeps tooling understandable |
| Routing | **React Router** | Teaches SPA routing fundamentals before meta-frameworks |
| Server state | **TanStack Query** | Teaches cache/invalidation thinking — a real mid-level differentiator |
| Client state | **Zustand** (small) | Shows when you *don't* need Redux |
| Styling | **Tailwind CSS** + small design-system layer | Fast, popular, forces component thinking |
| Drag & drop | **dnd-kit** | Modern, accessible DnD |
| Backend | **Node 20 + Express** | Boring on purpose; teaches HTTP fundamentals without magic |
| ORM | **Prisma** | Schema-as-code, great migration story for teaching |
| Database | **PostgreSQL** | Relational modeling is the core data skill |
| Cache/queue | **Redis + BullMQ** (sprint 9+) | Background jobs, the classic scaling pattern |
| Real-time | **Socket.IO** (sprint 8) | Rooms/namespaces map cleanly to project boards |
| Auth | **JWT access + refresh rotation**, bcrypt | Teaches session vs token tradeoffs explicitly |
| Validation | **Zod** (shared client/server schemas) | Single-source-of-truth validation |
| Language | **JavaScript (ESM) sprints 1–9 → TypeScript migration sprint 10** | The migration itself is a senior-level skill |
| Unit/integration tests | **Vitest + Supertest + Testing Library** | One runner across the stack |
| E2E | **Playwright** (sprint 11) | Industry standard |
| Monorepo | **npm workspaces**: `apps/web`, `apps/api`, `packages/shared` | Teaches package boundaries without Nx/Turbo complexity (Turborepo added sprint 15 if build times warrant) |
| CI/CD | **GitHub Actions** | Free, ubiquitous |
| Deploy | **Docker Compose → Fly.io/Render** (sprint 15) | Real deployment, low cost |

---

## 4. Repository & Git Workflow Conventions

- **Branches:** `sprint/NN-short-name` (e.g. `sprint/04-kanban-board`); fix-up branches `fix/...`
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`, `refactor:`). Each sprint PR should contain 8–20 well-scoped commits that tell a story — commits are a teaching artifact too.
- **PRs:** One per sprint, targeting `main`. Squash is **not** used (history is curriculum); merge commits preserve the narrative.
- **Tags/releases:** `v0.1.0` after sprint 5 (MVP), minor bumps each sprint after, `v1.0.0` after sprint 15. Each release has generated notes.
- **Labels:** `sprint-NN`, `level:L1`…`level:L5`, `type:feature|infra|quality`
- **Issues:** Each sprint gets a GitHub Milestone; sprint tasks are Issues linked in the PR ("dogfooding": we track building the tracker).
- **Protection:** `main` requires CI green + 1 review. Review comments simulate a senior reviewer even in solo mode (self-review pass).

### PR description template (`.github/pull_request_template.md`)

```markdown
## What & Why
## Scope (in / out)
## Screenshots / Demo
## How I tested this
## Learning objectives (this sprint teaches…)
## ADRs introduced
## Risks & rollback
## Reviewer checklist
```

---

## 5. Data Model (target end-state)

Introduced incrementally; shown here so early sprints can design toward it.

```
User        (id, email, passwordHash, name, avatarUrl, createdAt)
Project     (id, key, name, description, leadId, createdAt)
ProjectMember (projectId, userId, role: ADMIN|MEMBER|VIEWER)
WorkflowColumn (id, projectId, name, position, category: TODO|IN_PROGRESS|DONE)
Issue       (id, projectId, key "PROJ-123", type: EPIC|STORY|TASK|BUG|SUBTASK,
             title, description(richtext JSON), status→columnId, priority,
             assigneeId, reporterId, parentId, sprintId, storyPoints,
             position(fractional ordering), labels[], createdAt, updatedAt)
Sprint      (id, projectId, name, goal, state: PLANNED|ACTIVE|COMPLETED,
             startAt, endAt)
Comment     (id, issueId, authorId, body, createdAt, editedAt)
ActivityEvent (id, issueId, actorId, kind, payload JSON, createdAt)
Notification (id, userId, eventId, readAt, createdAt)
Attachment  (id, issueId, uploaderId, filename, size, mimeType, storageKey)
RefreshToken (id, userId, tokenHash, expiresAt, revokedAt)
```

Key teaching points embedded in the model: fractional indexing for ordering, event sourcing-lite for activity, soft ownership vs FK cascade decisions, unique compound keys (`projectId + issueNumber`).

---

# PHASE 1 — MVP (Sprints 1–5)

**Goal:** A usable single-team issue tracker: auth, projects, issues, a working Kanban board, and issue detail with comments. Tagged `v0.1.0`.

---

## Sprint 1 — Foundation & Walking Skeleton

**Theme:** "A senior sets up the project so everyone after them moves fast."
**Levels:** L1, L4

### Features
- Monorepo scaffold: `apps/web` (React+Vite), `apps/api` (Express), `packages/shared` (empty but wired)
- API: `GET /api/health` returning version + uptime; centralized error handler; request logging (pino); layered structure (`routes/ → controllers/ → services/`)
- Web: app shell (top nav, sidebar, empty board placeholder), React Router with 3 routes (`/`, `/projects`, `/login` stub), fetch wrapper calling health endpoint
- Tooling: ESLint (flat config) + Prettier + EditorConfig; husky + lint-staged pre-commit; commitlint enforcing Conventional Commits
- CI: GitHub Actions — install, lint, test (placeholder), build on every PR
- Docker Compose file for Postgres + Redis (used from sprint 2 on)
- `README.md` with setup-in-5-minutes instructions; `CONTRIBUTING.md` with the git workflow rules from §4

### Learning objectives
- Monorepo vs polyrepo tradeoffs; what npm workspaces actually do (hoisting, `workspace:` linking)
- Why layered backend structure beats "everything in routes"
- What CI is *for* (protecting `main`, not ceremony)
- ESM vs CJS in modern Node

### ADRs
- `0001-monorepo-with-npm-workspaces.md`
- `0002-express-over-nestjs-fastify.md`
- `0003-conventional-commits-and-no-squash.md`

### Exercises
- Add a `GET /api/version` endpoint through all three layers
- Break the lint config on purpose; watch CI fail; fix it
- Add a new route + nav item for `/settings` (stub)

### Definition of Done
- `npm run dev` boots web+api concurrently; CI green; health check renders in the web app footer

---

## Sprint 2 — Data Layer & Authentication

**Theme:** "Data modeling and auth are where juniors sink or swim."
**Levels:** L1, L2, L3

### Features
- Prisma + Postgres wired; initial migration: `User`, `Project`, `ProjectMember`, `RefreshToken`
- Auth API: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
  - bcrypt password hashing (cost factor discussed in ADR)
  - Short-lived JWT access token (15m) + rotating refresh token (httpOnly cookie, hashed at rest)
- Zod schemas in `packages/shared` used by both API validation middleware and web forms
- Auth middleware (`requireAuth`) + `GET /auth/me`
- Web: register/login pages with React Hook Form + Zod; auth context; protected routes; auto-refresh on 401 (interceptor pattern)
- Seed script creating demo users/projects
- **First real tests:** Vitest + Supertest integration tests for the auth flows (test DB via docker); Testing Library tests for the login form

### Learning objectives
- Relational modeling & migrations as code; why `RefreshToken` stores a hash
- JWT vs sessions honestly compared; refresh rotation & replay detection
- Validation at the boundary; sharing schemas across the stack
- Integration tests > mock-everything unit tests for API code

### ADRs
- `0004-jwt-with-refresh-rotation.md`
- `0005-zod-shared-validation.md`

### Exercises
- Add a `passwordConfirm` rule to the register schema (client+server)
- Write a failing test proving refresh tokens can't be reused, then make it pass
- Add rate-limit-shaped TODOs: find the 3 endpoints that will need limiting later

### Definition of Done
- Full register→login→refresh→logout cycle works in the browser; ≥85% coverage on auth service; migrations run in CI against a service container

---

## Sprint 3 — Projects & Issue CRUD

**Theme:** "REST API design and server-state caching done properly."
**Levels:** L2, L3

### Features
- Migration: `Issue`, `WorkflowColumn` (default columns To Do / In Progress / Done seeded per project)
- Project API: CRUD + member management (`POST /projects/:id/members`); project keys (`GJ`, `WEB`) with per-project issue counters (`GJ-101`) — teaches transactional counters
- Issue API: `POST/GET/PATCH/DELETE /projects/:key/issues`, list endpoint with basic filters (type, assignee, status) — pagination from day one (cursor-based)
- Consistent API error contract: `{ error: { code, message, details } }` + problem-details discussion in ADR
- Web: Projects list page, Create Project modal, Project → issue list view (table), Create/Edit Issue modal (type, title, description, priority, assignee)
- TanStack Query adopted: query keys convention, mutations with invalidation, loading/error states, devtools
- API tests for issue CRUD incl. authorization (member of project A can't touch project B)

### Learning objectives
- Resource-oriented API design; PATCH semantics; cursor vs offset pagination
- Transactions & race conditions (the issue-key counter is the teaching vehicle)
- Client cache thinking: query keys as a public API, invalidation strategy
- Authorization ≠ authentication; row-level checks in services

### ADRs
- `0006-cursor-pagination.md`
- `0007-api-error-contract.md`

### Exercises
- Add a `labels` string-array filter end to end
- Introduce (then fix) an N+1 in the issue list; measure with Prisma query logs
- Write the authorization test for DELETE before looking at the implementation

### Definition of Done
- Two demo users can each create projects, invite the other, and CRUD issues; unauthorized access paths tested

---

## Sprint 4 — Kanban Board

**Theme:** "The flagship UI: drag-and-drop, ordering, and optimistic updates."
**Levels:** L1, L2, L5

### Features
- Board view: columns from `WorkflowColumn`, issue cards (key, title, type icon, priority, assignee avatar, points)
- dnd-kit drag & drop: within-column reorder + cross-column move
- **Fractional indexing** for `position` (e.g. LexoRank-lite) — no "renumber everything" updates
- `PATCH /issues/:id/move` endpoint (columnId + position) with server-side validation
- Optimistic updates via TanStack Query (`onMutate` snapshot → rollback on error) — deliberately triggered failure path demoed in PR GIF
- Column management: rename, reorder, add/remove (guard: can't delete non-empty)
- Board filter bar (assignee avatars, type) — client-side for now
- Component tests for card/column rendering; unit tests for the fractional-index utility (property-based test introduced here)

### Learning objectives
- Why ordering is hard; fractional indexing vs integer gaps vs linked lists
- Optimistic UI as a contract: snapshot, apply, rollback, reconcile
- Accessibility in DnD (keyboard sensors, announcements)
- Scope control: what we deliberately punt to the real-time sprint (concurrent edits)

### ADRs
- `0008-fractional-indexing-for-ordering.md`
- `0009-optimistic-updates-strategy.md`

### Exercises
- Add a WIP-limit per column (UI badge + soft warning)
- Make the failure-rollback path observable: add a dev-only "fail next move" toggle
- Property test: 1,000 random moves never produce duplicate positions

### Definition of Done
- Smooth 60fps drag on a 100-card board; move survives refresh; rollback demonstrably works offline

---

## Sprint 5 — Issue Detail, Comments & MVP Release

**Theme:** "Ship it: the last 20% that makes it a product, plus release engineering."
**Levels:** L1, L3, L4

### Features
- Issue detail as URL-addressable side-panel/modal (`/projects/GJ/board?selected=GJ-42`) — teaches modal-with-URL-state pattern
- Rich description editing (TipTap, JSON in DB) with edit/save/cancel and dirty-state guard
- Comments: list, add, edit own, delete own; relative timestamps
- Activity trail v1: status/assignee changes recorded as `ActivityEvent` rows via a service-layer hook (foundation for sprints 8–9)
- Inline field editing on the panel (status, assignee, priority, points) reusing sprint-4 mutations
- Sub-tasks: create/complete checklist under an issue; progress bar on parent card
- Empty states, skeleton loaders, error boundaries, 404 page — "production feel" checklist
- **Release engineering:** version bump to `v0.1.0`, generated release notes, `CHANGELOG.md` (changesets or conventional-changelog), demo GIF in README, deploy preview via Docker Compose one-liner

### Learning objectives
- URL as state container (deep-linking, back button, shareability)
- Rich text storage tradeoffs (JSON vs HTML vs markdown)
- Recording domain events at the service layer (and why not DB triggers — ADR)
- What a release actually involves; semver honesty

### ADRs
- `0010-richtext-as-tiptap-json.md`
- `0011-activity-events-in-service-layer.md`

### Exercises
- Add an "emoji reaction" to comments end to end
- Deep-link bug hunt: seeded bug where refresh on `?selected=` loses state — find and fix
- Write the release notes for v0.1.0 yourself, then compare with generated ones

### Definition of Done
- Full MVP demo script (documented in `docs/DEMO.md`) runs clean: register → create project → board → issue detail → comment. `v0.1.0` tagged.

---

# PHASE 2 — Polish & Full Feature Set (Sprints 6–15)

**Goal:** From MVP to a genuinely production-shaped product — and from junior-level to senior-level concerns: performance, real-time, security, migrations at scale, testing depth, and operations. Tagged `v1.0.0`.

---

## Sprint 6 — Search, Filtering & JQL-lite

**Theme:** "Query engineering: the database is a skill, not a black box."
**Levels:** L2, L3, L5

### Features
- Server-side filtering: status, assignee, type, priority, labels, sprint, free-text — replaces sprint-4 client filtering
- Postgres full-text search on title/description (`tsvector` column + GIN index, trigger-maintained)
- **JQL-lite**: text query language (`type = bug AND assignee = me ORDER BY priority`) — hand-written tokenizer + recursive-descent parser in `packages/shared`, compiled to Prisma `where` clauses
- Saved filters per user; filter bar with query-builder UI + raw JQL input toggle
- Global quick-search (Cmd+K) across projects/issues with keyboard navigation
- Debounced search input; request cancellation via AbortSignal in TanStack Query
- `EXPLAIN ANALYZE` session documented in the learning brief: before/after adding indexes
- Parser unit tests (table-driven), fuzz test that random garbage never crashes it

### Learning objectives
- Indexes: B-tree vs GIN, when they're used, how to verify with EXPLAIN
- Writing a small parser — demystifies "language" work, big senior-signal skill
- Debounce vs throttle; cancelling stale requests
- API design for complex querying (GET+querystring vs POST+body — ADR)

### ADRs
- `0012-jql-lite-grammar-and-parser.md`
- `0013-postgres-fts-over-elasticsearch.md`

### Exercises
- Add `OR` and parentheses support to the grammar (tests first)
- Find the query that misses the index; fix with a composite index; prove with EXPLAIN
- Add `updated >= -7d` relative-date syntax

---

## Sprint 7 — Backlog, Sprints & Agile Planning

**Theme:** "Model a real workflow domain: state machines and business rules."
**Levels:** L2, L5

### Features
- Migration: `Sprint` table; issues gain `sprintId`; **backlog** = issues with no sprint
- Backlog view: ranked list, drag between backlog ↔ sprint buckets, bulk-move, inline estimate editing
- Epics: epic issue type becomes a grouping construct; epic swimlane/filter on board; epic progress (done points / total)
- Sprint lifecycle as an explicit **state machine** (PLANNED → ACTIVE → COMPLETED) in a domain module with guarded transitions:
  - only one ACTIVE sprint per project
  - starting requires ≥1 issue; completing prompts "move unfinished to next sprint / backlog"
- Board becomes sprint-scoped when a sprint is active
- Sprint report v1: completed vs committed points, scope-change list
- Domain-layer unit tests for every transition guard (the showcase for "test business logic without HTTP")

### Learning objectives
- State machines for domain rules — vs boolean-flag soup
- Where business rules live (domain services, not controllers, not the DB)
- Modeling "one active per parent" constraints (partial unique index)
- Product thinking: mapping Scrum concepts to data

### ADRs
- `0014-sprint-state-machine.md`
- `0015-partial-unique-index-for-active-sprint.md`

### Exercises
- Add a `CANCELLED` sprint state with rules you propose in a mini-ADR first
- Write the transition-guard tests for completion edge cases (0 issues done, all done)
- Bulk "move all unfinished to next sprint" — transaction required, prove it

---

## Sprint 8 — Real-time Collaboration

**Theme:** "WebSockets, cache reconciliation, and thinking in events."
**Levels:** L2, L3, L5

### Features
- Socket.IO server: JWT handshake auth, `project:{id}` rooms, connection lifecycle logging
- Server emits domain events (from the sprint-5 activity hook): `issue.moved`, `issue.updated`, `comment.added`, `sprint.started`…
- Web: socket client integrated **with TanStack Query** — events surgically update/invalidate caches (documented decision matrix: patch cache vs invalidate)
- Live board: moves by other users animate in; "someone else is viewing this issue" presence dots
- Conflict handling: stale-write detection via `updatedAt` precondition → 409 + "this issue changed, reload" UX
- Reconnection strategy: exponential backoff, on-reconnect full refetch of active queries
- Multi-client Playwright smoke test (two browser contexts see each other's moves) — first taste of E2E before sprint 11
- Local scale note: socket.io Redis adapter wired but single-node (ADR discusses horizontal scaling honestly)

### Learning objectives
- WebSocket lifecycle, rooms, auth on upgrade
- Push vs poll vs SSE tradeoffs
- Cache reconciliation: the hard part of real-time is client state, not the socket
- Optimistic updates + concurrent editors: last-write-wins vs preconditions

### ADRs
- `0016-socketio-over-raw-ws-and-sse.md`
- `0017-stale-write-preconditions.md`

### Exercises
- Add typing indicators on comments
- Kill the server mid-drag; document and fix what the client does
- Presence: show avatars of everyone viewing the board

---

## Sprint 9 — Notifications, Activity Feed & Background Jobs

**Theme:** "Asynchronous architecture: queues, workers, and eventual delivery."
**Levels:** L2, L3, L4

### Features
- BullMQ + Redis: `notifications` queue; worker process (`apps/worker`) — third workspace app
- Notification fan-out: assignment, @mention (rich-text mention nodes from sprint 5 pay off), comment on watched issue, sprint started/completed
- Watchers: auto-watch on interact, manual watch toggle
- In-app notification center: bell + unread count (real-time via sprint-8 sockets), mark read/all read, paginated list
- Email pipeline shape: templated emails (react-email) delivered to **Mailpit** in dev — teaches the pattern without a real ESP
- Job semantics done right: retries with backoff, idempotency keys, dead-letter queue, per-user batching ("digest" job coalesces bursts)
- Full activity feed on issue detail (all `ActivityEvent`s, humanized) + project-level feed
- Worker observability: job dashboards (bull-board), structured logs with correlation IDs from HTTP request → job

### Learning objectives
- Why queues exist; at-least-once delivery ⇒ idempotent handlers
- Fan-out on write vs on read
- Process separation (api vs worker) and what they share
- Correlation IDs / tracing across async boundaries

### ADRs
- `0018-bullmq-for-background-jobs.md`
- `0019-notification-fanout-on-write.md`

### Exercises
- Add "sprint ending tomorrow" scheduled (cron) job
- Make a handler non-idempotent on purpose; write the test that catches double-delivery; fix it
- Add notification preferences (per-type mute)

---

## Sprint 10 — TypeScript Migration

**Theme:** "Migrate a living codebase without stopping the world — the definitive senior skill."
**Levels:** L4, L5

### Features
- **Incremental** migration executed as a documented playbook (`docs/sprints/sprint-10.md` doubles as a reusable migration guide):
  1. TS toolchain + `allowJs: true`, `checkJs` on selectively
  2. `packages/shared` first (Zod schemas → inferred types exported to both apps)
  3. API: services & domain modules → controllers → routes; Prisma-generated types replace hand-rolled shapes
  4. Web: hooks/utils → components (leaf → root); typed TanStack Query keys/return types
  5. `strict: true` flipped at the end; `any`-count tracked in CI as a ratchet (may only decrease)
- End-to-end type safety showcase: one Zod schema → API validation → typed client → typed form
- Shared API client typed from shared schemas (ADR discusses tRPC/OpenAPI codegen alternatives)
- CI gains typecheck job; PR annotated with before/after `any` metrics

### Learning objectives
- Strangler-fig migration strategy; ratchets over big-bang
- Types as design feedback (migration will surface real latent bugs — each gets a `// LEARN:` and a test)
- `unknown` vs `any`, narrowing, discriminated unions (the activity-event payloads are the showcase)
- Zod ↔ TypeScript inference as single source of truth

### ADRs
- `0020-incremental-ts-migration-with-ratchet.md`
- `0021-shared-schema-inferred-types-over-codegen.md`

### Exercises
- Migrate one remaining JS file solo, PR-style, following the playbook
- Convert `ActivityEvent.payload` handling to a discriminated union; delete the runtime type-guessing
- Find one bug the compiler caught, write its regression test

---

## Sprint 11 — Testing Depth & E2E

**Theme:** "A testing strategy, not just tests: the pyramid made concrete."
**Levels:** L3, L4

### Features
- **Testing strategy doc** (`docs/TESTING.md`): what we test at which layer and *why* — the sprint's centerpiece artifact
- Playwright E2E suite: auth, project setup, board DnD, sprint lifecycle, real-time (multi-context), notifications — the top-10 user journeys
- Test data architecture: factory functions (`packages/test-factories`), per-test DB isolation (transaction rollback pattern vs truncate — ADR), seeded scenario snapshots
- Contract-ish tests: shared Zod schemas asserted against actual API responses (drift detection)
- MSW for web component tests (kill the ad-hoc fetch mocks)
- Flake hunt: identify and fix 2+ real flaky tests; document the patterns (await hygiene, clock control, network stubs)
- Coverage gates tuned per package (domain 90%+, UI lower — honesty about coverage as a metric)
- CI matrix: lint / typecheck / unit / integration / E2E as parallel jobs; E2E artifacts (traces, videos) uploaded on failure; total CI time budget <10min enforced

### Learning objectives
- Test pyramid vs trophy; cost-per-layer reasoning
- Determinism: why tests flake and how to make them not
- Factories vs fixtures; test isolation strategies
- Reading Playwright traces — debugging E2E like a senior

### ADRs
- `0022-test-isolation-transaction-rollback.md`
- `0023-coverage-policy-per-package.md`

### Exercises
- Write the E2E for a journey not covered; get it flake-free across 20 CI runs
- Take a provided flaky test; diagnose from the trace alone; fix it
- Add a mutation-testing spike (Stryker) on the JQL parser; report findings

---

## Sprint 12 — Performance

**Theme:** "Measure, don't guess: profiling and optimization across the stack."
**Levels:** L3, L5

### Features
- **Baseline first:** seed script generating realistic scale (50 projects, 20k issues, 100k events); documented before-metrics (Lighthouse, API p95s via autocannon, React Profiler flamegraphs)
- Backend: fix measured hot paths — N+1s (Prisma `include` audits), missing indexes, over-fetching (select projection), board payload slimming; Redis caching for hot reads (project members, columns) with explicit invalidation; ETag/304 on list endpoints
- Frontend: route-level code splitting + `React.lazy`, bundle analysis (before/after treemap in PR), list virtualization on backlog (TanStack Virtual), memoization where profiler proves it (and one place it *doesn't* help — documented), avatar lazy loading, `staleTime` tuning to kill redundant refetches
- Board at 1,000 cards: drag stays smooth (virtualized columns)
- Web Vitals (LCP/INP/CLS) reported from the app to a simple endpoint; perf budget checked in CI (bundle size ratchet, Lighthouse CI)
- Load test script + results table in learning brief

### Learning objectives
- Profiling tools across the stack (EXPLAIN, clinic/0x, React Profiler, Chrome perf tab)
- Caching layers & invalidation honesty; cache stampede mention
- Premature optimization vs measured optimization — every change has before/after numbers
- Percentiles > averages

### ADRs
- `0024-redis-read-cache-and-invalidation.md`
- `0025-perf-budgets-in-ci.md`

### Exercises
- Find and fix one more N+1 (one is left seeded, unlisted)
- Add virtualization to the notification list; prove with profiler
- Break the bundle budget with a heavy lib; make CI catch it; then tree-shake it

---

## Sprint 13 — Security Hardening & RBAC

**Theme:** "Think like an attacker; design permissions like an architect."
**Levels:** L2, L5

### Features
- **Full RBAC**: permission matrix (`docs/SECURITY.md`) — Admin/Member/Viewer × every action; centralized `can(user, action, resource)` policy module (single choke-point, exhaustively unit-tested); UI honors permissions (hidden vs disabled — UX ADR)
- Self-audit against **OWASP Top 10**, findings table in the learning brief; each fix is its own commit:
  - IDOR sweep (every endpoint re-checked for object-level authz — at least one seeded vuln to find)
  - Rate limiting (login brute-force, mutation endpoints) with Redis sliding window
  - Security headers via helmet (CSP with nonce, documented)
  - CSRF posture for cookie-based refresh flow
  - XSS: rich-text sanitization audit (TipTap JSON render path), DOMPurify where HTML surfaces
  - Secrets hygiene: dotenv-safe schema, gitleaks in CI
  - Dependency audit: `npm audit` + Dependabot config; one real CVE upgrade walked through
- Account security: password reset flow (token via sprint-9 email pipeline), session/refresh-token revocation UI ("log out everywhere")
- Audit log: admin-visible security events (logins, permission changes, deletions)
- Structured threat model (STRIDE-lite) for the board and auth flows

### Learning objectives
- AuthZ patterns: RBAC vs ABAC; policy centralization
- OWASP Top 10 hands-on, not as trivia
- Defense in depth; why UI checks are UX, not security
- Threat modeling as a design activity

### ADRs
- `0026-centralized-policy-module.md`
- `0027-rate-limiting-strategy.md`

### Exercises
- Find the seeded IDOR (hint: attachments); write the exploit test first, then fix
- Add a custom role; what breaks in the matrix?
- Run gitleaks against a planted fake secret in history; practice remediation

---

## Sprint 14 — UX Polish, Accessibility & Design System

**Theme:** "Craft: the difference between 'works' and 'feels professional'."
**Levels:** L1, L3, L5

### Features
- Mini design system: `packages/ui` — Button, Input, Select, Modal, Dropdown, Tooltip, Toast, Avatar, Tag; built on Radix primitives; documented in **Storybook** (deployed to GH Pages)
- Design tokens (spacing/type/color) as CSS variables; **dark mode** (system + manual toggle, persisted)
- **Accessibility pass to WCAG 2.1 AA:**
  - Full keyboard operability incl. board DnD (dnd-kit keyboard sensor + live-region announcements)
  - Focus management in modals/panels; visible focus rings; skip links
  - Color-contrast audit (fix table in learning brief); reduced-motion support
  - axe automated checks wired into Playwright; manual screen-reader test notes (NVDA) documented
- Command palette (Cmd+K) grows into full actions (create issue, jump, toggle theme)
- Micro-interactions: drag ghosts, drop animations, toast undo ("issue moved — Undo"), inline-edit affordances
- i18n foundation: strings externalized (react-i18next), one demo locale, date/number formatting via `Intl`
- Empty/error/loading state audit across every screen (checklist artifact)

### Learning objectives
- Component API design (controlled vs uncontrolled, composition, polymorphic `as`)
- Accessibility as engineering, not compliance checkbox
- Design tokens & theming architecture
- Undo patterns (action inversion vs snapshot)

### ADRs
- `0028-radix-based-internal-ui-package.md`
- `0029-design-tokens-and-theming.md`

### Exercises
- Build a `Popover` component matching the package conventions, with stories + a11y tests
- Navigate the entire board flow with the keyboard only; log and fix 3 issues
- Add undo to issue deletion

---

## Sprint 15 — Production Deployment, Observability & v1.0

**Theme:** "Own it in production: deploy, observe, operate, document."
**Levels:** L4, L5

### Features
- **Dockerization done right:** multi-stage builds (web, api, worker), non-root user, healthchecks, `.dockerignore`, image size before/after
- Environments: dev / staging / prod config strategy; 12-factor env validation at boot (fail fast)
- Deploy to Fly.io or Render: Postgres + Redis provisioned; **zero-downtime story**: release command runs migrations (expand/contract pattern documented with one real example)
- CI/CD: merge to `main` → staging auto-deploy; tagged release → prod deploy with manual approval gate (GitHub Environments)
- Observability:
  - Error tracking: Sentry (web + api + worker) with release tagging and source maps
  - Structured logs shipped; request IDs end-to-end (http → socket → job)
  - `/metrics` (prom-client): RED metrics; minimal Grafana dashboard JSON committed
  - Uptime check + alert (simple: healthcheck + notification)
- Operations docs: `docs/RUNBOOK.md` (deploy, rollback, migration failure, queue backlog, secrets rotation), incident template; one **practice incident** run and written up as a post-mortem (learning artifact)
- v1.0.0: full changelog, README overhaul (architecture diagram, GIF tour), `docs/ARCHITECTURE.md` capstone doc, retro on all 15 sprints (`docs/RETRO.md`)

### Learning objectives
- Containers & multi-stage builds; dev/prod parity
- Migration safety at deploy time (expand/contract)
- Observability three pillars in practice; SLO thinking (lite)
- Runbooks & incident habits — the operational maturity that defines senior

### ADRs
- `0030-deploy-target-and-pipeline.md`
- `0031-expand-contract-migrations.md`

### Exercises
- Perform a rollback drill on staging; time it; document it
- Cause a controlled incident (kill Redis on staging); follow the runbook; write the post-mortem
- Add a Grafana panel for socket connection count

### Definition of Done (project)
- Public URL live; `v1.0.0` tagged; demo script runs on prod; all 15 sprint PRs merged with complete artifacts; `docs/` reads as a standalone curriculum

---

## 6. Cross-Sprint Threads (tracked, not one-off)

These mature across sprints; each sprint's learning brief notes the thread's status:

1. **Error handling** — s1 centralized handler → s3 error contract → s8 conflict UX → s15 Sentry
2. **Events** — s5 activity rows → s8 socket emit → s9 queue fan-out
3. **Testing** — s2 first tests → grows every sprint → s11 strategy formalized
4. **Types** — s2 Zod runtime → s10 static migration
5. **Performance awareness** — s3 pagination → s4 60fps DnD → s6 indexes → s12 formal pass
6. **Security** — s2 auth → s3 authz checks → s13 formal hardening

## 7. Suggested Cadence & Sizing

- Each sprint ≈ 1–2 weeks part-time; PRs target **600–1,500 changed lines of product code** (docs excluded) — big enough to be real, small enough to review.
- If a sprint balloons, split trailing scope into a `sprint/NNb` follow-up PR rather than growing the diff (this itself is a taught behavior — scope control).

## 8. What "Done" Means for the Curriculum

A junior who has built or deeply reviewed all 15 PRs can demonstrate: data modeling, API design, auth, caching, real-time systems, async jobs, a TS migration, a real testing strategy, measured performance work, threat modeling, accessible UI craft, and production operations — the working definition of a mid-to-senior engineer.
