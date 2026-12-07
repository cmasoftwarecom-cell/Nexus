# EXECUTION PLAN — Nexus

Phase order is fixed by dependency, not by enthusiasm. Each phase ends at a canonical gate (`docs/production-guide/13-QA-RELEASE-GATES.md`, G0–G8). There is no G9; never invent gate IDs.

---

## 1. Phase map

| Phase | Scope | Gate | Exit evidence | Status 2026-12-07 |
|---|---|---|---|---|
| 0 | Repository baseline and audit | G0 (foundations) | inventory, audit report, baseline command output, dev stack, backup/restore drill, secret scan | **Blocked** — no source, no CI, no DB |
| 1 | Foundation: flavors, GraphQL/WS clients, secure tokens, router/theme/l10n, health endpoints | G0/G1 | app boots to a Go BFF on device; `/healthz`, `/readyz` green | Not started |
| 2 | Identity and security: server-side Google/Apple verification, refresh rotation, device binding, deletion, rate limits, audit | G1 | positive/negative token tests, reuse-burn test, migration-limit test | Not started |
| 3 | Social core: cursor feed, posts, media upload, like/comment/follow, profile, notifications, reports/blocks | G2 | feed SLO, business-post exclusion, IDOR tests | Not started |
| 4 | Messaging: WS lifecycle, persistent outbox, idempotency, ACK/delivered/read, retry, FCM | G3 | duplicate-after-retry = 0, offline queue test, WS auth test | Not started |
| 5 | Business and monetization: profiles, verification, business post, boosts, ledger, reconciliation, approvals | G4 | double-spend test, ledger balance assertions, idempotency replay, reconciliation flags duplicates | Not started |
| 6 | Dating and safety: 18+ attestation, matching, block/report/appeal, moderation workflow | G5/G6 | 18+ gate test, opacity of dating data, moderation SLA evidence | Not started |
| 7 | Growth and premium performance: referrals, groups, events, image cache, startup, scroll, Myanmar font QA | G5/G7 | measured targets on a named reference device | Not started |
| 8 | Production readiness: regression, load at 2× peak, DR drill, a11y, signed AAB, staged rollout, runbooks | G7/G8 | gate evidence files, store approval, on-call, go/no-go | Not started |

Dating is never exposed publicly until moderation staffing and the P1 response SLA are proven.

---

## 2. Dependencies and gates

```text
Phase 0 ──▶ Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4
                                   └──▶ Phase 5 ──▶ Phase 8
                        Phase 2 ──▶ Phase 6 (flag off until staffing proven)
                        Phase 3+ ──▶ Phase 7 (needs real screens to measure)
D-021 resolved ──▶ any purchase UI ──▶ Phase 8 store submission
```

- D-021 (store payments) blocks purchase UI and store submission only. Ledger, vouchers, boosts, and business posts proceed without it.
- `ledger` work in Phase 5 must not begin before Phase 2 auth and audit are green; money without actor identity is untestable.
- Phase 7 measurements require Phase 3+ screens on a physical mid-range Android device.

---

## 3. PR slicing

One domain or one purpose per PR. Never bundle:

- `feat/foundation-*` — flavors, clients, tokens, health
- `fix/auth-*`, `test/auth-*` — verification, rotation, device binding
- `feat/feed-*`, `fix/chat-*`, `perf/android-*` — one concern each
- `docs/<task>` — guide updates, including drift fixes

A PR that changes schema also carries the migration, the fresh-migrate output, and a rollback note. A PR that changes auth, money, or infra carries a rollback note.

---

## 4. Phase 0 unblocking (current priority)

The repository has documentation only. Phase 0 needs source. Acceptable unblock paths, in order of preference:

1. Owner pushes the real monorepo (backend, apps, contracts, deploy) to the authorized repository.
2. Owner provides the path to an existing local checkout to import.
3. Owner provides an alternate repository URL that contains the source.

Until one exists, Phase 0 stays **Blocked**; only document-level work (guide consistency, this package, inventory) may proceed. Do not scaffold a fake backend to satisfy a gate — a stub repository is not the product and would poison every later audit.

---

## 5. Per-phase working rules

1. Restate the phase goal in one sentence and list files to touch before editing.
2. Audit first: every task starts from an evidence record, not a ticket description.
3. Change the smallest surface; add the test that fails without the change.
4. Run the repository's real commands from the correct directory.
5. Update the matching guide part in the same PR when behavior or contract changes.
6. Write gate evidence to `docs/production-guide/evidence/<item-id>.md` (commit SHA, CI run, commands, results, manual verification, rollback note, timestamp).
7. Update `SESSION-STATE.md` and `CHANGELOG.md`.

A phase closes only with gate evidence — local green alone is not closure.
