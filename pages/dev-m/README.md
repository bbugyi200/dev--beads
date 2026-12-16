# Bead: dev-m — sase: axe maintenance enter cannot hold from a shell; it records the CLI's own PID, so the next tick clears it as stale

[Bead Pages](../README.md) / dev-m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** small
**Created:** 2026-12-15 23:02:35 EST

## Description

\## Bug

- **Location:** `src/sase/axe/maintenance.py start_maintenance / clear_stale_maintenance`

Source: dev-1.2 note #4, handed off as tailnet-34.4 PROPOSED FOLLOW-UP note #4.

Run `sase axe maintenance enter --reason x` from a shell, then wait one axe tick: the marker is gone.

Root cause, confirmed in source by the tailnet-34 land agent:

- `start_maintenance()` in `src/sase/axe/maintenance.py` records `"pid": os.getpid()`, which is the short-lived CLI process (called from `src/sase/main/axe_handler.py`).
- `clear_stale_maintenance()` clears any marker whose PID is no longer running.

So the hold ends as soon as the CLI exits. dev-1.2 and tailnet-34.2 both had to hold maintenance from a long-lived holder process that called `start_maintenance` from its own PID.


Operators cannot freeze axe from a shell or a gate command without writing a holder process. Fix by recording a holder or lease that outlives the CLI (for example an explicit owner PID or an expiry), or by adding a blocking hold subcommand.

## Lineage

```mermaid
flowchart TD
    n0["dev-m: sase: axe maintenance enter cannot hold from a shell; it records the CLI's own PID, so the next tick clears it as stale [open]"]
```
