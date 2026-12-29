# Bead: dev-40 — sase: a launch refused before any agent starts is held as launch unproven, with no reason shown

[Bead Pages](../README.md) / dev-40

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.dev-3y](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.kellys_mbp.dev-3y/README.md) · **Size:** large
**Created:** 2026-12-29 14:14:55 EST

## Description

An approved launch whose block fails to compile is held as `launch unproven`, and nothing
on the task, card or alert says why. The reason is only in the proc log on the launching
machine.

Seen on sase-27p: `sase bead work` ran for about 6 seconds and exited 1 with a compile error
before it launched an agent. The reservation stayed `submitted`, so Bob showed
`Held · launch unproven` and the alert said only "Nothing relaunches."

The hold itself is right for a lost launch: exit status alone does not prove that no agent
started. This case is different, because the launcher knows that it refused before launching.

Suggested fix: compile the block before the reservation is submitted, or let the launcher
record a "refused before launch" result with its reason. Then release the reservation, as
`TaskLaunchBlocked` already does, and show the reason in Bob.

---

\## Bug

- **Location:** `sase src/sase/scripts/_bead_task_triage_admission.py (_apply_admit); sase-bob src/bob_sase/harvest.py (_reconcile_in_flight)`

Grant an approved launch for a `bob` bead whose `sase_block` cannot compile, such as one
with two `%m` directives. The proc exits 1, `sase bead approved-launch status --json` keeps
the reservation `submitted`, and the next harvest writes `held / launch unproven`.
Compare `_apply_admit` in `src/sase/scripts/_bead_task_triage_admission.py`, which releases
only on `TaskLaunchBlocked`, with `_reconcile_in_flight` in sase-bob `harvest.py`.


Every approved launch that fails validation needs a person to read a remote log and resolve it by hand.

## Lineage

```mermaid
flowchart TD
    n0["dev-40: sase: a launch refused before any agent starts is held as launch unproven, with no reason shown [open]"]
```
