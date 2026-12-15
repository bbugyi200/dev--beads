# Bead: beads-2.5 — Line-borne agent link writer (bob-cli)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.5` · **Size:** medium
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-15 02:18:06 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

agent-bind: bob agents bind performs one guarded task transaction (note, line-borne link, tag consumption, block-id mint, optional lane raise, stamped Work Log), is idempotent, and keeps agent links out of derived titles.

## Notes

[2026-12-15T07:17:40Z · beads-2.5] PROPOSED FOLLOW-UP: Align bob-sase models with the real bob agents JSON — bob-sase BobClient.show_agent/update and BindResult read an `agent` object, but bob-cli emits `agent_note` for show, update, and bind (same note view). BindResult should read task (locator string), block_id, lane, lane_raised, replaced (stem or null), and agent_note per bob-cli docs/agents.md#json; bind-macro (beads-2.7) consumes it.

[2026-12-15T07:17:44Z · beads-2.5] PROPOSED FOLLOW-UP: Strip agent links from task-merge/split copy text — bob task merge copies a bound source task description via note_tasks::clean_description into the target requirement, so the req would carry [[agents/…|🤖 name]] and a chip; drop agent links there (bob-cli task_merge payload, docs/task-merge.md §2).

[2026-12-15T07:17:48Z · beads-2.5] PROPOSED FOLLOW-UP: Re-point agent notes on non-move relocations — only the bob task move engine (plus capture routing and restore, which share it) drags agent-note parent:/task: along (agents::residence); bob task archive to done/ leaves them stale. Extend the residence rule there, or have bob agents list warn on a task link that no longer resolves.

[2026-12-15T07:17:52Z · beads-2.5] PROPOSED FOLLOW-UP: Exclude agent links from bob-plugins derived titles — bob-cli display_title/normalize_title/title_for_mint and minting now drop [[<agents.folder>/…]] links, but plugin-side title derivation (walk cards and similar) must do the same so no card reads 🤖 <name>; fold into the agent-chip phase or a bob-plugins task.

[2026-12-15T07:17:55Z · beads-2.5] PROPOSED FOLLOW-UP: bob-cli decision records (memory carve-out, not written by this phase): (1) bob agents bind is the one task-line write per agent run and raises Ready/Next to In Progress, never touching derived Blocked (cites task-lanes-are-sticky, task-status-is-derived); (2) agent links are identity, not title — excluded from derived titles and minting, and moves drag the agent note parent:/task: along.

[2026-12-15T07:18:06Z · beads-2.5] bob-cli: added bob agents bind (src/native/agents/bind.rs, bind_cli.rs, links.rs, residence.rs). One guarded transaction under the vault lock: --expect digest guard (exit 3, writes nothing), closed-task refusal (exit 2), agent note created first (running, origin bind, -2/-3 stem suffix for other runs), then one task-line write that consumes #agent/#agent_plan/#agent_research, inserts [[agents/<YYYY>/<stem>|🤖 <name>]] before trailing fields and ^id (replacing a different agent link), mints a block ID when missing, raises [ ]/[*] to [/] (Blocked [?] untouched), and stamps one Work Log entry; stale_note undo; idempotent replay. Agent links are excluded from display_title, normalize_title, title_for_mint (3 copies), and suggest/mint_block_id; bob task move now drags agent-note parent:/task: along. JSON (schema_version 1) and docs in docs/agents.md#bind, task-move.md, regenerated CLI reference. Verified: 12 bind unit tests + residence/link/title tests; CLI tests for plugins-off Markdown match, byte-identical replay, --expect mismatch/closed refusals writing nothing, link survival through bob task move/merge/split, help ordering; just check green (fmt, clippy gate exit 0, 15828 tests passed / 0 failed); just docs-check passed; fixture vaults only; no sase/memory, Cargo.toml version, or CHANGELOG edits; epic-symbols: none.

## Dependencies

- **Depends on:** [beads-2.3](beads-2.3.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.4](beads-2.4.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [beads-2.7](beads-2.7.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md) | [beads-2.5](beads-2.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.10][1] | Need notes from bridge-commands, chip, bind phases for rollout smoke test | 1 |
| read-by | [agent:beads-2.3][2] | Coordinate the requests digest/locator contract the bind phase consumes | 1 |
| read-by | [agent:beads-2.5][3] | Need the phase scope and design file | 1 |
| read-by | [agent:beads-2.7][4] | Need sibling phase notes for bob-sase context and coordination | 2 |
| read-by | [agent:research.9e.cld][5] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][6] | Audit phase 5 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][7] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
