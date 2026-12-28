# Bead: dev-32 — sase-bob: a refused note of linked-task copies is still recorded as attached

[Bead Pages](../README.md) / dev-32

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-31.plan](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-31.plan/README.md) · **Size:** small
**Created:** 2026-12-27 22:29:19 EST

## Description

Copies of linked tasks are attached in src/bob_sase/sase_api.py by _attach_copies, which returns nothing. When the store refuses the note, it writes a plain note that says to ignore the names, but DraftResult does not say so. record_linked_targets in src/bob_sase/draft.py then takes the attached files from draft.copies, so the ledger's linked_targets rows name files the bead never got.

Suggested fix: return from _attach_copies whether the files were attached, carry that on DraftResult, and record no file names when they were not. Read at sase-bob 0707840.

---

\## Bug

- **Location:** `bobs-org/sase-bob src/bob_sase/sase_api.py:_attach_copies and src/bob_sase/draft.py:record_linked_targets`

Found by reading the code, not run: make project.append_note raise for the note that carries the copies, draft a bead with one copied linked task, then read its linked_targets row. It names the file although the bead has no such attachment.

Low. The late check never offers that copy again, and the lost file uses up one of the bead's 8 places.

## Lineage

```mermaid
flowchart TD
    n0["dev-32: sase-bob: a refused note of linked-task copies is still recorded as attached [open]"]
```
