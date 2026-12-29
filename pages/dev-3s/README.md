# Bead: dev-3s — bob-plugins: the task-tags fallback fixture is behind bob-cli

[Bead Pages](../README.md) / dev-3s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:39:07 EST

## Description

Proposed by dev-35.1.8 (note 2), which saw it on clean ff156faa. The dev-35.1 land agent reproduced it at 604c27c7 against bob-cli e1c2fae23. Not caused by that epic.

The recorded fallback fixture for task tags is behind bob-cli: the description of `#agent` is now "Hand to a SASE agent · links it into today". Record the fixture again from bob-cli. Without `BOB_CLI_DIR` the test is skipped, so a plain `npm test` does not show the drift.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-task-tags.cjs: the fallback fixture matches bob-cli output for the three-reserved config`

It fails every time with BOB_CLI_DIR set, on clean ff156faa and at 604c27c7, because a fixed string differs.

## Lineage

```mermaid
flowchart TD
    n0["dev-3s: bob-plugins: the task-tags fallback fixture is behind bob-cli [open]"]
```
