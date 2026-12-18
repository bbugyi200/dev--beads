# Bead: dev-q.5.1.2 — Prepare scratch chezmoi LuaSnip cutover and 5-shim cleanup patch

[Bead Pages](../README.md) / [dev-q.5.1](dev-q.5.1.md) / dev-q.5.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) · **Assignee:** `dev-q.5.1.2` · **Size:** medium
**Created:** 2026-12-18 11:35:18 EST
**Plan:** [202612/neovim\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)

## Description

chezmoi-cutover: verify and export the chezmoi LuaSnip cutover and 5-shim deletion inside a disposable scratch clone (no repo commit on the Build Track), adding config.snipstop load_standalone + debounced async regeneration + ghost-free reload + sase-macro-lsp cmp_entry_filter, run_onchange_after_export_snipstop_nvim.sh.tmpl, _snip_utils.lua pruning, .chezmoiremove updates, and busted/bashunit tests; pass chezmoi just check and register the verified git format-patch artifact.

## Dependencies

- **Depends on:** [dev-q.5.1.1](dev-q.5.1.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.5.1.3](dev-q.5.1.3.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.2/README.md) | [dev-q.5.1.2](dev-q.5.1.2.md) | 0 |
