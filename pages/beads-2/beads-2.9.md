# Bead: beads-2.9 — Agent chip and glyph in Obsidian (bob-plugins)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.9` · **Size:** medium
**Created:** 2026-12-14 22:21:06 EST · **Closed:** 2026-12-15 00:33:01 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

agent-chip: a display-only chip after agents/ links that reads agent-note frontmatter through the metadata cache only, plus the inline glyph that hides the robot alias, accessibility rules, and node tests.

## Notes

[2026-12-15T05:32:41Z · beads-2.9] PROPOSED FOLLOW-UP: bob-plugins fixture-copy tests ENOENT outside a bob-cli-relative layout — 12 npm test:unit cases (gap notes, snooze, walks planned-today, offer_close, task_wikilinks prose vectors) read canonical bob-cli fixtures from <repo>/../../../tests/fixtures, which does not exist in a sase external checkout (sase/repos/external/gh/bobs-org/bob-plugins); reproduced identically on the clean base (master 15221d09), so unrelated to agent chips. Fix: resolve the canonical dir via BOB_CLI_DIR / sibling ../bob-cli like scripts/docs-check.sh, or skip with a teaching message.

[2026-12-15T05:32:45Z · beads-2.9] PROPOSED FOLLOW-UP: bob-cli docs/agents.md could own the agent-chip display contract — other bob-plugins marks (mail-link-marks, off-clock chips, task-link marks) cite a bob-cli docs page as their display contract; agent chips are documented only in bob-plugins docs/agent-chips.md with vectors AC1–AC26 in scripts/test-ledger-tools-agent-chips.cjs. A short "Agent chip" section in bob-cli docs/agents.md (state → label table, neutral chip rule, closed-owner suppression) would match that convention.

[2026-12-15T05:33:01Z · beads-2.9] Agent chip + glyph shipped in bob-plugins bob-ledger-tools 1.187.33 (uncommitted at close; the turn finalizer commits). New fragments: 142m-agent-chips.js (pure core: [[agents/<YYYY>/<stem>|🤖 …]] tokenizer, agentNoteFactsFromFrontmatter per bob-cli docs/agents.md v1, labels for all 12 states incl. ● 12m / ✓ review · n / ✓ review · no evidence (amber) / ⊘ declined / ✕ failed / ? unknown / ◌ claimed|queued|held / ? asks you, neutral ⋯ no status for missing, unindexed, damaged, or unrecognized notes, elapsed formatting), 271j (Live Preview ViewPlugin: Decoration.mark over the alias 🤖 + chip widget at the link end, metadataCache changed/resolved and vault delete/rename listeners filtered to agents/, a minute tick that runs only while a running chip is on screen, toggle-agent-chips command + body.bob-agent-chips gate), 271k (Reading view sweep: glyph span + chip after a.internal-link, li[data-task] closed suppression). Zero subprocesses and zero vault writes (asserted by test). CSS: --bob-anatomy-glyph-agent stroke mask (16 viewBox, 1.75 stroke), caret-line reveal via .cm-line:not(.cm-active), amber via --text-warning, forced-colors and prefers-reduced-motion blocks. Docs: new docs/agent-chips.md (in nav) + Related link on bob-ledger-tools.md (that page was at 5999/6000 words, so a redundant phrase was trimmed). Verified: scripts/test-ledger-tools-agent-chips.cjs 26/26 (tokenizer, frontmatter→facts, every state label, closed-owner suppression, elapsed formatting, LP placement, reading view, toggle, liveness, CSS contract); npm run build:check clean; npm test perf 48/48 incl. the 'every production editor extension is timed' guard (createAgentChipsExtension added to EXPANDED_HOTSPOTS); npm run docs:check all gates passed. npm test:unit has 12 failures, all ENOENT on bob-cli fixtures outside this external checkout; they reproduce identically on clean base 15221d09 (see PROPOSED FOLLOW-UP). Per the plan, the worker did not run bob plugins sync; the deploy rides Bryan's next sync (rollout phase pilot checklist).

## Dependencies

- **Blocks:** [beads-2.10](beads-2.10.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.4](beads-2.4.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md) | [beads-2.9](beads-2.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.10][1] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 2 |
| read-by | [agent:beads-2.9][2] | Need the phase scope and design file | 1 |
| read-by | [agent:research.9e.cld][3] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][4] | Audit phase 9 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][5] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
