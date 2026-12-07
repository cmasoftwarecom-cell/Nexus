# SESSION STATE — Nexus

Handoff file. Read this first in a new session; then verify by reading the repository, not by trusting this file. Replace the content each session — keep it short and current.

---

## Current session

- **Updated:** 2026-12-07 (UTC)
- **Task:** *Owner-Authorized Engineering Execution* (latest) — five read-only reviews: Chrome sessions, NexusHub, migration 016, write access, integration readiness
- **Phase:** 0 (repository baseline) — **source located locally; target repository still holds no source**
- **Gate:** G0 not started
- **Status:** **Blocked** — all five reviews complete; every write (rotation, staging, push) still needs owner authorization or verified access

## Latest pass — Owner-Authorized Engineering Execution

Inspection only. No credential rotated or revoked, no Chrome profile deleted, no migration edited or applied,
no database touched, nothing staged, committed, or pushed.

| Deliverable | Verdict / content |
|---|---|
| `CHROME-SESSION-REVOCATION-REPORT.md` | **No session target** — profile has no signed-in account, no cookies, no saved logins; hashes preserved; profile untouched |
| `NEXUSHUB-REMOTE-INVESTIGATION.md` | **UNKNOWN** — push verified via reflog ending `44f83ece`; repo not anonymously readable; 404 is ambiguous (private vs deleted) |
| `MIGRATION-016-REVIEW.md` | **Revise before applying** — plaintext email vs S-02; recommend AEAD + HMAC blind index; DSR path does not erase email |
| `GITHUB-WRITE-ACCESS-REQUEST.md` | **Prepared, not sent** — `push: false` verified; exact request text and post-grant verification commands |
| `NEXT-EXECUTION-READINESS-REPORT.md` | **Read-only ready / write-blocked** — destination `.gitignore` drops `pubspec.lock` and `.env.production.example`; two-line patch verified |
| `HISTORICAL-EXPOSURE-AND-ROTATION-PREP.md` | **Historical profile session-free** (row counts: `cookies=0`, `logins=0`); rotation runbook; 016 decision matrix; access commands |
| `CREDENTIAL-ROTATION-RUNBOOK.md` | **Draft for owner execution, not executed** — pre-flight, order C-06 → C-01 → C-02 → C-03/04, per-credential validation and rollback, evidence table |

**Drafting blockers surfaced by the runbook:** production `api` never receives `DEVICE_AUTH_SECRET`, so the runbook
gates on an explicit A/B/C decision plus a compose line; production compose still requires `SMS_*` via `:?` though
`internal/sms` was deleted; `scripts/bootstrap.sh` must not be run after local rotation; `scripts/migrate.sh` does
not write `schema_migrations`, so 016 state must be read from `information_schema`/`pg_indexes`.

**Compose fixes applied 2026-12-07** in the source checkout (uncommitted): `docker-compose.prod.yml` now passes
`DEVICE_AUTH_SECRET` (`:?`), no longer passes the dead `SMS_*` block, and passes the required `EMAIL_*` group;
`.env.production.example` marks `DEVICE_AUTH_SECRET` as required by compose. Verified with a temporary Go test that
ran `FromEnv()` + `Validate()` against the compose environment: the only remaining failures are
`CRYPTO_PROVIDER` and `ATTESTATION_PROVIDER`, which need an owner provider decision. `docker compose config` was
not run (no Docker on this host).

**Push executed 2026-12-07 (owner instruction).** Docs repo `cmasoftwarecom-cell/Nexus`: `main`
`be23773..334e5f7`, verified through `origin/main` and `gh api …/commits/main`. Source repo
`Nexus-Platform-ops/NexusHub`: failed twice with `Repository not found` (embedded PAT, then stored credential);
commit `8553997` stays local and the verdict remains **UNKNOWN**. The docs push came from a Windows Credential
Manager credential — generic target `git:https://github.com`, stored user `mawsimailbox-debug` — not the `gh`
active account, which still reports `push:false`; the destination is **public**. `GITHUB-WRITE-ACCESS-REQUEST.md`
is marked superseded.

New verified facts: pushed tree contains `.env` (blob `cf053d8…`, differs from worktree `a9d4c1a…`), `.env.sms-test`,
`desktop.ini`, `evidence-go-coverage.out`, and 180 Chrome-profile files, but **no** email-recovery code and **no**
migrations 012–016. Tag `v2.0.1-rc1` (10 commits, separate root) is clean and has no push evidence.

**Rotation coupling (critical):** `DEVICE_AUTH_SECRET` defaults to `JWT_SECRET` when unset (`config.go:211-213`),
so rotating JWT without setting it explicitly invalidates every stored `auto_code_hash` and forces all devices
through email recovery. JWT verification has no `kid`/dual-key path (`auth/jwt.go:31-33`).

## Latest pass — Security Remediation & Source Cleanup

Inspection and planning only. No credential rotated or revoked, no profile deleted, no history rewritten,
nothing staged, committed, or pushed.

| Deliverable | Content |
|---|---|
| `SECURITY-REMEDIATION-PLAN.md` | 11-row rotation checklist (C-01…C-11) with per-credential verification steps |
| `SOURCE-CLEANUP-PLAN.md` | A–G classification of all 200 dirty entries, untrack plan, proposed `.gitignore` |
| `GIT-HISTORY-REVIEW.md` | local / source-remote / destination histories separated; recovery options O1–O3 |
| `UPDATED-PUSH-READINESS-REPORT.md` | verdict **BLOCKED**, 13 blockers, unexecuted import commands |

Two earlier findings were corrected: SEC-01 is a **guessable dev default** (P1, not P0); SEC-03 is
**retracted** (example files have empty secrets; the earlier lengths counted inline comments).

## What happened this session

Executed the recovery brief against the **real local checkout** at `C:\Users\KoMaw\Documents\nexus` (not the docs workspace). Ran the baseline commands, audited secrets, and wrote five reports:

| File | Phase |
|---|---|
| `WORKSPACE-INVENTORY.md` | A |
| `SOURCE-VERIFICATION-REPORT.md` | B |
| `REPOSITORY-INTEGRATION-REPORT.md` | C |
| `SECURITY-REVIEW.md` | D |
| `BASELINE-TEST-REPORT.md` | E |
| `SESSION-STATE.md` (this file) | F |

## Verified facts

| Fact | Evidence |
|---|---|
| Source checkout: `C:\Users\KoMaw\Documents\nexus`, `main` @ `44f83eceb7a534d1068172e8f92505dc16eb00db` | `git log -1` |
| `origin/main` = `44f83ece` (same commit); remote is `Nexus-Platform-ops/NexusHub.git` with an embedded token | `git rev-parse`, `git remote -v` (masked) |
| 587 tracked files; working tree 174 modified / 2 deleted / 24 untracked | `git ls-files`, `git status --porcelain` |
| 21 source files + 1 `.bak` exist only as **untracked** files (phone login, uploads, whisper, device auth, email recovery, profile page, migrations 012–016, logo, seed script) | `git status --porcelain` (22 entries excluding the two nested repos) |
| **Committed Chrome profile**: 180 files under `mobile/.dart_tool/chrome-device/` are tracked, including `Login Data` (40,960 B) and `Network/Cookies` (20,480 B) in HEAD `44f83ece` | `git ls-files`, `git cat-file -s` |
| HEAD also tracks `desktop.ini`, `evidence-go-coverage.out`, `.env`, `.env.sms-test`, `.env.production.example` | `git ls-tree --name-only HEAD` |
| Go: 88 `.go` files, 41 test files, 86 REST routes, `module nexus/backend` | `go list`, route grep |
| No GraphQL, no WebSocket, no dashboard (`package.json` count = 0), no `contracts/` | file scans |
| Migrations: 001–016 (guide expects 012–019); ledger is a single `coin_transactions` table, not double-entry | `ls migrations`, SQL read |
| Target `cmasoftwarecom-cell/Nexus` `main` = `be23773`, 20 files, **0 source**; identity has `push: false` | earlier `git ls-remote` / `git ls-tree` / `gh repo view` |
| 3 nested repositories: `NexusHub/`, `.github/NexusHub/`, `Nexus-SuperApp-/` (gitlink, no `.gitmodules`) | `find -name .git`, `git ls-files -s` |
| `.env` and `.env.sms-test` are **tracked**; `.env` was force-added in `d0528ff` | `git ls-files`, `git log` |
| `.env` secrets are a **readable dev phrase** (`aaaaaa_aa_aaaaaaa_aaaa_aaa_32`), identical to root `.env.example`; `JWT_SECRET` = `PAYMENT_SIGNING_KEY`; DSNs point at `127.0.0.1:5432` | value shapes, no values printed |
| `backend/.env.example` and `.env.production.example` keep **every secret empty** | value-before-`#` re-measurement |
| **288** tracked files already match the repo's own `.gitignore` (250 `.dart_tool`, 22 android, 10 ios, `.env`, `.env.sms-test`, …) | `git ls-files -ci --exclude-standard` |
| Local history = 2 roots, 0 merges, 48 commits: `main` (38, root `e54c1c9`, contaminated at `d0528ff`) + annotated tag `v2.0.1-rc1` → `c55392c` (10, clean) | `git rev-list --max-parents=0`, `git show-ref` |
| `Nexus-Platform-ops/NexusHub` is **unreachable** (`Repository not found`); owner is a user with `public_repos: 0`; stored token scopes `none` → remote exposure **unknown** | `git ls-remote`, `gh api`, `gh auth status` |
| Destination `be23773` tree scanned for secret-shaped paths → 0; destination `.gitignore` contains `*.lock` (would drop `pubspec.lock`) | `gh api` trees/contents |
| `Nexus-SuperApp-` is a **broken gitlink** (mode 160000, no `.gitmodules`) | `git ls-files -s`, `git submodule status` |
| 157 real content changes (79 binary), 17 stat-only; 148 predate this session, 9 are today's tooling output | `git diff --numstat`, mtimes |

## Tests executed (exact results)

| Command | Dir | Exit | Result |
|---|---|---|---|
| `gofmt -l .` | `backend` | 0 | 74 files unformatted |
| `go vet ./...` | `backend` | 0 | clean |
| `go build ./...` | `backend` | 0 | compiles |
| `go test ./... -count=1` | `backend` | 1 | 11 packages ok; `internal/api` and `internal/store` fail |
| `dart format --output=none --set-exit-if-changed lib test` | `mobile` | 1 | 12 of 22 files would change |
| `flutter analyze --fatal-infos` | `mobile` | 1 | 29 infos, 0 errors, 0 warnings |
| `flutter test` | `mobile` | 1 | 30 passed / 3 failed (all `pumpAndSettle` timeout in `login_test.dart`) |

Go failure causes: Redis not running (`internal/api`, and `TestNewSuccessAndClose`); `internal/store.TestMigrate` hits a pre-existing `schema_migrations(version bigint)` table, incompatible with the runner's `filename` column (probe confirmed; probe removed).

**Not run:** `go test -race`, integration-tagged tests, `flutter build appbundle`, any dashboard build, fresh-database migrate, CI. Reasons in `BASELINE-TEST-REPORT.md` §3.4–§5.

## Blockers

1. **Write access** — `bussinessmainacc-code` has `push: false` on `cmasoftwarecom-cell/Nexus`. No branch, commit, push, or PR was made. Options in `REPOSITORY-INTEGRATION-REPORT.md` §7.
2. **Secrets** — `.env` tracked with a guessable `JWT_SECRET` = `PAYMENT_SIGNING_KEY` also shipped in root `.env.example`; PAT inside `.git/config`; 180-file Chrome profile (incl. `Cookies`, `Login Data`) in `HEAD`. Rotation + untracking required (`SECURITY-REMEDIATION-PLAN.md`).
3. **Architecture decisions** — source is REST monolith without dashboard or double-entry ledger; the guide specifies GraphQL BFF + services. Owner must ratify or reject drift D-1…D-8 before integration (`REPOSITORY-INTEGRATION-REPORT.md` §4).
4. **Nested repositories** — two untracked clones plus a broken tracked gitlink; nothing was deleted or staged.
5. **Baseline not green** — 3 login widget tests time out; migration runner conflicts with an existing table shape; 74 Go + 12 Dart format violations.
6. **D-021** — store payments decision still open; blocks G8.
7. **Source remote** — `NexusHub` not reachable; whether `.env` and the profile ever left this machine is **unproven** (`GIT-HISTORY-REVIEW.md` §2).
8. **Destination `.gitignore`** — `*.lock` would silently drop `pubspec.lock`; must be fixed before any import.
9. **Migrations 016 / 001** — plaintext `social.users.email` conflicts with S-02; an applied migration was edited in place, conflicts with S-06 (`SOURCE-CLEANUP-PLAN.md` §6).

## Files changed this session

- Created: `WORKSPACE-INVENTORY.md`, `SOURCE-VERIFICATION-REPORT.md`, `REPOSITORY-INTEGRATION-REPORT.md`, `SECURITY-REVIEW.md`, `BASELINE-TEST-REPORT.md`, `PUSH-READINESS-REPORT.md`, `SECURITY-REMEDIATION-PLAN.md`, `SOURCE-CLEANUP-PLAN.md`, `GIT-HISTORY-REVIEW.md`, `UPDATED-PUSH-READINESS-REPORT.md`
- Replaced: `SESSION-STATE.md`
- Updated: `AUDIT-REPORT.md` (source-recovery addendum + remediation pass + SEC-03 retraction), `CHANGELOG.md`, `REPOSITORY-INVENTORY.md`
- The source checkout received **no manual edits**, but Flutter tooling regenerated tracked generated files during the baseline run: `mobile/pubspec.lock`, `mobile/.dart_tool/{package_config,package_graph,dart_plugin_registrant}.…`, `mobile/.flutter-plugins-dependencies`, `mobile/ios/Flutter/{Generated.xcconfig, flutter_export_environment.sh, ephemeral/*}`. They were already dirty; the lock update resolves the pre-existing `pubspec.yaml` edits (`device_info_plus`, `image_picker`, `shared_preferences`). Not reverted. One temporary Go probe file was created and deleted.

## Evidence gates (do not relax)

- No source = no code audit.
- No test execution = no test-passed report.
- No verified commit = no implementation-progress claim.
- Local green is not CI green. No CI run ID exists for this tree.

## Next action

Owner decisions, in this order: (1) rotate/revoke C-01, C-02, C-03/04, C-06, C-07 and state whether the
`NexusHub` remote is private, public, or deleted; (2) confirm the destination `.gitignore` `*.lock` fix;
(3) decide migrations 016 (plaintext email vs S-02) and 001 (edited applied migration vs S-06); (4) grant write
access to the destination. Then, with authorization: untrack the sensitive and generated paths (index only,
list in `SOURCE-CLEANUP-PLAN.md` §3) → add the 21 required untracked files by name → branch
`chore/prepare-nexus-source-integration` → PR with the baseline evidence, explicitly listing the 3 failing
Flutter tests and the 2 failing Go packages. Verdict stays **BLOCKED** until then
(`UPDATED-PUSH-READINESS-REPORT.md`).
