# Bead: dev-66.1.2 — A level works for one agent

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.2` · **Size:** medium
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-01 22:09:25 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

levels: add the urgency config, accept %u in prompts, save the level, and use it in the queue check.

## Notes

[2027-01-02T03:08:46Z · dev-66.1.2] PROPOSED FOLLOW-UP: test_publication_without_target_warns_but_keeps_primary_successful fails in any checkout with a long path — tests/test_commit_workflow_publication_outcomes.py (sase) looks for the repository path in console output that wraps in the middle of a long path. It fails the same way on the clean base b941cbebc3 at a 129-character path and passes at a short one.

[2027-01-02T03:08:50Z · dev-66.1.2] PROPOSED FOLLOW-UP: flaky sase test test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads — tests/ace/tui/test_refresh_warmup_gc.py sometimes finds one DetailHeaderSummary still alive. It failed in 1 of 5 runs on the clean base b941cbebc3, and also with this phase.

[2027-01-02T03:08:55Z · dev-66.1.2] HANDOFF for cli (dev-66.1.3): use set_urgency_profile, clear_urgency_profile, urgency_config and urgency_state from sase/core/runner_slots/urgency.py. The setter and the clearing function wake waiters. The Justfile has two --epic-symbol lines keyed to dev-66.1.3; drop them once the command calls these functions.

[2027-01-02T03:08:59Z · dev-66.1.2] HANDOFF for travel (dev-66.1.4): the saved level is urgency_level and urgency_source in agent_meta.json (read_urgency_level). It passes to re-execs, attached turns and in-process successors only. Restarts, retries, epics and swarms do not carry it yet, and the approval panel preview (approval_weight.py) and sase role list do not know levels.

[2027-01-02T03:09:04Z · dev-66.1.2] HANDOFF for jobs (dev-66.1.5): save urgency_source "job" with job_level. A later %u in such a session keeps the source "job", so that it covers planners too, as the table "Who a level covers" asks. One effect: on an agent that holds others, that typed level does not replace priority 5, because core only lets the source "typed" do that.

[2027-01-02T03:09:09Z · dev-66.1.2] HANDOFF for rows (dev-66.1.6): a waiting row has queue_capacity_urgency, wait_priority_urgency and queue_limit_is_typed, and each capacity snapshot puts the current limit on it. A running turn saves only its level, so its row shows no own limit yet. The agent_meta level is not on the scan record yet.

[2027-01-02T03:09:25Z · dev-66.1.2] A level works for one agent: config schema, %u with the launch check, the saved level, the lookup at each queue check, and every screen that reads a waiter's limit. New tests cover the four release-blocking items: a U3 worker starts within seconds of switching to Sleeping and one that does not fit stays queued; 5 PM applies with no scheduler; every row of both rule tables; breaking the config frees no waiter. Checks: sase-core 'sase tool run check' passed. sase 'sase tool run check' ended with 76489 passed and 1 failed, and that failure also happens on the clean base at a long checkout path (see note). All its lint and docs gates passed. 103 targeted TUI screenshot tests match.

## Dependencies

- **Depends on:** [dev-66.1.1](dev-66.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.3](dev-66.1.3.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.4](dev-66.1.4.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.5](dev-66.1.5.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.6](dev-66.1.6.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.2/README.md) | [dev-66.1.2](dev-66.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.1--1][1] | See what the next phase needs from core | 1 |
| read-by | [agent:dev-66.1.2][2] | Confirm notes and check for changes before closing | 2 |
| read-by | [agent:dev-66.1.4][3] | Need what the prerequisite phase landed | 2 |
| read-by | [agent:dev-66.1.5--1][4] | Check sibling phase notes for known clean-base failures and task bead IDs | 1 |
| read-by | [agent:dev-66.1.6][5] | See sibling phase state and notes | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.1.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.2/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.4/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.5.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
