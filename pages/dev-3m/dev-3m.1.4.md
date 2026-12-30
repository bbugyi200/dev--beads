# Bead: dev-3m.1.4 — Return the card to Running when a new agent takes over

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.4` · **Size:** medium
**Created:** 2026-12-29 10:25:31 EST · **Closed:** 2026-12-29 14:32:00 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

card_resume: In sase-bob, add one guarded ledger operation that points a Failed request at its new worker and moves it to Launched, write the card through bob's resume option, and alert again if the new worker fails. See "Phase card_resume" in the epic plan.

## Notes

[2026-12-29T19:32:00Z · dev-3m.1.4] Implemented Phase card_resume in sase-bob. Ledger.take_over (ledger/store.py) is the only way from failed to launched: current request only, replaces worker_agent, worker_run and a swarm lead, refuses the run it already had. New schema v20 column first_worker keeps who had the request first. Harvest writes the card first through bob --resume, then the ledger; an interrupted takeover is finished by the next tick. Failed cards older than 7 days cost one bead read. A bob without --resume leaves card and ledger Failed (old_bob = skip). Each replacement run that fails alerts once more (launch_failed:<request>:<run>); the first worker keeps its key. The replacement decides over an epic it did not start. For bob_claim: call Ledger.take_over(request_id, worker_agent=, worker_run=). Verified: sase tool run check passed (ToolRun 58d86ceee08e16f382e6dd5037256fe2: 4380 passed, 185 skipped, 92.48% coverage). New tests/e2e/test_takeover.py passes against a debug bob from bob-cli bb22b20f1. Other real-bob e2e cases pass except the five failures that dev-3o already tracks; mirror and privacy reproduced with the same message on clean base ea3c8af, the three capture cases match dev-3o but were not rerun on base. The six gateway e2e cases did not run: they need SASE_GATEWAY_BIN.

## Dependencies

- **Depends on:** [dev-3m.1.1](dev-3m.1.1.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [dev-3m.1.2](dev-3m.1.2.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3m.1.5](dev-3m.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md) | [dev-3m.1.4](dev-3m.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-3m.1.5][2] | Sibling phase results and interfaces for the takeover phase | 1 |
| read-by | [agent:dev-3m.1.6][3] | Sibling phase results and interfaces for coder_bind | 1 |
| read-by | [agent:dev-3m.1.7][4] | Check card_resume API | 1 |
| read-by | [agent:dev-3m.1.8][5] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
