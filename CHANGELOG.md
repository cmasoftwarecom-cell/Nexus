# CHANGELOG — Nexus repository

Actual changes only, with their evidence. This file records what exists on disk and in git; it is not a roadmap. Format follows Keep a Changelog; the project uses Conventional Commits.

---

## [Unreleased] — 2026-12-07

**Status:** two repositories, two states — do not conflate them.

- `cmasoftwarecom-cell/Nexus` `main` @ **`be23773`** ("Add project structure, docs, and gitignore"): the execution package, a root `02-DEVELOPMENT.md` stub, `.gitignore`, and six empty `.gitkeep` directories. Pushed by the owner directly to `main`. **Contains no source code.**
- This workspace (parent repository): 13 modified guide files still uncommitted; `NEXUS-AGENT-EXECUTION/` is a nested git repository, not tracked by the parent.

No CI exists in either repository. Corrections written after the push are local only and not yet in the remote.

### Security remediation pass — 2026-12-07 (inspection only)

No production change, no rotation, no revocation, no deletion, no history rewrite, no stage/commit/push.

#### Added
- `SECURITY-REMEDIATION-PLAN.md` — 11-credential rotation checklist with per-credential verification steps; exposure surface across working tree / local history / source remote / destination; positive controls.
- `SOURCE-CLEANUP-PLAN.md` — A–G classification of all 200 dirty entries (A 72, B 21, C 46, D 4, E 29, G 6), index-only untrack plan, proposed `.gitignore`, five conflicts needing owner decisions.
- `GIT-HISTORY-REVIEW.md` — local `main` (38 commits, contaminated at `d0528ff`), local tag `v2.0.1-rc1` (10 commits, clean), unreachable source remote, clean destination; recovery options O1–O3.
- `UPDATED-PUSH-READINESS-REPORT.md` — supersedes the earlier report; verdict **BLOCKED**, 13 blockers, unexecuted import commands that copy a clean tree rather than history.

#### Changed
- `SECURITY-REVIEW.md` — SEC-01 re-measured and downgraded P0 → P1 (the committed key is a readable dev phrase `aaaaaa_aa_aaaaaaa_aaaa_aaa_32`, not a random secret; DSNs are `127.0.0.1`); SEC-09 evidence confirmed; remediation order updated.
- `AUDIT-REPORT.md` — SEC-01 re-described, SEC-03 retracted, SEC-09/10/11/12 added, remediation-pass note appended.
- `SESSION-STATE.md`, `REPOSITORY-INVENTORY.md` (19 → 23 package files).

#### Evidence
- `git ls-files -ci --exclude-standard` = **288** tracked-but-ignored files (250 `.dart_tool`, 22 android, 10 ios, `.env`, `.env.sms-test`, `Nexus-SuperApp-`).
- `git rev-list --max-parents=0 --all` = 2 roots; `git rev-list --merges --count --all` = 0; 48 commits.
- `git ls-remote origin` → `Repository not found`; `gh api users/Nexus-Platform-ops` → user, `public_repos: 0`.
- Destination recursive tree scan for secret-shaped paths → 0 matches in `db6299b` and `be23773`.
- Destination `.gitignore` contains `*.lock` (would drop `pubspec.lock`) and `desktop.ini` already ignored.
- `git submodule status` → *no submodule mapping found for path 'Nexus-SuperApp-'*.
- 157 content changes (79 binary), 17 stat-only; 148 pre-date this session, 9 are today's Flutter tooling output.

#### Corrected in this pass
- SEC-03 was a measurement error: splitting on the first `=` counted inline `#` comments as secret bytes. With values taken before `#`, every secret in `backend/.env.example` and `.env.production.example` is empty.

### Owner-authorized engineering execution — 2026-12-07 (inspection only)

No rotation, no revocation, no deletion, no migration edit or execution, no database access, no stage/commit/push/PR.

#### Added
- `CHROME-SESSION-REVOCATION-REPORT.md` — the committed Chrome profile contains no `account_info`, no cookie rows, and no saved logins (size/NUL/host-count evidence); SHA-256 of five files preserved; no provider revocation target; profile untouched.
- `NEXUSHUB-REMOTE-INVESTIGATION.md` — push verified by four `update by push` reflog entries ending `44f83ece`; `d0528ff` is an ancestor of the first pushed tip `c7786c8`; repository not anonymously readable; authenticated 404 is ambiguous; **visibility stays UNKNOWN**.
- `MIGRATION-016-REVIEW.md` — plaintext `social.users.email` (+ `identity.social_identities.email`) vs S-02; OTP controls are sound; findings: enumeration oracles, raw driver errors logged, `dev_code` under `OTP_DEBUG`, `phone_verified=true` unconditional, DSR does not erase email; recommends AEAD + HMAC blind index (Option B).
- `GITHUB-WRITE-ACCESS-REQUEST.md` — `push: false` and `pull: true` re-verified; exact Write-access request text; post-grant verification commands; status **not sent, not granted**.
- `NEXT-EXECUTION-READINESS-REPORT.md` — 21 untracked source files still load-bearing; destination `.gitignore` simulation shows 19 dropped paths, of which `pubspec.lock` and `.env.production.example` are unintended; two-line patch verified in a scratch repo.

#### Changed
- `SECURITY-REMEDIATION-PLAN.md` — C-07 corrected from "revoke account sessions" to "no session material found"; owner confirms whether any other profile was in scope.
- `SESSION-STATE.md` — current task, status, and verified facts replaced with this pass.

#### Evidence
- `git reflog show origin/main` → 4 push entries, newest `44f83ec` at 2026-11-08 18:51:12 −0800.
- `git show 44f83ece:backend/internal/api/auth.go | grep -c email` → **0** (email feature never pushed).
- `git ls-tree -r 44f83ece | grep -c chrome-device/` → **180**; blob sizes Cookies 20,480 / Login Data 40,960 / History 204,800.
- `git hash-object .env` (`a9d4c1a…`) vs `git rev-parse 44f83ece:.env` (`cf053d8…`) → different secret-bearing versions.
- `gh api repos/cmasoftwarecom-cell/Nexus --jq .permissions` → `pull:true, push:false`; `branches/main` → `be23773`.
- Chrome files: `Preferences` `account_info` count 0; Cookies 28,672 B with 27,451 NUL and 0 host matches; `Login Data` and `Login Data For Account` byte-identical.
- Destination `.gitignore` simulation: `*.lock` ignores `pubspec.lock`; `!pubspec.lock` un-ignores it at any depth (scratch-repo test).

### Historical exposure and rotation preparation — 2026-12-07 (read-only)

#### Added
- `HISTORICAL-EXPOSURE-AND-ROTATION-PREP.md` — historical blobs at `44f83ece` queried in memory with Node's `node:sqlite` (`deserialize`), no temp files: `cookies=0`, `logins=0`, `insecure_credentials=0`, `password_notes=0`; `Preferences` has no `account_info`, empty `accounts_metadata_dict` and empty `last_list_accounts_binary_data`, 0 email-shaped strings. Historical size/hash table included.
- Rotation runbook for C-01/C-02, C-03/C-04, C-06 with blast radius, restart scope, validation, rollback, and history-retention notes.
- Migration decision matrix (revise 016 in place vs new 017) with SELECT-only state checks; 016 and 001 unchanged.

#### Evidence
- `git cat-file blob 44f83ece:…Cookies | sha256sum` → `e63e5ecb…` (20,480 B); current → `1481d376…` (28,672 B); row count 0 in both.
- `Login Data` historical hash equals current (`869676a0…`), `logins=0`.
- `Preferences` historical `account_info` = 0, `accounts_metadata_dict` keys = 0, email-shaped strings = 0.
- `internal/config/config.go:211-213` → `DEVICE_AUTH_SECRET` falls back to `JWT_SECRET`; rotating JWT alone breaks every stored `auto_code_hash`.
- Masked DSNs → all three use role `postgres` on `127.0.0.1`; production roles per `deploy/init-roles.sh` are `nexus_social`/`nexus_dating`.

### Credential rotation runbook draft — 2026-12-07 (draft only, nothing executed)

#### Added
- `CREDENTIAL-ROTATION-RUNBOOK.md` — owner-facing draft derived from the owner action items in `HISTORICAL-EXPOSURE-AND-ROTATION-PREP.md`. Status **DRAFT FOR OWNER EXECUTION — NOT EXECUTED**. Sections: ground rules, pre-flight, ordering/blast radius (C-06 → C-01 → C-02 → C-03/04), per-credential command sequences with validation and rollback, post-rotation evidence table, related deployment gaps, optional local rotation, stop conditions, value-generation appendix.

#### Findings recorded while drafting (no change made)
- `docker-compose.prod.yml` never passes `DEVICE_AUTH_SECRET` to `api`, so rotating `JWT_SECRET` alone silently resets every device binding (`internal/config/config.go:211-213`). The runbook gates on an explicit A/B/C decision and includes the required compose line.
- Production compose still requires `SMS_*` via `:?` even though `internal/sms` no longer exists; boot fails if the values are dropped.
- `scripts/bootstrap.sh` re-asserts dev role passwords and `postgres`, so it must not be run after a local rotation.
- `scripts/migrate.sh` applies SQL through `psql` without `schema_migrations`, so runner/ledger state for 016 cannot be inferred from it; state checks use `information_schema`/`pg_indexes` instead.

#### Evidence
- `docker-compose.prod.yml` `api.environment` → no `DEVICE_AUTH_SECRET` key; `db` uses `POSTGRES_PASSWORD`, `NEXUS_SOCIAL_PASSWORD`, `NEXUS_DATING_PASSWORD`.
- `internal/config/config.go:211-213` → `DeviceAuthSecret` defaults to `JWTSecret`.
- `deploy/init-roles.sh` → role passwords applied only on first init; env change alone does not rotate Postgres.

### Compose boot blockers fixed — 2026-12-07 (source working tree, uncommitted)

Owner instruction: "fix the compose blocking findings". Applied in the source checkout `C:\Users\KoMaw\Documents\nexus`; not staged, committed, or pushed.

#### Changed
- `docker-compose.prod.yml` (`api.environment`):
  - added `DEVICE_AUTH_SECRET: ${DEVICE_AUTH_SECRET:?…}` with a comment on the JWT fallback and the impact of rotation;
  - removed the four `SMS_*` entries (`internal/sms` is deleted and `internal/config` reads no `SMS_*` variable);
  - added the `EMAIL_PROVIDER` / `EMAIL_API_URL` / `EMAIL_API_KEY` / `EMAIL_FROM` group that `Config.Validate()` requires outside development and that compose previously did not pass.
- `.env.production.example`: `DEVICE_AUTH_SECRET` comment changed from "Optional … empty reuses JWT_SECRET" to "required by the prod compose file; set it to the current JWT_SECRET on an existing deployment". (The file's SMS → EMAIL section replacement pre-dated this pass.)

#### Not changed
- `CRYPTO_PROVIDER` / `ATTESTATION_PROVIDER`: still not passed. Wiring them requires the owner's provider choice and credentials.
- `scripts/bootstrap.sh`, `scripts/migrate.sh`, dev `docker-compose.yml` (its `SMS_*` entries use `:-` and are inert).

#### Evidence
- `git diff -- docker-compose.prod.yml .env.production.example` → only the hunks above; no tabs; every `api.environment` key at 6-space indent.
- Scratch Go test (created, run, deleted) calling `config.FromEnv()` + `Config.Validate()` with exactly the compose environment and placeholder values → `Ok`, remaining errors: `CRYPTO_PROVIDER must be awskms or gcpkms outside development`; `ATTESTATION_PROVIDER must be playintegrity or devicecheck outside development`.
- `docker compose config` **not run** — Docker is not installed on this machine and the runbook forbids rendering production secrets.
- `grep -rn "internal/sms" backend --include=*.go` → no matches; `grep -n SMS_ backend/internal/config/config.go` → no matches.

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

- Commands run: `git status --short`, `git diff --stat`, string sweeps (`staff JWT`, `/admin/graphql`, `UPDATE ledger.balances`, `One message = one UUID`), code-fence parity per edited file, `git ls-remote https://github.com/cmasoftwarecom-cell/Nexus.git`, `git ls-tree -r --name-only be23773`.
- Results: 13 modified guide files + this package locally; string sweeps returned 0 stale occurrences; fences balanced; remote `main` = `be23773` with 20 files and 0 source files.
- Tests: **not run** — no buildable tree (see `AUDIT-REPORT.md` R-01, R-06).
- CI: none exists.
- Rollback: documentation only; no schema, runtime, auth, or money code changed.

---

## [Source recovery] — 2026-12-07

Read-only inspection of the local checkout `C:\Users\KoMaw\Documents\nexus` @ `44f83ece`. No file was hand-edited; Flutter tooling regenerated tracked generated files (`pubspec.lock`, `.dart_tool`, iOS ephemeral) while running the baseline. No branch, commit, or push was made in either repository.

### Added

- `WORKSPACE-INVENTORY.md` — two workspaces, 587 tracked files, 195 dirty entries, 3 nested repositories, tracked build output.
- `SOURCE-VERIFICATION-REPORT.md` — per-component status; backend PARTIAL, mobile PARTIAL, dashboard MISSING, contracts MISSING, migrations PARTIAL, CI UNVERIFIED.
- `SECURITY-REVIEW.md` — 9 findings (SEC-01…SEC-09), values masked; remediation order. SEC-09: a 180-file Chrome profile (`Login Data`, `Network/Cookies`) is committed under `mobile/.dart_tool/chrome-device/`.
- `BASELINE-TEST-REPORT.md` — exact commands, directories, exit codes, pass/fail counts and environment limits.
- `REPOSITORY-INTEGRATION-REPORT.md` — target state, include/exclude matrix, drift table D-1…D-8, access blocker and pre-push checklist.

### Changed

- `PUSH-READINESS-REPORT.md` (new) — pre-push verification of the proposed integration; verdict **BLOCKED** (target is READ-only; no branch/commit; checks 2 and 3 fail).
- `SESSION-STATE.md` — replaced with the source-recovery state (source found locally, baseline measured, integration blocked on write access).
- `AUDIT-REPORT.md` — addendum: R-01/R-03 narrowed, R-04 confirmed, new findings SEC-01…SEC-08 and SRC-01…SRC-04.

### Evidence

- `gofmt -l .` → 74 files; `go vet ./...` → exit 0; `go build ./...` → exit 0; `go test ./... -count=1` → exit 1 (11 ok / 2 fail: Redis absent; `schema_migrations` shape).
- `dart format --output=none --set-exit-if-changed lib test` → exit 1 (12/22); `flutter analyze --fatal-infos` → exit 1 (29 infos, 0 errors); `flutter test` → exit 1 (30 pass / 3 fail).
- Secret scan: pattern grep for AWS/GitHub/Slack/Stripe/private-key/JWT shapes → 0 real hits (3 `sk_live_` matches are code comments).
- Temporary Go probe used to inspect `schema_migrations` columns; probe file deleted.

### Not done

- No commit, no push, no PR: `push: false` on `cmasoftwarecom-cell/Nexus`.
- No history rewrite, no nested `.git` removal, no `.env` deletion.
- `go test -race`, integration tests, release build, and CI were not run.

---

## [691f456] — 2026-12-06

### Added

- Initial import: production guide Parts 00–16, `AGENTS.md`, `README.md`, logo, prototype HTML files (v6–v16), spec and upgrade-plan documents, `docs.zip`.

No tests, no CI at this commit.
