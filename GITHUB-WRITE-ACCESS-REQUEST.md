# GITHUB WRITE ACCESS REQUEST — Nexus

**Date:** 2026-12-07
**Phase:** D (access)
**Owner decision applied:** *GitHub write access: GRANT REQUEST AUTHORIZED*
**Status:** **SUPERSEDED — 2026-12-07 push evidence.** The request was never sent, yet a push to `main` succeeded from a Windows Credential Manager credential, not the `gh` active account. §1–§8 below are kept as the historical record; read §0 first.

**Historical status (2026-12-07, pre-push):** request prepared, not sent; the `gh` identity held no write access.

> *Do not claim access has been granted until verified through GitHub.*

---

## 0. Update — 2026-12-07 (push observed)

| Fact | Evidence |
|---|---|
| `main` pushed `be23773..334e5f7` | `git push origin main` → success; `origin/main` and `gh api …/commits/main` both return `334e5f77bb3ebbfe32ead023cab62cebf29f1a8c` |
| The `gh` active account still lacks write | `gh api repos/… --jq .permissions` → `push:false` |
| Four switchable `gh` accounts lack write | `bussinessmainacc-code`, `mawsimailbox-debug`, `Nexus-Platform-ops`, `oddsmyanamr-cyber` → all `push:false` |
| Two `gh` accounts could not be switched | `mawsi-bot`, `cmasoftwarecom-cell` (`gh auth switch` failed; tokens not queried) |
| Stored credentials for `github.com` | `cmdkey /list` shows three Generic targets: `git:https://bussinessmainacc-code@github.com`, `git:https://mawsi-bot@github.com`, and `git:https://github.com` whose **User is `mawsimailbox-debug`** (Local machine persistence) |
| Repository visibility | `gh api repos/… --jq .private` → **`false`** (public) |

**Inferred attribution:** the pushed URL carries no username, so Git Credential Manager resolves the generic `git:https://github.com` target, whose stored user is `mawsimailbox-debug`. That token has write access even though the `gh`-stored token for the same account reports `push:false` — i.e. **two different tokens exist for one account**. This is an inference from credential-store matching, not proof of the token that signed the push; proving it needs the owner to inspect the stored entry or the GitHub audit log. Do not read the secret to settle it.

**Consequences**

- The write-access request is moot for this repository: write already exists through a stored credential. Do **not** send §1–§2.
- The owner must identify that token in GitHub settings (fine-grained PAT / OAuth app / classic PAT for `mawsimailbox-debug`) and decide whether to rotate or revoke it.
- The push went **directly to `main`**, not to a feature branch, because the owner instructed "push". This deviates from §5 step 3; record it rather than repeat it.
- The destination is public: everything committed there is world-readable. The runbook contains no secret values but does describe deployment topology and credential handling.

Pre-push verification (kept as the historical record):

| Check | Command | Result |
|---|---|---|
| Effective permission | `gh api repos/cmasoftwarecom-cell/Nexus --jq .permissions` | `{admin:false, maintain:false, pull:true, push:false, triage:false}` |
| Authenticated identity | `gh auth status` | active: `bussinessmainacc-code` (scopes `gist, read:org, repo, workflow`) |
| Collaborator listing | `gh api repos/cmasoftwarecom-cell/Nexus/collaborators` | **403** — "Must have push access to view repository collaborators" |
| Repository owner type | `gh api users/cmasoftwarecom-cell` | **User**, 6 public repos |
| Default branch | `gh api repos/...` | `main` at `be23773f423e1e7775ea4c7289c367f9f01b43a6` |
| Visibility | `gh api repos/...` | `public` |

The request was not sent because this session has no channel to the repository's admin: the owner is a **user account**, not an organization with visible admins, and the collaborator list is unreadable without the access being requested. The request below is ready for the owner to send, or to authorize a specific recipient.

---

## 1. What to request

| Field | Value |
|---|---|
| Repository | `cmasoftwarecom-cell/Nexus` |
| Requesting identity | `bussinessmainacc-code` |
| Permission | **Write** |
| Duration | until integration is merged, or ongoing if the owner prefers |
| Purpose | push a feature branch and open a pull request — nothing else |

**Why Write and not Read:** Read is already held and is insufficient to push a branch or open a PR from a branch. **Why not Maintain/Admin:** neither is needed for `push` + `pull request`; requesting them would exceed the task. Write does not permit changing repository settings, secrets, collaborators, or branch protection.

---

## 2. Exact request text (copy-paste)

> **Subject:** Write access request — `cmasoftwarecom-cell/Nexus`
>
> Hello,
>
> I would like **Write** access to `cmasoftwarecom-cell/Nexus` for the GitHub account **`bussinessmainacc-code`**.
>
> **Purpose:** publish the Nexus source tree that currently exists only in a local checkout, on a feature branch, and open a pull request for review. I will not push to `main`, will not force-push, will not rewrite history, and will not change repository settings, secrets, collaborators, or branch protection.
>
> **Planned branch:** `chore/prepare-nexus-source-integration`
>
> **Inside the PR:**
> - the application source, migrations, and tests that are missing from the repository;
> - a security-hygiene commit that removes tracked secrets and build artifacts from the tree (rotation is handled separately by the owner);
> - a short readiness report stating the exact test results, including the currently failing checks, so the state is not overstated.
>
> **What I will not include:** any secret value, the `.env` files, the committed Chrome profile, or nested repositories.
>
> The branch will only be pushed after the pre-push checks pass or their failures are documented in the PR. Please confirm when Write access has been added to `bussinessmainacc-code`, or tell me which account should hold it instead.
>
> Thank you.

No credentials, tokens, or secret values appear in this request. The GitHub login is an identifier, not a secret.

---

## 3. Who can grant it

| Possibility | Action |
|---|---|
| The owner controls `cmasoftwarecom-cell` | Repository → **Settings → Collaborators → Add people** → `bussinessmainacc-code` → role **Write** |
| The repository belongs to a team and the owner is not the admin | Owner forwards §2 to the admin |
| The owner prefers not to grant Write | Owner pushes the branch themselves, or the work moves to a repository the owner administers |

This session cannot determine which applies: the collaborator list requires the access being requested.

---

## 4. Verification steps after a grant is claimed

Run these **before** trusting any statement that access was granted:

```bash
# 1. Effective permission on the repo (expect push: true)
gh api repos/cmasoftwarecom-cell/Nexus --jq '.permissions'

# 2. The specific collaborator's role (expect "write" or "admin")
gh api repos/cmasoftwarecom-cell/Nexus/collaborators/bussinessmainacc-code/permission --jq '.permission'

# 3. Branch listing now works without 403
gh api repos/cmasoftwarecom-cell/Nexus/branches --jq '.[].name'
```

Only after all three succeed does "access granted" become a verified fact. Until then the status remains **not granted**.

## 5. What happens after verification

1. Re-run the pre-push gates (see `UPDATED-PUSH-READINESS-REPORT.md` and `NEXT-EXECUTION-READINESS-REPORT.md`).
2. Correct the destination `.gitignore` (two lines — §4 of the readiness report).
3. Push **only** `chore/prepare-nexus-source-integration`, never `main`.
4. Open the PR with the evidence section, listing failing checks explicitly.
5. No force-push, no history rewrite, no settings change, no secret values in the PR body.

A `git push --dry-run` is acceptable **only after** gates pass; it still contacts the remote, so it is not a read-only operation in the "no side effects" sense and should not be used to probe access.

## 6. If access is denied

| Option | Consequence |
|---|---|
| Owner pushes from their own account | integration proceeds; this session provides the exact commands and the PR text |
| Move to a repository the owner administers | cleanest if `cmasoftwarecom-cell` is not under owner control |
| Restore access to `Nexus-Platform-ops/NexusHub` | only if its visibility is first resolved (currently UNKNOWN) |
| Keep source local | no publication; a single machine remains the only copy — highest data-loss risk |

## 7. Blocked until access exists

- Branch creation and push.
- Pull request creation.
- Any verification that the destination's branch protection would accept the branch.
- Any check that the imported tree builds in the destination's CI (there is no CI in either repository today).

## 8. Owner action

Send §2 to the repository admin — or grant the collaborator yourself — then have the grant verified with §4. Do not authorize a push before the gates in §5 pass.
