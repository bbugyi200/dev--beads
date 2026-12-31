# Bead: dev-4f.1.5 — Show the agents before launch (sase-bob)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.5` · **Size:** small
**Created:** 2026-12-30 16:19:54 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

preview: sase bob preview lists each step, agent, model and the owner, or says why the block is refused and what to write instead.

## Notes

[2026-12-31T04:15:05Z · dev-4f.1.5] PROPOSED FOLLOW-UP: mark_leading_refs in sase-core marks +project at the start of a later --- segment as leading — in crates/sase_core/src/editor/sase_block/scan.rs:788-809, mark_leading_refs iterates over every segment instead of only the first segment, so `A\n---\n+dev\nB` gets leading=true instead of misplaced_project_override and silently reroutes the whole block to dev.

## Dependencies

- **Blocks:** [dev-4f.1.11](dev-4f.1.11.md) ◐ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.4](dev-4f.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.5](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.5.md) | [dev-4f.1.5](dev-4f.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.4][1] | Sibling phase context for the plan phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md

<!-- sase:referenced-by:end -->
