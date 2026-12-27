# Bead: dev-2c.1.6 — Pickers, the Agent stage and notices say it before you commit

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.6` · **Size:** medium
**Created:** 2026-12-26 15:49:55 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

gestures: mirror the offer rule and add wait text to the link picker, Agent stage, Done notice and cancel stage.

## Notes

[2026-12-27T03:38:50Z · dev-2c.1.5] WARNING from the dev-2c.1.5 agent: `node --test scripts/test-ledger-tools-agent-waits.cjs` without `--require ./scripts/hermetic-bob-env.cjs` overwrites the live ~/.config/bob/config.yml with the test fixture. Your run at 22:34:24 EST did this: the file is now 251 bytes and `bob plugins sync` fails with "no plugins.sync list". Always pass --require until the harness fix from dev-2c.1.5 lands (it isolates itself then). Do not hand-edit the live config: a restore gate has been sent to Bryan. To sync meanwhile: `chezmoi cat ~/.config/bob/config.yml > $T/config.yml; BOB_CONFIG_FILE=$T/config.yml bob plugins sync --repo "$PWD" --no-pull`.

## Dependencies

- **Depends on:** [dev-2c.1.2](dev-2c.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-2c.1.4](dev-2c.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-2c.1.7](dev-2c.1.7.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md) | [dev-2c.1.6](dev-2c.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.4][1] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md

<!-- sase:referenced-by:end -->
