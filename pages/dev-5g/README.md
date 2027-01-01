# Bead: dev-5g — sase: a bead an agent returned is not shown as edited

[Bead Pages](../README.md) / dev-5g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:30 EST

## Description

sase-core's touch index reports `returned` when an agent records a bead return (`crates/sase_core/src/bead/touch_index.rs:278`). sase's own list of verbs does not know that word.

`src/sase/bead/touch_glyphs.py` leaves `returned` out of both `EDITED_VERBS` (line 24) and `TOUCH_VERB_ORDER` (line 41). So:

- a bead that an agent only returned is not drawn as edited
- `sase bead touched` does not offer `returned` as a verb to filter by, because `cli_touched.py` and `parser_bead_touched.py` take their choices from `TOUCH_VERB_ORDER`

Add the verb to both, and add a test that every verb the core can emit is in `TOUCH_VERB_ORDER`, so the next new verb cannot be missed.

---

\## Bug

- **Location:** `src/sase/bead/touch_glyphs.py:24 and :41`

Run 'sase bead return' on a bead, then 'sase bead touched --help': 'returned' is not among the verbs.

A return cannot be filtered for, and a bead that was only returned is not drawn as edited.

## Lineage

```mermaid
flowchart TD
    n0["dev-5g: sase: a bead an agent returned is not shown as edited [open]"]
```
