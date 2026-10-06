# Sprint Execution Choreography (applies to every sprint)

Every sprint playbook (`sprint-01.md` … `sprint-15.md`) follows this same 6-phase order.

> **As-built note (2026-10-06):** the standard below was only partly followed in elirc/gitjira. At tag `v1.0.0` the code has
> 142 `// LEARN:` comments, 4 `// GOTCHA:`, 3 `// WHY:` and no `// TRY:`. `docs/concepts/` has 5 explainers
> (idempotency, incremental-migration, parsing, state-machines, websockets), not one per sprint from 06 on. Commit bodies
> from Sprint 06 on contain `Why this way:` 12 times and `Notice:` 14 times. Planted findings were caught as described, but
> red→green pairs were often collapsed into one fix commit. See `README.md` (Plan vs. what was built).

The AI generates **everything** — code, commits, PR, both sides of the review conversation.
The junior's job is to observe, read, and do the exercises. The playbooks only list what is
*specific* to each sprint; this file defines the repeating sequence.

## Teaching-depth standard (raised from Sprint 06 onward)

The commits and comments ARE the curriculum, so they carry more than the change. Apply all
of the following from Sprint 06 on:

**Commit message bodies** use a structured teaching format:
```
type(scope): imperative subject

<what changed, 1–2 sentences>

Why this way: <the decision and the alternative rejected, 1–2 sentences>
Notice: <what a junior should look at / learn from this commit>
See also: <related commit, ADR, or the theme it advances>   (when relevant)
```
Not every commit needs all four lines — trivial chores stay short — but any commit that
introduces a pattern, a tradeoff, or a non-obvious technique gets the full treatment.

**Inline comment vocabulary** (grep-able tags, each with a distinct job):
- `// LEARN:` — explains a pattern/concept a junior wouldn't know yet (the workhorse).
- `// WHY:` — justifies a non-obvious decision where the code alone looks arbitrary.
- `// GOTCHA:` — flags a trap, footgun, or surprising behavior to remember.
- `// TRY:` — an inline micro-exercise ("change X, predict what breaks, then check").

**Every sprint also adds a short concept explainer** to `docs/concepts/` — a one-page,
framework-agnostic write-up of the sprint's central idea (e.g. `parsing.md`,
`websockets.md`, `idempotency.md`) that a junior could read without the codebase. Linked
from the learning brief.

**Self-review comments** grow to 4–6 per PR and each ends with a one-line takeaway a junior
can carry to any codebase, not just this one.

## Personas

The AI writes in two distinct voices so the junior sees a realistic collaboration:

- **Author** — writes the code, commits, PR description, self-review comments, and replies to review.
- **Reviewer (Senior)** — reviews the PR, asks questions, requests changes, approves. Firm but kind; every comment explains *why*, not just *what*.

## Planted findings (🎯)

Each sprint's Phase 1 deliberately includes 1–3 imperfections (marked 🎯 in the playbook).
The Author commits them "innocently"; the Reviewer catches them in Phase 3; the Author fixes
them with follow-up commits. This is the single most valuable teaching device in the project:
juniors watch a real review cycle change real code. Planted findings are never revealed as
planted inside the PR itself (the playbook is the answer key).

## The 6 phases, in order

### Phase 0 — Sprint setup (before any code)
1. Create GitHub **Milestone** `Sprint NN — <name>`.
2. Open a **stakeholder request issue**: the sprint's goal written in deliberately vague
   product-owner voice ("Users need to find their tickets faster"). The Author replies with
   clarifying questions; the stakeholder (a third, minimal persona) answers; the Author posts
   a **decomposition comment** proposing the breakdown.
3. Create the sprint's **child Issues** from that decomposition (listed per playbook), each
   following the issue template: user story, acceptance criteria, explicit out-of-scope,
   estimate, test notes. Label `sprint-NN` + level labels, attach to the milestone, link the
   stakeholder issue.
4. Every 4–5 sprints (see playbooks 04, 09, 13) run a visible **triage/grooming pass** on the
   backlog: close one issue as `wontfix` with reasoning, mark a `duplicate`, re-prioritize,
   split anything oversized.
5. If the sprint changes process/tooling, update `CONTRIBUTING.md` in this sprint's branch, not before.

### Phase 1 — Branch & commit sequence
1. Branch from `main`: `sprint/NN-short-name`.
2. Make the commits **in the exact order listed** in the playbook. Order is pedagogy:
   infrastructure → schema/migrations → server → client → tests → docs. Each commit must
   build and pass lint on its own (juniors will check out individual commits).
3. Conventional Commit messages; commit **bodies** explain reasoning (1–3 sentences) —
   the body is a teaching artifact.
4. `// LEARN:` comments go in as part of the commit that introduces the code they explain.
5. Push after the first 2–3 commits and open a **Draft PR** immediately so the junior can
   watch CI run on every subsequent push. Continue committing/pushing in order.
6. **Issues stay alive during the sprint:** as commits land, tick issue checklists and leave
   2–3 short comments per sprint on the interesting issues — approach notes ("going with a
   partial unique index, see ADR 0015") and scope changes ("rejecting unknown PATCH fields
   moved out, filed #NN").

### Phase 2 — Author self-review
1. When the commit sequence is complete, the Author adds **inline PR comments** on their own
   diff (each playbook lists the required ones): a guided tour of the interesting decisions,
   prefixed `📘 Self-review:`.
2. Author fills the full PR description from the template, including the Learning objectives
   and Reviewer checklist sections, plus screenshots/GIFs listed in the playbook.
3. Mark the PR **Ready for review**.

### Phase 3 — Simulated senior review (the main event)
1. Reviewer does a first pass: a mix of praise comments (call out what's done well and why),
   questions, and the 🎯 planted findings — submitted as **Request changes**.
2. Author replies to every thread: agrees and fixes, or pushes back with reasoning on at
   least one thread per sprint (juniors must see respectful disagreement; sometimes the
   Author's position wins and the thread resolves with no code change).
3. Author pushes **fix commits** (`fix:`/`refactor:` — never squashed or force-pushed;
   the correction history is curriculum).
4. Reviewer verifies fixes, resolves threads, leaves a short summary comment, **Approves**.

### Phase 4 — Merge
1. Merge with a **merge commit** (no squash — see ADR 0003). Merge commit message references
   the milestone and closes the sprint's issues (`Closes #N`).
2. Tag the merge `sprint-NN` (every sprint — each project state must be checkout-able),
   in addition to any semver tag from Phase 5.
3. Delete the branch on GitHub (the commits live on in history).

### Phase 5 — Post-merge wrap-up
1. Update `CHANGELOG.md`; bump version; **tag** if the playbook says so (v0.1.0 after
   sprint 5, minor bumps after, v1.0.0 after sprint 15) and publish a GitHub Release
   with generated notes plus a hand-written "What to study in this release" section.
2. Publish the **sprint snapshot**, in two halves:
   - `docs/state/sprint-NN.md` committed to the repo (versioned — juniors can
     `git diff` two snapshots to watch the architecture evolve): what the system can do now,
     mermaid architecture diagram, metrics table (coverage, endpoints, bundle size, p95 once
     they exist), tech-debt register delta, known limitations.
   - A pinned **"Sprint NN Snapshot" issue** (label `snapshot`; previous one unpinned and
     closed) quoting that doc and adding the study layer: what to read in this sprint's PR
     and in what order, plus 3–5 checkpoint questions whose answers live in the merged PR.
3. **File one bug issue** against the merged work (from sprint 3 on): proper repro steps,
   expected/actual, severity triage, then a debugging-narrative comment thread
   (hypothesis → evidence → root cause) resolved by a small follow-up fix PR — juniors must
   also see surgical fix PRs, not only sprint-sized ones.
4. Close the milestone.
5. Append a short retro entry (3 bullets: went well / was hard / watch next sprint) to
   `docs/RETRO.md`.
6. Confirm `docs/sprints/sprint-NN.md` (learning brief, committed in Phase 1) lists the
   junior **exercises** — these are done by the junior on their own branches after merge.

## Rules that never bend

- History is immutable once pushed: no force-push, no squash, no rebase of shared branches.
- Every push must leave CI green except when a playbook explicitly stages a red build as a lesson.
- Every PR contains all 8 educational artifacts from SPEC.md §2.2.
- The Reviewer never fixes code directly — only the Author commits. (Review suggestions may
  use GitHub suggestion blocks; the Author applies them, so the commit is attributed correctly.)
- **Answer-key hygiene:** snapshot issues, bug issues, and all in-repo artifacts must never
  reference the playbooks or mark anything as planted (🎯). The plants must read as organic
  inside the product repo; the playbooks in the planning repo are the only answer key.
- **Single-account note:** on GitHub all personas post from one account. Every comment is
  prefixed with its persona (`**Author:**`, `**Reviewer (Senior):**`, `**Stakeholder:**`).
  GitHub forbids formally approving your own PR, so the Reviewer's approval is a final
  comment (`✅ Approved — LGTM`) rather than a review state.
