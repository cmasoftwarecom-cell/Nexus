# AUDIT RULES — Nexus

How to inspect, classify, and evidence findings. Applies to every phase.

---

## 1. Method

1. **Inventory once.** Walk the tree, record path → module → dependency → test. Store it in `REPOSITORY-INVENTORY.md`. Never re-walk the repository for the same question.
2. **Read in order:** file tree → `AGENTS.md` → guide part for the domain → interfaces (GraphQL SDL, protobuf, function signatures) → implementation → direct callers → tests → migrations → broader dependencies.
3. **Audit the lifecycle,** not the screen: `UI → API contract → domain logic → database → response → UI state`. A rendered screen with no persistence is **Missing**, not Implemented.
4. **Check the negative space.** For each claimed feature, look for the table, the migration, the contract field, the test, and the error path. Any absent link downgrades the status.
5. **Record evidence while inspecting.** Path plus symbol plus line range captured at read time. Never reconstruct line numbers later from memory.

Do not audit from the guide alone. The guide describes intent; only the tree proves existence.

---

## 2. Finding record

Every finding gets an ID (`R-nn` repo-level, `D-nn` domain-level) and this record:

| Field | Content |
|---|---|
| Feature | Domain or module |
| Location | Repository-relative path; symbol; line range |
| Status | Implemented / Partial / Missing / Unverified |
| Evidence | File, function, test, API response, or command output |
| Problem | The specific engineering gap, not a generality |
| Severity | P0 / P1 / P2 / P3 (below) |
| Proposed fix | Smallest correction that closes the gap |
| Dependencies | Modules or decisions required first |
| Verification | Exact command or test that will prove the fix |
| Confidence | High / Medium / Low, with reason |

`Implemented` requires evidence for the full lifecycle. `Unverified` means the code exists but you could not execute it; state why.

---

## 3. Severity

| Level | Definition | Examples |
|---|---|---|
| **P0** | Security, money, data corruption, or launch-blocking | auth bypass, IDOR on private data, unaudited balance write, secret in repo, cross-schema write from `social`, missing 18+ gate before dating mutations |
| **P1** | Core flow broken or unverifiable | feed duplicates or leaks business posts into For You, refresh rotation missing, message duplication on retry, migration cannot run from zero, RPO/RTO untested |
| **P2** | Secondary defects | missing validation at a boundary, N+1 on a hot path, incomplete empty/error states, missing localization key |
| **P3** | Cosmetic or documentary | spacing, copy, stale doc reference |

Fix P0 before any feature work. Report P1 with an owner or a plan; never leave it unassigned.

---

## 4. Evidence standard

Valid evidence: repository-relative path + symbol + observed command output (exit code, counts), or a test name with its assertion, or an HTTP/GraphQL response captured from a running local stack.

Invalid evidence: a chat statement, a document quote describing intent, a screenshot without a commit SHA, "should work", an assumption about a library, or a test that was skipped.

Rules:

- Never fabricate line numbers, test output, or CI results.
- A test that could not run is reported as `not run` with the blocking reason — never as passed.
- Commands are reported with their working directory and exact argv.
- Redact secrets, tokens, DSNs, cookies, and PII from every quoted output; mask as `<redacted>`.

---

## 5. Documentation-vs-code drift

When the repository contradicts `docs/production-guide/`:

1. Record the finding with both citations.
2. Treat the repository as fact for what exists.
3. Do not change code to match a document.
4. Do not change a ratified decision (`D-xxx`) or invariant without an owner decision.
5. Fix the document in the same PR that changes behavior; if the document is right and code is wrong, open a fix PR instead.

Known drift already resolved in the working tree (see `AUDIT-REPORT.md`): dashboard described as React/Vite (D-022), chat identifier duplication, dashboard auth described as staff JWT, business-post flow showing a direct balance write.

---

## 6. Security and safety handling

- Do not print secrets, tokens, JWTs, passwords, DSNs, keystores, or full environment files — even when asked for "raw output".
- Read-only probes first; confirmation before anything destructive or shared-state.
- Never scan, fuzz, or load-test production. Load tests run against staging with synthetic data.
- Never log request bodies for auth, chat, dating, or media.
- Integration tests use synthetic data only.

---

## 7. Audit output

Maintain two artifacts, updated — not rewritten — each session:

- `AUDIT-REPORT.md` — findings, evidence, severity, resolution status, unresolved issues, owner decisions needed.
- `REPOSITORY-INVENTORY.md` — file index plus the per-domain coverage matrix.

A phase is audited only when every domain in scope has a status, an evidence citation, and a severity or an explicit "no finding".
