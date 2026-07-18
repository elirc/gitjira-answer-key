# Sprint Playbooks

Execution playbooks for the AI that builds GitJira. The AI generates **all** code, commits,
PRs, and both sides of every review conversation; the junior engineer observes and studies
the resulting GitHub history, then does the exercises on their own branches.

- Product/curriculum spec: [../SPEC.md](../SPEC.md)
- Repeating 6-phase choreography every sprint follows: [WORKFLOW.md](WORKFLOW.md)
- ⚠️ **These playbooks are the answer key** (planted findings are marked 🎯). They live in the
  planning repo, not in the product repo the junior studies.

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
