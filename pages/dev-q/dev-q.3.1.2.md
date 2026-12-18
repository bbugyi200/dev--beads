# Bead: dev-q.3.1.2 — Cut over Rust loaders and sase-macro-lsp onto snipstop-core

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.2` · **Size:** medium
**Created:** 2026-12-18 11:39:40 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Description

core-loaders-lsp: rewire macro_catalog::loader_sources::load_user_snippets and load_editor_snippet_catalog exclusively onto snipstop-core plus opt-in project .snipstop.yml and read-only macro overlay, replace sase_macro_lsp::catalog_cache with atomic (context, revision) snapshots, switch lsp_convert.rs to to_vscode_snippet_body, add suffix trigger completion, and pass sase tool run check.

## Dependencies

- **Depends on:** [dev-q.3.1.1](dev-q.3.1.1.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [dev-q.3.1.3](dev-q.3.1.3.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.2/README.md) | [dev-q.3.1.2](dev-q.3.1.2.md) | 0 |
