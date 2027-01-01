# Bead: dev-4f.1 — Run any SASE swarm from a Bob task, with one agent that returns it

[Bead Pages](../README.md) / [dev-4f](README.md) / dev-4f.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.land`
**Created:** 2026-12-30 16:19:53 EST · **Closed:** 2026-12-31 20:53:03 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/swarm_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md

<!-- sase:links:end -->

## Description

A Bob task's sase block can start several agents, the preview shows who runs and who finishes, and exactly one agent returns the task.

## Notes

[2026-12-31T02:20:48Z · toobig-eh.plan_research_host.0] DISCOVERED ISSUE: ten sase tests on master 3602067333 fail against sase-core 75afad7c (dev-4f.1.3), which returns new wording and codes (unsupported_dispatch_directive, user_identity_directive, competing_workers). Files: tests/test_bead/test_work_sase_block.py (3), test_work_sase_block_cli.py (2), test_work_sase_swarm.py (5). They still expect 'cannot be combined', 'reserved', 'declared swarms' and 'added or removed'. The same ten fail on a clean export of HEAD, so sase tool run check is red in checkouts that build this core (run c9278e2b71ec0cb4b50d47ee7e80960b). sase-core-revision.txt still pins 9c5844c2, so update these tests with the core pin ratchet.

[2026-12-31T04:26:42Z · toobig-ei.loading_delta_scaled.0] DISCOVERED ISSUE: tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members (sase) expects only chats and artifacts after 'wait.', but sase-core 3f08dc0f (dev-4f.1.7) also offers 'results'. It fails on unmodified sase origin/master 597d3e9587 with sase-core at 3f08dc0f. The current sase-core pin (75afad7c) does not include that commit, so the test should start failing in CI when the pin moves past it. Fix: add 'results' to the expected names together with the pin move. Seen in ToolRun 6e8042a2b406d5eb5074c166b7bd46a2.

[2027-01-01T01:53:03Z · dev-4f.1.land] VERIFIED. All 13 phases landed: 11 commits in sase, 4 in sase-bob, 4 in sase-core. The code follows the five decisions: forks save diffs, one plan approval per fork, swarms on by default, no land model setting, glossary term added. sase's core pin 642ff754 includes the guard, shape and proof commits. No epic symbols.

Tests on current master of all repos, with source builds and scripted models: the 8 swarm e2e cases, the blocks case and the 10 research cases pass. So do 694 sase-bob tests and 561 of 562 swarm tests in sase. The one failure is fixed below.

INTEGRATION, committed with this turn in sase:
- test_task_swarm_plan.py still expected the old refusal for a project named in a later step. Commit 5c5eb313 of dev-4f.1.13 changed it, and master CI has been red on that since the pin moved.
- A block that can't be planned told the reader to run a dry run on bob-preview, which is no bead, and the dry run never gave the reason (dev-4f.1.11 #3). The refusal now says what to check, and the dry run prints the error.
sase tool run check d061e711c99022b52af38c72027aefa0 passed. Nothing else that landed since the epic began needed a change: roles, fractional capacity and bead followers already work with swarms.

NOT VERIFIED: no swarm has run with real models. The live two-agent check of saved diffs failed twice before it could prove anything (dev-4f.1.6 #6, dev-4f.1.10 #4). Case 1 covers the same path with real runners, finalizers and remotes. I filed no task, because the sponsor's own check is that run.

FOLLOW-UPS
New: dev-56 (1.1 #1), dev-57 (1.2 #1, only the model half reproduces), dev-58 (1.4 #4), dev-59 (1.6 #7), dev-5a (1.10 #6), dev-5b (1.13 #4, older than the epic, but planning swarms now trigger it), dev-5c (1.13 #5), dev-5d (1.11 #2).
Added to: dev-u (1.1 #2, 1.2 #2), dev-13 (1.3 #1), dev-10 (1.4 #3), dev-t (1.6 #3, 1.9 #1).
Already fixed: 1.5 #1 in 5c5eb313, 1.6 #2 in dev-4f.1.4, 1.9 #2 and epic note 2 in 8f1f69c279, epic note 1 in 597d3e9587, 1.11 #3 here, 1.13 #3 by the pin.
Declined: 1.10 #5, the live run, as said above.
NO COMMIT note 1.13 #1: that run was killed by its own test harness (1.13 #2). The rerun finished and committed.
dev-2b is closed. dev-3o still holds its five e2e failures, and six gateway cases were not run. Two other tests fail in sase master CI (test_app_import_budget, test_standing). Both started before this epic's last commit and not with one of its commits.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) | [dev-4f.1](dev-4f.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@64d641d`](https://github.com/bugyi-life/dev--plans/commit/64d641da84948af08d45fbb30e80d70943589a2b) | chore(plans): mark the swarm blocks plan done | [dev-4f.1](dev-4f.1.md) | 2026-12-31 20:55:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.1][1] | Need parent epic context and any notes or epic symbols | 1 |
| read-by | [agent:dev-4f.1.10][2] | Need epic notes and sibling phase status | 1 |
| read-by | [agent:dev-4f.1.11][3] | Epic notes for launch phase | 1 |
| read-by | [agent:dev-4f.1.2][4] | Need parent epic context and sibling phase status | 1 |
| read-by | [agent:dev-4s.1.7][5] | Did an earlier dev epic create a sase feature flag, and in which store | 1 |
| read-by | [agent:dev-4s.1.9][6] | Check sibling epic state touching sase-bob tracking | 1 |
| read-by | [agent:dev-4s.cld][7] | Check status of the swarm epic followers build on | 1 |
| read-by | [agent:dev-4s.final][8] | Check the state of the swarm blocks epic | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.2/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md
[6]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.9/README.md
[7]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.cld/README.md
[8]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.final/README.md

<!-- sase:referenced-by:end -->
