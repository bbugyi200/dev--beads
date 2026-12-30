# Bead: dev-43.1.2 — Name the owning machine in bob agents list and show

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.2` · **Size:** small
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 01:24:12 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

owner_view: In bob-cli, add `owner` and `owned` to every agent note's JSON, and name the machine in the text of `bob agents list` and `show`. First half of dev-3p.

## Notes

[2026-12-30T06:24:12Z · dev-43.1.2--1] Verified owner_view in bob-cli: added owner and owned to list_row_json and note_json (list, show, update, bind, accept, drop, redo), dispatch-only text display (show owner row, list @<owner> with >=2 machines), invalid-routing null/warning behavior, docs/agents.md and docs/reference/json-outputs.md updates, and unit + CLI tests. Verified with sase tool run check (run 86ce352cd72c7071823c9e6211192f62, exit 0, verdict pass) and just docs-check (449 passed, 1 skipped; docs/reference/json-outputs.md at 5,988 words). With an older bob build, sase-bob keeps probing until updated.

## Dependencies

- **Blocks:** [dev-43.1.3](dev-43.1.3.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.2.md) | [dev-43.1.2](dev-43.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.2--1][1] | Verify phase scope, decisions, and current status before closing | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.2.md

<!-- sase:referenced-by:end -->
