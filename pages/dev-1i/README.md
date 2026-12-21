# Bead: dev-1i — sase-bob: dispatch pause and resume fail at once when a tick holds the ledger lock

[Bead Pages](../README.md) / dev-1i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1g--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md) · **Size:** small
**Created:** 2026-12-21 17:04:00 EST

## Description

Found while diagnosing the failed dev-1g rollout gate on athena (2026-12-21).

ROOT CAUSE: `pause_dispatch` and `resume_dispatch` in `src/bob_sase/harvest.py` call `open_ledger(env)` with the default `wait_seconds=0`. That default is meant for ticks, which must exit at once; launch-gate and claim commands already pass a wait. Ticks run about once a minute and were sampled holding `dispatch.lock` for 17 to over 30 seconds at a time, so a single pause or resume can easily fail with `another process holds the dispatch ledger lock`. The hint printed with it (`a dispatch tick is already running; this one exits`) is written for ticks.

FIX: pass a wait longer than a normal tick to both calls, print a hint suited to a human command when the wait runs out, and test both commands against a held lock.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/harvest.py pause_dispatch, resume_dispatch`

While a dispatch tick is running, run: sase bob dispatch resume --reason test. It exits nonzero with 'another process holds the dispatch ledger lock'. Seen in the dev-1g rollout gate output.

Anyone pausing or resuming intake, by hand or from a gate. A failed pause is worse than a failed resume, since intake keeps running.

## Lineage

```mermaid
flowchart TD
    n0["dev-1i: sase-bob: dispatch pause and resume fail at once when a tick holds the ledger lock [open]"]
```
