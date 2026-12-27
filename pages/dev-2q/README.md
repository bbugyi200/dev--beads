# Bead: dev-2q — bob task relate: say which agents a completing label starts

[Bead Pages](../README.md) / dev-2q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-2c.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 07:34:18 EST

## Description

Proposed by dev-2c.1.2 (note 4). bob-cli's src/native/capture/agent_waits.rs (find_agent_starts) already computes the answer for a capture batch; bob task relate writes one relation and could ask the same rule. See docs/task-relations.md section 24.

---

\## Feature proposal

When 'bob task relate' completes a task through a complete label and that leaves a tagged task with nothing unfinished to wait for, add agent_starts[] to its JSON and 'starts 1 agent' to its text, as bob capture does.

The epic's plan asked for this only in 'bob capture'. Nothing starts wrongly today; one command is just silent about it.

## Lineage

```mermaid
flowchart TD
    n0["dev-2q: bob task relate: say which agents a completing label starts [open]"]
```
