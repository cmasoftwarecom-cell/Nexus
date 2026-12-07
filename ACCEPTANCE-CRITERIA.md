# ACCEPTANCE CRITERIA — Nexus

A feature is not done because it renders, compiles, or was described. It is done when the evidence named here exists.

---

## 1. Feature done

All ten must hold:

1. The user interaction works end to end.
2. Server-side validation rejects invalid input with a stable error code.
3. Persistence is correct and survives restart.
4. Error, empty, loading, and offline states behave.
5. Authorization is enforced on the server, not by hiding UI.
6. The tests required by `AGENTS.md` §8 for this change type pass.
7. Regression risk in adjacent flows is checked.
8. Documentation and contracts are updated in the same PR.
9. Observability exists: logs without PII, metrics for the failure modes.
10. Acceptance evidence is recorded (command output, device/browser, commit SHA).

---

## 2. Task done (repository level)

All five from `AGENTS.md` §12:

1. Merge to `main` via a linked PR, diff limited to the task.
2. Required tests green in CI for the final SHA.
3. Evidence file at `docs/production-guide/evidence/<item-id>.md`.
4. Rollback note for schema, infra, money, or auth changes.
5. Guide updated when behavior or contract changed.

Local green is not evidence. A chat statement is not evidence. A screenshot without a commit SHA is not evidence.

---

## 3. Gate mapping

Phases close only at canonical gates. No invented gate IDs, no "G9".

| Gate | Theme | Exit evidence |
|---|---|---|
| G0 | Foundations | CI green, fresh migrate from zero, dev stack, backup/restore drill, secret scan |
| G1 | Identity | Google/Apple server verification, onboarding, refresh rotation, device binding/migration |
| G2 | Social core | posts/media/feeds/likes/comments/blocks/reports, feed SLO, IDOR tests |
| G3 | Chat | offline queue, idempotency, WS auth, push, dormancy job |
| G4 | Business | tier gating, ledger invariants, pricing, double-spend, vouchers, boost, reconciliation |
| G5 | Growth | referral attribution, groups, events, analytics privacy |
| G6 | Dating | 18+ gate, match rules, openers/dormancy, moderation coverage |
| G7 | Hardening | pentest closed, load at 2× peak, DR drill, a11y and localization |
| G8 | Launch | store approval, staged rollout, on-call, status page, go/no-go |

---

## 4. Performance targets (release)

| Metric | Target |
|---|---|
| Cached first feed render | ≤ 500 ms |
| Critical API p95 | ≤ 300 ms |
| Cold app start (defined mid-range Android) | ≤ 2.5 s |
| Warm app start | ≤ 1.2 s |
| Scroll | 60 FPS target on low-end Android |
| Crash-free sessions | ≥ 99.8% at release (halt floor 99.5%) |
| Thumbnail display (normal test network) | ≤ 1 s |
| Chat local send feedback | ≤ 100 ms |
| Duplicate messages after retry | 0 |

Record the device model, network profile, dataset, and measurement tool in the evidence file. A number without that context is not a result.

---

## 5. Test level by change type

| Change | Required |
|---|---|
| Pure logic (pricing, cursors, claims) | unit, table-driven; fuzz where parsing input |
| Resolver/service behavior | unit + integration against real Postgres |
| Migration | fresh migrate from zero + schema-invariant queries + rollback note |
| Money / points / boost | concurrency double-spend test, ledger balance assertions, idempotency replay |
| Auth / session / device | positive and negative token tests, refresh reuse burn, migration limit |
| Feed / ranking | business-post exclusion, block exclusion, duplicate-free pagination |
| Flutter UI | widget test + device journey; goldens only in CI on Linux |
| Dashboard (Flutter Web) | widget test + `integration_test` on Chrome + RBAC denial via API |
| GraphQL contract | schema diff + persisted-operation validation + client codegen diff |
| Performance-sensitive path | budget check + EXPLAIN for the query |

Never skip, disable, or delete a failing test to pass CI. A bug fix ships with the regression test that failed before the fix.

---

## 6. Blocking conditions

A feature cannot be accepted when any of these is true:

- it violates INV-01…INV-12 or S-01…S-08;
- it writes `ledger.balances` outside the ledger posting path, or credits value without an idempotency key;
- it stores or transmits coordinates, phone numbers, or plaintext email;
- it enforces tier, balance, 18+, block, or privacy rules only on the client;
- it ships schema changes without a fresh-migrate run;
- it ships a purchase flow that contradicts the D-021 decision;
- its evidence names a CI run that predates the final commit.
