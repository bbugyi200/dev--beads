# Bead: dev-4f.1.3 — Add the one-owner rule to the core (sase-core)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.3` · **Size:** medium
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 19:16:51 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

shape: one core function that finds a swarm's owner or its loose ends, plus an opt-in block analysis that allows swarms.

## Notes

[2026-12-30T23:56:40Z · dev-4f.1.3] PROPOSED FOLLOW-UP: Existing flake dev-13 recurred in sase-core — check ee9406ae4783092ba4d01ca023b4bbc0 failed only telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting (145.167754 ms vs 100 ms), then the isolated test passed immediately on the unchanged tree. No new task needed.

[2026-12-31T00:16:51Z · dev-4f.1.3] Implemented the one-owner rule and opt-in swarm block analysis in sase-core. For the planner, ratchet the core pin after this lands and call analyze_swarm_shape({"agents": [{"name": "...", "step": 1, "wait_for": [...]}]}) for undeclared swarms only. It returns owner or loose_ends, waves, external_waits, and problems with code. analyze_sase_block accepts allow_swarms (default false) and reports step_count and fork_count including known macro bodies. Verified all 33,867 ordered graphs of one to six agents, invalid graphs, external waits, compact forks, per-step models, restrictions, declared swarm compatibility and PyO3 round trips. Full sase tool run check f0af3b0023005be5bccececc264aa896 passed on the unchanged tree after the dev-13 flake. git diff --check passed and epic-symbols found no entries.

## Dependencies

- **Depends on:** [dev-4f.1.1](dev-4f.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.4](dev-4f.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.3/README.md) | [dev-4f.1.3](dev-4f.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.13][1] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-4f.1.4][3] | Sibling phase context for the plan phase | 3 |
| read-by | [agent:dev-4f.1.6][4] | Determine whether the core phase already documented the ten base SASE block test mismatches | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.3/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.6.md

<!-- sase:referenced-by:end -->
