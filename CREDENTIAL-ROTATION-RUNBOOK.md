# CREDENTIAL ROTATION RUNBOOK — Nexus

**Date drafted:** 2026-12-07
**Status:** **DRAFT FOR OWNER EXECUTION — NOT EXECUTED**
**Scope:** C-01 `JWT_SECRET`, C-02 `PAYMENT_SIGNING_KEY`, C-03/C-04 Postgres passwords, C-06 NexusHub PAT, plus the external signers and the device-secret decision they depend on.

> This runbook contains **no secret values and no personal session data**. Every value is a placeholder. Do not paste a generated value into this file, a ticket, a chat, a screenshot, or a commit.

---

## 0. Ground rules

1. **One operator, one window.** Rotation of C-01…C-04 touches a running service; do it in a low-traffic window with the person who can restart containers.
2. **Generate on the target host**, write directly to the secret file or secret manager, never through a shell history that is logged.
3. **Never run `docker compose config`** on production to verify: it renders resolved environment variables, including secrets, to stdout.
4. **Never use `git push` or `git push --dry-run` to test anything.**
5. **Do not rewrite Git history.** Rotation neutralizes the old values; purging history is a separate, signed-off operation with a coordinated re-clone.
6. **Do not run `scripts/bootstrap.sh` after rotating the local database password** — it resets the `postgres` password to a hardcoded development value (§9).
7. If any step fails its validation, stop and use that step's rollback before continuing to the next item.

---

## 1. Pre-flight (do all of this before changing anything)

| # | Check | Command / action | Expected |
|---|---|---|---|
| 1 | Correct stack | `docker compose --env-file .env.production -f docker-compose.prod.yml ps` | `db`, `redis`, `api`, `web` up; `migrate` exited 0 |
| 2 | Baseline health | `curl -fsS "$NEXUS_PUBLIC_API_URL/healthz"` and `…/readyz` | 200 |
| 3 | Secret file permissions | `stat -c '%a %U:%G' .env.production` | `600`, owned by the deploy user |
| 4 | Back up the current env file | `umask 077; cp -a .env.production .env.production.rotbak` | backup is `600`; destroy after the window (§6) |
| 5 | Back up the database | `bash scripts/backup.sh` (or the host's existing backup job) | backup completes; path recorded |
| 6 | Capture one pre-rotation access token **in memory** | sign in through the app; keep the token in a shell variable only | used for the 401 check; never written to disk |
| 7 | Device strategy decided | §4.1 Option A / B | recorded in the evidence table |
| 8 | External parties available | payment provider admin, owner of the top-up signer, GitHub admin (for C-06) | confirmed in writing |
| 9 | Production compose bootability | confirm `DEVICE_AUTH_SECRET`, `EMAIL_API_URL`, `EMAIL_API_KEY`, `EMAIL_FROM` are set; confirm `CRYPTO_PROVIDER` / `ATTESTATION_PROVIDER` are resolved (see §8) | see §8: SMS is gone from compose; crypto/attestation still block boot |

**Stop if** the stack is not healthy at step 1–2, or the `.env.production` backup is not mode `600`.

---

## 2. Order and blast radius

| Order | Item | Downtime | Blast radius | External coordination |
|---|---|---|---|---|
| 1 | C-06 PAT | none | local clone only | GitHub admin (revoke) |
| 2 | C-01 JWT + device secret | api restart (~seconds) | **all sessions**, possibly **all device bindings** | none, but announce |
| 3 | C-02 payment key | api restart | top-ups and webhook credits fail until the provider and signer update | payment provider + top-up signer owner |
| 4 | C-03/C-04 DB passwords | api + migrate restart | API cannot connect if any DSN lags | none |

Rationale: start with the item that cannot break the service, end with the one whose failure mode is a hard dependency outage during a known window.

---

## 3. Step 1 — C-06: NexusHub personal access token

No service impact. This is the only item fully under the owner's control.

```bash
# 1. Confirm the remote currently embeds a credential, without printing it
git remote -v | sed -E 's#//[^@]*@#//***@#'

# 2. Revoke the token in GitHub (owner, browser)
#    Settings -> Developer settings -> Personal access tokens
#    (classic or fine-grained, whichever issued it)
#    Revoke, do not merely regenerate into the same URL.

# 3. Point the remote at SSH
git remote set-url origin git@github.com:Nexus-Platform-ops/NexusHub.git

# 4. Verify: URL is clean
git remote -v

# 5. Verify: SSH identity works (read-only)
ssh -T git@github.com

# 6. Verify: the remote is reachable without a token (fetch only)
git ls-remote --heads
```

| Validation | Expected |
|---|---|
| `git remote -v` | `git@github.com:Nexus-Platform-ops/NexusHub.git`, **no** `@` credential |
| `ssh -T` | "successfully authenticated" (exit 1 is normal for GitHub's shell) |
| `git ls-remote --heads` | either refs or the same access error as before — **not** a prompt for a password |

**If the repository is not reachable over SSH:** confirm the SSH key is the one the owner intends (`ssh-add -l`), then fall back to the OS credential manager. Do not restore the revoked token.

**Rollback:** not applicable — revocation is one-way. If push access is lost entirely, the outcome is the same as today (`push: false` on the destination); no service is affected.

**Note:** this does **not** resolve whether `NexusHub` still exists or is private. That remains UNKNOWN.

---

## 4. Step 2 — C-01: `JWT_SECRET` (and the device secret)

### 4.1 Decision gate — pick one before editing anything

`DEVICE_AUTH_SECRET` **defaults to `JWT_SECRET` when unset** (`internal/config/config.go:211-213`). Device Auto-Codes are `HMAC(secret, "nexus-device:"+deviceID)` stored as `auto_code_hash`; the same HMAC is recomputed at device login.

Until 2026-12-07 `docker-compose.prod.yml` did not pass `DEVICE_AUTH_SECRET` to `api`; it now does (§4.2), so the choice below is actually effective. **On an existing deployment, set `DEVICE_AUTH_SECRET` before the next `up -d`** or Compose refuses to start the `api` service.

| Option | What you set | Effect on users | Assessment |
|---|---|---|---|
| **A — bridge** | `DEVICE_AUTH_SECRET` = the **old** JWT value; rotate JWT | sessions end; device bindings survive | fastest, but keeps a compromised secret alive for device HMACs |
| **B — clean rotation** | `DEVICE_AUTH_SECRET` = a **new** value; rotate JWT | sessions end; **all devices re-bind** via email recovery | recommended end state; announce it |

There is no implicit option any more: the compose mapping is mandatory, so `up -d` fails before the API starts if the value is missing. Setting `DEVICE_AUTH_SECRET` equal to the **new** JWT is B with a shared key, not a separate option.

If B is chosen, warn support: every user on an unrecognised-device path will be sent through the recovery flow.

### 4.2 Compose mapping (in place since 2026-12-07)

The `api` service now receives the variable:

```yaml
# docker-compose.prod.yml, api.environment
      DEVICE_AUTH_SECRET: ${DEVICE_AUTH_SECRET:?set DEVICE_AUTH_SECRET in .env.production}
```

Before this line existed, putting `DEVICE_AUTH_SECRET` in `.env.production` had **no effect** and the JWT fallback applied. The `:?` form makes a missing or empty value fail `up -d` instead of silently falling back.

### 4.3 Rotate

```bash
# Generate 48 random bytes as 96 hex characters (no quoting or URL issues)
openssl rand -hex 48

# For Option A only: the device secret is the OLD JWT value; copy it from the
# old .env.production.rotbak into DEVICE_AUTH_SECRET. Do not re-generate.

# Edit with permissions preserved; use sudoedit/vim, not echo
sudoedit .env.production
#   JWT_SECRET=<new 96-hex value>
#   DEVICE_AUTH_SECRET=<new value for B, old JWT value for A>

# Recreate only the api container so it picks up the new environment
docker compose --env-file .env.production -f docker-compose.prod.yml up -d api
```

Requirements the new value must meet (`config.go:276-288`): at least 32 characters outside development, not a placeholder, and **different from `PAYMENT_SIGNING_KEY`**.

### 4.4 Validation

| Check | Command | Expected |
|---|---|---|
| Service up | `curl -fsS "$NEXUS_PUBLIC_API_URL/healthz"` | 200 |
| Dependencies reachable | `curl -fsS "$NEXUS_PUBLIC_API_URL/readyz"` | 200 |
| Old access token rejected | `curl -s -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $OLD_ACCESS" "$NEXUS_PUBLIC_API_URL/api/v1/auth/me"` | **401** |
| New sign-in works | sign in through the app (or a fresh device-login request) | 200 with tokens |
| Device binding, Option A | device-login with an existing `device_id` | **200** (binding preserved) |
| Device binding, Option B | device-login with an existing `device_id` | **202** with `REQUIRE_EMAIL_VERIFICATION` (binding reset, expected) |

### 4.5 Rollback

Restore `JWT_SECRET` (and `DEVICE_AUTH_SECRET`) from `.env.production.rotbak`, then `up -d api`. Old tokens validate again, but the compromised key is back in use. Time-box rollback to the rotation window; after that, fix forward.

**Git history:** the old JWT value remains in local and pushed history. Rotation makes it inert for this deployment; it does not delete it.

---

## 5. Step 3 — C-02: `PAYMENT_SIGNING_KEY`

Two consumers, both must change in the same window:

1. `POST /api/v1/coins/topup` verifies `X-Payment-Signature = HMAC(key, uid:amount:requestID)` (`internal/api/coins.go:51-55`). The signer is **not in this repository**.
2. `POST /api/v1/payments/webhook` verifies provider webhooks (`internal/api/payments.go:152`). The provider holds the signing configuration.

### 5.1 Sequence

```bash
# 1. Generate a distinct value - must differ from JWT_SECRET
openssl rand -hex 48

# 2. Write it to .env.production
sudoedit .env.production
#   PAYMENT_SIGNING_KEY=<new 96-hex value>

# 3. Update the payment provider dashboard to sign with the new key
#    (provider-side action; no value goes into a ticket)

# 4. Update the external top-up signer with the same value
#    (owner of that tool; confirm the change)

# 5. Recreate the api container
docker compose --env-file .env.production -f docker-compose.prod.yml up -d api
```

### 5.2 Validation

| Check | How | Expected |
|---|---|---|
| Old signature rejected | provider "resend" of an event signed with the old key, or the signer's pre-rotation test vector | **401** `invalid webhook signature` |
| New signature accepted | provider dashboard test event signed with the new key | **200**, and a ledger row for the test user |
| Top-up path | external signer sends one signed top-up for a controlled test account | **200**, idempotent replay does not double-credit |
| Service health | `/healthz`, `/readyz` | 200 |

### 5.3 Rollback

Revert both sides together: old env value **and** old provider/signer configuration, then `up -d api`. A one-sided rollback leaves webhooks failing.

**Timing:** rotate this **before** a low-traffic window ends, not at its start — provider dashboards can lag. If the provider cannot update in the window, defer C-02; do not rotate it alone.

---

## 6. Step 4 — C-03/C-04: Postgres passwords

### 6.1 What is wired where (verified from `docker-compose.prod.yml`)

| Secret | Role | Used by |
|---|---|---|
| `POSTGRES_PASSWORD` | `nexus` (superuser/owner) | `migrate` service DSN, db container init |
| `NEXUS_SOCIAL_PASSWORD` | `nexus_social` | `DATABASE_URL` of `api` |
| `NEXUS_DATING_PASSWORD` | `nexus_dating` | `DATABASE_DATING_URL` of `api` |

Generate **three different** values. The development `.env` uses one shared password for all three; production must not repeat that.

The official Postgres image applies `POSTGRES_PASSWORD` only on **first initialisation of an empty volume**. Changing the env var alone does **not** change an existing role. The password must be altered inside the running server first.

### 6.2 Sequence

```bash
# 0. Backup first (pre-flight step 5 must already be done)
bash scripts/backup.sh

# 1. Change the three role passwords interactively.
#    \password prompts twice, does not echo, and quotes correctly.
docker compose --env-file .env.production -f docker-compose.prod.yml exec db \
  psql -U nexus -d nexus
#   \password nexus
#   \password nexus_social
#   \password nexus_dating
#   \q

# 2. Update the three env values (they must match what was typed above)
sudoedit .env.production
#   POSTGRES_PASSWORD=<new A>
#   NEXUS_SOCIAL_PASSWORD=<new B>
#   NEXUS_DATING_PASSWORD=<new C>

# 3. Recreate the one-shot migration job, then the api
docker compose --env-file .env.production -f docker-compose.prod.yml up -d migrate
docker compose --env-file .env.production -f docker-compose.prod.yml up -d api
```

If `up -d migrate` reports the container already exited non-zero, read its logs before starting the api — a failed migration means the DSN or the role change is wrong.

### 6.3 Validation

| Check | Command | Expected |
|---|---|---|
| Migration DSN (`nexus`) | `docker compose … ps -a` shows `migrate` exited **0** | 0 |
| API DSNs (`nexus_social`, `nexus_dating`) | `curl -fsS "$NEXUS_PUBLIC_API_URL/readyz"` | 200 (readiness pings the DB) |
| App path | one authenticated read (e.g. `/api/v1/auth/me` with a fresh token) | 200 |
| Old password inert | optional: a connection string with the old password fails | authentication error |
| No container drift | `docker compose … ps` | `db`, `redis`, `api`, `web` up |

Do **not** validate by running `scripts/migrate.sh`: it bypasses `schema_migrations`, re-runs every `.sql` file, and its default URL hardcodes the old development password.

### 6.4 Rollback

`\password` each role back to the value in `.env.production.rotbak`, restore the three env values, then recreate `migrate` and `api`. The old password is compromised, so this is a last resort inside the window.

---

## 7. Post-rotation checklist and evidence record

| # | Check | Result |
|---|---|---|
| 1 | C-06 token revoked; remote is SSH; `git remote -v` has no credential | ☐ |
| 2 | `JWT_SECRET` changed; old access token returns 401 | ☐ |
| 3 | `DEVICE_AUTH_SECRET` explicitly set to the old JWT (A) or a new value (B) | ☐ |
| 4 | `PAYMENT_SIGNING_KEY` changed; provider test event accepted; old-signed event rejected | ☐ |
| 5 | Three Postgres role passwords changed; `migrate` exited 0; `/readyz` 200 | ☐ |
| 6 | No secret appears in `git status`, any commit, any log line, or any ticket | ☐ |
| 7 | `.env.production` still mode `600` | ☐ |
| 8 | Rotated values stored in the owner's password manager / secret store | ☐ |
| 9 | `.env.production.rotbak` destroyed after the window (not archived with the app) | ☐ |

**Evidence record (fill in, values excluded):**

| Item | UTC start | UTC end | Operator | Old credential inert? | Verification result | Notes |
|---|---|---|---|---|---|---|
| C-06 | | | | | | |
| C-01 | | | | | | |
| C-02 | | | | | | |
| C-03/04 | | | | | | |

---

## 8. Deployment gaps (compose items fixed 2026-12-07; scripts untouched)

1. **Fixed — `DEVICE_AUTH_SECRET` is now passed by `docker-compose.prod.yml`** with `:?`, so it can no longer be silently empty and the JWT fallback only applies if the operator deliberately sets the same value.
2. **Fixed — the dead `SMS_*` block is gone.** `backend/internal/sms/` no longer exists and `internal/config` reads no `SMS_*` variable; the `:?` entries were a boot failure unrelated to rotation. The block was replaced by the `EMAIL_*` group the API requires outside development, which compose previously did not pass either.
3. **Open (scripts) — `scripts/bootstrap.sh` hardcodes the development database password and resets the `postgres` role on every run.** After rotating locally, running it silently undoes the rotation.
4. **Open (scripts) — `scripts/migrate.sh` applies every `.sql` file with `psql` and writes no `schema_migrations` rows**, so the migration ledger cannot be used to determine whether 016 was applied when this script was used. Use `information_schema`/`pg_indexes` checks from the migration review.
5. **Open (owner decision) — `CRYPTO_PROVIDER` and `ATTESTATION_PROVIDER` are required outside development but compose passes neither.** With every example value filled and the two fixes above applied, `Config.Validate()` returns exactly these two errors. Wiring them needs the owner's provider choices (`awskms` vs `gcpkms`, `playintegrity` vs `devicecheck`) and the matching credentials, so no line was added.

Items 1–2 were applied to `docker-compose.prod.yml` and `.env.production.example` on 2026-12-07 with owner authorization; items 3–5 are recorded, not fixed.

---

## 9. Optional: local development rotation

Local `.env` uses plain `KEY=value` lines (no `export`, no quotes), so:

```bash
# Rotate interactively as the superuser
sudo -u postgres psql
#   \password postgres
#   \password nexus_social
#   \password nexus_dating
#   \q

# Update DATABASE_URL / DATABASE_DATING_URL / MIGRATIONS_URL in .env
# (passwords must be URL-safe: use hex, as recommended)

# Run the API with the file sourced
set -a; . ./.env; set +a
make run
```

**Hazards:**
- `scripts/bootstrap.sh` resets the `postgres` password to the development value; do not run it after rotating, or parameterize it first (code change, owner-authorized).
- `scripts/migrate.sh` defaults to the old hardcoded DSN; export `MIGRATIONS_URL` or prefer `go run ./cmd/migrate`.
- The local `.env` is tracked in history; rotation does not untrack it. That is the separate hygiene commit.

---

## 10. Stop conditions

Stop and roll back the current step if any of these occurs:

- `/healthz` or `/readyz` is not 200 after a restart.
- `migrate` exits non-zero after the DB step.
- A payment test event is rejected with the new key.
- The device-binding behaviour differs from the chosen option (§4.4) in an unexpected direction.
- A secret becomes visible in terminal output that is logged, in a ticket, or in `git status`.
- The provider or external signer cannot update within the window (defer C-02).
- Any step would require rewriting history, force-pushing, or using the old PAT — all prohibited.

---

## Appendix A — value requirements and generation

| Item | Minimum | Recommended | Notes |
|---|---|---|---|
| `JWT_SECRET` | 32 chars outside dev | `openssl rand -hex 48` (96 chars) | must differ from payment key |
| `PAYMENT_SIGNING_KEY` | 32 chars | `openssl rand -hex 48` | must differ from JWT |
| `DEVICE_AUTH_SECRET` | 32 chars | `openssl rand -hex 48` | bridge option reuses old JWT |
| Postgres passwords (×3) | provider default | `openssl rand -hex 24` (48 chars) | **hex only** — avoids `@ : / ?` URL-encoding in DSNs |

Hex output is recommended everywhere because it is safe in `.env` files, DSNs, and shell arguments without quoting.

## Appendix B — placeholder conventions

| Placeholder | Meaning |
|---|---|
| `<new 96-hex value>` | output of `openssl rand -hex 48` |
| `<new 48-hex value>` | output of `openssl rand -hex 24` |
| `.env.production.rotbak` | pre-rotation copy, mode 600, destroyed after the window |
| `$NEXUS_PUBLIC_API_URL` | public base URL from `.env.production` |
| `$OLD_ACCESS` | pre-rotation access token held only in shell memory |
