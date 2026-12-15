# Bead: beads-2.4 — Agent note species and bob agents update/list/show (bob-cli)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.4` · **Size:** medium
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-14 23:44:49 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

agent-note: add the agents/<YYYY>/<stem>.md species with v1 frontmatter, a bob-managed region, and user-owned Notes; inert rendering of agent text; idempotent, generation-safe update/list/show verbs.

## Notes

[2026-12-15T04:44:27Z · beads-2.4] PROPOSED FOLLOW-UP: Record the agent-note species decision in bob-cli decisions web — agents/<YYYY>/<stem>.md classified by folder (not a property-card species in v1), the agent note is the only post-bind write target, and Bob owns only v1 keys + the <!-- bob:agent:begin v1 --> region; phase rules forbade sase/memory edits, so this needs a memory-task owner.

[2026-12-15T04:44:31Z · beads-2.4] PROPOSED FOLLOW-UP: Give the new Go To Notes kind `agent` its own SF Symbol and label in bob-mac-capture — NoteGotoPickerPresentation decodes unknown kinds to the generic note fallback, so agent notes currently show as plain notes (safe, but indistinct).

[2026-12-15T04:44:34Z · beads-2.4] PROPOSED FOLLOW-UP: Rebalance bob-cli reference pages that sit at the 6000-word lint cap — docs/reference/configuration.md (5999), json-outputs.md (5999), and vault-format.md (5998) leave no headroom, so every new feature must trim unrelated prose; move dense subsections into budget-exempt contract pages.

[2026-12-15T04:44:38Z · beads-2.4] Handoff for beads-2.5 (bind) and beads-2.3 (requests): src/native/agents/ already has note::new_note/render_note (NewAgentNote), store::AgentsVault::relative_for, validate_stem, atomic_write, lock_vault, and clock_now — bind should reuse them and drop their cfg_attr(not(test), allow(dead_code)); bob agents requests should add a member to AGENTS_MEMBERS in src/runner.rs, a Command Mode row or EXCLUDED entry, and a section in docs/agents.md (contract page registered as order 67).

[2026-12-15T04:44:49Z · beads-2.4] bob-cli: agents/<YYYY>/<stem>.md species (folder-classified, Go To Notes kind agent, agents.folder config default agents), v1 frontmatter, 12 reserved states (writes running/review/review_thin/declined/failed/unknown), versioned bob-managed region, inert agent text via gmail inert boundary, and bob agents list/show/update with schema_version 1 JSON; contract page docs/agents.md registered (order 67) with pointers from configuration/vault-format/json-outputs/capture. Verified: just check green (fmt, clippy gate, cargo test --workspace 15748 passed/0 failed; no new clippy warnings in touched files), just docs-check passed (budgets under 6000, contract registry/llmstxt/README hash updated), tests use fixture vaults via BOB_DIR only; no sase/memory, Cargo.toml version, or CHANGELOG edits; epic-symbols: none.

## Dependencies

- **Blocks:** [beads-2.5](beads-2.5.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [beads-2.9](beads-2.9.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md) | [beads-2.4](beads-2.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:beads-2.5][2] | Check what the agent-note phase landed and its notes | 1 |
| read-by | [agent:research.9e.cld][3] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][4] | Audit phase 4 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][5] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
