# Sprint Playbooks

Execution playbooks for the AI that builds GitJira. The AI generates **all** code, commits,
PRs, and both sides of every review conversation; the junior engineer observes and studies
the resulting GitHub history, then does the exercises on their own branches.

- Product/curriculum spec: [../SPEC.md](../SPEC.md)
- Repeating 6-phase choreography every sprint follows: [WORKFLOW.md](WORKFLOW.md)
- ⚠️ **These playbooks are the answer key** (planted findings are marked 🎯). They live in the
  planning repo (published as elirc/gitjira-answer-key), not in the product repo the junior studies.

| # | Playbook | Sprint | Release |
|---|---|---|---|
| — | [WORKFLOW.md](WORKFLOW.md) | The 6 phases, personas, planted-finding rules | — |
| 1 | [sprint-01.md](sprint-01.md) | Foundation & Walking Skeleton | — |
| 2 | [sprint-02.md](sprint-02.md) | Data Layer & Authentication | — |
| 3 | [sprint-03.md](sprint-03.md) | Projects & Issue CRUD | — |
| 4 | [sprint-04.md](sprint-04.md) | Kanban Board | — |
| 5 | [sprint-05.md](sprint-05.md) | Issue Detail, Comments & MVP Release | **v0.1.0** |
| 6 | [sprint-06.md](sprint-06.md) | Search, Filtering & JQL-lite | v0.2.0 |
| 7 | [sprint-07.md](sprint-07.md) | Backlog, Sprints & Agile Planning | v0.3.0 |
| 8 | [sprint-08.md](sprint-08.md) | Real-time Collaboration | v0.4.0 |
| 9 | [sprint-09.md](sprint-09.md) | Notifications, Feeds & Background Jobs | v0.5.0 |
| 10 | [sprint-10.md](sprint-10.md) | TypeScript Migration | v0.6.0 |
| 11 | [sprint-11.md](sprint-11.md) | Testing Depth & E2E | v0.7.0 |
| 12 | [sprint-12.md](sprint-12.md) | Performance | v0.8.0 |
| 13 | [sprint-13.md](sprint-13.md) | Security Hardening & RBAC | v0.9.0 |
| 14 | [sprint-14.md](sprint-14.md) | UX Polish, A11y & Design System | v0.10.0 |
| 15 | [sprint-15.md](sprint-15.md) | Production, Observability & v1.0 | **v1.0.0** |

## Anatomy of every playbook

1. **Phase 0 — Setup:** milestone + GitHub issues to create.
2. **Phase 1 — Commit sequence:** exact ordered commits with messages, what each contains,
   which `// LEARN:` comments land where, and the 🎯 planted findings committed "innocently."
3. **Phase 2 — Author self-review:** required inline PR comments (`📘 Self-review:` tour).
4. **Phase 3 — Review round:** the Reviewer's findings (catching the 🎯 plants), at least one
   respectful-disagreement thread per sprint, and the Author's fix commits.
5. **Phase 4 — Merge:** merge commit closing the sprint's issues.
6. **Phase 5 — Wrap-up:** changelog/tag/release, retro entry, and the junior's exercises.

## Plan vs. what was built (verified 2026-10-06)

These are **plans**. The merged PRs on elirc/gitjira are what actually happened, and they diverge. There are fewer and coarser commits than listed. Planned red→green pairs were often collapsed into a single fix commit. Several features were cut (email/digest, epics, password reset, admin audit log and others) or done more simply. Sprints 03, 07, 09 and 13 have a verified **"As built"** section at the end of the playbook. For every sprint, the merged PR is:

| # | Merged PR | Commits (planned → actual) | Issues closed | Tag |
|---|---|---|---|---|
| 1 | #8 | 17 | #2–#7 | `sprint-01` |
| 2 | #17 | 18 | #11–#16 | `sprint-02` |
| 3 | #27 | 15 → 12 | #20–#26 | `sprint-03` |
| 4 | #39 | 11 | #33–#38 | `sprint-04` |
| 5 | #49 | 7 | #42–#48 | `v0.1.0` |
| 6 | #57 | 15 | #52–#56 | `v0.2.0` |
| 7 | #66 | 12 → 10 | #60–#65 | `v0.3.0` |
| 8 | #74 | 6 | #69–#73 | `v0.4.0` |
| 9 | #82 | 14 → 8 | #77–#81 | `v0.5.0` |
| 10 | #89 | 5 | #84 | `v0.6.0` |
| 11 | #100 | 16 | #93 | `v0.7.0` |
| 12 | #110 | 10 | #104 | `v0.8.0` |
| 13 | #119 | 15 → 9 | #112 | `v0.9.0` |
| 14 | #131 | 6 | #125 | `v0.10.0` |
| 15 | #141 | 9 | #133 | `v1.0.0` |

Commit counts are from `gh pr view <n> --json commits`. For the sprints without an "As built" section, only the actual count is shown, and their playbooks have not been checked line by line. Sprint titles also drifted: Sprint 09 shipped as "Notifications & Background Jobs" and Sprint 14 as "Design System & Accessibility". Two more PRs exist outside the sprint sequence: #30 (the `?limit` fix after Sprint 03) and #143 (workflow hardening after v1.0.0).
