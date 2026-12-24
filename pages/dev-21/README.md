# Bead: dev-21 — bob-plugins: npm test never runs two test files, and nothing checks the hand-kept lists

[Bead Pages](../README.md) / dev-21

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1t.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 21:53:22 EST

## Description

Proposed by dev-1t.1.2 (#6) and confirmed by the dev-1t.1 land agent at 99a81b61. Not caused by that epic.

The `test:unit` and `test:perf` scripts in `package.json` name every test file by hand. Two files were never added, so `npm test` never runs them:

- `scripts/test-ledger-tools-record-sheet-beats.cjs` (added in 0e7a99df)
- `scripts/test-ledger-tools-universal-snapshots-landing.cjs` (added in aa9b0421)

Both pass today, 12 tests in all.

Fix: add both files, then add a test that fails when a `scripts/test-*.cjs` file is in neither list. Four files need an exemption because they are not unit tests: `test-ledger-tools-fakenode-inspect-child.cjs` is a helper, and `test-obsidian-perf-smoke.cjs`, `test-obsidian-task-cycle-settle-e2e.cjs` and `test-obsidian-task-settle-undo.cjs` do not use `node:test`.

---

\## Bug

- **Location:** `bob-plugins package.json, scripts test:unit and test:perf`

Compare scripts/test-*.cjs with the names in test:unit and test:perf. The two files are in neither.

A regression in the Beats sheet or universal snapshots that only these tests cover would go unnoticed.

## Lineage

```mermaid
flowchart TD
    n0["dev-21: bob-plugins: npm test never runs two test files, and nothing checks the hand-kept lists [open]"]
```
