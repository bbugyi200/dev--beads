# Bead: dev-35.1.2 — Agent notes keep the recipe and the log stamps

[Bead Pages](../README.md) / [dev-35.1](dev-35.1.md) / dev-35.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.plan.md) · **Assignee:** `dev-35.1.2` · **Size:** medium
**Created:** 2026-12-28 14:22:45 EST · **Closed:** 2026-12-28 15:38:48 EST
**Plan:** [202612/obsidian\_agent\_log.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_agent_log.md)

## Description

recipe: save the exact SASE block on the agent note at pickup in bob-cli, and add the logged_at, logged_state and log_settled_at keys with their update flag.

## Notes

[2026-12-28T20:38:36Z · dev-35.1.2] PROPOSED FOLLOW-UP: Agent Card History misreads a saved SASE block with an unbalanced fence or a bob:agent marker inside an inner fence — agentCardHistory in bob-plugins plugins/bob-ledger-tools/src/142n-agent-card-model.js toggles on any run of the same fence character and ignores its length, so such a recipe can make History say "damaged" (found by reading the code, not run). Bob itself parses these notes correctly. Fits phase look or card: compare fence lengths, and skip the fence while collecting timeline entries.

[2026-12-28T20:38:41Z · dev-35.1.2] Names for later phases (bob-cli): AgentNote::saved_recipe() gives SavedRecipe {text, machine} only while its bytes match the recipe key; None means "not saved". show, bind and update JSON have agent_note.saved_recipe {text, revision, machine} or null; list has only recipe. The block is under **SASE block**, right after the callout. logged_at, logged_state and log_settled_at are Option<String> on AgentFacts; phase log_run sets the first two. update --log-settled is -L: needs --origin dispatch, the note owner, and logged_at (else invalid_value). An older Bob that updates a note drops the saved block but keeps the recipe key, so saved_recipe is null then.

[2026-12-28T20:38:48Z · dev-35.1.2] Claims (direct and queued) save the task's SASE block byte for byte with its machine on the agent note, with its revision in recipe; list/show/docs have the three log keys; update --log-settled is owner-only, logged-only and idempotent, also on dropped notes; accept and redo refuse logged notes with run_logged. Verified: sase tool run check passed (run 8aa2e4d061b8502a41500fcc0cccc4bf; only doc and comment wording changed after it) and bob-docs check passed. Tests cover a claim with, without and with an @machine block, a queued claim, a retry, an older note, CRLF, and recipes with fences or bob:agent text.

## Dependencies

- **Blocks:** [dev-35.1.3](dev-35.1.3.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [dev-35.1.4](dev-35.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [dev-35.1.5](dev-35.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-35.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.2/README.md) | [dev-35.1.2](dev-35.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-35.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-35.1.3][2] | Prior phase notes | 1 |
| read-by | [agent:dev-35.1.4][3] | Sibling phase notes for the requests phase | 2 |
| read-by | [agent:dev-35.1.5][4] | What the predecessor phase landed | 2 |
| read-by | [agent:dev-35.1.9][5] | See what earlier phase landed and its notes | 1 |
| read-by | [agent:dev-35.1.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.5/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.9/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.1.land.md

<!-- sase:referenced-by:end -->
