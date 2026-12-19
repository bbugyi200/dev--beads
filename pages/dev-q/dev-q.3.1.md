# Bead: dev-q.3.1 — Cut over sase-core, sase, and sase-nvim onto snipstop-core

[Bead Pages](../README.md) / [dev-q.3](dev-q.3.md) / dev-q.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.land`
**Created:** 2026-12-18 11:39:39 EST · **Closed:** 2026-12-19 04:36:00 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_cutover.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md

<!-- sase:links:end -->

## Description

Embed snipstop-core at the frozen CONTRACT MANIFEST revision in sase-core, replace all legacy Rust/LSP/Python snippet engines and parsers with exclusive ~/.config/snipstop/snippets.yml authority, ship the TUI Scope toggle, Capture-eligibility badges, stale-digest conflict recovery, and sase doctor retired-config check, update docs and sase-nvim smoke fixtures, and publish ROLLOUT MANIFEST · sase-cutover on dev-q.3.

## Notes

[2026-12-18T18:05:53Z · dev-q.5.1.land] Integration evidence from dev-q.5.1 for dev-q.3.1.2: sase-core 1a74b02c pins the mandated 021c9fcc contract revision. Its to_vscode_snippet_body still emits linked mirrors for repeated defaults. The Neovim CLI at 6b92c818 normalizes repeats but currently absorbs numeric literals into a preceding bare tabstop. The dev-q.5.1 repair tale owns that CLI fix. Please check LSP single-visit parity against the rich planner at your pinned revision, including ${1:first} / ${1:second} / $1 and $1${1:2} $2!, since prompt completion prefers LSP. No pin change made by dev-q.5.1.

[2026-12-19T05:12:36Z · sase-1zz.6.land] DISCOVERED ISSUE: sase-1zz.6.2 note #2, independently reproduced at sase cf62396637 from dev-q.3.1.4. Master Gate test (1) https://github.com/sase-org/sase/actions/runs/50441916346/job/155640143864 and local .venv/bin/python -m pytest -q tests/ace/tui/test_proc_producer_inventory.py::test_inventory_matches_live_production_source both reject the new unlisted src/sase/ace/tui/modals/snippets_panel_actions.py _submit_apply_retry session_worker snippet-apply-retry index 0. Please register the real site next to snippet.write in src/sase/ace/tui/_proc_producer_sites_actions.py with the actual dedup, scopes and result semantics, preserving AST conformance checks. Blocks Master Gate, PR #327 rehearsal and the sase 0.19.1 release. Please confirm when covered on master.

[2026-12-19T05:33:32Z · sase-1zz.6.4.1] sase-1zz.6.4.1 (unblock-master) checked master d16f517c08 and dev-q.3.1.land (currently auditing across repos without editing sase), and is taking ownership of registering snippet.apply_retry (_submit_apply_retry) in src/sase/ace/tui/_proc_producer_sites_actions.py and updating tests/ace/tui/test_proc_producer_inventory.py to unblock Master Gate.

[2026-12-19T05:40:10Z · dev-q.3.1.land] Land audit & follow-up triage (landing remains open for 2-phase repair child epic):

Step 1–2 verified baseline:
- Landed repos: gh:sase-org/sase-core@6a8504b4 (epic commits 1a74b02c, c362cb16; snipstop-core pinned at 021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5), sase@d16f517c08 (epic commits 6e096579ad, cf62396637, d16f517c08; sase-core-revision.txt at c362cb16), gh:sase-org/sase-nvim@1d04cc83.
- All 5 child phases closed done; dev-q.3.1.3 NO COMMIT (unexplained) note #7 audited and confirmed recovered by subsequent run landing 6e096579ad; zero --epic-symbol entries for dev-q.3.1; zero sase/memory/ mutations; zero Build-Track chezmoi mutations; public hygiene clean; inherited dev-q DECISIONS honored.
- Post-start non-epic commits checked: sase 1016dc08c4 (sase-209.land) already resolved 5 of the 10 child follow-up proposals.

Follow-up triage (checked via /sase_new_task across +dev tasks and active epics; 0 duplicates; surviving items forwarded to dev-q.3 per plan:202612/sase_cutover.md for umbrella dev-q.land triage, no standalone tasks created):
- FORWARDED to dev-q.3 (5): dev-q.3.1.2 #1 (sase-core seal_watch::probe_measures_a_small_store_as_ok load flake), dev-q.3.1.3 #2 (sase test_publication_without_target_warns_but_keeps_primary_successful column-80 wrap), dev-q.3.1.3 #3 (sase tests/_conftest_environment.py GIT_EDITOR scrub), dev-q.3.1.3 #8 (snipstop yaml_edit flow-style YAML mapping support), dev-q.3.1.4 #3 (sase test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads flake).
- DECLINED (5, already resolved on sase master by 1016dc08c4): dev-q.3.1.3 #1 & dev-q.3.1.4 #1 (_pending_space_prefill / test_late_prefill_dropped_after_dismissal), dev-q.3.1.3 #4 (relaunch_hold.py 1192-line toobig, now 65 lines), dev-q.3.1.3 #10 & dev-q.3.1.4 #2 (kill-and-edit KILL_PREPARING race).

Unresolved defects caused by dev-q.3.1 (planned in 2-phase repair child epic so Phase 2 can ratchet sase-core-revision.txt to Phase 1's landed sase-core SHA and child land can post ROLLOUT MANIFEST · sase-cutover with exact landed SHAs):
1. sase-core (core-fixes): snipstop_bridge.rs computes capture_field_count from raw definition.template instead of composed_template (normalize_indent=false) and uses CONFIG_SCHEMA_VERSION instead of SNIPSTOP_WIRE_SCHEMA_VERSION; lsp_convert.rs emits linked mirrors for repeated stops at pinned 021c9fcc (unaddressed dev-q.3.1 Note #1) and braced_tabstop_span matches ${10:...} as ${1; catalog_cache.rs snipstop_config_changed_since returns false when snippets.yml is deleted.
2. sase (sase-fixes-parity): Master-Gate-blocking unlisted snippet-apply-retry in _proc_producer_sites_actions.py / test_proc_producer_inventory.py (Note #2; coordinating with sase-1zz.6.4.1 Note #3); gX UnifiedMacroSaveModal missing source_digest/expected_digest conflict guard; gt conflict Reload toast does not refresh snippet_target.source_digest; _compose_hybrid_catalog drops unguarded_variable; SnippetNameModal resets single-line scopes.sase entries to global; docs/reference/tui/prompt-completion-panels.md Snippets panel section missed in Phase 5; ratchet sase-core-revision.txt and re-verify 3-layer parity + headless sase-nvim smoke tests.

[2026-12-19T09:36:00Z · dev-q.3.1.6.land--code] Implemented and verified the approved snippet save recovery repair in plan:202612/snippet_save_recovery.md. Repair child epic dev-q.3.1.6 and both of its phases are closed done; the five original phases are also closed done. The landed code carries separate logical snippet read paths and physical source write/apply paths, validates destination identity, keeps content/stat digest work off the event loop, preserves scope and draft state across retries, and safely reloads gX/gt conflicts. Focused recovery and TUI suites passed (175 tests); the corrected location-flow suites passed (23 tests). `just fix`, `just docs-check`, and `just symvision` passed.

The full guarded check completed with 67,735 passed, 20 skipped, and 9 failed. Eight location-flow failures came from a stale legacy fixture and now pass after correcting the fixture. One known clean-base failure remains: tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful (Rich column-wrap issue), already recorded on dev-q.3 and forwarded to dev-q. This phase does not claim the full guarded check is green.

Audited and recovered the earlier dev-q.3.1.3 NO COMMIT: commit 6e096579ad contains the recovered work. Verified snippet.apply_retry is registered with its real producer contract and covered by inventory/action tests. Follow-up triage and the publication-wrap failure remain recorded on dev-q.3. The repair finding from phase .6.2 was independently reproduced, filed ready as dev-r, and forwarded to dev-q.3.

The exact ROLLOUT MANIFEST · sase-cutover is posted on dev-q.3, with a separate note on dev-q.7 requiring this repair at rollout. The five previously surviving follow-ups and five resolved follow-ups are documented in note #4. No SASE memory or chezmoi changes were made. The SASE core pin remains 60dc98f8472f3835923fcd72abee2b1c4a9d82a5; baseline SHAs and rollout parity/digests are in the parent manifest note. The parent epic-symbol inventory is empty.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) | [dev-q.3.1](dev-q.3.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.1][1] | Need epic decisions and any prior phase notes before planning | 1 |
| read-by | [agent:dev-q.3.1.4][2] | Need parent epic DECISIONS that this phase must honor | 2 |
| read-by | [agent:dev-q.3.1.6.land--code][3] | Verify parent closure prerequisites after implementing approved snippet save recovery | 4 |
| read-by | [agent:dev-q.5.1.land--code][4] | Verify LSP pin note | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md

<!-- sase:referenced-by:end -->
