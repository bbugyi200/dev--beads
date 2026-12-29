# Bead: dev-35.1.3 — bob agents drop --log

[Bead Pages](../README.md) / [dev-35.1](dev-35.1.md) / dev-35.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.plan.md) · **Assignee:** `dev-35.1.3` · **Size:** medium
**Created:** 2026-12-28 14:22:45 EST · **Closed:** 2026-12-28 19:58:41 EST
**Plan:** [202612/obsidian\_agent\_log.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_agent_log.md)

## Description

log_run: add --log and --keep-recipe to bob agents drop, behind the agents.run_log switch, as a crash-safe local write.

## Notes

[2026-12-29T00:58:28Z · dev-35.1.3] For later phases (bob-cli): drop -a STEM --log/-l [--keep-recipe/-k]; core in src/native/agents/log_run.rs. JSON adds log {task, line, stamp, result, entry: added|present|deleted, recipe: saved|copied|not_saved|none, task_recipe: removed|kept|none, may_be_running, owner}. Codes: run_log_off, run_manual, run_not_started, agent_not_linked, redo_pending, state_conflict, task_closed, task_not_found, ambiguous_note/task, note_queue_pending (exit 1), stale_note (exit 1; run it again to finish). The note keeps its state until the owner settles it, so read logged_at for "logged". --expect-state is ignored once a run is logged. A run in review or review_thin always counts as started. The run must still be linked on its task line. docs/agents.md#drop-log has the tables.

[2026-12-29T00:58:32Z · dev-35.1.3] For phase card: (1) no bob JSON reports agents.run_log; only the config file or the run_log_off refusal says that it is off. (2) A plain d removes the block that ran even when a new #agent tag is already on the line, as the plan table says; pass --keep-recipe there if that tag should reuse the recipe.

[2026-12-29T00:58:36Z · dev-35.1.3] PROPOSED FOLLOW-UP: a run claimed without a SASE block can get a later draft in its Agent Log entry — the note has no recipe key then, which looks the same as a run claimed before Bob saved blocks, so drop --log copies the block that the task has now (the task keeps it). A marker written at claim for "had no block" would tell them apart; it changes the shared contract, so it was left alone.

[2026-12-29T00:58:41Z · dev-35.1.3] bob agents drop --log and --keep-recipe work behind agents.run_log (off by default); plain drop is unchanged. Verified: sase tool run check passed (run a2aa0f7d875c019d859e3b69ff2b43f4) and just docs-check passed. Tests cover each refusal, each row of the recipe table, a crash after each write and the repeat, two links on one line, CRLF, a task inside its own agent note, a queued change, and a run from claim to log to settled. No vault and no memory notes touched.

## Dependencies

- **Depends on:** [dev-35.1.1](dev-35.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [dev-35.1.2](dev-35.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [dev-35.1.8](dev-35.1.8.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-35.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.3/README.md) | [dev-35.1.3](dev-35.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-35.1.3][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-35.1.5][2] | Sibling phase status and notes | 1 |
| read-by | [agent:dev-35.1.8][3] | Need landed notes from dependency phases | 1 |
| read-by | [agent:dev-35.1.9][4] | See what earlier phase landed and its notes | 1 |
| read-by | [agent:dev-35.1.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.8/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.9/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.1.land.md

<!-- sase:referenced-by:end -->
