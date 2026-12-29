# Bead: dev-3q — bob-plugins: agent capsule cases of the task anatomy e2e expect an old tooltip

[Bead Pages](../README.md) / dev-3q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:38:43 EST

## Description

Proposed by dev-35.1.7 (note 1), which saw it on clean f1a5ad71. The dev-35.1 land agent reproduced it at 604c27c7. Not caused by that epic.

All four "agent capsule" cases (light and dark, live and reading) expect the tooltip "#agent · armed for SASE dispatch\nSpace g to toggle". The capsule also says "Links in when it starts" since `142w-agent-today-model.js` adds that line. Update the expected title in `scripts/obsidian-task-anatomy-look-e2e.cjs`, in `runAgent`.

---

\## CI failure

- **Node:** `scripts/obsidian-task-anatomy-e2e.cjs --only agent`

All four cases failed on clean f1a5ad71 and again at 604c27c7. The expected text differs from the text that the plugin writes on purpose.

## Lineage

```mermaid
flowchart TD
    n0["dev-3q: bob-plugins: agent capsule cases of the task anatomy e2e expect an old tooltip [open]"]
```
