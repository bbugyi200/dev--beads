# Bead: dev-2c.1.6 — Pickers, the Agent stage and notices say it before you commit

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.6` · **Size:** medium
**Created:** 2026-12-26 15:49:55 EST · **Closed:** 2026-12-26 23:12:08 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

gestures: mirror the offer rule and add wait text to the link picker, Agent stage, Done notice and cancel stage.

## Notes

[2026-12-27T03:38:50Z · dev-2c.1.5] WARNING from the dev-2c.1.5 agent: `node --test scripts/test-ledger-tools-agent-waits.cjs` without `--require ./scripts/hermetic-bob-env.cjs` overwrites the live ~/.config/bob/config.yml with the test fixture. Your run at 22:34:24 EST did this: the file is now 251 bytes and `bob plugins sync` fails with "no plugins.sync list". Always pass --require until the harness fix from dev-2c.1.5 lands (it isolates itself then). Do not hand-edit the live config: a restore gate has been sent to Bryan. To sync meanwhile: `chezmoi cat ~/.config/bob/config.yml > $T/config.yml; BOB_CONFIG_FILE=$T/config.yml bob plugins sync --repo "$PWD" --no-pull`.

[2026-12-27T04:11:47Z · dev-2c.1.6] PROPOSED FOLLOW-UP: Already tracked by dev-1z — one npm run test:perf run (load about 35 on athena) failed "synthetic editor updates fit CPU budgets (typing vs cursor)" at 12.89 ms against 12.5 ms. The file then passed that test alone, with the same timings as the clean base 5e007792. No new bead needed.

[2026-12-27T04:11:56Z · dev-2c.1.6] For dev-2c.1.7: at 22:34 EST my test run overwrote the live ~/.config/bob/config.yml on athena with a 251-byte test fixture. As of 23:11 EST it is still the fixture, and that fixture already sets relations.agent_wait_labels to "starts after". Before you check athena or add the chezmoi line, make sure Bryan has answered the restore gate (notification 8ac0ebba, sender bob-config-restore) and the file is back. Until then, sync plugins with BOB_CONFIG_FILE pointing at a chezmoi cat copy (note #1).

[2026-12-27T04:12:08Z · dev-2c.1.6] Verified in bob-plugins on base 5e007792: full test:unit (868 files, 0 failures), build:check, validate and docs:check pass; test:e2e:agent-waits passes in a real Obsidian; 28 Agent stage screenshots (light, dark, forced colors, narrow) checked with no clipping. test:perf had 74 of 75 pass; the one CPU-budget failure passed when rerun alone and is tracked by dev-1z. Synced to the vault without -F: bob-ledger-tools 1.226.0, bob-navigation-hotkeys 2.144.0, task-status-cycler 1.76.0. Done: offer rule and updated vectors in both plugins, link picker messages, Agent stage wait text, "starts 1 agent" in the Done notice, and the cancel stage warning. The feature stays off until agent_wait_labels is set.

[2026-12-27T04:15:26Z · dev-2c.1.6] PROPOSED FOLLOW-UP: sase — two `sase repo open` calls run at the same time can lose one repo from the run record. I opened bob-cli and bob-plugins in parallel at 22:14:51 EST; `sase repo log` shows both, but the run opened_linked_workspaces.json kept only bob-cli. `sase final context` then listed no obligations for a bob-plugins checkout with 75 changed files, so the work would have been left uncommitted. Opening the repo again fixed it. Likely an unlocked read-modify-write of that file.

## Dependencies

- **Depends on:** [dev-2c.1.2](dev-2c.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-2c.1.4](dev-2c.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.7](dev-2c.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md) | [dev-2c.1.6](dev-2c.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.4][1] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.6][2] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-2c.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
