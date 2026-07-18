# Sprint 14 Playbook — UX Polish, Accessibility & Design System

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/14-design-system` · Milestone: `Sprint 14 — Design System & A11y` · Version at end: `v0.10.0`

## Phase 0 — Setup
Create issues:
1. `packages/ui: design tokens + core components on radix` — L1/L2
2. `Storybook, deployed to GitHub Pages` — L4
3. `Dark mode (system + manual, persisted)` — L1
4. `WCAG 2.1 AA pass: keyboard, focus, contrast, reduced motion` — L3/L5
5. `axe checks in playwright + NVDA manual test notes` — L3
6. `Command palette: full actions` — L1
7. `i18n foundation + Intl formatting` — L2
8. `Undo toasts; empty/error/loading audit` — L1/L3

## Phase 1 — Commit sequence
1. `feat(ui): design tokens as css variables` — spacing/type/color scales; `// LEARN:` on tokens as the API between design and code.
2. `feat(ui): Button, Input, Select with stories` — radix-based; component API conventions doc in the package README (controlled/uncontrolled, composition, polymorphic `as`).
3. `feat(ui): Modal, Dropdown, Tooltip, Toast, Avatar, Tag with stories` — 🎯 **planted:** Modal's focus trap doesn't return focus to the trigger element on close.
4. `ci: build and deploy storybook to github pages` —
5. `refactor(web): migrate app onto packages/ui` — big mechanical diff; body teaches how to review mechanical refactors (spot-check pattern + trust the visual diff).
6. `feat(web): dark mode — tokens flip, system + manual toggle, persisted` — `// LEARN:` on why tokens made this a small commit.
7. `feat(web): keyboard-only board operation + live-region announcements` — extends sprint-4 sensors to full parity ("GJ-42 moved to In Progress, position 3 of 7" announced).
8. `fix(web): focus management pass — panels, skip links, visible focus rings` —
9. `fix(web): color-contrast audit fixes` — audit table (token, ratio before/after) in the brief. 🎯 **planted:** the "muted" text token passes on white but fails AA on the dark theme's surface color.
10. `feat(web): reduced-motion support` — `prefers-reduced-motion` kills drag animations and toasts' slide.
11. `test(e2e): axe checks wired into playwright journeys` — a11y violations fail CI; allowlist file for known-and-ticketed issues (empty at merge).
12. `feat(web): command palette — full actions` — create issue, jump to project/issue, toggle theme; sprint-6 quick-search grows up.
13. `feat(web): i18n foundation` — react-i18next, strings externalized, one demo locale, `Intl` dates/numbers; body explains why now (before more UI lands) not later.
14. `feat(web): undo toasts — issue delete and move` — action-inversion undo; `// LEARN:` on inversion vs snapshot undo models.
15. `docs: state audit checklist, NVDA test notes, ADRs 0028-0029, sprint-14 brief, glossary` — glossary: focus trap, live region, AA, token, controlled component.

## Phase 2 — Author self-review
- On component conventions: one component (Select) annotated line-by-line as the exemplar.
- On the mechanical migration commit: the spot-check protocol used.
- On NVDA notes: what a screen reader actually announced on the board, transcript-style.
- PR body: Storybook link, dark-mode GIF, keyboard-only board video.

## Phase 3 — Review round
Reviewer (Request changes):
- 🎯 **Finding 1 (commit 3):** "Open the issue modal with Enter, close with Escape — focus lands on `<body>`. Keyboard users are teleported to nowhere; that's a WCAG 2.4.3 failure. Radix supports this — wire `onCloseAutoFocus` back to the trigger; add the focus-return assertion to the axe journey." → `fix(ui): return focus to trigger on modal close` + test.
- 🎯 **Finding 2 (commit 9):** "Your audit table checked tokens against light surfaces only — muted text on the dark theme's raised surface is 3.9:1, below AA's 4.5:1. Contrast is per *pairing*, not per token: extend the audit to the dark matrix." → `fix(ui): dark-theme contrast — muted token pairing fixes` + updated table covering both themes.
- Question (pushback wins): Reviewer suggests visual-regression snapshots on all stories now. Author: axe + focused assertions cover the risk; full snapshot suites are a flake/maintenance tax the team shouldn't buy pre-1.0 — files the sprint-11 deferred issue with a post-v1 trigger condition. Resolved.
- Praise: tokens making dark mode cheap; the announced-drag transcript; empty allowlist at merge.

## Phase 4 — Merge
Closes issues 1–8.

## Phase 5 — Wrap-up
- Tag `v0.10.0`; retro.
- Junior exercises: build `Popover` to the package conventions with stories + a11y tests; do the keyboard-only full-flow run and log three findings; add undo to sprint completion.
