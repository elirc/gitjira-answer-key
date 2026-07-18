# Sprint 15 Playbook — Production Deployment, Observability & v1.0

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/15-production` · Milestone: `Sprint 15 — Production & v1.0` · Version at end: **`v1.0.0`**

Special structure: Phase 5 is the longest of the project — it includes the practice incident, the capstone docs, and the v1.0.0 release ceremony.

## Phase 0 — Setup
Create issues:
1. `Dockerize web, api, worker (multi-stage, non-root, healthchecks)` — L4
2. `Env strategy + fail-fast validation` — L4
3. `Provision staging + prod (Fly.io/Render, Postgres, Redis)` — L4
4. `CI/CD: staging auto-deploy, prod gated deploy` — L4
5. `Migrations at deploy: expand/contract` — L4/L5
6. `Observability: Sentry, metrics, logs, uptime` — L3
7. `RUNBOOK.md + practice incident` — L5
8. `v1.0.0: ARCHITECTURE.md, README overhaul, RETRO.md` — L5

## Phase 1 — Commit sequence
1. `feat(infra): multi-stage dockerfiles for api and worker` — image size before/after in body. 🎯 **planted:** containers run as root.
2. `feat(infra): web build container + static serving` —
3. `feat(infra): production docker-compose for local prod-parity` — `// LEARN:` on dev/prod parity and what still differs.
4. `feat(api): fail-fast env validation at boot` — zod schema for env (the pattern comes full circle); boot refuses with a precise message listing missing vars.
5. `chore(infra): provision staging — fly.toml/render config, postgres, redis` — secrets set out-of-band; documented step-by-step for reproducibility.
6. `feat(infra): release phase runs migrations before new instances serve` — 🎯 **planted:** migrations run as an instance start command — with 2 instances, both race to migrate.
7. `docs: expand/contract migration pattern with a worked example` — renames `Issue.position` type as the example: expand (add column, dual-write), migrate, contract (drop old) across two releases.
8. `ci: staging auto-deploy on main; prod deploy on tag with approval gate` — GitHub Environments; the approval screenshot goes in the brief.
9. `feat(observability): sentry for web, api, worker` — release tagging + source maps; a deliberate test error thrown and screenshotted end-to-end.
10. `feat(api): /metrics with RED metrics (prom-client)` — request rate/errors/duration; queue depth gauge from the worker.
11. `chore(observability): grafana dashboard json + uptime check` — dashboard committed as code; simple healthcheck alerting.
12. `feat(api+worker): request ids end-to-end (http → socket → job)` — completes the sprint-9 correlation work across process boundaries; one trace shown in the brief.
13. `docs: RUNBOOK.md` — deploy, rollback, migration failure, queue backlog, secrets rotation; incident template.
14. `docs: ARCHITECTURE.md capstone` — system diagram, every major decision linking its ADR — the whole project on one page.
15. `docs: README overhaul + docs index for the curriculum` — GIF tour; "study path" table mapping all 15 PRs to skills.
16. `docs: ADRs 0030-0031, sprint-15 brief, glossary` — glossary: expand/contract, RED, SLO, runbook, post-mortem, blue-green.

## Phase 2 — Author self-review
- On the Dockerfiles: layer-by-layer walkthrough of what multi-stage buys.
- On expand/contract: why the naive `ALTER` locks the table and what the two-release dance costs vs saves.
- On the approval gate: what "a human clicks a button" is actually for.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 1):** "Both images run as root — a container escape becomes a host problem, and most platforms warn on it. Add a non-root user in the final stage; verify with `docker inspect`. While there: no `HEALTHCHECK` on the worker image." → `fix(infra): non-root users and worker healthcheck` — sprint-13 defense-in-depth thread linked.
- 🎯 **Finding 2 (commit 6):** "Scale to 2 instances and deploy: both run migrations concurrently — advisory-lock luck at best, corruption at worst. Migrations belong in a *release phase* that runs once before instances swap, not in instance start. Fly/Render both support this; move it, and document in the runbook what happens when the release phase fails (deploy aborts, old version keeps serving)." → `fix(infra): run migrations in single-run release phase` + runbook section. Thread: the difference between "works on one box" and "works during a deploy."
- Question (no change): "Kubernetes?" → Author: PaaS keeps the curriculum on concepts (release phases, health checks, env) that transfer to k8s later; ADR 0030. Resolved with a smile.
- Praise: dashboard-as-code; the env validator full-circle moment; ARCHITECTURE.md.

## Phase 4 — Merge
Closes issues 1–8.

## Phase 5 — Wrap-up (extended — the capstone)
1. **Practice incident (staged and written up):** on staging, Redis is killed. Alarms fire; the RUNBOOK's queue-backlog page is followed live; incident notes taken in real time; service restored; `docs/postmortems/2026-XX-XX-redis-outage.md` written blameless-style (timeline, impact, root cause, action items — two of which become real issues).
2. **Rollback drill:** previous version redeployed on staging, timed, documented in the runbook with the real number.
3. `docs: RETRO.md` — the full 15-sprint retrospective: each sprint's biggest lesson, the recurring themes tallied (authz-follows-the-transport appeared 4 times; check-then-act twice; measure-before-optimizing throughout), and "what we'd do differently."
4. Tag **`v1.0.0`**; GitHub Release: full changelog, the study-path table, links to every sprint brief and post-mortem.
5. Close the final milestone. Project's definition of done (SPEC §8) checked item by item in the release notes.
6. Junior exercises: perform your own rollback drill and beat the documented time; cause a different controlled incident (fill the disk on staging) and write the post-mortem; add a Grafana panel for socket connection count.
