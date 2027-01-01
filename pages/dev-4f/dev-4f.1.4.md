# Bead: dev-4f.1.4 — Plan a block's agents without starting any (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.4` · **Size:** medium
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 22:52:21 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

plan: one read-only function that turns a block into named agents, an owner, a fingerprint or a clear refusal, using the task's project.

## Notes

[2026-12-31T03:51:52Z · dev-4f.1.4] For later phases: call plan_task_swarm(block, bead_id=..., project=...) in sase/bead/task_swarm_plan.py. None means the ordinary path (one agent, or a declared swarm). A plan has agents, owner, owner_added, output_stores, fingerprint and refusal(code, message, detail). Only message may leave the machine; detail may quote the task. task_swarm_lines(plan) in task_swarm_types.py is the shared table. Still to do in the compile and land phases: (1) the plan does not yet refuse worker macros such as #bob or #bd/work_task inside a swarm step; (2) #plan in a step or fork is planned but gets no special handling; (3) PlannedSwarmAgent.prompt keeps the %id line of the launch planner, so replace it with the full name; (4) a block with several steps that %if(should_run=false) reduces to one agent returns None, and the ordinary path still refuses its ---; (5) a real launch still refuses swarm blocks, and the dry run says so.

[2026-12-31T03:51:56Z · dev-4f.1.4] Behavior change that came with the core pin (sase-core 75afad7c, phase dev-4f.1.3): %dispatch and %repeat are now errors in every sase block, also when it starts one agent. Before, %dispatch:<machine> in a one-agent block launched. This matches the plan ("Refused for now") and the task ("we do not need to support remote machines"), so the sase tests, launch refusal reasons and bead-work.md now say it.

[2026-12-31T03:52:00Z · dev-4f.1.4] PROPOSED FOLLOW-UP: Symvision in sase falls back to a stale cached sase-bob clone (~/.cache/symvision, Dec 18) when sase-bob is not open in the workspace — sase tool run check then fails on 8 sase-bob URI pragmas although current sase-bob uses the symbols. Workaround: sase repo open sase-bob, then set SYMVISION_EXTERNAL_REPO_PATHS to the printed path. A fix is to refresh the cached clone.

[2026-12-31T03:52:04Z · dev-4f.1.4] PROPOSED FOLLOW-UP: A macro body that mixes %{%m:opus | ...} with real Jinja still fails to render — Jinja reads {%m as a tag. This phase fixed it only for text written in a sase block (render_authored_block).

[2026-12-31T03:52:21Z · dev-4f.1.4] Added plan_task_swarm and its dry-run table; macro swarms and plan_launch_slots now use the macros of the project each segment names; glossary strand "swarm" added. Verified: sase tool run check 4e6b1e2cd060d5bea74594e627a3456a passed (with SYMVISION_EXTERNAL_REPO_PATHS set to the current sase-bob checkout, see the follow-up note), 55 planner tests cover names, waits, owner, every refusal without quoted text, fingerprint, table and no command run; CLI tests show that a dry run changes nothing and a real launch still refuses swarm blocks. From /tmp, "+sase #sase/reads(ai)" now plans 4 agents, not 1. Correction to my earlier note: %repeat was already refused; only %dispatch is new.

## Dependencies

- **Depends on:** [dev-4f.1.3](dev-4f.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.5](dev-4f.1.5.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.8](dev-4f.1.8.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.4](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md) | [dev-4f.1.4](dev-4f.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.10][1] | Need what earlier phases landed, for the land phase | 1 |
| read-by | [agent:dev-4f.1.11][2] | Handoff notes on fingerprint and planning | 1 |
| read-by | [agent:dev-4f.1.13][3] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.4][4] | Confirm it closed | 3 |
| read-by | [agent:dev-4s.1.2][5] | Check how this cross-repo epic handles the host-owned core commit and subsequent SASE pin | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.11/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.2/README.md

<!-- sase:referenced-by:end -->
