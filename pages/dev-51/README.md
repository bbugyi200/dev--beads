# Bead: dev-51 — sase: a bead counts as free while another agent launched for it is still queued

[Bead Pages](../README.md) / dev-51

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-50](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50/README.md) · **Size:** large
**Created:** 2026-12-31 14:06:25 EST

## Description

SASE decides whether a new agent may take a bead over by looking at the bead's assignee.
An agent that was launched for the bead under another name, and has not claimed it yet, is
not seen. So two agents can be started for one bead, and the second is only stopped when
it tries to claim.

`sase bead work <task-id>` does not have this gap. It uses
`preview_bead_work_launch_selection`, which finds agents by the bead they were launched
for.

Take care with the fix: two queued agents that see each other must not both refuse. One of
them has to win, for example the one that was launched first.

Found while planning dev-50, which gives `sase bead work <plan_file>` its own check. That
does not cover `sase plan approve` or a typed `%id(bead=...)`.

---

\## Bug

- **Location:** `sase src/sase/bead/takeover.py (_read_verdict), src/sase/agent/bead_takeover.py (refuse_held_bead)`

Seen on athena on 2026-12-31 with sase 6c5051819e (read-only checks):

1. Task `sase-2a8` is in progress and assigned to agent `sase-2a8`, which is dead.
2. Agent `1px` was started with `%id(bead=sase-2a8)` and is queued.
3. `check_bead_takeover` for `sase-2a8` with an anonymous claimer returns
   `action='takeover'`, reason `stranded`, and no holder.
4. `sase plan approve ~/.sase/plans/202612/stats_range_yesterday.md --dry-run` exits 0 and
   offers a new coder on `sase-2a8`, without a word about `1px`.
5. `sase bead work sase-2a8 --dry-run` does find `1px` and says that a real launch would
   start no agent.


Anyone who approves a plan or types %id(bead=...) while an agent for that bead is queued. The second agent takes a queue place and a workspace, then fails at its claim.

## Lineage

```mermaid
flowchart TD
    n0["dev-51: sase: a bead counts as free while another agent launched for it is still queued [open]"]
```
