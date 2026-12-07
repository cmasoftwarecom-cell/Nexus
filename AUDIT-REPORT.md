# AUDIT REPORT — Nexus

Living document. Findings are appended and their status updated; resolved findings keep their evidence. Repository is the source of truth.

**Audit date:** 2026-12-07 · **Commit:** `691f456` · **Branch:** `main` · **Scope:** repository baseline (Phase 0), document consistency

---

## Summary

The authorized repository contains **documentation, prototypes, and a logo only**. There is no backend, mobile app, dashboard, GraphQL contract, migration set, deploy configuration, or CI workflow. Phase 0 cannot produce a code baseline, and G0 cannot start. Everything below that is not marked resolved is a consequence of that single condition or of an open owner decision.

| ID | Severity | Finding | Status |
|---|---|---|---|
| R-01 | P0 (blocking) | No product source in the repository | Open — blocked |
| R-02 | P0 (blocking) | No CI workflows; no run ID can ever be cited | Open — blocked |
| R-03 | P1 | No migrations; schema exists only in Part 03 | Open — blocked |
| R-04 | P1 | No GraphQL contract; SDL exists only in Part 05 | Open — blocked |
| R-05 | P2 | No `scripts/preflight.sh`, `scripts/check-generated.sh`, `deploy/` | Open — blocked |
| D-01 | P0 | Guide described the dashboard as React/Vite/npm/Playwright (contradicts D-022) | Resolved in working tree |
| D-02 | P1 | Business-post flow showed a direct `UPDATE ledger.balances`, contradicting S-01 as written | Resolved in working tree (S-01 narrowed, owner-approved) |
| D-03 | P1 | Chat flow carried two identifiers for one message (`clientMsgId` vs `Idempotency-Key`) | Resolved in working tree |
| D-04 | P1 | Dashboard auth described as "staff JWT" in one part, session cookie in another | Resolved in working tree |
| D-05 | P2 | Reported flow diagrams contained duplicated steps | Resolved in working tree |
| D-06 | P2 | `00-INDEX.md` §3.1 "Verified facts" cites no commit or CI evidence | Open — needs source |
| D-07 | P2 | Usability test sheet defines T1–T7 only; review expects T1–T45 | Open — needs scope decision |
| A-01 | P0 | D-021 store payments policy unresolved | Open — owner decision |

---

## R-01 — No product source (P0, blocking)

**Evidence:** tree walk and `git ls-files` of `main` @ `691f456` (47 tracked files). Absent: `backend/`, `apps/mobile/`, `apps/dashboard/`, `contracts/`, `deploy/`, `scripts/`, `.github/`, `go.work`, any `pubspec.yaml`, any `*.sql`. Present: 17 guide files, `AGENTS.md`, `README.md`, `.gitignore`, `logo.png`, 22 prototype HTML files, 5 spec/plan/notes files. `docs.zip` is on disk but ignored and untracked.

**Impact:** no build, test, lint, migrate, or runtime verification is possible. Any "baseline green" statement about this repository is false. Phase 1–8 cannot start.

**Verification when unblocked:** `ls backend apps contracts deploy scripts .github` exits 0 and `cd backend && go build ./...` runs.

**Needed:** owner pushes the monorepo, provides a local checkout path, or provides an alternate repository URL containing the source.

**Access attempt 2026-12-07:** `cmasoftwarecom-cell/Nexus` is public and **empty** — `git ls-remote` returns 0 refs (a control probe against a nonexistent repo returned `Repository not found`, exit 128), `gh api` reports `size: 0`, `default_branch: main`. The authenticated identity `bussinessmainacc-code` has `pull: true`, **`push: false`**. Empty repository + read-only access means it can resolve neither R-01 nor the docs target. Required next input: a pushed branch and commit SHA, or collaborator write access.

---

## R-02 — No CI (P0, blocking)

**Evidence:** `.github/workflows/` absent. `AGENTS.md` §9/§12 and `13-QA-RELEASE-GATES.md` assume a CI that produces a run ID per SHA.

**Impact:** Definition of Done cannot be satisfied; no PR can carry valid CI evidence.

**Needed:** add `ci.yml` exactly as specified in `09-INFRASTRUCTURE-CICD.md` §8.2, with backend, mobile, dashboard (Flutter Web), fresh-migrate, and secret-scan jobs. Do not claim a run until one exists.

---

## R-03 — No migrations (P1)

**Evidence:** `backend/migrations/` absent. `03-DATABASE.md` defines DDL `012`–`019` and `identity.schema_version`; none of it is executable today.

**Impact:** fresh-database gate and schema-invariant tests cannot run; the ledger triggers and RLS policies are unverified.

**Needed:** implement migrations from the DDL in Part 03 during Phase 1, with fresh-migrate evidence.

---

## R-04 — No GraphQL contract (P1)

**Evidence:** `contracts/` absent; `05-API-CONTRACT.md` holds the SDL in prose. gqlgen bindings do not exist.

**Impact:** client codegen, persisted-operation validation, and schema-diff checks are impossible; chat idempotency rules are documented but unenforced.

**Needed:** extract SDL into `contracts/`, generate Go and Dart artifacts, commit generated output, verify with `scripts/check-generated.sh`.

---

## R-05 — Missing repository tooling (P2)

**Evidence:** `scripts/preflight.sh`, `scripts/check-generated.sh`, `deploy/docker-compose.dev.yml` referenced by `AGENTS.md` §6 and absent from the tree.

**Impact:** documented local-verification commands fail on path absence.

**Needed:** add the scripts in Phase 1 or correct the documentation to match reality.

---

## D-01 — Dashboard stack drift (P0, resolved in working tree)

**Evidence:** prior text in `07-SUPER-DASHBOARD.md` §2 and `02-DEVELOPMENT.md` specified React + TypeScript + Vite and `npm`/Playwright commands; `AGENTS.md` §0 and `00-INDEX.md` D-022 require Flutter Web.

**Resolution:** Part 07 stack, topology, deployment (static `build/web` behind Nginx at `/admin/`), and testing now describe Flutter Web; Part 02 tree and commands updated; Part 09 CI dashboard job builds `build/web`; Parts 08/10/13 dependency-scan and test rows updated. `npm` remains only as repository tooling and as an explicit superseded reference in D-022.

**Status:** fixed on disk; **not committed, not pushed, no CI** — so not closed by the Definition of Done.

---

## D-02 — Balance write vs S-01 (P1, resolved in working tree)

**Evidence:** `03-DATABASE.md` §12.4, `04-BACKEND.md` business-post handler, and `07-SUPER-DASHBOARD.md` `ops.adjust_points` all insert postings **and** update `ledger.balances` in the same transaction. `AGENTS.md` S-01 and `11-MONETIZATION-LEDGER.md` previously forbade any direct `UPDATE`, and no projection trigger exists in the documented schema.

**Owner decision (2026-12-06): Option A.** Keep the ledger-owned aggregate update; narrow the rule instead of changing the schema.

**Resolution:** S-01 now reads exactly: wallet balance changes must result from balanced double-entry postings in the same transaction; only the ledger module's posting path may update `ledger.balances` as its transactionally maintained aggregate; application and domain services must not write it; the posting path enforces idempotency, non-negative balances, and debits = credits. Aligned in `AGENTS.md`, `00-INDEX.md` §6.3, `01` §6.3, `03` §12.4, `04`, `07` §8 rules, `10` RB-11, `11`. No `UPDATE` removed; each is now annotated as posting-path-only. Doc set version 1.2.

**Status:** fixed on disk; not committed.

---

## D-03 — Chat identifier duplication (P1, resolved)

**Evidence:** `sendMessage` carried `clientMsgId` while the idempotency policy named `Idempotency-Key` with no relationship between them.

**Resolution:** `01` §6.4 and `05` §6 now state the header MUST carry the same UUID as `clientMsgId` — one message, one UUID; `(chat_id, client_msg_id)` remains the unique dedup key; message and outbox insert in one transaction, then `COMMIT`, publisher after commit.

**Status:** fixed on disk; not committed.

---

## D-04 — Dashboard auth inconsistency (P1, resolved)

**Evidence:** `01` §6.5 and the trust-boundary list said "staff JWT"; `07` §4 specifies an opaque `nexus_admin` cookie with TOTP, CSRF, and Origin checks.

**Resolution:** `01` now uses the cookie flow with roles `owner|admin|ops`, `X-CSRF-Token`, `Origin`, and commit ordering.

**Status:** fixed on disk; not committed.

---

## D-05 — Duplicated flow steps (P2, resolved)

**Evidence:** reviewer found repeated outbox lines, a paragraph duplicated by bullets, and repeated role-check/transaction steps in `01` §6.4–§6.5.

**Resolution:** single outbox path, one merged explanation paragraph, one role check / one transaction / one `COMMIT` per flow.

**Status:** fixed on disk; not committed.

---

## D-06 — Uncited "verified facts" (P2, open)

**Evidence:** `00-INDEX.md` §3.1 asserts stack facts without commit or CI links.

**Blocked by:** R-01/R-02. Cannot be satisfied until source and CI exist. Do not fill it with document citations.

---

## D-07 — Test ID coverage (P2, open)

**Evidence:** `NEXUS-v1-USABILITY-TEST.md` defines capture rows T1–T7 with empty result columns; the external review asks for T1–T45.

**Impact:** test traceability claim is unverifiable.

**Needed:** either extend the sheet to the reviewed ID range with owners and instructions, or obtain a decision that the review's numbering was illustrative. Do not fabricate results for IDs that have no test.

---

## A-01 — Store payments (P0, owner decision)

**Evidence:** `AGENTS.md` §14 D-021; `14-APP-STORE-LAUNCH.md`.

**Impact:** no purchase UI, no store submission. Ledger, vouchers, boosts, and business posts are not blocked.

**Needed:** owner selects store billing (adapter + server verification + idempotent credit) or out-of-app sale (counsel approval, no CTAs in store builds).

---

## Unresolved issues carried forward

1. Source access (R-01) — the single blocker for all engineering phases.
2. CI (R-02) — required for any Definition-of-Done claim.
3. D-021 (A-01) — required before G8.
4. D-06/D-07 — documentation traceability, resolvable without source but not by guessing.
