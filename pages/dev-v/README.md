# Bead: dev-v — snipstop: yaml\_edit planner does not support flow-style YAML mappings

[Bead Pages](../README.md) / dev-v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** medium
**Created:** 2026-12-19 08:02:00 EST

## Description

Reported by dev-q.3.1.3 #8 (forwarded via dev-q.3 #4). In `bbugyi200/snipstop` (verified still line-oriented at `f79c852e6f543b946cae9f0fc7fec94de5189d07`), `load_snipstop_catalog` (via `serde_saphyr`) parses valid YAML 1.2 flow-style mappings such as `snippets: { demo: "hello" }`, but the line-oriented edit planner in `crates/snipstop-core/src/yaml_edit.rs` (`find_top_level_section`, `parse_entry_blocks`, `delete_from_section`, `upsert_into_section`) only scans indented block-mapping entries and returns `NotFound` when planning deletes or edits on those entries. Support flow-style mapping sections (either updating in place or normalizing the touched section cleanly to block style while preserving comments and unrelated sections) with unit tests covering upsert, remove, and move.

---

\## Bug

- **Location:** `snipstop crates/snipstop-core/src/yaml_edit.rs (find_top_level_section, parse_entry_blocks, delete_from_section, upsert_into_section)`

Create an isolated YAML file containing `version: 1\nsnippets: { demo: "hello" }\n`. Call `load_snipstop_catalog` (reads 1 global entry `demo`), then call `plan_remove_in_text` / `plan_snipstop_delete` for `demo` in global scope: returns `NotFound`. Reformatting the same entry as a block mapping (`snippets:\n  demo: "hello"\n`) plans and deletes cleanly.

Valid hand-edited Snipstop YAML configs that use flow-style mappings load cleanly for listing and expansion but fail mutation commands (`snipstop add/rm/mv` and SASE `gt`/`gX` save/delete flows).

## Lineage

```mermaid
flowchart TD
    n0["dev-v: snipstop: yaml_edit planner does not support flow-style YAML mappings [open]"]
```
