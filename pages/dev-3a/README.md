# Bead: dev-3a — sase-bob: a reserved task whose bead store won't open is put off forever without a warning

[Bead Pages](../README.md) / dev-3a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-38](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-38/README.md) · **Size:** medium
**Created:** 2026-12-28 18:14:35 EST

## Description

A reserved request whose project's bead store cannot be opened is deferred on every tick, with no limit
and no warning. The person who tagged the task sees nothing.

- `Drafter._guarded` in `src/bob_sase/draft.py` catches `SaseApiError` and only adds to `deferred`.
- `_run_stages` in `src/bob_sase/tick.py` does not count `deferred` or `stores_failed` as a problem, so
  the tick ends as `outcome=no_op reason=quiet` with `errors=0`.
- `sase bob doctor` and `sase bob dispatch` never mention either count. Doctor showed 0 errors.
- `sase bob scan --dry-run` said "would launch", because it does not open the bead store.
- The error text is dropped, so the cause was found only by reading git and lease logs by hand.

Seen on the Mac on 2026-12-28: one bob-cli task stayed `reserved` from 16:35 to after 18:12 over 96
store openings, all failed.

Possible fix: record the class and time of a request's last deferral; after a few minutes, write a
warning row on the task and make doctor report the project whose store does not open.

---

\## Bug

- **Location:** `src/bob_sase/draft.py (Drafter._guarded), src/bob_sase/tick.py (_run_stages)`

Tag a task #agent for a project whose operational lease fails on this machine. The tick reserves it, then reports deferred=1 stores_failed=1 with outcome=no_op reason=quiet on every pass. sase bob doctor shows 0 errors.

The person waits for an agent that never starts, and no command or card says why.

## Lineage

```mermaid
flowchart TD
    n0["dev-3a: sase-bob: a reserved task whose bead store won't open is put off forever without a warning [open]"]
```
