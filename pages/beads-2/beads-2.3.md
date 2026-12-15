# Bead: beads-2.3 — Read-only bob agents requests contract (bob-cli)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.3` · **Size:** medium
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-15 01:11:44 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

agents-requests: add the bob agents noun with a versioned, read-only requests JSON listing tagged live tasks (locator, digest, lane, parent chain, snapshot, flags) plus a --task single-task mode, with zero SASE knowledge.

## Notes

[2026-12-15T06:11:40Z · beads-2.3] For agent-bind (beads-2.5): reuse crate::native::agents::requests::block_digest(contents, &NoteTask) for --expect (12 hex, SHA-256 over the task line + child subtree with trailing whitespace dropped) so bind and requests agree byte-for-byte; request_for_task(root, agents_folder, locator) already resolves note:block-id, [[note#^id]], path#^id, and path@hex8[~N] (ParsedLocator is private in requests.rs; widen it if bind needs the NoteTask). Agent links are recognised as non-embed [[<agents.folder>/…]] on the task line; snapshot_title already strips them, independent of display_title/normalize_title/title_for_mint, which bind still owns.

[2026-12-15T06:11:44Z · beads-2.3] Shipped bob agents requests in bob-cli (src/native/agents/requests.rs, requests_cli.rs): schema_version 1 JSON listing live #agent/#agent_plan/#agent_research tasks (locator, block_id, residence, line, 12-hex block digest, lane, status_symbol, blocked_reason using blocked-marks keys, eligible, mode, parent_chain with stem/path/kind/project_name_aliases/sase_project, snapshot title/reqs/notes/images, flags gmail/recurring/prj_line, agent_links) plus -t/--task single-task mode (request + warnings) over every locator form; text table and detail views; one cached vault walk (vault_cache namespace agent_requests); zero SASE knowledge; never writes the vault. Registered in runner/native/completion/Command Mode catalog; documented in docs/agents.md#requests with regenerated CLI reference. Verified: 11 new unit tests (lane filtering incl. cancelled/done/blocked, digest stability vs in-block edits, gmail/recurring/prj flags, locators with/without block IDs, blocked reasons, snapshot, parent chain incl. cycles/missing parents, JSON schema snapshot) and 4 CLI tests; just fmt, just lint, full just test (9833 lib + 5042 cli, 0 failures), and just docs-check all pass; bob-sase BobClient models (RequestsReport/AgentRequest) parse the real output.

## Dependencies

- **Depends on:** [beads-2.2](beads-2.2.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [beads-2.5](beads-2.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md) | [beads-2.3](beads-2.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:beads-2.5][2] | Check requests phase handoff notes for the bind phase | 1 |
| read-by | [agent:research.9e.cld][3] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][4] | Audit phase 3 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][5] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
