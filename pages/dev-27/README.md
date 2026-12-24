# Bead: dev-27 — bob-cli: add Bob's warning rows to the note-bullet glossary entry

[Bead Pages](../README.md) / dev-27

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-25--code](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-25.md) · **Size:** small
**Created:** 2026-12-24 09:52:03 EST

## Description

bob-cli's glossary entry for "note bullet" lists every row under a task that is not a note, and the mark each such row wears. The fix for dev-25 added one: Bob's own warnings are now a `warning` row in the task anatomy, never a note, with a triangle in place of the dot. The entry still implies that they are notes.

The contract is in bob-cli's `docs/task-anatomy.md`, "Bob's warnings" (`#warnings`), and the vectors are TA41 to TA44 in `tests/fixtures/task_anatomy/vectors.json`.

Do this only after the dev-25 change has landed in bob-cli. The approved plan for dev-25 (`plan:202612/agent_refusal_row_loop.md`) asked for this bead because a plan in the dev project cannot authorize an edit to bob-cli's memory.

---

\## Memory update

- **Path:** `glossary/note-bullet.md`

In bob-cli's `sase/memory/glossary/note-bullet.md`:

1. First paragraph, the list of rows that are not notes. After "a [[gmail-task]] wire (a direct link-only bullet to a saved mail note)," add: "one of Bob's own warnings (a direct child that starts with `⚠️ AGENT:`, `⚠️ **GMAIL ROUTE:**` or `⚠️ **KEEP ROUTE:**`; the same text deeper is a note),".
2. **Display** paragraph, the list of marks. Change "answer A, link and log glyphs" to "answer A, warning triangle, link and log glyphs".

Then run `sase memory init` in bob-cli.

## Lineage

```mermaid
flowchart TD
    n0["dev-27: bob-cli: add Bob's warning rows to the note-bullet glossary entry [open]"]
```
