# Bead: dev-2c.1.1 — bob decides what a tagged task waits for

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.1` · **Size:** medium
**Created:** 2026-12-26 15:49:53 EST · **Closed:** 2026-12-26 17:55:42 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

verdict: add relations.agent_wait_labels, the wait verdict, waits_for on request records, and shared test vectors in bob-cli.

## Notes

[2026-12-26T22:55:24Z · dev-2c.1.1] PROPOSED FOLLOW-UP: bob-cli glossary memory "SASE Block" (and the generated docs/reference/glossary.md) says `bob agents requests` is schema 3 — it is schema 4 while relations.agent_wait_labels is not empty; no decision of this epic authorizes that memory edit.

[2026-12-26T22:55:28Z · dev-2c.1.1] Facts for the later phases: a label that is only in agent_wait_labels (not in successor_labels) is not yet a configured effect in RelationsConfig::effect_labels()/label_effect(), so `bob relations list` and the "new label" rule do not know it; phase offers item 4 covers that list. The rule for the words (chip, tooltip, reason words) is src/native/agents/waits/words.rs and docs/task-relations.md §24.6. locator is null when a link finds no task, and title is then the link as written. sase-bob must also read agent_wait_labels_invalid (exit 2, version 3).

[2026-12-26T22:55:42Z · dev-2c.1.1] bob-cli: relations.agent_wait_labels (may overlap successor_labels only; a lost entry makes bob agents requests exit 2 with agent_wait_labels_invalid), the wait verdict in src/native/agents/waits.rs, schema 4 with waits_for[], agent_wait_labels[] on every successful answer, the chip and tooltip text, 30 shared vectors (AW1-AW30) covering every reason code, and docs/task-relations.md §24 plus the agents, JSON and config references. Verified on the final tree: sase tool run check passed (run d75de8437a2c77cd468a5989c5fbee73: fmt, clippy, all test binaries) and just docs-check's gates passed. Also ran the built binary read-only on the real vault: with the label off the answer stays version 3; with it on, linked open tasks got no_agent and task_done verdicts, two through replacements. The vault had no tagged task at the time, so a live waiting tag was only tested in fixtures.

[2026-12-26T23:57:28Z · dev-2c.1.1] Before the commit I moved the change onto upstream 0f6507867 (two doc conflicts in docs/agents.md, and docs/reference/configuration.md kept inside its word budget). sase tool run check passed again on that tree (run 4e236910524cd8a7a2d37772af49918c), and so did the docs gate.

## Dependencies

- **Blocks:** [dev-2c.1.2](dev-2c.1.2.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.3](dev-2c.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.4](dev-2c.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.1/README.md) | [dev-2c.1.1](dev-2c.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.1][1] | Confirm the bead is closed before the final declaration | 3 |
| read-by | [agent:dev-2c.1.2][2] | Need what the prior phase landed | 1 |
| read-by | [agent:dev-2c.1.3][3] | Need what the schema 4 bob phase landed | 1 |
| read-by | [agent:dev-2c.1.4][4] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.6][5] | Context for phase dev-2c.1.6: sibling status and notes | 1 |
| read-by | [agent:dev-2c.1.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
