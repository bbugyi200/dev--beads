# Bead: dev-4s.1.10 — Show the number of agents on the Agent Card (bob-plugins)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.10` · **Size:** xsmall
**Created:** 2026-12-30 23:09:55 EST · **Closed:** 2026-12-31 03:08:10 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

card: add a count such as 7 agents to the card's host facts.

## Notes

[2026-12-31T08:07:58Z · dev-4s.1.10] PROPOSED FOLLOW-UP: docs/agent-chips.md is at the 6000-word reference budget cap (the assembled reference/plugins/agent-chips.md is now exactly within it) — the next addition there fails docs-check lint and must trim elsewhere or split the page.

[2026-12-31T08:08:03Z · dev-4s.1.10] PROPOSED FOLLOW-UP: bob plugin sync warns that bob-emoji has 4 tracked files in the vault Git repo (.obsidian/plugins/bob-emoji/{data.json,main.js,manifest.json}); untracking needs a human decision on each host, so it was left alone.

[2026-12-31T08:08:10Z · dev-4s.1.10] Agent Card host facts now show 'N agents' from agent_count when the swarm has two or more (none for 1, 0, missing, or non-integer). Edited bob-plugins plugins/bob-ledger-tools/src/142n-agent-card-model.js, rebuilt main.js (build:check clean), added AC-card-17 to scripts/test-ledger-tools-agent-card.cjs (34/34 card tests pass), trimmed docs/agent-chips.md to stay within the reference word budget (docs:check passes, 3 pre-existing develop/ warnings), full npm run test:unit 15758 pass / 0 fail. Deployed with bob plugins sync --no-pull (dry-run now up to date). agent_count field confirmed against bob-cli docs/agents.md. Changes remain uncommitted in the external bob-plugins checkout; commit decision deferred to the final declaration.

## Dependencies

- **Blocks:** [dev-4s.1.11](dev-4s.1.11.md) ◐ · ⧖ 2026-12-30
- **Depends on:** [dev-4s.1.8](dev-4s.1.8.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.10](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.10/README.md) | [dev-4s.1.10](dev-4s.1.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.10][1] | Need the phase scope and design file for the assigned phase bead | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.10/README.md

<!-- sase:referenced-by:end -->
