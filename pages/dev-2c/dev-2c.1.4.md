# Bead: dev-2c.1.4 — Both tasks show the wait in Obsidian

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.4` · **Size:** medium
**Created:** 2026-12-26 15:49:54 EST · **Closed:** 2026-12-26 21:57:47 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

chips: twin the verdict in Bob Ledger Tools and draw the waiting chip, the next-agent mark and the tooltip sentence.

## Notes

[2026-12-27T02:57:42Z · dev-2c.1.4] PROPOSED FOLLOW-UP: point the waiting-chip link in bob-cli docs/task-tag-marks.md at reference/plugins/agent-waits.md — it goes to the agent-chips page for now, because the docs gate rejects a page that bob-plugins has not landed yet

[2026-12-27T02:57:47Z · dev-2c.1.4] Bob Ledger Tools 1.224.0 twins the verdict, passes a byte-identical copy of agent_waits/vectors.json (AW1-AW30), and draws the waiting chip, the next-agent count and the capsule sentence in Live Preview and Reading view. api.agentWaits v1 (labels, forTask, waitingOn, subscribe) is ready for phase gestures; contract in docs/develop/plugin-apis.md, user page docs/agent-waits.md. Also fixed: in Reading view the relation index used the hidden editor text, so marks went stale after the open note changed. Verified: bob-plugins build check, unit 15111 pass / 0 fail, perf 75/75, validate, docs:check; bob-cli sase tool run check and docs-check; scripts/preview-agent-waits.cjs images in light, dark and forced colors (lowest contrast 5.71:1); npm run test:e2e:agent-waits in a real scratch Obsidian, with failed, redo, partial, landed and checked-off runs; deployed with bob plugins sync, no force. The live config has no agent_wait_labels yet, so nothing shows until it is set.

## Dependencies

- **Depends on:** [dev-2c.1.1](dev-2c.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.5](dev-2c.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.6](dev-2c.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md) | [dev-2c.1.4](dev-2c.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-2c.1.5][2] | Need notes on what the previous phase landed | 1 |
| read-by | [agent:dev-2c.1.6][3] | Context for phase dev-2c.1.6: sibling status and notes | 1 |
| read-by | [agent:dev-2c.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
