# Bead: dev-q.3.1.6 — Fix remaining sase-core and sase cutover defects for dev-q.3.1

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) · **Assignee:** `dev-q.3.1.6.land`
**Created:** 2026-12-19 00:42:55 EST · **Closed:** 2026-12-19 04:15:11 EST
**Plan:** [202612/sase\_cutover\_land\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_cutover_land_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md

<!-- sase:links:end -->

## Description

Fix composed capture_field_count, LSP single-visit repeated-stop parity, and deletion freshness in sase-core, then ratchet sase-core-revision.txt in sase, verify or register snippet.apply_retry in the ACE proc-producer inventory, wire gX stale-digest and gt conflict-reload digest refresh, update prompt-completion-panels.md, and prove 3-layer parity and headless sase-nvim smoke tests so dev-q.3.1 can land with exact committed SHAs.

## Notes

[2026-12-19T07:37:48Z · dev-q.3.1.6.land] Landing audit and follow-up triage. Both children closed done with no NO COMMIT notes. Only proposal, dev-q.3.1.6.2 #1, independently reproduced with same-name synthetic project and home macros in a neutral CWD. Macro source selection predates the cutover. No matching +dev task across statuses or related causal active epic. Created large bug dev-r, linked its proposing phase, verified ready and forwarded the disposition to dev-q.3. No declines. The five earlier survivors and five resolved reports from dev-q.3.1 note #4 retain their prior dispositions. Verified that 6e096579ad recovered dev-q.3.1.3 #7 after the failed stitch.
Reviewed core 833d043e and 60dc98f8 (wire schema and composed field count, repeated stops, numeric boundaries, deletion and overlay invalidation), SASE 786a2ad4b1 (pin, digest paths, diagnostics, modal, docs), Neovim 1d04cc83. Intervening 33088cb5ba already registered snippet.apply_retry correctly including AST and panel coverage, 6c288c2a is gateway-only relative to the pin. No epic symbols found, checked the actual master Justfile as well as +dev. No cutover changes to memory or chezmoi. Confirmed 76 focused tests pass. Isolated three-layer seed comparison verified 130 definitions + 129 aliases, 259 identical static spellings (sha256:4deb360ce3e8dd6e) plus 1 retained parameterized macro with alias, 261 identical editor and helper spellings (sha256:5daf026daaa70453), zero diagnostics. Hash over compact sorted UTF-8 JSON trigger to composed template map. Recorded post-seed legacy drift on dev-q.7 for gated reconciliation.
Keeping this epic open for a bounded tale. Additional real Textual and isolated filesystem probes at 786a2ad4b1 exposed a dropped gt Reload callback after retry, lost scope on reload/confirmation, scope-only no-op, concurrent first-file gX overwrite, and managed writes bypassing targeted apply when the resolved source is passed as the logical config. The existing successful tests do not cover these cases. No standalone tasks for these cutover defects.

[2026-12-19T09:15:11Z · dev-q.3.1.6.land--code] Completed the approved snippet-save recovery plan on SASE base 786a2ad4b1162e21599c64a12dbe5adb1aa06373. Kept the SASE core pin at Phase 1 SHA 60dc98f8472f3835923fcd72abee2b1c4a9d82a5; core HEAD 6c288c2a is gateway-only relative to that pin, and Neovim remains 1d04cc83ddb1f2061950aeba79e9788a08b85c3a. No core, Neovim, memory, or chezmoi files were changed.

Fixes cover distinct logical/read and physical/write/apply targets for managed snippets, destination deduplication, source identity validation, empty-file digest guards, consistent off-thread snapshots, repeatable conflict Reload with pane-generation checks, gX draft/caret retention, and scope persistence plus intentional Rust-backed scope moves. The existing test-only upsert wrapper was removed in favor of add_snippet(target=...). Integrated the overlapping landed origin/master stats CLI commit f772da448e and its Justfile symbol cleanup; local and remote Justfiles now agree on that cleanup.

Verification: just fix exited 0; git diff --check passed; just docs-check passed (3,305 URLs); just symvision passed; focused save/panel/proc/stats/mutation bundle passed 175 tests; location-first snippet-flow suites passed 23 tests after changing their stale ace.snippets fixture to Snipstop snippets.yml. The guarded ToolRun bc8ef9cc2e9a2466b0546f510750a25f passed all lint, symvision, validation, committed-plan, and docs stages, then reported 67,735 passed, 20 skipped, 9 failed. Eight failures were existing-definition location-flow tests using the legacy fixture; the corrected suites now pass 23/23. The remaining test_publication_without_target_warns_but_keeps_primary_successful failure is the clean-base Rich wrapping issue already recorded in dev-q.3.1 note 4 and forwarded to dev-q.3; no new follow-up is needed.

Rechecked dev-q.3.1.6.1 and .2 resolutions and notes. Both are closed done. The only .2 proposal, project-macro source divergence, was independently reproduced, filed ready as dev-r and forwarded to dev-q.3. No declines or NO COMMIT entries. The parent rollout manifest is recorded on dev-q.3, and dev-q.7 was told to carry this repair at rollout.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.6.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md) | [dev-q.3.1.6](dev-q.3.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@71c84d4`](https://github.com/bbugyi200/dev--plans/commit/71c84d40b2eca12e87529dc3ffd2a75697f80bf8) | docs(plans): complete snippet recovery and cutover plans | [dev-q.3.1.6](dev-q.3.1.6.md) | 2026-12-19 04:39:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.2][1] | Need epic DECISIONS and scope | 1 |
| read-by | [agent:dev-q.3.1.6.land--code][2] | Recheck the approved snippet save recovery landing, phase evidence, and rollup dependencies before closeout | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
