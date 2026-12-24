# Bead: dev-24 — bob-plugins: the note version sheet probably shows oversized paragraph gaps

[Bead Pages](../README.md) / dev-24

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1t.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 21:53:57 EST

## Description

Proposed by dev-1t.1.5 (#3). Not caused by the dev-1t.1 epic: the rules date from dc005572 (2026-12-16).

The note version sheet draws kept Markdown with `snapshotInertRender`, whose page carries Obsidian's `markdown-rendered` class. Paragraph margins come from `.bob-snapshot-inert-p`, a single class. Obsidian's own `.markdown-rendered p` rule outranks it, so paragraphs get Obsidian's larger margins. List items are `<p class="bob-snapshot-inert-li">`, so they are probably affected too.

dev-1t.1.5 saw these gaps in real Obsidian in the plan reader, which uses the same renderer and classes, and fixed them there with two-class selectors under `.bob-snapshot-inert-document`. That epic had decided to leave the version sheet alone.

Nobody has looked at the version sheet itself yet, so confirm the gaps there first. If they are real, raise the specificity of the shared rules and drop the copies under `.bob-snapshot-inert-document`.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/styles.css, .bob-snapshot-inert-p and .bob-snapshot-inert-li`

In real Obsidian, open the version sheet for a note whose kept version has several paragraphs and a list, and compare the gaps with `margin: 0 0 0.75em` for `.bob-snapshot-inert-p` and `0.1em 0` for `.bob-snapshot-inert-li` in `plugins/bob-ledger-tools/styles.css`. Inferred from the CSS and from the same defect in the plan reader; not yet reproduced in the sheet.


Kept note versions look looser than designed. Cosmetic only.

## Lineage

```mermaid
flowchart TD
    n0["dev-24: bob-plugins: the note version sheet probably shows oversized paragraph gaps [open]"]
```
