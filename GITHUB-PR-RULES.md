# GITHUB PR RULES — Nexus

Aligned with `AGENTS.md` §10. Where this file and `AGENTS.md` disagree, `AGENTS.md` wins.

---

## 1. Before branching

Check and record: current branch, `git status`, uncommitted work, latest remote commit, and whether the target files are already modified. Never overwrite unrelated user work. If the worktree contains changes you did not make, stop and ask before branching.

`main` is always deployable. Work happens on a branch; nothing is committed to `main` directly.

---

## 2. Branch names

```text
feat/<domain>-<task>       feat/chat-outbox-retry
fix/<domain>-<issue>       fix/feed-duplicate-cursor
perf/<domain>-<target>     perf/android-image-cache
test/<domain>-<scope>      test/auth-refresh-rotation
docs/<task>                docs/d-022-flutter-web
```

One branch serves one PR. Do not reuse a branch after its PR merges.

---

## 3. Commits

Format: Conventional Commits — `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`, `perf:`, `build:`, `ci:`; scope optional (`feat(chat): ...`).

Rules:

- Stage **named files only** — never `git add -A` or `git add .` when unrelated work exists.
- One logical change per commit; do not mix a refactor, a formatting sweep, or a dependency bump into a feature commit.
- Commit only when the owner asks. Push only when the owner asks. Commit and push are separate operations.
- Never amend a pushed commit, never force-push, never rewrite shared history. Correct with a new commit.
- Never `--no-verify`; if a hook fails, fix the cause.
- Verify what is staged (`git status` after adding) before committing; a secret in a commit is an incident — do not push it, rotate what was exposed, and report.

---

## 4. PR contents

Title: specific, under ~70 characters.

Body sections (all required):

```markdown
## Summary            what changed, 1–3 bullets
## Motivation         why it was necessary, with the failing behavior
## Repository Evidence files and symbols inspected (paths)
## Implementation     files modified and technical decisions
## Testing            exact commands, exit codes, passed/failed counts, or "not run: reason"
## Security Impact    auth, authorization, data, secret implications
## Performance Impact measured before/after, or "not measured, why"
## Migration Impact   schema changes, compatibility, rollback
## Risks              known limitations, unresolved items
## Screenshots        Android/Chrome captures for UI changes (no secrets, no PII)
## Rollback           how to revert safely
```

A PR that touches schema includes the fresh-migrate output. A PR that touches auth, money, or infra includes a rollback note. A PR that changes behavior updates the matching guide part.

---

## 5. Review and merge

- One review required. At single-owner size the owner may self-review with a written checklist included in the PR.
- The agent never merges, never enables auto-merge, and never dismisses a review — merge is an explicit owner action.
- A failing required check blocks the PR. Do not disable the check, skip the test, or lower the assertion to get green.
- Do not open a PR that mixes domains or includes unrelated cleanup.

---

## 6. GitHub access handling

| Situation | Action |
|---|---|
| Access + permission confirmed | Push the feature branch, open the PR, record the URL from the API response |
| Repository read-only | Prepare commits locally if authorized, provide the exact push/PR commands, state that no PR was created |
| No access | Produce a patch or a branch description, state the blocker, continue with local work only |

Never claim a PR, push, or merge without a confirmed response. Never push to `main`, never push to a repository you were not authorized to use, and never print a remote URL that embeds credentials.

---

## 7. Evidence trail

After opening a PR, record in `AUDIT-REPORT.md` / `CHANGELOG.md`: branch, commit SHAs, PR URL, CI run ID, and the commands whose results are quoted. A CI result counts only if it belongs to the final SHA of the PR.
