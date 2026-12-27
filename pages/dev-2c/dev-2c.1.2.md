# Bead: dev-2c.1.2 — bob's offers, capture text and label list know about waits

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.2` · **Size:** medium
**Created:** 2026-12-26 15:49:53 EST · **Closed:** 2026-12-26 22:12:03 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

offers: stop offering tagged tasks as successors, reword the authoring text, and report agents a completion starts, in bob-cli.

## Notes

[2026-12-27T03:11:30Z · dev-2c.1.2] For phase gestures: the offer rule is vectors SA37-SA41 (held reason `has_agent`, fields `starts_after` and `message`) and the sentences are SU-P32 to SU-P48 in bob-cli tests/fixtures/relation_successor/vectors.json. Rule order: already_planned, already_started, blocked, hidden, has_agent, waits_for. `relation_successor.verdict` got no new values, because Bob Mac Capture shows `message` only for offers, already_parked and already_closed.

[2026-12-27T03:11:36Z · dev-2c.1.2] PROPOSED FOLLOW-UP: Bob Mac Capture shows the raw code has_agent for a held relation row — CaptureRelationHeldPresentation.heldReasonText prints an unknown reason as it is, so a tagged source reads "not offered: has_agent". Show the row's new `message` instead.

[2026-12-27T03:11:41Z · dev-2c.1.2] PROPOSED FOLLOW-UP: Bob Mac Capture shows no sentence for a label that is only in relations.agent_wait_labels — its relation close effect needs offers_source, so relation_successor.message is ignored there. A label that is also a successor label, such as "starts after", works.

[2026-12-27T03:11:45Z · dev-2c.1.2] PROPOSED FOLLOW-UP: bob task relate does not name the agents that a complete label starts — only bob capture reports agent_starts[] and "starts 1 agent", as the plan asks. The same completion through bob task relate says nothing about them.

[2026-12-27T03:12:03Z · dev-2c.1.2] bob-cli: tagged or agent-held sources are no longer offered (SA37-SA41), new links say what the agent waits for (agent_wait, all four table messages), completions report agent_starts[] and 'starts 1 agent', bob relations list and rename know agent wait labels, docs, help and both authorized memory notes updated. Verified: sase tool run check exit 0 (fmt, clippy, all tests; run 8e73387ae29fa05637153b934b80c6a3), just docs-check passed, and the gestures tried by hand on a scratch vault. Confirmed against Bob Mac Capture's decoder that message is shown as it is, except for the two gaps in the PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [dev-2c.1.1](dev-2c.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.6](dev-2c.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.7](dev-2c.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.2/README.md) | [dev-2c.1.2](dev-2c.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-2c.1.4][2] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.6][3] | Context for phase dev-2c.1.6: sibling status and notes | 1 |
| read-by | [agent:dev-2c.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
