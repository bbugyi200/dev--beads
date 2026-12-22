# Bead: dev-1o — sase: plan validation reports a memory overlap for two different strands of one web

[Bead Pages](../README.md) / dev-1o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.land/README.md) · **Size:** small
**Created:** 2026-12-22 01:03:25 EST

## Description

Two memory decisions that each name a different strand of the same memory web are refused as if they named the same note.

`resolve_memory_records` in `src/sase/sdd/_plan_decisions_shared.py` adds `web:<scope>:<path>` to the note keys for every web section, even when the selector named one strand. `_check_memory_overlap` in `src/sase/sdd/plan_decisions_host.py` then compares keys across decisions, so any two strands of one web collide on the web key. The strand keys added a few lines later are already distinct.

Likely fix: add the web key only when the selector names the whole web, and still report an overlap between a whole-web grant and any strand of that web.

Found by dev-z.2 (note 1) while planning two bob-cli decision-record corrections, and reproduced by the dev-z land agent on sase ea3c620809. The other half of that note, naming a memory note in another repository, is filed separately.

---

\## Bug

- **Location:** `src/sase/sdd/_plan_decisions_shared.py::resolve_memory_records`

In a bob-cli checkout, validate a tale plan whose `decisions:` holds two toggles, one with `memory: [decisions:task-owned-sase-blocks]` and one with `memory: [decisions:capture-edits-sase-blocks]`:

    sase plan validate plan.md
    error [decision-memory-overlap] decisions 'first' and 'second' resolve to the same note


A plan cannot give the reviewer separate yes/no answers for two records in one web, such as two bob-cli decisions.

## Lineage

```mermaid
flowchart TD
    n0["dev-1o: sase: plan validation reports a memory overlap for two different strands of one web [open]"]
```
