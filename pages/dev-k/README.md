# Bead: dev-k — sase: the local artifact-link index keeps rows whose source events a history rewrite removed

[Bead Pages](../README.md) / dev-k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:02:05 EST

## Description

\## Bug

- **Location:** `sase incremental artifact-link projection (~/.sase/projects/<key>/artifact-links.json)`

Source: dev-1.1 note #7, handed off as tailnet-34.4 PROPOSED FOLLOW-UP note #2. tailnet-34.4 rechecked it on 2026-12-15 at 22:45 EST.

athena's `~/.sase/projects/gh_bbugyi200__dev/artifact-links.json` (generation 412) still holds 7 rows targeting `research:202611/` paths that the dev-1.1 `dev--research` history rewrite purged, with 18 `research.61` tokens among them. No sidecar store has those events any more.

The incremental projection never drops rows whose source events have vanished. `sase artifact doctor --fix` (a full rebuild from truth) would probably clear them, but it was not run unasked. The tailnet-34 land agent's read-only `sase artifact doctor` in dev on 2026-12-15 also reports index rows that are not durable ("Index extra rows 4").

The fix belongs in sase: when a sidecar's history is rewritten, the incremental artifact-link projection should notice that source events vanished and drop their rows, or force a full rebuild.


Local link queries and Links tables on athena keep showing edges to purged research paths and run names. Removing purged data from published sidecars does not remove it from the local read model; it stays local-only and is never published. apollo has not been checked.

## Lineage

```mermaid
flowchart TD
    n0["dev-k: sase: the local artifact-link index keeps rows whose source events a history rewrite removed [open]"]
```
