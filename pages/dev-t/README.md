# Bead: dev-t — sase: test\_publication\_without\_target\_warns\_but\_keeps\_primary\_successful fails on deep checkout paths due to Rich 80-column wrap

[Bead Pages](../README.md) / dev-t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** small
**Created:** 2026-12-19 08:01:18 EST

## Description

Reported by dev-q.3.1.3 #2 (forwarded via dev-q.3 #2) and independently reproduced by dev-q.3.1.6.land--code. In `sase` (verified still present at de0713e3a0ea540705b89e9d110f97e21037aade), `tests/test_commit_workflow_publication_outcomes.py:307-308` normalizes stdout with `output = " ".join(capsys.readouterr().out.split())` and asserts `f"skipped for repository {os.getcwd()!r}" in output`. When `sase` is checked out at a deep path (such as an agent-opened external checkout under `.../sase/repos/external/projects/sase`), Rich wraps the warning at 80 columns mid-path (e.g. `externa\nl/projects/sase`), so `.split()` + `" ".join(...)` inserts a space inside the path and fails the assertion. Either configure a wide/no-wrap console in the test or strip line-wrap breaks before asserting.

---

\## CI failure

- **Node:** `tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful`

Deterministic whenever `os.getcwd()` is long enough for Rich to soft-wrap the warning at column 80 (reproduced consistently across clean sase commits 18e8ebf25c, 3916f0cf32, d16f517c08, and 786a2ad4b1, and assertion confirmed unchanged at de0713e3a0:307-308).

## Lineage

```mermaid
flowchart TD
    n0["dev-t: sase: test_publication_without_target_warns_but_keeps_primary_successful fails on deep checkout paths due to Rich 80-column wrap [open]"]
```
