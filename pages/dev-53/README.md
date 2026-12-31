# Bead: dev-53 — bob-cli: decision record for the Ctrl+Shift+A key to a task's agent

[Bead Pages](../README.md) / dev-53

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4z--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4z.md) · **Size:** small
**Created:** 2026-12-31 15:08:41 EST

## Description

bob-plugins shipped `Ctrl+Shift+A` (`bob-navigation-hotkeys:task-card-agent`) for dev-4z, by `plan:202612/agent_card_keymap.md`. From any line of a task it opens the Agent Card when the most urgent agent needs Bryan or has finished, and the Agent stage otherwise. bob-cli's `decisions` web has no record of it, and one record is now partly wrong.

1. Add a decision record for the key. It should state: which line stands for which task or run (an Agent Log run is its own run; a requirement or a managed line is its owner's; a Task Link is its linked task); which states open the card; and that the key never writes or launches, so launching stays on `Enter` in the stage.
2. Mark `decisions:task-card-agent-stage` as `superseded-in-part`. Its line "Reviewing a run takes `a` and then `Enter`" and its trigger about a "direct jump to the Agent Card" no longer hold. The rest does: `a` still opens the stage.

The behavior is documented in bob-plugins `docs/task-card-agent-runs.md`, under "Straight to the agent". The dev-4z plan could not authorize a memory edit in another repository. Closing this needs Bryan's explicit permission for the edit.

---

\## Memory update

- **Path:** `decisions/task-card-agent-stage.md`

Add a decision record for Ctrl+Shift+A, and mark decisions:task-card-agent-stage as superseded-in-part.

## Lineage

```mermaid
flowchart TD
    n0["dev-53: bob-cli: decision record for the Ctrl+Shift+A key to a task's agent [open]"]
```
