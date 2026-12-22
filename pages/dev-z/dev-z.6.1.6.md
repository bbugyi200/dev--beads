# Bead: dev-z.6.1.6 — Remove SASE's legacy research prompt rewriter

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.6` · **Size:** medium
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 10:24:10 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

declarative-swarms: Remove work_research.py's legacy launch path, keep shared swarm data and validation, and verify task_dispatch through bead work.

## Notes

[2026-12-21T15:23:58Z · dev-z.6.1.6] PROPOSED FOLLOW-UP: sase tool run check lint (symvision) fails on clean-tree external symbols in src/sase/agent/bead_binding.py (BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead) and src/sase/bead/approved_launch.py (launch_proc_status) against linked sase-bob; untouched by declarative-swarms, no errors in changed files.

[2026-12-21T15:24:10Z · dev-z.6.1.6] Removed work_research.py legacy launch path; ResearchPromptPlan and safe_clan_summary_text now live in work_types.py with updated work/work_sase_block/work_sase_swarm imports. cli_work_task routes only via declared task_dispatch compiler and refuses stored mode=research beads without a sase_block recipe before claim/launch. Deleted test_cli_work_research_task.py; test_work_sase_block_cli.py now asserts the refusal with no mutation. Verified: focused suites 107 passed + 67 passed, real-plugin tests skip (no task_dispatch in installed plugin), ruff/mypy clean; sase tool run check symvision failure is pre-existing external sase-bob symbols, recorded as follow-up.

## Dependencies

- **Blocks:** [dev-z.6.1.10](dev-z.6.1.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-z.6.1.3](dev-z.6.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.6/README.md) | [dev-z.6.1.6](dev-z.6.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1g--esc_7c7d4920][1] | Check the phase that removed work_research.py | 1 |
| read-by | [agent:dev-z.6.1.10][2] | Need epic decisions and predecessor evidence for the round-trip phase | 1 |
| read-by | [agent:dev-z.6.1.6][3] | check landed work and notes | 3 |
| read-by | [agent:dev-z.6.1.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][5] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
