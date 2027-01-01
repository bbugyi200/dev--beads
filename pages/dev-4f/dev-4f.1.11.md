# Bead: dev-4f.1.11 — Launch swarms from Bob tasks, switched off (sase-bob)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.11` · **Size:** medium
**Created:** 2026-12-30 16:19:55 EST · **Closed:** 2026-12-31 09:36:54 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

launch: the bob_sase.swarms settings, delivery text for members and the owner, exposure checks, the size gate and the recheck.

## Notes

[2026-12-31T14:00:09Z · dev-4f.1.11] HANDOFF for track (dev-4f.1.12) and proof (dev-4f.1.13).
1. sase changed too: swarm_fingerprint (task_swarm_types.py, version 2) no longer includes the bead ID. sase-bob saves it before the bead has an ID, so the old hash could never match at launch. A host sase without this change refuses every swarm launch as changed, so update sase on the host before turning swarms on.
2. The ledger (v21) has Request.swarm (TaskSwarm: fingerprint, owner, agents, asks) and Request.swarm_owner, the owner's full name. lead_agent is set at the claim and moves on take_over. #research_swarm has swarm=None and keeps its old path.
3. Harvest and reactions only look up the owner by name so far (_worker_agent_for). Progress, questions and failures of other members are for track.
4. The switch is bob_sase.swarms.enabled, checked in sase_block._swarm_setting_refusals. Its default is in config.py, default_config.yml and config.schema.json, and tests/test_config.py and tests/test_entry_points.py pin it.
5. ask_over is applied at intake and stored, so changing it affects new requests only.
6. sase bob claim refuses a task whose block starts several agents (swarm_requires_launch).
7. sase-bob's .venv from PyPI (sase 0.20.0) skips the real-planner tests and fails about 150 others. Run just install-venv with SASE_PYTHON_PATH and SASE_CORE_WHEEL set.

[2026-12-31T14:36:32Z · dev-4f.1.11] PROPOSED FOLLOW-UP: flaky sase test test_a_cut_off_command_is_handed_over_once[power-cut] (tests/fakey/test_reboot_e2e.py) — failed once in sase tool run check a1dd3de180b72c66ec3b20ea69159dbf with "git config --local sase.workspaceGitObjectsSource true failed ... could not lock config file .git/config: File exists" (_reboot_harness.py:234), then passed 5 of 5 reruns with this change and 3 of 3 on the clean base. Two git config writes race in the test primary checkout; the write may need a retry.

[2026-12-31T14:36:38Z · dev-4f.1.11] PROPOSED FOLLOW-UP: the invalid-block refusal in sase task_swarm_plan.py (line 264) names the placeholder bead when sase-bob plans a block — it tells the reader to run "sase bead work bob-preview --dry-run", and no such bead exists. Leave the command out when there is no bead yet.

[2026-12-31T14:36:54Z · dev-4f.1.11] Task swarms launch from Bob tasks when bob_sase.swarms.enabled is on; the default is off. Verified: sase-bob `sase tool run check` 748851431db61923688bc5203d1953c6 passed against the current sase source, including 33 new tests in tests/test_swarm_launch.py for the settings, exposure, bead text, fingerprint holds, size gate, owner, claim and answer. With sase's real planner, the fingerprint saved at the draft equals the one computed at launch for a fork, a chain and a #plan fork. Existing #research_swarm tests pass unchanged. sase `sase tool run check` a1dd3de180b72c66ec3b20ea69159dbf passed every lint, type and docs stage; its test stage had 1 failure in 3538 tests, a git config lock race in test_reboot_e2e.py that passed 5 of 5 reruns (noted as a follow-up). NOT verified: a live launch or the sase-bob e2e suite, which need a debug bob; the proof phase covers both.

## Dependencies

- **Depends on:** [dev-4f.1.10](dev-4f.1.10.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.12](dev-4f.1.12.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.5](dev-4f.1.5.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.9](dev-4f.1.9.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.11](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md) | [dev-4f.1.11](dev-4f.1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.11][1] | Check for changes or new notes before finishing | 2 |
| read-by | [agent:dev-4f.1.12][2] | Handoff from previous phase | 1 |
| read-by | [agent:dev-4f.1.13][3] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.5--2][4] | Check launch phase details to write an accurate handoff note | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.12/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.5.md

<!-- sase:referenced-by:end -->
