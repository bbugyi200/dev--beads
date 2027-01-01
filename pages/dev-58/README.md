# Bead: dev-58 — sase: a model fork beside real Jinja fails to render in macros and prompts

[Bead Pages](../README.md) / dev-58

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** medium
**Created:** 2026-12-31 20:50:41 EST

## Description

Proposed by dev-4f.1.4 (#4) and reproduced by dev-4f.1.land on sase b25e0b4049.

Jinja reads the `{%` in `%{%m:opus | ...}` as the start of a block tag. A macro whose body has such a fork and also real Jinja fails to render. dev-4f.1.4 fixed this only for text written in a `sase` block (`render_authored_block`). The same text in a normal prompt fails too, through `render_toplevel_jinja2`.

Fix: share the protection that `render_authored_block` uses with macro bodies and top-level prompts.

---

\## Bug

- **Location:** `src/sase/macro/_processor_render.py and src/sase/macro/_jinja.py`

Expand a macro with the body "%{%m:opus | %m:sonnet} Fix {{ 1 + 1 }}.": MacroArgumentError, "template error: Encountered unknown tag 'm'". A space after the brace, as in "%{ %m:opus", avoids it.

Authors of macros and prompts that fork over models and use a variable get a template error that does not point at the fork.

## Lineage

```mermaid
flowchart TD
    n0["dev-58: sase: a model fork beside real Jinja fails to render in macros and prompts [open]"]
```
