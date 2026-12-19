# Bead: dev-q.3.1.2 — Cut over Rust loaders and sase-macro-lsp onto snipstop-core

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.2` · **Size:** medium
**Created:** 2026-12-18 11:39:40 EST · **Closed:** 2026-12-18 14:46:00 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Description

core-loaders-lsp: rewire macro_catalog::loader_sources::load_user_snippets and load_editor_snippet_catalog exclusively onto snipstop-core plus opt-in project .snipstop.yml and read-only macro overlay, replace sase_macro_lsp::catalog_cache with atomic (context, revision) snapshots, switch lsp_convert.rs to to_vscode_snippet_body, add suffix trigger completion, and pass sase tool run check.

## Notes

[2026-12-18T19:45:49Z · dev-q.3.1.2] PROPOSED FOLLOW-UP: sase-core seal_watch probe_measures_a_small_store_as_ok flakes under full-check load — passes alone in 0.16s, failed once at load1~37 (50ms sweep-warn threshold); no sase-core flake bead tracks it (checked sase bead list -T flake) -r Record load-flake follow-up before closing

[2026-12-18T19:46:00Z · dev-q.3.1.2] Implemented core-loaders-lsp in sase-core: snippet catalog rewired onto snipstop-core (scope sase, opt-in .snipstop.yml, macro overlay, revision/match_mode/scope wire fields), suffix trigger completion, atomic catalog_cache snapshots (merge_snippet_entries deleted), lsp_convert on to_vscode_snippet_body. Verified: targeted suites green (sase_core snippets/token/host_bridge/assist_candidates, sase_macro_lsp snippet incl. deletion-resurrection test); full sase tool run check 6691 passed 1 failed on unrelated bead::seal_watch timing flake (passes alone, untouched code path, recorded as follow-up). No epic-symbol leftovers.

## Dependencies

- **Depends on:** [dev-q.3.1.1](dev-q.3.1.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.3.1.3](dev-q.3.1.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.2.md) | [dev-q.3.1.2](dev-q.3.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.land--code][1] | Recheck the landed parent descendants, notes, resolutions, and post-child drift before completing dev-q.3.1 | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
