# TOKEN AND CONTEXT CONTROL — Nexus

Purpose: read the repository once, remember it structurally, and spend context on implementation — not on re-reading.

---

## 1. One inventory, many sessions

- Walk the tree once per baseline and write `REPOSITORY-INVENTORY.md` with: path, module, dependency, test coverage, one-line purpose.
- Maintain the per-domain coverage matrix there; update rows, do not re-walk the whole tree.
- Re-walk only when the tree changes materially (new top-level directory, new service, new migration set) or when the inventory contradicts what you observe.
- If a new commit lands, diff the tree (`git diff --stat <old>..<new>`) against the inventory instead of re-reading everything.

---

## 2. Read order

1. File tree (from the inventory).
2. `AGENTS.md` and the relevant guide part.
3. Interfaces only: GraphQL SDL fields, handler signatures, repository methods, migration DDL headers.
4. The implementation behind those interfaces.
5. Direct callers.
6. Tests for that behavior.
7. Related migrations.
8. Broader dependencies — only after the above.

Prefer: targeted ranges, symbol search, function-level reads, `git diff`, test names. Avoid: whole generated files, whole guide parts when one section answers the question, re-reading a file because you forgot its content — take a note instead.

---

## 3. Context budget (planning targets)

| Share | Use |
|---|---|
| ~20% | Project context: invariants, contracts, the active domain |
| ~50% | Active implementation: the files being changed and their callers |
| ~20% | Tests and evidence: commands, output, failures |
| ~10% | Handoff: state, next action, blockers |

When context runs low:

1. Stop expanding scope.
2. Write `SESSION-STATE.md` with the current phase, task, files inspected, files changed, test results, known failures, and exactly one next action.
3. Record exact paths and line ranges — not summaries of them.
4. Resume from that file; do not rebuild context from scratch.

---

## 4. What to keep in memory versus in files

In files (persistent, shared):

- audit findings and their evidence;
- decisions and open questions;
- the file index and coverage matrix;
- changelog of real changes;
- session handoff.

In the working context only:

- the current diff;
- the test output you are about to act on;
- hypotheses you have not verified.

Never treat a previous session's summary as evidence. Verify the file, symbol, or command output before acting on it. The repository is the source of truth; agent memory is not.

---

## 5. Evidence references

Every finding and every claim in a report cites repository-relative path + symbol + line range + command or test. Capture the line range at the time you read it. If the file changed later, re-anchor or mark the reference stale — never invent a number.

---

## 6. Session close checklist

- [ ] `SESSION-STATE.md` updated: phase, task, inspected, changed, tests, failures, next action.
- [ ] `AUDIT-REPORT.md` updated with new findings and statuses.
- [ ] `CHANGELOG.md` updated with real changes and their tests.
- [ ] `REPOSITORY-INVENTORY.md` updated if the tree changed.
- [ ] Scratch files removed; worktree contains only intended changes.
- [ ] Report issued in the format from `MASTER-INSTRUCTIONS.md` §5.
