# Bead: dev-l — sase: the dev artifact-link outbox keeps growing, and the rename's bead-ref alias rows (beads-N to dev-N) never drain

[Bead Pages](../README.md) / dev-l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:02:22 EST

## Description

\## Bug

- **Location:** `src/sase/sdd/_artifact_link_outbox_drain.py; ~/.sase/projects/gh_bbugyi200__dev/artifact-link-outbox.jsonl`

Source: dev-1.1 note #8, handed off as tailnet-34.4 PROPOSED FOLLOW-UP note #3.

athena's `~/.sase/projects/gh_bbugyi200__dev/artifact-link-outbox.jsonl` grew from 100 rows (2026-12-15 13:04 EST) to 151 rows (22:45 EST). Doctor reports 0 dropped and 0 invalid.

The tailnet-34 land agent's read-only check on 2026-12-15 at about 23:30 EST found 151 rows from 20 agents:

- **120 per-agent `observation` read rows.** Oldest about 26 h old, from agents such as `1n1--code` and `dev-2.land`.
- **31 trusted `alias` rows** from producer `sase.artifact-link-renames` (`bead:beads-N` to `bead:dev-N`). The tailnet-34.2 lineage rename queued them at 2026-12-15 23:49Z.

The rename queued 79 such rows across 6 project outboxes: dev 31, sase 31, bob-cli 5, bob-sase 5, sase-bob 3, tailnet 4. None has drained since, although sase has had 9 commits and its outbox was rewritten at 22:53 EST.

No bead-ref alias event exists in any sidecar's `link-events/` tree. In contrast, 978 research-ref alias events are durable in sase--research. `_entry_is_trusted_machine_event` (`src/sase/sdd/_artifact_link_outbox_drain.py`) treats these rows as always eligible. Commit-path drains select rows by agent name, though, so machine rows wait for an unselected drain, and bead-ref aliases may have no writable durable root.

Determine:

- whether the observation rows are retained by design (compare sase-1vo, bob-cli's retained observation rows)
- whether bead-ref alias rows can drain at all, and if not, where they should become durable

Two durable dev--plans link events still name `bead:beads-N` and rely on these aliases to resolve on other machines.


The outbox only grows, and every drain rereads it. Until the bead-ref alias rows become durable, old bead:beads-N refs in other projects' immutable link events resolve to dev-N only on athena, through the queued outbox rows, and not on apollo or from published sidecars.

## Lineage

```mermaid
flowchart TD
    n0["dev-l: sase: the dev artifact-link outbox keeps growing, and the rename's bead-ref alias rows (beads-N to dev-N) never drain [open]"]
```
