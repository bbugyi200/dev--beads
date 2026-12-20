# Bead: dev-18 — sase-core: emit Jinja delimiter and variable semantic tokens from sase lsp

[Bead Pages](../README.md) / dev-18

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4.1.land/README.md) · **Size:** medium
**Created:** 2026-12-20 18:01:10 EST

## Description

Proposed by dev-z.4.1.6 (note 1) while landing epic dev-z.4.1.

`sase lsp` (sase-core `crates/sase_macro_lsp/src/semantic_tokens.rs`) emits no semantic tokens for Jinja delimiters or variables: `{{ bob }}` and `{% if x %}` come back untokenized. The installed binary confirms it: the dev-z.4.1 land agent's real-LSP Obsidian smoke on 2026-12-20 got a 10-type legend, and the only tokens it returned were `+`, `dev`, `plan` and the macro name. Bob SASE (bob-plugins `plugins/bob-sase/src/035-tokens.js`, `065-highlights.js`) fills the gap with lexical Jinja spans and lets server spans take precedence. The Mac Capture client (dev-z.5) and Neovim would have to duplicate that fallback.

Proposal: add Jinja delimiter and variable token types to the semantic-token legend and emit them. They could also cover multi-line expressions and `{% raw %}` literal zones, so every client gets one native classification. Then let Bob SASE drop or narrow its lexical Jinja gap-filler.

---

\## Feature proposal

Proposed by dev-z.4.1.6 (note 1) while landing epic dev-z.4.1.

`sase lsp` (sase-core `crates/sase_macro_lsp/src/semantic_tokens.rs`) emits no semantic tokens for Jinja delimiters or variables: `{{ bob }}` and `{% if x %}` come back untokenized. The installed binary confirms it: the dev-z.4.1 land agent's real-LSP Obsidian smoke on 2026-12-20 got a 10-type legend, and the only tokens it returned were `+`, `dev`, `plan` and the macro name. Bob SASE (bob-plugins `plugins/bob-sase/src/035-tokens.js`, `065-highlights.js`) fills the gap with lexical Jinja spans and lets server spans take precedence. The Mac Capture client (dev-z.5) and Neovim would have to duplicate that fallback.

Proposal: add Jinja delimiter and variable token types to the semantic-token legend and emit them. They could also cover multi-line expressions and `{% raw %}` literal zones, so every client gets one native classification. Then let Bob SASE drop or narrow its lexical Jinja gap-filler.


Epic dev-z.4.1 was scoped as "no sase-core or sase change" and met its Jinja highlighting requirement with a client-side lexical fill. A server-side token change touches the shared LSP legend for every client, so it belongs to sase-core, not to the Obsidian plugin epic.

## Lineage

```mermaid
flowchart TD
    n0["dev-18: sase-core: emit Jinja delimiter and variable semantic tokens from sase lsp [open]"]
```
