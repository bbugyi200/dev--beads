# Bead: dev-3r — bob-plugins: Accept, Drop and Request changes on the Agent Card ignore the resolved bob path

[Bead Pages](../README.md) / dev-3r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:38:55 EST

## Description

Proposed by dev-35.1.8 (note 1); the dev-35.1 land agent confirmed it in the source at 604c27c7. Not caused by that epic.

`agentCardRunAction` in `plugins/bob-ledger-tools/src/271l-plugin-agent-card.js` calls `bobSpawnJson` without `resolveBobPath`, so Accept, Drop and Request changes start whichever `bob` is on PATH. Log run passes `resolveBobPath: () => this.apiStatsBobPath()` and so finds the right one.

Fix: pass the same resolver in `agentCardRunAction`, with a test that the resolved path is used.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/271l-plugin-agent-card.js, agentCardRunAction`

Read agentCardRunAction: its bobSpawnJson call has no resolveBobPath, and 236-plugin-stats-data.js then falls back to the plain name bob. The Log run call in 271t-plugin-agent-run-log.js passes one.

An Obsidian that was not started from a shell, as on the Mac, may not find bob or may run an old one. This was read in the code and not seen on a Mac.

## Lineage

```mermaid
flowchart TD
    n0["dev-3r: bob-plugins: Accept, Drop and Request changes on the Agent Card ignore the resolved bob path [open]"]
```
