# PROJECT CONTEXT — Nexus

Persistent context for the execution agent. Read once per session, then read only what the active task needs (see `TOKEN-CONTROL.md`). Repository source outranks this file; when they diverge, report the drift.

**Context verified:** 2026-12-07 against commit `691f456` on branch `main`.

---

## 1. Current repository state (verified)

| Item | Verified state | Evidence |
|---|---|---|
| Branch / HEAD | `main` @ `691f456927cfcf053e17352fbf242494a878f455` "chore: initial import of Nexus docs, production guide, and prototypes" | `git log -1` |
| Remote | `NexusAppBuilder/Nexus-Platform-9a304783` over SSH | `git remote -v` |
| Tracked content | 47 files: guide parts 00–16, `AGENTS.md`, `README.md`, `.gitignore`, logo, 22 prototype HTML files, 5 spec/plan/notes files | `git ls-files` |
| Untracked local file | `docs.zip` — ignored by `.gitignore:31` (`*.zip`), not part of the repository | `git check-ignore -v docs.zip` |
| `backend/` | **Absent** — no `go.work`, no `go.mod`, no `cmd/`, no `internal/`, no `migrations/` | directory listing |
| `apps/mobile/` | **Absent** — no `pubspec.yaml`, no `android/` | directory listing |
| `apps/dashboard/` | **Absent** — no `pubspec.yaml` | directory listing |
| `contracts/` | **Absent** — no GraphQL SDL, no persisted operations | directory listing |
| `deploy/`, `scripts/` | **Absent** | directory listing |
| `.github/workflows/` | **Absent** — no CI has ever run for this repository | directory listing |
| Toolchain on the owner's workstation | Go 1.27.4, Flutter 3.50.1 (stable), Node 24.22.1, git 2.55.0; **no** Docker, `psql`, Python, or `make` on PATH | local probe |

Consequence: **G0 is blocked.** There is nothing to build, test, migrate, or lint. Any report claiming a green baseline from this tree is false.

The production server referenced by the guide (`149.28.136.202`) was unreachable when probed; no source has been recovered from it.

---

## 2. Intended architecture

```text
Flutter Android ──HTTPS/WS──▶ BFF :8080 ──▶ social :8081 / dating :8082 (loopback)
                                  ├──▶ PostgreSQL 16 + PostGIS (identity, social, dating, market, ledger, ops)
                                  ├──▶ Redis 7 (cache, rate limits, pub/sub)
                                  └──▶ Cloudflare R2 (presigned media, worker re-encode)
Flutter Web dashboard ──HTTPS──▶ Nginx :443 (admin.nexus.mm, Cloudflare Access)
                                  ├── /admin/    → static build/web
                                  └── /graphql   → 127.0.0.1:8090 admin API
Worker ◀──ops.outbox── PostgreSQL ──▶ FCM, R2, analytics
```

One Go module ships `bff`, `social`, `dating`, `worker`, `admin`, `migrate`, `seed`. Domain isolation: social never writes `ledger`/`market`; dating never reads `social` content.

**Dashboard stack:** Flutter Web — `go_router`, `flutter_riverpod`, `graphql_flutter` + `graphql_codegen`, theme tokens from Part 07, `flutter test` + `integration_test` on Chrome. No React, no Vite, no npm, no Playwright (D-022).

---

## 3. Domain ownership

| Module | Owns | Public through |
|---|---|---|
| `identity` | users, oauth_identities, devices, sessions, settings, staff | BFF auth, user queries |
| `social` | posts, media, likes, comments, follows, blocks, chats, messages, groups, events, referrals | BFF queries/mutations |
| `dating` | dating_profiles, photos, likes, matches, threads | BFF, 18+ scoped, feature-flagged |
| `market` | businesses, verifications, boosts, points_products, points_orders | BFF business queries; dashboard |
| `ledger` | accounts, journal_entries, postings, balances | internal only; dashboard read + controlled writes |
| `ops` | reports, moderation_actions, audit_log, remote_config, feature_flags, outbox, idempotency_keys | dashboard; worker |

---

## 4. Contracts that must not drift

- **One public API:** GraphQL. REST exists only for auth, media, and health.
- **Idempotency:** `Idempotency-Key` (UUIDv7, 24 h) required for `createPost`, `createBusinessPost`, `boostPost`, `sendMessage`, `sendDatingMessage`, `createPointsOrder`, `requestVerification`, `requestAccountDeletion`. For chat mutations the header MUST carry the same UUID as `clientMsgId` — one message, one UUID.
- **Pagination:** cursor only, stable key `(created_at, id)`; no offsets.
- **Pricing:** business post cost `round(reach_km × 10)`; allowed 0.4/0.8/1.5 km → 4/8/15 points; verification 10,000 MMK one-time; boost 50 points. Server-computed; client previews only.
- **Dashboard auth:** opaque `nexus_admin` session cookie (HttpOnly, Secure, SameSite=Strict, 8 h), TOTP MFA, `X-CSRF-Token` double submit, `Origin` check, RBAC `owner|admin|ops|finance|support` enforced server-side.
- **Chat:** message + `ops.outbox` insert in one transaction, then `COMMIT`; the publisher emits only after commit; client reconciles via sync cursor on reconnect.

---

## 5. Invariants (summary — `AGENTS.md` §3 is canonical)

- INV-01…INV-12: composer tiers, business posts in Nearby only, points pricing and insufficient-balance UX, township-only location, free growth features, one-phone-one-account migration limits, dating openers/dormancy config, 18+ gate.
- S-01: wallet balances change only via balanced double-entry postings in one transaction. Only the ledger module's posting path may update `ledger.balances` as its transactionally maintained aggregate. Application and domain services never write it. The path enforces idempotency, non-negative balances, and debits = credits.
- S-02: no GPS, no coordinates, email hashed, analytics without content.
- S-03: server-verified tokens, refresh rotation, reuse burns the family, device-bound sessions.
- S-04: schema isolation; social never writes ledger/market.
- S-05: every admin read of sensitive data and every write is audited.
- S-06: forward-only migrations; applied files immutable.
- S-07: secrets only from env or mode-0600 root files; fail boot when missing.
- S-08: done requires commit SHA + CI run + evidence file.

---

## 6. Commands (defined by the guide; not yet executable here)

```bash
# backend
cd backend && gofmt -l . && go vet ./... && go test ./... -race -count=1 && go build ./...
# migrations
cd backend && go run ./cmd/migrate up
# mobile
cd apps/mobile && flutter pub get && flutter analyze --fatal-infos && flutter test
# dashboard (Flutter Web)
cd apps/dashboard && flutter pub get && flutter analyze --fatal-infos && flutter test
cd apps/dashboard && flutter build web --release --base-href=/admin/
# repo checks
bash scripts/preflight.sh && bash scripts/check-generated.sh
```

Run these only after the corresponding directories exist; otherwise record `not run: path absent`.

---

## 7. Decisions in force

| ID | Decision | Status |
|---|---|---|
| D-001 | Go + PostgreSQL, not Firebase/Firestore | Ratified |
| D-004 | Backend stack is Go/Postgres/Redis/R2 | Ratified |
| D-021 | Store payments policy (Play/Apple) | **Open — blocks G8 and any store submission** |
| D-022 | Super Dashboard is Flutter Web in `apps/dashboard` | Ratified (owner, 2026-12-05) |
| — | S-01 narrowed to scope the balance aggregate write to the ledger posting path | Owner-approved 2026-12-06; canonical text in `AGENTS.md` §3 |

---

## 8. Privacy and safety constraints

- Township-level location only; no coordinates anywhere in schema, API, analytics, or logs.
- No phone numbers; email stored hashed; display name is a nickname.
- Media: EXIF stripped by server re-encode; MIME and size validated; scan before public.
- Dating: 18+ server attestation before any dating mutation; never joins to social reporting or exports.
- Analytics: pseudonymous UUIDs only; suppress aggregates below 20 users.
- Chat, dating, auth, and media request bodies are never logged.
