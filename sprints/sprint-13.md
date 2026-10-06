# Sprint 13 Playbook — Security Hardening & RBAC

Follows [WORKFLOW.md](WORKFLOW.md). Branch: `sprint/13-security` · Milestone: `Sprint 13 — Security` · Version at end: `v0.9.0`

Special structure: the Reviewer plays **pentester** this sprint — Phase 3 includes an adversarial pass, and one vulnerability (the attachments IDOR, seeded quietly back in sprint 5's attachment stub) is caught there rather than in Phase 1.

## Phase 0 — Setup
Create issues:
1. `Permission matrix (docs/SECURITY.md) + central policy module` — L2/L5
2. `OWASP Top 10 self-audit with findings table` — L5
3. `Rate limiting (redis sliding window)` — L2
4. `Security headers, CSRF posture, XSS/sanitization audit` — L3
5. `Secrets hygiene: dotenv-safe, gitleaks CI, dependabot` — L4
6. `Password reset + "log out everywhere"` — L2
7. `Admin audit log` — L2
8. `Threat model (STRIDE-lite) for auth + board` — L5

## Phase 1 — Commit sequence
1. `docs: permission matrix — role × action for every resource` — the matrix precedes code (like TESTING.md did); gaps found while writing it are listed honestly.
2. `feat(api): central policy module — can(user, action, resource)` — single choke-point; exhaustive table-driven tests generated *from the matrix doc* so doc and code can't drift. `// LEARN:` on policy centralization vs scattered ifs.
3. `refactor(api): route all endpoint authz through the policy module` — the sprint-3/4/8 ad-hoc checks migrate; diff shows deletions of scattered checks.
4. `feat(web): permission-aware UI` — hidden vs disabled decision per the UX ADR; `// LEARN:` "UI checks are UX; the server is the security boundary."
5. `docs: OWASP top-10 audit findings table` — each row: finding, severity, commit that fixes it (filled in as subsequent commits land). The attachments IDOR is **absent** from this table — the Author missed it; the pentest pass catches it.
6. `fix(api): IDOR sweep — object-level authz on every endpoint` — fixes the table's IDOR rows with exploit-style tests.
7. `feat(api): rate limiting — login and mutation buckets` — redis sliding window; 429 + Retry-After; the sprint-2 exercise's answer revealed and cross-referenced.
8. `feat(api): security headers via helmet + csp with nonce` — each header explained in a `// LEARN:` block; CSP report-only first, then enforced (two-step documented).
9. `fix(api): csrf posture for the refresh cookie flow` — sameSite + custom-header requirement; why this flow needs no token, argued in body.
10. `fix(web): rich-text render-path sanitization audit` — TipTap JSON→DOM path audited; DOMPurify where HTML surfaces; XSS attempt test with a malicious doc.
11. `chore: dotenv-safe schema, gitleaks in ci, dependabot config` — boot fails fast on missing env; one real CVE upgrade walked through in the body.
12. `feat(api+web): password reset via sprint-9 email pipeline` — single-use hashed token, constant-time compare, no user-enumeration in responses (`// LEARN:` on each).
13. `feat(api+web): session revocation — log out everywhere` — refresh-token family revocation UI.
14. `feat(api): admin audit log` — logins, permission changes, deletions; admin-only view.
15. `docs: STRIDE-lite threat model, ADRs 0026-0027, sprint-13 brief, glossary` — glossary: IDOR, CSP, CSRF, enumeration, STRIDE, defense in depth.

## Phase 2 — Author self-review
- On the policy tests generated from the matrix: how doc-drift now fails CI.
- On CSP: how to read a violation report; the report-only rollout pattern.
- On password reset: the four quiet decisions (hashing, single-use, constant-time, no enumeration) and the attack each blocks.

## Phase 3 — Review round (pentest pass)
Reviewer opens with: "Reviewing this one as an attacker. Everything below was attempted against the branch."
- 🎯 **Finding 1 — the seeded IDOR:** "Attachment download takes `/attachments/:id` and checks only that I'm authenticated. IDs are sequential. I fetched another project's attachment — here's the repro. Your commit-6 sweep covered issue endpoints but attachments were added in sprint 5 and forgotten: sweeps need a *checklist of resources*, not a memory of endpoints." → two commits: `test(api): failing exploit test — cross-project attachment access` then `fix(api): object-level authz on attachment download`; the OWASP table gains the row with a note that it was found in review — the meta-lesson (audits miss things; layered review exists for this) written into the brief.
- 🎯 **Finding 2 (commit 7):** "Rate limit keys on IP only — corporate NAT locks out a whole office, and an attacker rotating IPs isn't slowed on a targeted account. Key login limiting on IP *and* on account." → `fix(api): dual-key rate limiting for login` + tests.
- Question (no change): "Why RBAC and not ABAC?" → ADR 0026 cited: matrix fits the domain; ABAC's flexibility unneeded; migration path documented. Resolved.
- Praise: matrix-generated tests; report-only CSP rollout; enumeration-safe reset responses.

## Phase 4 — Merge
Closes issues 1–8.

## Phase 5 — Wrap-up
- Tag `v0.9.0`; retro (theme: "the finding the audit missed").
- Junior exercises: add a custom role and see what the matrix + generated tests force you to decide; run gitleaks against the planted fake secret in history and practice remediation; attempt three attacks from the threat model against staging and write up results.

## As built: PR #119 (verified 2026-10-06)

Checked against `gh pr view 119 -R elirc/gitjira`, its review threads, and tag `sprint-13`. The plan above is kept as written. These are the differences:

- **9 commits, not 15:**
  - matrix and policy module (one commit);
  - authz refactor;
  - helmet plus login rate limiting (one commit);
  - OWASP table plus gitleaks plus dependabot (one commit);
  - two gitleaks-CI follow-ups;
  - the IDOR fix;
  - dual-key limiting;
  - docs.
- **Rate limiting is in-process** (`apps/api/src/middleware/rate-limit.js`, a `Map` of request timestamps), not Redis. Headers come from `helmet()` with its defaults. There is no nonce-based CSP and no report-only rollout.
- **Not built, in this sprint or later:**
  - permission-aware UI;
  - the CSRF commit;
  - rich-text sanitization (there is no rich text, per ADR 0010);
  - password reset;
  - log out everywhere;
  - the admin audit log.

  Fail-fast env validation arrived in Sprint 15 (`feat(api): fail-fast env validation at boot`, Zod), not through dotenv-safe.
- **Pentest framing kept:** the Reviewer's comment opens "Reviewing this one as an attacker". The IDOR was found in review as planned, but it was fixed in a single commit, `fix(api): object-level authz on attachment download (IDOR) — found in…`. Per the Author's reply, the exploit test `apps/api/test/attachment-idor.test.js` was written red first. Finding 2 was fixed by `fix(api): dual-key login rate limiting (IP AND account)`. The RBAC-vs-ABAC question was answered with ADR 0026.
- **Closed only #112** (the stakeholder request). From Sprint 10 on, each PR closes a single issue (usually the stakeholder request) instead of 5–8 child issues. Tagged `v0.9.0`.
