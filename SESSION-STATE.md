# SESSION STATE — Nexus

Handoff file. Read this first in a new session; then verify by reading the repository, not by trusting this file. Replace the content each session — keep it short and current.

---

## Current session

- **Updated:** 2026-12-07
- **Phase:** 0 — repository baseline
- **Status:** **Blocked** (no product source in the authorized repository)
- **Gate:** G0 not started

## Task in progress

Document-level consistency work only: the production guide set was reconciled to D-022 (Flutter Web dashboard), the dashboard auth flow, chat idempotency, and the narrowed S-01 rule. The execution package (`NEXUS-AGENT-EXECUTION/`) was created. No application code exists to audit or change.

## Verified facts this session

| Fact | Evidence |
|---|---|
| Branch `main` @ `691f456` | `git log -1` |
| Remote `NexusAppBuilder/Nexus-Platform-9a304783` (SSH) | `git remote -v` |
| Repository holds 47 tracked files: guide 00–16, AGENTS.md, README, `.gitignore`, logo, 22 prototypes, 5 spec/plan/notes files (`docs.zip` is ignored and untracked) | `git ls-files` |
| No `backend/`, `apps/mobile/`, `apps/dashboard/`, `contracts/`, `deploy/`, `scripts/`, `.github/` | tree walk |
| No Go module, no `pubspec.yaml`, no migrations, no CI workflow | tree walk |
| No Nexus source found under any of the four accessible GitHub accounts | `gh repo list`, `git ls-remote` probes (2026-12-07) |
| Production host `149.28.136.202` unreachable when probed | SSH probe timeout |

## Files inspected (this session)

- `AGENTS.md`
- `docs/production-guide/00-INDEX.md`
- `docs/production-guide/01-PRODUCT-ARCHITECTURE.md` (§5–§7)
- `docs/production-guide/03-DATABASE.md` (§11–§12, ledger functions)
- `docs/production-guide/04-BACKEND.md` (§business post, §ledger)
- `docs/production-guide/05-API-CONTRACT.md` (§6 idempotency)
- `docs/production-guide/07-SUPER-DASHBOARD.md` (§2–§12)
- `docs/production-guide/09-INFRASTRUCTURE-CICD.md` (ci.yml)
- `docs/production-guide/10-OPERATIONS-RUNBOOKS.md` (RB-11)
- `docs/production-guide/11-MONETIZATION-LEDGER.md`
- `docs/production-guide/13-QA-RELEASE-GATES.md`
- `NEXUS-v1-USABILITY-TEST.md`

## Files changed (working tree, uncommitted)

| Path | Purpose |
|---|---|
| `README.md` | project summary and agent package entry point |
| `AGENTS.md` | S-01 narrowed to the ledger posting path; header date |
| `docs/production-guide/00-INDEX.md` | D-022 row, Node tooling row, S-01 restatement, doc version 1.2 |
| `docs/production-guide/01-PRODUCT-ARCHITECTURE.md` | §6.3–§6.5 flows, trust boundary 5, NFR-05 |
| `docs/production-guide/02-DEVELOPMENT.md` | dashboard tree, commands, codegen |
| `docs/production-guide/03-DATABASE.md` | §12.4 retitled to ledger posting path |
| `docs/production-guide/04-BACKEND.md` | balance-write scope comment |
| `docs/production-guide/05-API-CONTRACT.md` | `Idempotency-Key` = `clientMsgId` rule |
| `docs/production-guide/07-SUPER-DASHBOARD.md` | Flutter Web stack, deployment, testing, balance rule |
| `docs/production-guide/08-SECURITY-PRIVACY.md` | dependency scan commands |
| `docs/production-guide/09-INFRASTRUCTURE-CICD.md` | dashboard CI job, nightly trigger |
| `docs/production-guide/10-OPERATIONS-RUNBOOKS.md` | RB-11 repair-path scope |
| `docs/production-guide/11-MONETIZATION-LEDGER.md` | scoped balance rule |
| `docs/production-guide/13-QA-RELEASE-GATES.md` | Flutter Web test rows |
| `NEXUS-AGENT-EXECUTION/*` | this package (11 files) |

## Tests executed

None. `not run` — there is no buildable tree: no Go module, no Flutter project, no migrations, no CI. Running any documented command now would fail on path absence, and recording that as a baseline result would be noise, not evidence.

## Known failures / blockers

1. **No product source** — Phase 0–8 cannot start. Needs the owner to push the monorepo, point at a local checkout, or provide a repository URL that contains the source.
2. **Repository access** — `cmasoftwarecom-cell/Nexus` is public but empty (0 refs, `size: 0`); identity `bussinessmainacc-code` has `pull: true`, `push: false`. No commit SHA exists to audit. Required: a pushed branch + SHA, or collaborator write access.
3. **No CI** — `.github/workflows/` is absent; no run ID can be cited for any change in this repository.
4. **D-021 open** — store payments decision blocks purchase UI and any store submission (G8).

## Evidence gates (do not relax)

- No source = no code audit.
- No test execution = no test-passed report.
- No verified commit = no implementation-progress claim.

## Next action

Obtain the source tree, then run Phase 0: inventory → baseline commands → `AUDIT-REPORT.md` findings. Until the source arrives, do not scaffold a stub backend and do not claim a baseline.
