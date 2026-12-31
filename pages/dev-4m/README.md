# Bead: dev-4m — sase: a legend can cite research written in the same turn if its directory is new

[Bead Pages](../README.md) / dev-4m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 19:16:18 EST

## Description

Proposed by dev-48.1.3 (PROPOSED FOLLOW-UP #2) and checked in the code by the dev-48.1 land agent. It is older than the epic, whose plan asked for legend behavior to stay as it was.

A legend must rest on research that existed before the planning turn, so SASE rejects a report written in the same turn with `legend-research-self-created`. The check compares the report's path with `git status`. When the report's directory is new, Git lists the directory and not the files in it, so nothing matches and the legend is accepted.

Fix: in the legend branch of `src/sase/sdd/plan_research_host.py`, call `_is_same_turn_created` with `new_directories=True`, as the tale and epic branch already does. Then drop the parameter if every caller passes it, and add a legend test with a report in a new directory.

---

\## Bug

- **Location:** `src/sase/sdd/plan_research_host.py _is_same_turn_created (legend caller)`

Write a report into a new, uncommitted directory of the research repo, name it under research: in a legend plan, and validate the plan in the same turn. No legend-research-self-created error appears. With the report in an existing directory, the error appears.

A legend can rest on research that nobody saw before the plan was written.

## Lineage

```mermaid
flowchart TD
    n0["dev-4m: sase: a legend can cite research written in the same turn if its directory is new [open]"]
```
