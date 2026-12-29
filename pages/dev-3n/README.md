# Bead: dev-3n — bob-cli: agent notes of a nested task keep a stale task link when the parent moves

[Bead Pages](../README.md) / dev-3n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:38:11 EST

## Description

Proposed by dev-35.1.4 (note 2) and reproduced by the dev-35.1 land agent at bob-cli e1c2fae23. Not caused by that epic: linked agents always had it.

`bob task move` and the archive re-point agent notes only for the task that was moved. The callers (`src/native/task_move/plan.rs`, `src/native/collect_done/plan.rs`) pass only root tasks to `plan_agent_residence`. A nested task that moves along keeps a stale `task:` link on its own agent note.

Fix: also pass every nested task of the moved block that has an agent link or an Agent Log. Cover a move and an archive, with a linked run and a logged one.

---

\## Bug

- **Location:** `bob-cli src/native/task_move/plan.rs and src/native/collect_done/plan.rs`

In a scratch vault, put a task ^child with its own agent note under ^parent in a.md. Run bob task move a:parent -t b. Afterwards the note of ^parent says [[b#^parent]], and the note of ^child still says [[a#^child]], although the child is in b.md now.

The child's run points at a task that is not there, and its logged runs drop out of logged_runs, so its next run is refused or not linked.

## Lineage

```mermaid
flowchart TD
    n0["dev-3n: bob-cli: agent notes of a nested task keep a stale task link when the parent moves [open]"]
```
