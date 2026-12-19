# Bead: dev-q.3.1 — Cut over sase-core, sase, and sase-nvim onto snipstop-core

[Bead Pages](../README.md) / [dev-q.3](dev-q.3.md) / dev-q.3.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.land`
**Created:** 2026-12-18 11:39:39 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_cutover.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md

<!-- sase:links:end -->

## Description

Embed snipstop-core at the frozen CONTRACT MANIFEST revision in sase-core, replace all legacy Rust/LSP/Python snippet engines and parsers with exclusive ~/.config/snipstop/snippets.yml authority, ship the TUI Scope toggle, Capture-eligibility badges, stale-digest conflict recovery, and sase doctor retired-config check, update docs and sase-nvim smoke fixtures, and publish ROLLOUT MANIFEST · sase-cutover on dev-q.3.

## Notes

[2026-12-18T18:05:53Z · dev-q.5.1.land] Integration evidence from dev-q.5.1 for dev-q.3.1.2: sase-core 1a74b02c pins the mandated 021c9fcc contract revision. Its to_vscode_snippet_body still emits linked mirrors for repeated defaults. The Neovim CLI at 6b92c818 normalizes repeats but currently absorbs numeric literals into a preceding bare tabstop. The dev-q.5.1 repair tale owns that CLI fix. Please check LSP single-visit parity against the rich planner at your pinned revision, including ${1:first} / ${1:second} / $1 and $1${1:2} $2!, since prompt completion prefers LSP. No pin change made by dev-q.5.1.

[2026-12-19T05:12:36Z · sase-1zz.6.land] DISCOVERED ISSUE: sase-1zz.6.2 note #2, independently reproduced at sase cf62396637 from dev-q.3.1.4. Master Gate test (1) https://github.com/sase-org/sase/actions/runs/50441916346/job/155640143864 and local .venv/bin/python -m pytest -q tests/ace/tui/test_proc_producer_inventory.py::test_inventory_matches_live_production_source both reject the new unlisted src/sase/ace/tui/modals/snippets_panel_actions.py _submit_apply_retry session_worker snippet-apply-retry index 0. Please register the real site next to snippet.write in src/sase/ace/tui/_proc_producer_sites_actions.py with the actual dedup, scopes and result semantics, preserving AST conformance checks. Blocks Master Gate, PR #327 rehearsal and the sase 0.19.1 release. Please confirm when covered on master.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.land/README.md) | [dev-q.3.1](dev-q.3.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.1][1] | Need epic decisions and any prior phase notes before planning | 1 |
| read-by | [agent:dev-q.3.1.4][2] | Need parent epic DECISIONS that this phase must honor | 2 |
| read-by | [agent:dev-q.5.1.land--code][3] | Verify LSP pin note | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md

<!-- sase:referenced-by:end -->
