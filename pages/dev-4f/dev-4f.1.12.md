# Bead: dev-4f.1.12 — Follow a swarm on one card (sase, sase-bob)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.12` · **Size:** medium
**Created:** 2026-12-30 16:19:55 EST · **Closed:** 2026-12-31 11:50:47 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

track: one agent note per swarm with progress, questions from any member, a named failure, and recovery after a retry.

## Notes

[2026-12-31T16:50:42Z · dev-4f.1.12] HANDOFF for dev-4f.1.13 (proof): (1) sase-bob now counts a sase without sase.agent.host_completion.lookup_task_swarm as unable to plan swarms, so doctor reports an error and swarm blocks are refused until the host sase has this phase. Update sase before bob. (2) The member stage is in bob_sase/task_swarm.py (swarm_stage), and harvest._map_swarm calls it. (3) Tests use fakes and real artifact records. No live swarm has been followed yet, so the proof should watch one card go Queued, 0 of n, 1 of n, landing, Review, plus one failed member retried with `sase bead work <bead>`. (4) The added land agent is recognised by its short name `land` only to show "landing". Ownership always comes from the recorded swarm_owner.

[2026-12-31T16:50:47Z · dev-4f.1.12] sase: added lookup_task_swarm(bead_id) and observe(swarms=...), which return the recorded owner and each member with its host verdict (retries fold into the planned member, declared swarms give None, unreadable or disagreeing records name no owner), with the host-completion reference page. sase-bob: one card follows the members until the owner starts and then the owner (progress, questions before failures, named failure with the exact retry command, Failed back to Running on a newer run of the failed member); drop, cancel and logged runs account for every member; docs/dispatch.md. Tests cover every table row, both kinds of retry, a failure while another member asks, unreadable swarm, bead store and index, a cancel in each stage, drop, logged run, plan with child epic and an outside takeover. `sase tool run check` passed in sase (run f11bb75650bae1024acb9b11dade34a6) and sase-bob (run 2bae611a6a0d588bdc41e21a812c648a). Not run against a live swarm: that is dev-4f.1.13.

## Dependencies

- **Depends on:** [dev-4f.1.11](dev-4f.1.11.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.13](dev-4f.1.13.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.12](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.12/README.md) | [dev-4f.1.12](dev-4f.1.12.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.11][1] | Write the handoff for the next phase | 1 |
| read-by | [agent:dev-4f.1.12][2] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4f.1.13][3] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4s.1.2][4] | Check sponsor intent and overlapping swarm work before implementing dev-4s.1.2 | 1 |
| read-by | [agent:dev-4s.1.8][5] | Neighbor epic also touches agent pages | 1 |
| read-by | [agent:dev-4s.1.9][6] | It changes sase-bob tracking | 1 |
| read-by | [agent:dev-4s.final][7] | Follower display overlaps the swarm lookup phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.12/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.2/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.8/README.md
[6]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.9/README.md
[7]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.final/README.md

<!-- sase:referenced-by:end -->
