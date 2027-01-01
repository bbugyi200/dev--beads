# Bead: dev-4f.1.1 — Refuse blocks that run as the wrong thing (sase-core, sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.1` · **Size:** small
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 18:14:21 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

guard: refuse undeclared macro swarms, script guards and processes in a block, and give every saved diff its own file.

## Notes

[2026-12-30T21:59:59Z · dev-4f.1.1] PROPOSED FOLLOW-UP: Fix has_typed_launch_directive false positives on bare %if/%proc prose — sase/src/sase/macro/_directive_scan.py:has_typed_launch_directive returns True for bare prose like "%if is plain text" or "Fix %proc timeout handling", disagreeing with _directive_collect_code.py and docs/reference/macros/directive-syntax.md (which treat %if/%proc without (, :, or + as literal prose)

[2026-12-30T22:14:18Z · dev-4f.1.1] PROPOSED FOLLOW-UP: Override GIT_EDITOR=true alongside -c core.editor=true in git rebase --continue — under Antigravity CLI (GIT_EDITOR=false in env), git -c core.editor=true rebase --continue fails because $GIT_EDITOR takes precedence over core.editor, breaking 17 rebase/bead-sync tests in sase (e.g. test_create_commit_resolves_artifact_link_add_add_rebase_conflict, test_epic_launch_collision_chain, test_bead_cancel_e2e, test_bead_change_e2e) that all pass when GIT_EDITOR is unset

[2026-12-30T23:14:21Z · dev-4f.1.1] Implemented phase guard across sase-core and sase: sase-core analyze_sase_block now reports missing_task_dispatch from macro_bodies (replacing the un-authorable swarm tag) plus unsupported_if_directive and unsupported_proc_directive (direct and via macro bodies) while keeping static %if(should_run=...) and bare prose legal; sase enforces the same refusals in compile_sase_block_task_prompt, verify_rendered_block, validate_and_probe_directives, and declared-swarm validation, keeps #research_swarm unchanged, updates Reference docs, and makes save_diff create files exclusively with a random suffix on same-second collision. Verified with sase tool run check passing in both repos (sase-core run 86e50a2a1fce0f1cbd7401b54e1ab12c, sase run 85d3ec0f5ccbc5e6d97ce8ee7a7239fa).

## Dependencies

- **Blocks:** [dev-4f.1.3](dev-4f.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.6](dev-4f.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.1/README.md) | [dev-4f.1.1](dev-4f.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.1][1] | Verify PROPOSED FOLLOW-UP notes formatting on dev-4f.1.1 | 6 |
| read-by | [agent:dev-4f.1.13][2] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.2][3] | Check if sibling phase hit the same clean-base bead rebase test failure | 1 |
| read-by | [agent:dev-4f.1.3][4] | Check which guard changes landed in the core and how they were verified | 1 |
| read-by | [agent:dev-4f.1.4][5] | See whether a sibling met the sase-bob pragma errors | 3 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.2/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.3/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md

<!-- sase:referenced-by:end -->
