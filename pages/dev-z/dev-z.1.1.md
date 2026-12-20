# Bead: dev-z.1.1 — Compile task-owned SASE blocks into bead-bound launches

[Bead Pages](../README.md) / [dev-z.1](dev-z.1.md) / dev-z.1.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.land`
**Created:** 2026-12-19 16:01:27 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_block_dispatch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md

<!-- sase:links:end -->

## Description

Give editors, intake and bead work one static block contract and launch direct tasks and declared research swarms with deterministic owners.

## Notes

[2026-12-20T00:52:05Z · sase-21n.land] DISCOVERED ISSUE: During sase-21n landing on sase master 4974a9c14f, just symvision reports TaskDispatch, parse_task_dispatch and validate_task_dispatch as unused public symbols in src/sase/macro/task_dispatch.py from 33968893bb (dev-z.1.1.7). Existing loaders consume only task_dispatch_from_mapping and tests do not count. Please wire intended consumers or privatize internal definitions during dispatch integration. The other three ACE symbols are tracked separately by sase-21n.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.land/README.md) | [dev-z.1.1](dev-z.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.10][1] | Need the epic decisions and notes | 1 |
| read-by | [agent:dev-z.1.1.3][2] | Need parent epic DECISIONS and phase design for block-scan | 2 |
| read-by | [agent:dev-z.1.1.4][3] | Need parent epic DECISIONS and phase list for block-api | 3 |
| read-by | [agent:dev-z.1.1.5][4] | Need the parent epic decisions that govern this phase | 1 |
| read-by | [agent:dev-z.1.1.6][5] | Check parent epic DECISIONS and context | 1 |
| read-by | [agent:dev-z.1.1.8][6] | Need epic DECISIONS that bind swarm-template work | 1 |
| read-by | [agent:dev-z.1.1.9][7] | Need parent epic DECISIONS and status | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.5/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.6/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.8/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.9/README.md

<!-- sase:referenced-by:end -->
