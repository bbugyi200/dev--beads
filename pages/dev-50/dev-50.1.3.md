# Bead: dev-50.1.3 — Make the Agent Card follow the new coder

[Bead Pages](../README.md) / [dev-50.1](dev-50.1.md) / dev-50.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-50--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-50.md) · **Assignee:** `dev-50.1.3` · **Size:** medium
**Created:** 2026-12-31 14:20:11 EST · **Closed:** 2027-01-01 01:04:38 EST
**Plan:** [202612/bead\_work\_tale\_plans.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_work_tale_plans.md)

## Description

card: in sase-bob, move a running or coderless declined card to the agent that took its bead over.

## Notes

[2027-01-01T06:04:38Z · dev-50.1.3] sase-bob: the Agent Card follows the agent that took its bead over. (1) A launched direct/plan card whose bead another session's live run holds moves to it (take_over expect=launched, no --resume). (2) A 'plan committed without coder' card resumes for a coder in its own or the planner's session. (3) A coder that finished between ticks is credited by its return's exact run, for launched+unknown and for coderless cards (ledger correct_coderless). (4) sase bob claim accepts a proven coderless bead. Shared rules are in the new src/bob_sase/takeover.py; the support probe is gateway.bob_supports_coderless_resume. On a bob without 'declined without an outcome' in its help, coderless cards are left alone and that claim stays refused. Verified: 39 cases of tests/test_takeover.py failed on the old code and pass now; sase tool run check exit 0 (run 98784fd49a9c1a22c795cbac64292bc4, 5069 passed, mypy and ruff clean); with a debug bob built from the landed bob-cli, tests/e2e/test_takeover.py (8, including the coderless resume), test_real_sase_takeover.py (9), test_real_sase_plans.py and test_real_sase_claim.py (16) pass against disposable vaults. Docs updated: dispatch.md, commands.md, bob-contracts.md. Changes are uncommitted in the opened sase-bob checkout until this run's finalizer commits them.

## Dependencies

- **Depends on:** [dev-50.1.2](dev-50.1.2.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-50.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.3/README.md) | [dev-50.1.3](dev-50.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-50.1.2][1] | Check sibling phase context | 1 |
| read-by | [agent:dev-50.1.3][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.3/README.md

<!-- sase:referenced-by:end -->
