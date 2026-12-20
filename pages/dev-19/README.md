# Bead: dev-19 — bob-plugins: api.taskLinks typed keystrokes p95 perf test intermittently exceeds 12 ms

[Bead Pages](../README.md) / dev-19

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 18:01:17 EST

## Description

Proposed by dev-z.4.1.10 (note 1) while landing epic dev-z.4.1.

`scripts/test-block-id-prompt-task-links-api-performance.cjs:155`, test "api.taskLinks typed keystrokes p95 takes at most 12 ms over 5,000 tasks", failed at 22.9 ms during `npm test` (monitor a3w5exb96pm1) and at 21.07 ms on the first `npm run test:perf` retry, then passed at 7.11 ms on the next retry with all 55 perf tests green.

On unchanged bob-plugins 8f080785 the isolated file passed at 6.32 ms. On clean 17a5458d it passed at 7.16 ms isolated and 7.79 ms in the suite. The phase changed neither block-id-prompt nor the benchmark, so the fail rate looks load-dependent: roughly 2 of 4 suite-level runs failed, and every isolated or serial rerun passed.

---

\## Flake report

- **Test:** `scripts/test-block-id-prompt-task-links-api-performance.cjs::api.taskLinks_typed_keystrokes_p95`
- **Repro:** `cd bob-plugins && npm test   # or: npm run test:perf`

Proposed by dev-z.4.1.10 (note 1) while landing epic dev-z.4.1.

`scripts/test-block-id-prompt-task-links-api-performance.cjs:155`, test "api.taskLinks typed keystrokes p95 takes at most 12 ms over 5,000 tasks", failed at 22.9 ms during `npm test` (monitor a3w5exb96pm1) and at 21.07 ms on the first `npm run test:perf` retry, then passed at 7.11 ms on the next retry with all 55 perf tests green.

On unchanged bob-plugins 8f080785 the isolated file passed at 6.32 ms. On clean 17a5458d it passed at 7.16 ms isolated and 7.79 ms in the suite. The phase changed neither block-id-prompt nor the benchmark, so the fail rate looks load-dependent: roughly 2 of 4 suite-level runs failed, and every isolated or serial rerun passed.

## Lineage

```mermaid
flowchart TD
    n0["dev-19: bob-plugins: api.taskLinks typed keystrokes p95 perf test intermittently exceeds 12 ms [open]"]
```
