# Bead: dev-3m.1.1 — Judge the card by the agent that returned the work

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.1` · **Size:** small
**Created:** 2026-12-29 10:25:31 EST · **Closed:** 2026-12-29 11:49:22 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

credit: In sase-bob, read who recorded a bead's return and in which run, and judge a failed or ended run's card by that agent once it has settled. Route a planning swarm's bead down the plan path whenever the swarm had a planner. See "Phase credit" in the epic plan.

## Notes

[2026-12-29T16:49:22Z · dev-3m.1.1--1] Implemented Phase credit in sase-bob (docs/dispatch.md, src/bob_sase/sase_api.py, src/bob_sase/harvest.py, tests/test_sase_api.py, tests/test_harvest.py, tests/test_run_reads.py): preserved recorded_by/run on BeadReturnFacts, judged failed or ended cards by the returning agent once settled (verifying its run metadata names the bead and keeping hand_return=first_agent), routed planning swarms down the plan path whenever the swarm had a planner while preserving .final swarms, and added returners to agents_to_follow. Verified with full sase-bob check under GIT_EDITOR=true (monitor ppqhdzk66bhq, wrapper ToolRun 1388bae15a9136580ae6349ba110b807, check ToolRun 0e7dee95f8526b0397b4a29100d886cf): ruff check, ruff format --check, mypy --strict, and pytest --cov all passed (4321 passed, 180 skipped, 0 failed, 92.43% coverage >= 90%); sase bead epic-symbols dev-3m.1.1 clean.

## Dependencies

- **Blocks:** [dev-3m.1.4](dev-3m.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.1.md) | [dev-3m.1.1](dev-3m.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.1--1][1] | Verify bead state, notes, and epic decisions before closing | 1 |
| read-by | [agent:dev-3m.1.4][2] | Sibling phase results | 2 |
| read-by | [agent:dev-3m.1.6][3] | Sibling phase results and interfaces for coder_bind | 1 |
| read-by | [agent:dev-3m.1.8][4] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
