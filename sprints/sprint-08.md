# Sprint 08 Playbook — Real-time Collaboration

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/08-realtime` · Milestone: `Sprint 08 — Real-time` · Version at end: `v0.4.0`

## Phase 0 — Setup
Create issues:
1. `Socket.IO server: JWT handshake, project rooms` — L2
2. `Domain events emitted from the activity seam` — L2
3. `Client socket ↔ TanStack Query cache reconciliation` — L2/L5
4. `Presence (viewing indicators)` — L1
5. `Stale-write detection (409 + reload UX)` — L2/L5
6. `Reconnection strategy` — L3
7. `Multi-client E2E smoke test` — L3

## Phase 1 — Commit sequence
1. `feat(api): socket.io server with JWT handshake auth` — auth middleware on upgrade; connection lifecycle logging. 🎯 **planted:** `project:{id}` room join takes the id from the client without verifying project membership.
2. `feat(api): emit domain events from the activity seam` — the sprint-5 hook now also publishes `issue.moved`, `issue.updated`, `comment.added`, `sprint.started` to project rooms; event payload shapes defined in `packages/shared` (zod — these become the discriminated-union showcase in sprint 10).
3. `chore(api): wire socket.io redis adapter` — single node today; ADR 0016 discusses horizontal scaling honestly.
4. `feat(web): socket client module with typed event handlers` — connection tied to auth lifecycle.
5. `feat(web): cache reconciliation — events patch or invalidate queries` — the decision matrix (patch vs invalidate per event type) as a `// LEARN:` table in code and prose in the brief. 🎯 **planted:** the board component subscribes on mount but never unsubscribes — every board visit adds a duplicate handler.
6. `feat(web): live board — remote moves animate in` — remote-move animation distinguishes "someone else did this."
7. `feat(api+web): presence — who is viewing board/issue` — presence dots with avatars; heartbeat + disconnect cleanup.
8. `feat(api): stale-write preconditions` — mutations carry `expectedUpdatedAt`; mismatch → 409 catalog error. `// LEARN:` on optimistic concurrency control vs locks.
9. `feat(web): conflict UX — "this issue changed" reload prompt` — pairs with the 409; GIF in PR.
10. `feat(web): reconnection with backoff + refetch-on-reconnect` — exponential backoff; on reconnect, invalidate active queries (missed events are unrecoverable — stated honestly, with the alternative designs in the brief).
11. `test(e2e): two-context playwright smoke — moves propagate` — first Playwright in the repo (minimal harness; formalized in sprint 11); two browser contexts, one drags, the other sees it.
12. `docs: ADRs 0016-0017, sprint-08 brief, glossary` — glossary: room, handshake, OCC, backoff, fan-out.

## Phase 2 — Author self-review
- On the decision matrix: why `comment.added` patches the cache but `sprint.started` invalidates broadly.
- On event payloads in shared: the contract discipline — server and client import the same schema.
- On reconnect: what is knowably lost during a gap and why refetch beats replay here.
- PR video: two side-by-side windows, live drag propagation.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 1):** "Any authenticated user can `join('project:7')` and receive another team's live events. The handshake authenticated the *user*, not their *membership*. Verify membership on every room join; add the test (user outside the project joins → receives nothing)." → `fix(api): authorize room joins against project membership` + test. Thread names the class: authz gaps move to wherever the new transport is — third recurrence of the theme (3, 4, now 8), explicitly tallied.
- 🎯 **Finding 2 (commit 5):** "Navigate board → issue → board three times, then move a card: the move handler fires four times (check the console counter). Subscriptions leak. Return the cleanup function from the effect; add a mount/unmount/mount test." → `fix(web): clean up socket subscriptions on unmount` + test. Thread teaches effect-cleanup reasoning generally.
- Question (pushback wins): Reviewer suggests full event-sourcing replay for reconnect gaps. Author declines with a cost/benefit argument (complexity vs a rare 2-second gap covered by refetch); Reviewer concedes — juniors see a senior *not* over-engineering.
- Praise: shared event schemas; presence cleanup on disconnect.

## Phase 4 — Merge
Closes issues 1–7.

## Phase 5 — Wrap-up
- Tag `v0.4.0`; retro.
- Junior exercises: add comment typing indicators; kill the API mid-drag and document what the client does, then improve it; add board-viewer avatars using the presence channel.
