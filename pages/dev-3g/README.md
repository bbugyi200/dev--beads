# Bead: dev-3g — sase: loading one artifact's links takes about 13 seconds in the sase project

[Bead Pages](../README.md) / dev-3g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:14:13 EST

## Description

Found by the dev-2z.1 land agent while checking `sase artifact read -p sase`.

Loading the links of one sase artifact takes about 13 seconds of CPU on apollo, so each audited read or `show` of a sase report takes 15 seconds or more. The dev project's own reports take about 3.

It is not specific to `-p`. `load_artifact_rows` on the store that sase's own agents use took 13.43 s for 7 rows, and the store that `-p` builds took 13.42 s. About 10 to 11 seconds of that is durable events alone. Under a profiler, `artifact_link_event_snapshot` reduces roughly 10,800 durable events and 1,729 queued ones. It also calls `artifact_link_events_reduce` and `artifact_link_collision_partition` about once per queued entry.

One read needs the rows of one reference. Options include reusing the aggregate index while it is current, or filtering events by reference before reducing them.

---

\## Bug

- **Location:** `ArtifactLinkStore.load_artifact_rows and artifact_link_event_snapshot`

On apollo, run: time sase artifact show -p sase <any sase research reference>

Audited reads and artifact show of sase reports take 15 seconds or more.

## Lineage

```mermaid
flowchart TD
    n0["dev-3g: sase: loading one artifact's links takes about 13 seconds in the sase project [open]"]
```
