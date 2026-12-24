# Bead: dev-1z — bob-plugins: CPU-budget tests for the nav tree and editor updates fail on a busy machine

[Bead Pages](../README.md) / dev-1z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1t.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 21:52:57 EST

## Description

Proposed by dev-1t.1.1 (#4), dev-1t.1.2 (#7) and dev-1t.1.4 (#2), and reproduced by the dev-1t.1 land agent. Not caused by that epic.

Several bob-plugins CPU-budget tests compare measured CPU time with a fixed limit. On a busy apollo the same work costs more CPU time, so they fail on trees that did not change the code under test:

- `scripts/test-ledger-tools-nav-groups-tree-performance.cjs`: "tree index builds 8,000 files within 30 ms best-of-5 CPU".
- `scripts/test-editor-update-cpu-performance.cjs`: "synthetic editor updates fit CPU budgets", "expanded editor workload registers and paints migrated renderer families", and "ANSWERED pills cost one text check per document version in a note without an answer".

dev-19 tracks the same symptom in the `api.taskLinks` benchmark.

One way to fix this: time a fixed reference workload in the same process and scale each budget by it, or skip the budget with a clear message when the reference shows a busy machine. Keep the tests able to catch a real slowdown.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-nav-groups-tree-performance.cjs::tree_index_builds_8,000_files_within_30_ms_best-of-5_CPU`
- **Repro:** `npm run test:perf, while other work keeps the machine at load 24 or more`

The epic's tree (99a81b61) and its base (bc37a7d0), run at the same moment on apollo (16 CPUs, load 24 to 31):

| Test | Epic's tree | Base |
| --- | --- | --- |
| tree index, 10 paired runs | 10 failed, 32.0 to 39.2 ms | 10 failed, 30.2 to 37.2 ms |
| ANSWERED pills, 10 paired runs | 3 failed | 1 failed |
| synthetic editor updates, 1 run | failed, best 17.50 ms against 12.5 | failed, best 15.69 ms |
| expanded workload, cursor+scroll, 1 run | failed, best 60.30 ms against 54 | failed, best 59.68 ms |

dev-1t.1.4 and dev-1t.1.5 each had all 66 perf tests pass on nearly the same code. test:perf already runs one file at a time, so the load comes from other work on the machine.

## Lineage

```mermaid
flowchart TD
    n0["dev-1z: bob-plugins: CPU-budget tests for the nav tree and editor updates fail on a busy machine [open]"]
```
