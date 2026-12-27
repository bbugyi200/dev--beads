# Bead: dev-2c.1.3 — sase-bob leaves a waiting tag alone

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.3` · **Size:** medium
**Created:** 2026-12-26 15:49:54 EST · **Closed:** 2026-12-26 22:25:44 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

dispatch: read schema 4, hold waiting tags in intake, write refusal rows, and show waits in status, scan, preview and doctor.

## Notes

[2026-12-27T03:25:27Z · dev-2c.1.3] For later phases, what sase-bob now does with waits (docs/dispatch.md "Waiting for another task"):
- `sase bob preview -f json` has top-level waits_for[] exactly as bob sends it, finished entries included. A task that only waits keeps allowed and arming.allowed true. A refused wait makes both false in every mode, with refusal code wait_<reason> (wait_loop, wait_target_missing, ...).
- `sase bob scan --dry-run -f json`: counts.waiting, and per task waiting, waits_for[] and launchable (false while it waits).
- `sase bob dispatch status -f json`: waits.total and waits.by_state. Text line "waits   3 · 1 needs you · ..." only when a tag waits.
- `sase bob claim -f json`: waits, the number of unfinished waits a claim skipped.
- `sase bob doctor`: check bob.agent_wait_labels names the labels, and warns on a bob without the setting. Use it as the rollout check on each dispatch machine before the config line lands.
- Rollout order for dev-2c.1.7: update sase-bob on every dispatch machine first. An older one stops all dispatch on schema 4 instead of launching early. To turn the feature off, remove the tags of waiting tasks before emptying the list.
- Checking A off wakes the short lane only when a sync brought the change and A has an agent tag or link. Otherwise the next tick releases B.

[2026-12-27T03:25:32Z · dev-2c.1.3] PROPOSED FOLLOW-UP: sase-bob is still red on a clean main without this phase — 95 unit tests fail or error on a pristine export of 5a97f65, and GitHub CI run 52015739382 fails on 89 of the same. All are tracked, so corroborate rather than file anew: dev-15 (82 of them pass once sase-research-artifacts is installed from source), dev-1m (7 in tests/test_reactions.py, "task changed" vs "changed") and dev-1n (6 in tests/test_macro_workflow.py; they pass with an empty HOME).

[2026-12-27T03:25:38Z · dev-2c.1.3] PROPOSED FOLLOW-UP: dead links in the sase-bob docs — 8 links in docs/commands.md, docs/bob-contracts.md and docs/dispatch.md point at bob-cli/blob/main, which is a 404 because the default branch is master, and the #sharing-the-lock anchor in docs/dispatch.md has no heading.

[2026-12-27T03:25:44Z · dev-2c.1.3] sase-bob keeps a tag waiting until bob says every task it starts after has landed. It reads requests schema 3 and 4, holds the tag in intake without further bob calls, releases it once with a fresh arrival time, writes one row for a link that can never be satisfied, and shows waits in status, scan, preview, claim, the #bob macro and doctor. The short lane skips waiting tags. A mistake in the label list no longer reads as "task gone" in harvest.
Verified: all 10 acceptance drills pass in tests/e2e/test_agent_waits.py on a debug bob built from bob-cli f70364193 (12 tests, including the linked bead and its result, and a wrong label list). The other fake-SASE e2e files pass, and so do 12 test_real_sase_* files on source SASE. test_real_sase_gateway, _research, _capture, _sandbox and _fixture were not run. Two test_questions e2e tests that failed on clean main now pass, because the harness got the missing cancel fake. Ten mutations of the new code are each caught by a unit test. sase tool run check: lint and mypy clean, 3298 passed, 13 failed, and all 13 fail on clean main too (dev-1m, dev-1n), with sase-research-artifacts installed in the venv for dev-15.

## Dependencies

- **Depends on:** [dev-2c.1.1](dev-2c.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.7](dev-2c.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.3/README.md) | [dev-2c.1.3](dev-2c.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-2c.1.4][2] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.6][3] | Context for phase dev-2c.1.6: sibling status and notes | 1 |
| read-by | [agent:dev-2c.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
