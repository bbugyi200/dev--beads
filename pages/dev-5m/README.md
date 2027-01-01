# Bead: dev-5m — sase: test\_files\_dispatch\_skips\_active\_and\_workspace\_fallback finds files that another test left in a cache

[Bead Pages](../README.md) / dev-5m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.1.land.md) · **Size:** small
**Created:** 2027-01-01 02:39:41 EST

## Description

probe_files_deck(missing) reported 2 pages for an agent that has no files. desired_file_pages reads module-level caches (file_cache and _selected_agent_linked_delta_cache, keyed by the agent's identity), and the test does not clear them. Likely cause, not proven: another test in the same xdist worker left entries for an agent with the same identity. Fix: clear both caches around the test, or give its agents identities no other test uses.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback`
- **Repro:** ``

On sase 451916d594 plus unrelated bead changes: failed in 1 of 2 parallel full scoped runs (line 201, has_content=True, count=2). Passed 12 of 12 times when rerun alone or with its own file.

## Lineage

```mermaid
flowchart TD
    n0["dev-5m: sase: test_files_dispatch_skips_active_and_workspace_fallback finds files that another test left in a cache [open]"]
```
