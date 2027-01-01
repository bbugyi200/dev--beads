# Bead: dev-4f.1.5 — Show the agents before launch (sase-bob)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.5` · **Size:** small
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-31 03:50:34 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

preview: sase bob preview lists each step, agent, model and the owner, or says why the block is refused and what to write instead.

## Notes

[2026-12-31T04:15:05Z · dev-4f.1.5] PROPOSED FOLLOW-UP: mark_leading_refs in sase-core marks +project at the start of a later --- segment as leading — in crates/sase_core/src/editor/sase_block/scan.rs:788-809, mark_leading_refs iterates over every segment instead of only the first segment, so `A\n---\n+dev\nB` gets leading=true instead of misplaced_project_override and silently reroutes the whole block to dev.

[2026-12-31T08:50:29Z · dev-4f.1.5--2] Handoff for dev-4f.1.11 (launch):
- sase_api.py: TaskSwarmPlannerImpl (plus TaskSwarmPlanFacts, TaskSwarmAgentFacts, TaskSwarmRefusalFacts, FakeTaskSwarmPlanner, detect_task_swarm_support, TaskSwarmPlannerUnavailableError) wraps sase.bead.task_swarm_plan.plan_task_swarm into sase-free facts (agents, owner/owner_name, owner_added, output_stores, fingerprint, refusal). SaseBlockAnalyzerImpl.analyze also accepts allow_swarms=True.
- sase_block.py: decide_sase_block (and scan.classify/recheck_destination/scan) accepts optional swarm_planner, plans with PREVIEW_SWARM_BEAD_ID ("bob-preview"), populates ResolvedSaseBlock.swarm and SaseBlockDecision.swarm, refuses with SWARM_SUPPORT_UNAVAILABLE_CODE when sase lacks plan_task_swarm, and currently unconditionally appends SWARMS_NOT_ENABLED_CODE for valid planned swarms; launch can gate that refusal on bob_sase.swarms settings, exposure/size checks, and pass the real bead ID when launching/rechecking.
- commands.py: _preview_swarm builds the preview JSON swarm object (propagating SWARMS_NOT_ENABLED_CODE from block_refusals) and _swarm_preview_lines renders the step/agent/model/owner table and allowed/refused line.

[2026-12-31T08:50:34Z · dev-4f.1.5--2] Implemented read-only task swarm planning and preview/scan display in sase-bob (sase_api.py, sase_block.py, scan.py, intake.py, commands.py, docs/commands.md, tests). Verified with full sase tool run check in sase-bob: run c480cbcc8fbebc675edb34e1d39b2f8c (monitor 7pat5d20qfsk) passed (exit 0; ruff, mypy --strict, 4782 passed, 200 skipped, 92.94% coverage). Verified no leftover epic-symbols for dev-4f.1.5.

## Dependencies

- **Blocks:** [dev-4f.1.11](dev-4f.1.11.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.4](dev-4f.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.5](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.5.md) | [dev-4f.1.5](dev-4f.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.11][1] | Upstream preview phase handoff notes | 1 |
| read-by | [agent:dev-4f.1.13][2] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.4][3] | Sibling phase context for the plan phase | 1 |
| read-by | [agent:dev-4f.1.5--2][4] | Check phase details and existing notes before adding handoff note and closing | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.5.md

<!-- sase:referenced-by:end -->
