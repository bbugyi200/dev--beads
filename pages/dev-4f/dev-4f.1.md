# Bead: dev-4f.1 — Run any SASE swarm from a Bob task, with one agent that returns it

[Bead Pages](../README.md) / [dev-4f](README.md) / dev-4f.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.land`
**Created:** 2026-12-30 16:19:53 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/swarm_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md

<!-- sase:links:end -->

## Description

A Bob task's sase block can start several agents, the preview shows who runs and who finishes, and exactly one agent returns the task.

## Notes

[2026-12-31T02:20:48Z · toobig-eh.plan_research_host.0] DISCOVERED ISSUE: ten sase tests on master 3602067333 fail against sase-core 75afad7c (dev-4f.1.3), which returns new wording and codes (unsupported_dispatch_directive, user_identity_directive, competing_workers). Files: tests/test_bead/test_work_sase_block.py (3), test_work_sase_block_cli.py (2), test_work_sase_swarm.py (5). They still expect 'cannot be combined', 'reserved', 'declared swarms' and 'added or removed'. The same ten fail on a clean export of HEAD, so sase tool run check is red in checkouts that build this core (run c9278e2b71ec0cb4b50d47ee7e80960b). sase-core-revision.txt still pins 9c5844c2, so update these tests with the core pin ratchet.

[2026-12-31T04:26:42Z · toobig-ei.loading_delta_scaled.0] DISCOVERED ISSUE: tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members (sase) expects only chats and artifacts after 'wait.', but sase-core 3f08dc0f (dev-4f.1.7) also offers 'results'. It fails on unmodified sase origin/master 597d3e9587 with sase-core at 3f08dc0f. The current sase-core pin (75afad7c) does not include that commit, so the test should start failing in CI when the pin moves past it. Fix: add 'results' to the expected names together with the pin move. Seen in ToolRun 6e8042a2b406d5eb5074c166b7bd46a2.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) | [dev-4f.1](dev-4f.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.1][1] | Need parent epic context and any notes or epic symbols | 1 |
| read-by | [agent:dev-4f.1.10][2] | Need epic notes and sibling phase status | 1 |
| read-by | [agent:dev-4f.1.11][3] | Epic notes for launch phase | 1 |
| read-by | [agent:dev-4f.1.2][4] | Need parent epic context and sibling phase status | 1 |
| read-by | [agent:dev-4s.cld][5] | Check status of the swarm epic followers build on | 1 |
| read-by | [agent:dev-4s.final][6] | Check the state of the swarm blocks epic | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.2/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.cld/README.md
[6]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.final/README.md

<!-- sase:referenced-by:end -->
