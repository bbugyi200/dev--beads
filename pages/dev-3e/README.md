# Bead: dev-3e — sase: an unlocked docs install takes a pymdown-extensions release that the Pygments pin breaks

[Bead Pages](../README.md) / dev-3e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:14:00 EST

## Description

Proposed by dev-2z.1.1 (PROPOSED FOLLOW-UP #11). The dev-2z.1 land agent reproduced it on sase master b47cc1db1e.

`pyproject.toml` pins `pygments==2.19.2` but takes `pymdown-extensions` only through `mkdocs-material>=9.7,<10`. A new environment now gets pymdown-extensions 14.1, which needs Pygments 2.20 or later without declaring it. `uv.lock` still holds pymdown-extensions 10.21.2, so locked installs pass.

Add a bound for pymdown-extensions that suits the Pygments pin, or raise the Pygments pin.

---

\## CI failure

- **Node:** `tests/test_docs_heading_anchors.py::test_page_heading_ids_match_python_markdown_toc`

It fails every time in a new environment that has pygments 2.19.2 and pymdown-extensions 14.1. The dev-2z.1.1 agent and the dev-2z.1 land agent both saw it.

## Lineage

```mermaid
flowchart TD
    n0["dev-3e: sase: an unlocked docs install takes a pymdown-extensions release that the Pygments pin breaks [open]"]
```
