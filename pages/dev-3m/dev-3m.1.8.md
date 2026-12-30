# Bead: dev-3m.1.8 — Prove the rescue with real bob and SASE

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.8` · **Size:** medium
**Created:** 2026-12-29 10:25:32 EST · **Closed:** 2026-12-30 00:12:23 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

proof: In sase-bob's end-to-end suite, replay the failed-run rescue and its refusals against a real `bob` and a real SASE, and fix what they show. See "Phase proof" in the epic plan.

## Notes

[2026-12-30T05:12:18Z · dev-3m.1.8] PROPOSED FOLLOW-UP: Dropping a Failed card leaves its replacement agent running — If the owner drops a Failed card after a new agent took the bead over but before the next dispatch tick has followed it, the card stays dropped, but that agent keeps working and no card shows it. Filing the card in the Agent Log in the same moment does stop the agent. Seen in the "dropped" and "logged" cases of tests/e2e/real_sase_takeover.py in sase-bob. Decide whether a drop should stop the agent too, or say so somewhere.

[2026-12-30T05:12:23Z · dev-3m.1.8] All nine cases of the plan pass in sase-bob's new tests/e2e/test_real_sase_takeover.py (9 tests, run twice) against a debug bob and source SASE. Only the agents' model turns are stand-ins.
Two small defects found and fixed: (1) sase-bob: 'sase bob claim' replaced bead IDs, agent names and paths in SASE's refusal and takeover notice with the word 'project', so the commands in them did not work. (2) sase: a real parked hijack was refused as 'is being recovered', without naming 'sase agent recover'; it now does.
'sase tool run check' passes in sase-bob and in sase. The rest of the real-bob e2e suite passes except the five cases that dev-3o tracks, which fail with the same messages. The six gateway cases did not run: they need SASE_GATEWAY_BIN.

## Dependencies

- **Depends on:** [dev-3m.1.7](dev-3m.1.7.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md) | [dev-3m.1.8](dev-3m.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.8][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
