# Bead: dev-35.1.4 — Bob reports logged runs

[Bead Pages](../README.md) / [dev-35.1](dev-35.1.md) / dev-35.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.plan.md) · **Assignee:** `dev-35.1.4` · **Size:** medium
**Created:** 2026-12-28 14:22:45 EST · **Closed:** 2026-12-28 19:56:11 EST
**Plan:** [202612/obsidian\_agent\_log.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_agent_log.md)

## Description

requests: report logged_runs on each request, keep logged agent notes pointing at a moved task, and give waiting tasks an agent_logged reason, in bob-cli.

## Notes

[2026-12-29T00:56:02Z · dev-35.1.4] For phases next_run and card: requests[].logged_runs[] (bob-cli, always present, schema 3 and 4) has stem, path, agent, bead, project, visibility, owner, logged_at, log_settled_at, state, logged_state, outcome, summary, verify, evidence [{text, link: {status, url, label, project} or null}], entry. Keys shared with the agent note keep its names, so the check is "verify". state is the state now (dropped once settled); logged_state is the state the run had when logged. A run is held while log_settled_at is null; owner is the machine to name. entry:false means unsettled with no entry, so it can hold but not unlock. An entry whose agent note is missing or damaged is left out, with a warning. Wait reason agent_logged also applies when the link is still on the line but the note has logged_at (a cut-short log write); vector AW31 pins this for the plugin twin.

[2026-12-29T00:56:06Z · dev-35.1.4] PROPOSED FOLLOW-UP: agent notes of a nested task do not follow a move or archive of its parent — bob task move and the archive re-point agent notes only for the moved root task, so a child task that has its own agent link or Agent Log keeps a stale task: link, and its logged runs then drop out of logged_runs. This was already so for linked agents (found by reading task_move/plan.rs and collect_done/plan.rs, not run).

[2026-12-29T00:56:11Z · dev-35.1.4] bob-cli: every request record has logged_runs; moves, archives and changed block IDs re-point logged agent notes; waits have agent_logged. Verified: sase tool run check succeeded (run 879d2feb1414bef38e9b782e08e2fe0e). After it only test data and a comment changed; the 131 affected tests, cargo fmt --check and just docs-check passed again. Tests cover matched and unmatched pairs, a deleted entry, several runs, a moved task with a new block ID, an archived task and its live double, and wait vector AW31.

## Dependencies

- **Depends on:** [dev-35.1.1](dev-35.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [dev-35.1.2](dev-35.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [dev-35.1.6](dev-35.1.6.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [dev-35.1.8](dev-35.1.8.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-35.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.4/README.md) | [dev-35.1.4](dev-35.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-35.1.3][1] | Sibling requests status | 1 |
| read-by | [agent:dev-35.1.4][2] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-35.1.5][3] | Sibling phase status and notes | 1 |
| read-by | [agent:dev-35.1.6][4] | Sibling phase notes | 2 |
| read-by | [agent:dev-35.1.8][5] | Need landed notes from dependency phases | 1 |
| read-by | [agent:dev-35.1.9][6] | See what earlier phase landed and its notes | 1 |
| read-by | [agent:dev-35.1.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.5/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.6/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.8/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.9/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.1.land.md

<!-- sase:referenced-by:end -->
