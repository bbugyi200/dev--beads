# Bead: dev-1q — bob-plugins: cabinets fallback paint test fails when its 20 ms sleep overshoots under load

[Bead Pages](../README.md) / dev-1q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.land/README.md) · **Size:** small
**Created:** 2026-12-22 01:03:37 EST

## Description

The test asserts zero paints 20 ms after arming a 5 ms fallback timer, then one paint 80 ms later. On a busy host the 20 ms sleep overshoots, the fallback has already used up its waits, and the paint has landed.

Both sleeps are real time in `scripts/test-ledger-tools-cabinets-perf.cjs` (line 215 on). Driving the fallback with a fake clock, or waiting on its state instead of on elapsed time, would remove the race. The code under test is in `plugins/bob-ledger-tools/src/240wd-plugin-cabinet-view.js`.

Found by the dev-z land agent. The test and code date from 2026-11-27, before that epic.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-cabinets-perf.cjs::fallback-waits-while-the-stack-is-mounted`
- **Repro:** `seq 24 | xargs -P 24 -I{} node --test --test-name-pattern="fallback waits while the stack is mounted" --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinets-perf.cjs`

bob-plugins 5b6fb996 on athena, tree unchanged. Failed once in the unit suite at concurrency 20 (`1 !== 0` at line 228), passed when its file ran as its own process, then failed 1 of 24 parallel runs of this one test at load 31 on 64 CPUs.

## Lineage

```mermaid
flowchart TD
    n0["dev-1q: bob-plugins: cabinets fallback paint test fails when its 20 ms sleep overshoots under load [open]"]
```
