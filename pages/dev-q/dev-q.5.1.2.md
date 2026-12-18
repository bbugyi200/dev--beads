# Bead: dev-q.5.1.2 — Prepare scratch chezmoi LuaSnip cutover and 5-shim cleanup patch

[Bead Pages](../README.md) / [dev-q.5.1](dev-q.5.1.md) / dev-q.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) · **Assignee:** `dev-q.5.1.2` · **Size:** medium
**Created:** 2026-12-18 11:35:18 EST · **Closed:** 2026-12-18 12:17:20 EST
**Plan:** [202612/neovim\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:13527bd5a12da2e624e20801 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

chezmoi-cutover: verify and export the chezmoi LuaSnip cutover and 5-shim deletion inside a disposable scratch clone (no repo commit on the Build Track), adding config.snipstop load_standalone + debounced async regeneration + ghost-free reload + sase-macro-lsp cmp_entry_filter, run_onchange_after_export_snipstop_nvim.sh.tmpl, _snip_utils.lua pruning, .chezmoiremove updates, and busted/bashunit tests; pass chezmoi just check and register the verified git format-patch artifact.

## Notes

[2026-12-18T17:17:15Z · dev-q.5.1.2] PROPOSED FOLLOW-UP: Reconcile pruned LuaSnip placeholder defaults and divergent prose bodies — 2 of 30 pruned _snip_utils.lua triggers carried Lua-only default placeholder strings where migrated snippets.yml uses bare $N, and 4 pruned triggers had divergent Lua vs snippets.yml bodies.

[2026-12-18T17:17:20Z · dev-q.5.1.2] snipstop_sha=6b92c8189ffa099d8481d1f0fb51da36254cb959 chezmoi_base_sha=330123250fc8393ab35eb84a2a7df89c260b9a8d patch_artifact=file:explicit:13527bd5a12da2e624e20801 patch_sha256=abeaeb9424ec6a9fbb0786e35c7973ef213cd8dcdbfed988bee262787d366daa pruned=30 (29 global + 1 scopes.sase) kept=31 (3 special + 28 editor-local) excluded=3 (cb, cbb, +1 all.lua overlap) shims_deleted=5. Verified full chezmoi just check (fmt-check, keep-sorted, ruff, mypy, llscheck, luacheck 0 warnings/182 files, nvim busted 14 passed/2 pre-existing pending, hammerspoon busted 720 passed, bashunit 770 passed incl. 7 new hook tests, pytest 26 passed), git am --3way in fresh clone, headless multi-gen LuaSnip/cmp_luasnip reload + empty {} clear, disposable HOME .chezmoiremove + export hook execution, and clean live checkouts.

## Dependencies

- **Depends on:** [dev-q.5.1.1](dev-q.5.1.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.5.1.3](dev-q.5.1.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.2/README.md) | [dev-q.5.1.2](dev-q.5.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.5.1.land--code][1] | Recheck closed child 2 | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md

<!-- sase:referenced-by:end -->
