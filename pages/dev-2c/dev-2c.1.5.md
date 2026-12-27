# Bead: dev-2c.1.5 — Robots on the link rows

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.5` · **Size:** small
**Created:** 2026-12-26 15:49:54 EST · **Closed:** 2026-12-26 22:40:18 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

rows: draw agent marks on starts-after and starts-before rows, and add the redo caution to the Agent Card.

## Notes

[2026-12-27T03:40:14Z · dev-2c.1.5] PROPOSED FOLLOW-UP: Confirm the live ~/.config/bob/config.yml on athena is restored — at 22:34 EST on 2026-12-26 the dev-2c.1.6 agent ran a waits test without the hermetic preload, and the harness replaced the live config with its 251-byte fixture (which also turns agent_wait_labels on). A gate asking Bryan to run `chezmoi apply --force ~/.config/bob/config.yml` is pending (custom-1fd33001-adb5-43cc-95e9-0dadab34618a). The harness isolates itself from this phase on. Phase dev-2c.1.7 should check the file before it turns the setting on.

[2026-12-27T03:40:18Z · dev-2c.1.5] Done in bob-plugins (Bob Ledger Tools 1.225.0): LINKS and LINKED FROM entries whose label is in agent_wait_labels show the other task's robot in Live Preview and Reading view, also while the row shows as text; Request changes says how many agents already started from this work. An empty setting draws nothing. TA10 and Deferred updated. Verified: unit 15123 pass / 0 fail / 36 skipped, perf 75/75, validate, docs:check, e2e in real Obsidian (agent-waits 15 checks, task-link-agent-marks 34, relation-move), preview images looked at in light, dark and forced colors. Synced to the vault without -F, byte-identical; the sync read the chezmoi copy of the config through BOB_CONFIG_FILE because another agent's test run had overwritten the live one (see note).

## Dependencies

- **Depends on:** [dev-2c.1.4](dev-2c.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.7](dev-2c.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.5/README.md) | [dev-2c.1.5](dev-2c.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.4][1] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.5][2] | Re-check phase scope and any change | 3 |
| read-by | [agent:dev-2c.1.6][3] | See whether the config restore was requested | 2 |
| read-by | [agent:dev-2c.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
