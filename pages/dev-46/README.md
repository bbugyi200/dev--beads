# Bead: dev-46 — sase-bob: a card stays Failed while a retried epic phase is working

[Bead Pages](../README.md) / dev-46

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 01:13:37 EST

## Description

Listed as a follow-up in the plan of epic dev-3m.1 ("Left out") and filed by its land agent.

A Bob task can run as an epic. When one phase fails and nothing else is running, the Agent Card
turns Failed. If that phase is then started again, the card stays Failed the whole time it works.
It only changes at the end, when the task's return arrives within seven days.

A Failed card also offers Run again, which cancels the open bead. SASE then stops every agent on
it, so pressing it here would stop healthy work.

dev-3m.1 fixed the same problem for a failed worker. It does not help here, because the task's
bead keeps its assignee: only the phase's own bead is worked on again.

What is already there to build on:

- `bob agents update --resume <agent>` moves a Failed card back to an active state (bob-cli
  bb22b20f1). It was kept general enough for this case.
- `Ledger.take_over` in sase-bob is the only move from failed to launched. It replaces the worker
  and its run, so a retried phase probably needs a variant that keeps them.

Whether the card should turn Failed at all while a retry is pending is discussed in
research:202612/bob_agent_status_after_phase_retries__cdx.md.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/harvest.py (_is_followed, _follow_new_worker)`

Reproduced on sase-bob main ab41eb9 with the harness of `tests/test_harvest.py`:

1. Claim and launch a plan request, then add an epic with one phase
   (`_seed_plan_epic`, `_seed_plan_phase`).
2. Seed the phase as `failed` and the land agent as waiting, then harvest. The card and the
   ledger say `failed`, `phase failed`.
3. Seed the phase as `running` and harvest twice. Both still say `failed`, `phase failed`.


Bryan sees a failure where work is going on, and Run again on that card would cancel the bead and stop the retried phase.

## References

- [research:202612/bob\_agent\_status\_after\_phase\_retries\_\_cdx.md](https://github.com/bbugyi200/dev--research/blob/HEAD/202612/bob_agent_status_after_phase_retries__cdx.md)

## Lineage

```mermaid
flowchart TD
    n0["dev-46: sase-bob: a card stays Failed while a retried epic phase is working [open]"]
```
