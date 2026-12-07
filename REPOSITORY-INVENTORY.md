# REPOSITORY INVENTORY — Nexus

Persistent file index and coverage matrix. Update by diff, not by re-walking the tree (see `TOKEN-CONTROL.md`). Machine-readable basics: repository-relative path, kind, module, purpose.

**Baseline:** `main` @ `691f456` + working-tree changes, 2026-12-07. Counts: 47 files tracked at HEAD; 11 new files in `NEXUS-AGENT-EXECUTION/` (working tree, uncommitted). `docs.zip` exists on disk but is ignored and untracked.

---

## 1. Documentation — production guide

| Path | Purpose | Tests |
|---|---|---|
| `AGENTS.md` | normative operating rules, invariants, commands, DoD | — |
| `docs/production-guide/00-INDEX.md` | master index, decision register, conventions | — |
| `docs/production-guide/01-PRODUCT-ARCHITECTURE.md` | tiers, topology, ADRs, request flows, NFRs | — |
| `docs/production-guide/02-DEVELOPMENT.md` | repo layout, local setup, migrations, commands | — |
| `docs/production-guide/03-DATABASE.md` | DDL `012`–`019`, roles, RLS, triggers, backup | — |
| `docs/production-guide/04-BACKEND.md` | auth, feeds, chat, media, ledger, outbox, jobs | — |
| `docs/production-guide/05-API-CONTRACT.md` | GraphQL SDL, errors, pagination, rate limits | — |
| `docs/production-guide/06-FLUTTER-APP.md` | app architecture, offline, tier gating, signing | — |
| `docs/production-guide/07-SUPER-DASHBOARD.md` | modules, RBAC, audit; Flutter Web stack (D-022) | — |
| `docs/production-guide/08-SECURITY-PRIVACY.md` | threat model, tokens, privacy, incidents | — |
| `docs/production-guide/09-INFRASTRUCTURE-CICD.md` | Nginx, systemd, Postgres/Redis, CI, deploy | — |
| `docs/production-guide/10-OPERATIONS-RUNBOOKS.md` | SLOs, alerts, runbooks (RB-xx) | — |
| `docs/production-guide/11-MONETIZATION-LEDGER.md` | points, vouchers, boosts, reconciliation | — |
| `docs/production-guide/12-ANALYTICS-GROWTH.md` | events, KPIs, dashboards | — |
| `docs/production-guide/13-QA-RELEASE-GATES.md` | test requirements, G0–G8, evidence | — |
| `docs/production-guide/14-APP-STORE-LAUNCH.md` | Play/App Store procedures, D-021 | — |
| `docs/production-guide/15-LAUNCH-POSTLAUNCH.md` | T−21→T+30, go/no-go, support | — |
| `docs/production-guide/16-PERPLEXITY-GUIDE.md` | Burmese guide for the external reviewer | — |

There is no `docs/production-guide/evidence/` directory yet. Gate evidence files do not exist.

## 2. Specs, plans, UX references

| Path | Kind | Use |
|---|---|---|
| `README.md` | readme | repository entry point |
| `Nexus Production Upgrade Plan — Premium Android.md` | plan | phases, performance targets (secondary; `AGENTS.md` outranks) |
| `NEXUS-v7-PRODUCTION-SPEC-GAPS.md` | spec | historical gap report; Firebase option void (D-004) |
| `NEXUS-v1-USABILITY-TEST.md` | test sheet | capture rows T1–T7; results empty |
| `nexus-v15-production-blueprint.md` | blueprint | UX intent only |
| `Guide က Developer .txt` | notes | developer notes, not authoritative |
| `nexus-social-shell-v6 … v16(.min).html` | prototypes (22 files) | UX reference only — never shipped, embedded, or ported |
| `logo.png` | asset | brand asset |

`docs.zip` is present locally but is not repository content: `.gitignore:31` (`*.zip`) excludes it and it is untracked. Never cite it as evidence.

## 3. Agent execution package

| Path | Purpose |
|---|---|
| `NEXUS-AGENT-EXECUTION/MASTER-INSTRUCTIONS.md` | identity, authority, hard rules, reporting |
| `NEXUS-AGENT-EXECUTION/PROJECT-CONTEXT.md` | architecture, contracts, invariants, commands |
| `NEXUS-AGENT-EXECUTION/AUDIT-RULES.md` | audit method, severity, evidence standard |
| `NEXUS-AGENT-EXECUTION/EXECUTION-PLAN.md` | phases, gates, PR slicing |
| `NEXUS-AGENT-EXECUTION/TOKEN-CONTROL.md` | context budget and read strategy |
| `NEXUS-AGENT-EXECUTION/GITHUB-PR-RULES.md` | branch, commit, PR, access handling |
| `NEXUS-AGENT-EXECUTION/ACCEPTANCE-CRITERIA.md` | DoD, gates, performance targets |
| `NEXUS-AGENT-EXECUTION/SESSION-STATE.md` | handoff state |
| `NEXUS-AGENT-EXECUTION/AUDIT-REPORT.md` | findings and evidence |
| `NEXUS-AGENT-EXECUTION/CHANGELOG.md` | real changes and tests |
| `NEXUS-AGENT-EXECUTION/REPOSITORY-INVENTORY.md` | this file |

None of these files execute; they are instructions and records. They must never contradict `AGENTS.md`.

## 4. Expected-but-absent paths

Every path below is referenced by the guide or `AGENTS.md` and does **not** exist. This is the Phase 0 gap list.

| Path | Expected content | Blocking finding |
|---|---|---|
| `go.work`, `backend/go.mod` | Go workspace and module | R-01 |
| `backend/cmd/{bff,social,dating,worker,admin,migrate,seed,vouchers}` | service entrypoints | R-01 |
| `backend/internal/{auth,identity,feed,posts,chat,media,ledger,market,dating,moderation,outbox,config}` | domain packages | R-01 |
| `backend/migrations/` | DDL `012`+ | R-03 |
| `backend/graphql/` | gqlgen bindings | R-04 |
| `contracts/` | SDL, persisted operations, JSON schemas | R-04 |
| `apps/mobile/` (`lib/{app,core,features,graphql,l10n}`, `test/`, `integration_test/`, `android/`, `pubspec.yaml`) | Flutter Android app | R-01 |
| `apps/dashboard/` (`lib/{app,core,features,graphql}`, `test/`, `integration_test/`, `pubspec.yaml`) | Flutter Web dashboard | R-01 |
| `deploy/` (`docker-compose.dev.yml`, nginx, systemd, scripts) | local and production deploy | R-05 |
| `scripts/preflight.sh`, `scripts/check-generated.sh`, `scripts/smoke.sh` | repo checks | R-05 |
| `.github/workflows/ci.yml` | CI | R-02 |
| `docs/production-guide/evidence/` | gate evidence files | R-02 |

## 5. Coverage matrix (Phase 0)

Status vocabulary: Implemented / Partial / Missing / Unverified. Everything is `Missing` because no source exists; `Unverified` is not used — there is nothing to verify.

| Domain | Schema | API | Domain logic | Mobile | Dashboard | Tests | Status |
|---|---|---|---|---|---|---|---|
| Authentication and identity | Missing | Missing | Missing | Missing | Missing | Missing | Missing |
| Profiles and settings | Missing | Missing | Missing | Missing | Missing | Missing | Missing |
| Feed and discovery | Missing | Missing | Missing | Missing | — | Missing | Missing |
| Posts, composer, media | Missing | Missing | Missing | Missing | — | Missing | Missing |
| Comments, reactions, follows | Missing | Missing | Missing | Missing | — | Missing | Missing |
| Messaging and notifications | Missing | Missing | Missing | Missing | — | Missing | Missing |
| Business profiles and verification | Missing | Missing | Missing | Missing | Missing | Missing | Missing |
| Points, ledger, boosts | Missing | Missing | Missing | Missing | Missing | Missing | Missing |
| Dating and matching | Missing | Missing | Missing | Missing | — | Missing | Missing |
| Moderation and reporting | Missing | Missing | Missing | — | Missing | Missing | Missing |
| Admin dashboard | — | Missing | Missing | — | Missing | Missing | Missing |
| Media processing | Missing | Missing | Missing | — | — | Missing | Missing |
| Infrastructure and operations | Missing | — | Missing | — | — | Missing | Missing |

Update a cell only with evidence, and record the finding that justifies the change in `AUDIT-REPORT.md`.
