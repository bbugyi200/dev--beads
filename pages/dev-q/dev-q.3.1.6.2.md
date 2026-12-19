# Bead: dev-q.3.1.6.2 — Ratchet sase-core, fix sase TUI/proc/doc gaps, and prove parity

[Bead Pages](../README.md) / [dev-q.3.1.6](dev-q.3.1.6.md) / dev-q.3.1.6.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) · **Assignee:** `dev-q.3.1.6.2` · **Size:** small
**Created:** 2026-12-19 00:42:55 EST · **Closed:** 2026-12-19 02:25:25 EST
**Plan:** [202612/sase\_cutover\_land\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:dev-r][1] | Phase 2 reported different projection sources for the same macro during parity verification |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-r/README.md

<!-- sase:links:end -->

## Description

sase-fixes-parity: ratchet sase-core-revision.txt to Phase 1 landed sase-core SHA, verify or register snippet.apply_retry in _proc_producer_sites_actions.py and inventory tests, wire gX source_digest conflict guard and gt conflict-reload digest refresh, preserve unguarded_variable diagnostics and existing sase scope in SnippetNameModal, update docs/reference/tui/prompt-completion-panels.md, pass sase tool run check and docs-check, and prove 3-layer parity plus headless sase-nvim smoke tests.

## Notes

[2026-12-19T07:13:19Z · dev-q.3.1.6.2] PROPOSED FOLLOW-UP: Align project-macro source resolution between sase-core CatalogLoader and sase get_all_macros — one project macro projects in load_editor_snippet_catalog but not in load_snippet_catalog (same name resolves to different snippet triggers per loader); snippet-surface parity is byte-identical, this is macro-loader scope only.

[2026-12-19T07:25:25Z · dev-q.3.1.6.2] Phase 2 done and green. Ratcheted sase-core-revision.txt c362cb16 -> 60dc98f8472f3835923fcd72abee2b1c4a9d82a5 (Phase 1 SHA; origin/master has since moved to 6c288c2a via unrelated core-gateway feat at 01:37, pin intentionally stays at Phase 1). apply_retry verified present+covered, no registration needed. Wired gX source_digest guard (UnifiedSaveLocation/UnifiedMacroSaveResult.source_digest populated off-thread, modal passes it in snippet mode, _write_snippet_target passes expected_digest) with conflict-modal test. Wired gt Reload digest refresh (on_digest_refreshed callback through save_snippet/_recover_snippet_conflict into refresh_snippet_target_disk_state) with reload-then-save regression test. Catalog now preserves unguarded_variable diagnostics (unit test). SnippetNameModal preserves existing sase scope (unit test). Docs updated for braced defaults, Scope toggle, badges, Reload/Review diff, apply-failed retry. Verification: sase tool run check ff7b96896398e35f4a35ca24e028c9f7 exit 0; docs-check pass; 3-layer parity OK (fixture 15 spellings sha 1fcdfcb4dbf33c7f, greet composed capture count 2, seeded 259 spellings sha 8e87ab24e2ed7fd6, shared macro templates identical); headless nvim smoke x3 pass (snippet, placeholder, config). One PROPOSED FOLLOW-UP recorded: project-macro source-resolution divergence between sase-core loader and sase loader (single extra editor-side trigger, shared set identical). epic-symbols clean.

## Dependencies

- **Depends on:** [dev-q.3.1.6.1](dev-q.3.1.6.1.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.6.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.2/README.md) | [dev-q.3.1.6.2](dev-q.3.1.6.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-q.3.1.6.land--code][2] | Need the second completed repair phase evidence before rolling up the tale | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
