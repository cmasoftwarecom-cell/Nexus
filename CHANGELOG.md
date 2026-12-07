# CHANGELOG — Nexus repository

Actual changes only, with their evidence. This file records what exists on disk and in git; it is not a roadmap. Format follows Keep a Changelog; the project uses Conventional Commits.

---

## [Unreleased] — 2026-12-07

**Status:** working tree only. **Not committed. Not pushed. No CI run.** Commit SHAs and CI run IDs are added when those operations actually happen.

### Added

- `NEXUS-AGENT-EXECUTION/` — the execution package: `MASTER-INSTRUCTIONS.md`, `PROJECT-CONTEXT.md`, `AUDIT-RULES.md`, `EXECUTION-PLAN.md`, `TOKEN-CONTROL.md`, `GITHUB-PR-RULES.md`, `ACCEPTANCE-CRITERIA.md`, `SESSION-STATE.md`, `AUDIT-REPORT.md`, `CHANGELOG.md`, `REPOSITORY-INVENTORY.md`. Purpose: separate persistent project context from per-phase execution rules so the agent does not rebuild context each session.
  - Tests: none applicable (documentation). Verified by file presence and internal cross-reference check.
  - Correction applied: the source brief named a React/Vite dashboard; the package specifies Flutter Web per D-022.

### Changed

- `NEXUS-AGENT-EXECUTION/MASTER-INSTRUCTIONS.md` — added §2.1 evidence gates: no source = no code audit; no test execution = no test-passed report; no verified commit = no implementation-progress claim.
- `NEXUS-AGENT-EXECUTION/AUDIT-REPORT.md`, `SESSION-STATE.md` — recorded the `cmasoftwarecom-cell/Nexus` access probe (public, empty, `push: false`) as part of R-01.
- `README.md` — replaced the one-line stub with a project summary, source precedence, the agent package entry point, and the current blocked state.
- `AGENTS.md` — S-01 restated to scope the `ledger.balances` aggregate write to the ledger module's posting path; "Last updated" set to 2026-12-06. Owner-approved narrowing (Option A).
- `docs/production-guide/00-INDEX.md` — doc set 1.1 → 1.2; D-022 row added; superseded React/Vite row marked; Node row limited to repository tooling; non-negotiable #3 restated with the posting-path scope; §7.4 chat idempotency rule.
- `docs/production-guide/01-PRODUCT-ARCHITECTURE.md` — §6.3 business post: no direct balance write, `COMMIT` before the BFF response; §6.4 chat: single transaction, `→ COMMIT`, one outbox path, one merged explanation paragraph; §6.5 dashboard: `nexus_admin` cookie + CSRF + Origin, roles `owner|admin|ops`, single role check / transaction / `COMMIT`, publisher after commit; trust boundary 5; NFR-05 aligned to ≥ 99.8% at release (halt floor 99.5%).
- `docs/production-guide/02-DEVELOPMENT.md` — dashboard tree, commands, codegen, and preflight now use Flutter Web.
- `docs/production-guide/03-DATABASE.md` — §12.4 retitled "ledger module posting path"; the `UPDATE ledger.balances` line annotated as posting-path-only. SQL itself unchanged.
- `docs/production-guide/04-BACKEND.md` — comment on the business-post balance write identifying it as ledger posting-path code.
- `docs/production-guide/05-API-CONTRACT.md` — `Idempotency-Key` MUST equal `clientMsgId` for `sendMessage` and `sendDatingMessage`.
- `docs/production-guide/07-SUPER-DASHBOARD.md` — stack, topology, deployment, and testing converted to Flutter Web; `/graphql` admin endpoint consistency; rules now state other services call `ops.adjust_points` and never write `ledger.balances`.
- `docs/production-guide/08-SECURITY-PRIVACY.md` — dependency-scan row uses `flutter pub outdated`; `npm audit` limited to repository tooling.
- `docs/production-guide/09-INFRASTRUCTURE-CICD.md` — `ci.yml` dashboard job builds Flutter Web with `--base-href=/admin/` and runs Chrome integration tests; nightly schedule added; host layout notes `/opt/nexus/admin`.
- `docs/production-guide/10-OPERATIONS-RUNBOOKS.md` — dependency-scan wording; RB-11 balance rebuild labelled a ledger-owner repair path.
- `docs/production-guide/11-MONETIZATION-LEDGER.md` — absolute "never update" replaced with the scoped S-01 rule; RB-11 reference retained.
- `docs/production-guide/13-QA-RELEASE-GATES.md` — unit, dashboard E2E, dependency, and evidence rows use Flutter Web commands.

### Removed

- Superseded React/Vite/npm/Playwright expectations for `apps/dashboard` across Parts 00, 02, 07, 08, 09, 10, 13 (retained only as explicit "superseded by D-022" statements).

### Evidence

- Commands run: `git status --short`, `git diff --stat`, string sweeps (`staff JWT`, `/admin/graphql`, `UPDATE ledger.balances`, `One message = one UUID`), code-fence parity per edited file.
- Results: 13 modified files + this package; string sweeps returned 0 stale occurrences; fences balanced.
- Tests: **not run** — no buildable tree (see `AUDIT-REPORT.md` R-01, R-02).
- CI: none exists.
- Rollback: revert this branch; documentation only, no schema, runtime, auth, or money code changed.

---

## [691f456] — 2026-12-06

### Added

- Initial import: production guide Parts 00–16, `AGENTS.md`, `README.md`, logo, prototype HTML files (v6–v16), spec and upgrade-plan documents, `docs.zip`.

No tests, no CI at this commit.
