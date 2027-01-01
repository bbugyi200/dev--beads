# Bead: dev-4s.1.7 — Save each follower's contribution (sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.7` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 19:21:37 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

contribute: collect outcome, commits, diffs and reports when a follower ends, add sase bead contribute, and keep writing behind a flag.

## Notes

[2026-12-31T21:22:17Z · dev-4s.1.7] PROPOSED FOLLOW-UP: `sase flag new` writes the flag bead to the wrong project store — run from a sase checkout opened as an external repo inside a dev workspace, it created the bead in the dev store (dev-4x, closed as superseded by sase-2a1). The sase flag lint only reads the sase bead store, so the flag would have failed CI. It should follow the checkout that holds the registry.

[2026-12-31T21:22:22Z · dev-4s.1.7] PROPOSED FOLLOW-UP: `just fix` does not regenerate the feature_flags block of src/sase/config/sase.schema.json — a new flag needs a separate `just sync-feature-flags-schema`, and the config reference pages are only right if that runs before `just fix`. Add it to `just fix`, like the completion and footprint syncs.

[2026-12-31T21:58:27Z · dev-4s.1.7] PROPOSED FOLLOW-UP: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails on clean sase master 1ab73f4d58 — the TUI startup import measures 11,367,569 bytes against the 11,366,949 cap. It was 11,366,625 at a0d270c2b5; the growth came with 1ab73f4d58, e33e888a46, 234b2ad03e and 6c5051819e (largest: schema_object_form +340, axe._config_targets +134, detach_scope +102). This phase adds 248 bytes for its flag definition.

[2027-01-01T00:21:25Z · dev-4s.1.7] PROPOSED FOLLOW-UP: tests/test_bead/test_task_swarm_plan.py::test_a_refusal_says_what_to_write_and_never_quotes_the_block (case B-several_projects) fails on clean sase master ca6fea19b4 — the core now answers project_position where the test expects several_projects. Likely sase-core 5c5eb313 "refuse a project ref that opens a later step", which the sase pin now includes.

[2027-01-01T00:21:30Z · dev-4s.1.7] PROPOSED FOLLOW-UP: tests/test_role_request.py can time out on a busy host — test_two_requests_at_once_never_share_the_same_units and test_four_light_agents_on_a_small_machine_all_get_their_turn raised queue.Empty with ten test processes running, and passed alone on the same tree.

[2027-01-01T00:21:37Z · dev-4s.1.7] Followers' contributions are saved on the bead when they end, and 'sase bead contribute' leaves one sentence; writing is behind the beta flag bead_contributions (flag bead sase-2a1; dev-4x was the same flag in the wrong store, closed as superseded). No core change was needed; the sase pin on master already includes the binding. Tests cover both flag states, a member ending after the close, a retry, killed and dead members, and four members saving at once. Verification: the last full 'sase tool run check' ran before the final merge with sase master: all lint gates passed, 75522 tests passed, 3 failed. After that merge I ran lint (ruff, mypy, symvision), the docs check and 3178 related tests, not the full check again. Remaining failures are not from this phase: the publication test (dev-t), the TUI import budget and one task-swarm plan case, both red on clean master, and two role-request tests that timed out under load and pass alone. See the follow-up notes.

## Dependencies

- **Depends on:** [dev-4s.1.4](dev-4s.1.4.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4s.1.6](dev-4s.1.6.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4s.1.9](dev-4s.1.9.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.7](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md) | [dev-4s.1.7](dev-4s.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.land][1] | See whether the import budget failure is already recorded | 1 |
| read-by | [agent:dev-4s.1.11][2] | Check for earlier evidence of the intermittent git pull failure in the late contribution test | 1 |
| read-by | [agent:dev-4s.1.6][3] | Check sibling state before the core change | 1 |
| read-by | [agent:dev-4s.1.7][4] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4s.1.9][5] | Sibling notes needed for the bridge phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.11/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.6/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.9/README.md

<!-- sase:referenced-by:end -->
