# Bead: dev-q.5.1.1 — Upgrade snipstop VS Code exporter and atomic --output

[Bead Pages](../README.md) / [dev-q.5.1](dev-q.5.1.md) / dev-q.5.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) · **Assignee:** `dev-q.5.1.1` · **Size:** medium
**Created:** 2026-12-18 11:35:18 EST
**Plan:** [202612/neovim\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)

## Description

vscode-exporter: extend VsCodeSnippet, VsCodeExportOptions, to_vscode_snippet_body, and snipstop export --format vscode in bbugyi200/snipstop with --vscode-scope, --exclude, default MatchMode::Suffix omission (+ --include-suffix opt-in), single-visit repeated placeholder normalization, atomic --output via write_text_atomic, tests, and regenerated CLI docs; pass just check and commit snipstop.

## Dependencies

- **Blocks:** [dev-q.5.1.2](dev-q.5.1.2.md) ◐ · ⧖ 2026-12-18
