# Bead: dev-5f — sase: load the agent index once when a prompt waits on several agents

[Bead Pages](../README.md) / dev-5f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:23 EST

## Description

`build_wait_results` (`src/sase/axe/run_agent_wait_results.py:74`) calls `_result(dependency)` once per agent, and each call loads the artifact index again. `run_results` in the same file reads a whole batch with one query.

Measured in dev-4s.1.4: about 0.2 seconds per agent waited on. A swarm step that waits for ten agents spends about two seconds on this before it starts.

**Wanted.** Use the same batched query for both functions, with a test that the index is loaded once for several agents.

---

\## Feature proposal

Make build_wait_results use one batched artifact query, as run_results already does.

The repeated loading was there before dev-4s.1 and has nothing to do with followers.

## Lineage

```mermaid
flowchart TD
    n0["dev-5f: sase: load the agent index once when a prompt waits on several agents [open]"]
```
