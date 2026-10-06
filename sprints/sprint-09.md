# Sprint 09 Playbook — Notifications, Activity Feed & Background Jobs

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/09-notifications-jobs` · Milestone: `Sprint 09 — Notifications & Jobs` · Version at end: `v0.5.0`

## Phase 0 — Setup
Create issues:
1. `apps/worker: BullMQ worker process` — L2/L4
2. `Notification fan-out (assign, @mention, watched-issue comment, sprint events)` — L2
3. `Watchers model + auto-watch` — L2
4. `In-app notification center (live badge)` — L1
5. `Email pipeline to Mailpit (react-email templates)` — L2
6. `Job reliability: retries, idempotency, DLQ, digest batching` — L3/L5
7. `Activity feeds (issue + project)` — L1
8. `Correlation IDs across http → job` — L3

## Phase 1 — Commit sequence
1. `feat(worker): scaffold apps/worker with bullmq connection` — third workspace app; graceful shutdown; body explains process separation (what api and worker share: `packages/shared`, prisma client — and what they must not).
2. `feat(db): migration — Notification, Watcher tables` —
3. `feat(api): enqueue notification jobs from the domain-event seam` — the sprint-5/8 seam now also enqueues; `// LEARN:` on why fan-out happens in a worker, not in the request path (latency + retry semantics).
4. `feat(worker): notification fan-out handler` — resolves watchers + assignee + @mentions into Notification rows. 🎯 **planted:** handler is not idempotent — a retried job creates duplicate notifications.
5. `feat(api+web): watchers — auto-watch on interaction, manual toggle` —
6. `feat(shared): mention extraction from tiptap json` — walks the rich-text tree for mention nodes (sprint-5 investment pays off; called out).
7. `feat(web): notification center — bell, unread badge, list` — badge updates live via sprint-8 socket; mark read / mark all read; paginated.
8. `feat(worker): email rendering with react-email, delivery to mailpit` — templated assignment/mention emails; docker-compose gains Mailpit; body explains ESP-shaped abstraction without a real ESP.
9. `feat(worker): retries with backoff and dead-letter queue` — failed jobs land in a DLQ after N attempts; bull-board dashboard mounted (dev only) so juniors can *see* queues.
10. `feat(worker): digest batching` — burst of events within 2 minutes coalesces into one notification/email; `// LEARN:` on debouncing server-side with delayed jobs.
11. `feat(api+worker): correlation ids from request to job` — request id flows into job payload and worker logs; body shows a full trace across both processes for one @mention.
12. `feat(web): activity feed on issue detail + project feed page` — humanized ActivityEvents ("Ana moved GJ-42 to Done").
13. `test(worker): fan-out and batching tests` — 🎯 the idempotency gap has no test — its absence is the finding.
14. `docs: ADRs 0018-0019, sprint-09 brief, glossary` — glossary: at-least-once, idempotency key, DLQ, fan-out, correlation id.

## Phase 2 — Author self-review
- On the enqueue seam: the full event journey diagram — mutation → ActivityEvent → socket emit → queue → worker → Notification row → socket badge update.
- On DLQ: how to inspect a dead job in bull-board and replay it.
- On digest batching: the delayed-job trick, step by step.
- PR body: screenshot of Mailpit inbox + bull-board.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 4):** "BullMQ is at-least-once. Kill the worker after the DB write but before the ack — on redelivery the user gets the notification twice. Derive an idempotency key (eventId + recipientId), enforce with a unique constraint, treat violation as success. Write the double-delivery test *first*." → two commits: `test(worker): prove duplicate delivery on redelivery` (red) then `fix(worker): idempotent fan-out via unique event-recipient key` (green). The playbook's clearest red→green teaching moment.
- 🎯 **Finding 2 (commit 7):** "Mark-all-read races with incoming notifications: the badge count can go negative (mark-all in flight while a new notification lands). Make mark-all-read timestamp-bounded (`readAt` set only for notifications created before the click)." → `fix(api): bound mark-all-read by request timestamp` + test.
- Question (no change): "Why fan-out on write instead of computing feeds on read?" → Author cites ADR 0019 (read-heavy workload, small team sizes); Reviewer probes the celebrity-problem edge, Author documents the threshold where the answer flips. Resolved.
- Praise: correlation-id trace; digest batching design.

## Phase 4 — Merge
Closes issues 1–8.

## Phase 5 — Wrap-up
- Tag `v0.5.0`; retro.
- Junior exercises: add a "sprint ends tomorrow" cron job; add per-type notification mute preferences; break idempotency locally and watch the unique constraint catch it.

## As built: PR #82 (verified 2026-10-06)

Checked against `gh pr view 82 -R elirc/gitjira`, its review threads, and tag `sprint-09`. The plan above is kept as written. These are the differences:

- **8 commits, not 14.** The worker, enqueue seam, fan-out and watchers landed as one commit, `feat: background notification jobs with BullMQ worker + fan-out`. The handler lives in `apps/api/src/jobs/notification-handler.js`, consumed by `apps/worker/src/index.js`. Two commits were small follow-ups: `fix(web): actually render the notification bell in the nav` and a migration-order fix.
- **Not built, in this sprint or later:** Mailpit/react-email delivery, digest batching, request→job correlation ids, bull-board, and a project feed page. Mentions are parsed from plain comment text by regex (`packages/shared/src/mentions.js`), not from TipTap JSON, because rich text was deferred (ADR 0010).
- **Finding 1** was caught as planned: the handler used `crypto.randomUUID()` as `dedupeKey`. The fix uses `${eventId}:${userId}` and treats `P2002` as already delivered. **Finding 2** was caught too: `markAllRead` is bounded by `createdAt <= now`. Both fixes landed in **one** commit, `fix: idempotent notification fan-out + bounded mark-all-read`, not the planned separate red and green commits.
- The fan-out-on-write question was not a review thread. The PR body only cites ADR 0019.
- Closed #77–#81 (five, not eight). Tagged `v0.5.0`.
