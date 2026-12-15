# Bead: beads-7 — bob-cli: decision records for the agent identity loop (#agent family, agent notes, bind, agent links)

[Bead Pages](../README.md) / beads-7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** medium
**Created:** 2026-12-15 09:17:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Consolidates PROPOSED FOLLOW-UPs from beads-2.2 (#1), beads-2.4 (#1) and beads-2.5 (#5),
triaged by the beads-2 land agent. The beads-2 epic plan's "Memory carve-out" forbade
phase workers from editing `sase/memory/`, and left these records to land-agent triage.

Write new bob-cli decision records (bob-cli project, `sase/memory/decisions/`), citing
the shipped code. Use `/sase_memory_write`, which needs Bryan's permission:

1. **`#agent` family reservation and agent-signature refusal.** Exact
   `#agent`/`#agent_plan`/`#agent_research` are capture-edge task tags, never types
   (shared `AGENT_REQUEST_TAGS` in `src/native/agent_tags.rs`, family dispatch in
   `src/native/reserved_tags.rs`). `%a` writes `#agent` on new tasks only (grammar 49).
   Agent-signed writers refuse to add family tags (`agent_request_refused`); removing
   one stays allowed.
2. **The agent note species.** `agents/<YYYY>/<stem>.md` is classified by folder and is
   not a property-card species in v1. Bob owns only the v1 keys and the
   `<!-- bob:agent:begin v1 -->` region; `## Notes` is user-owned. The agent note is the
   only post-bind write target.
3. **Bind is the one task-line write per agent run.** It raises Ready/Next to In
   Progress and never touches derived Blocked (cite `decisions:task-lanes-are-sticky`
   and `decisions:task-status-is-derived`).
4. **Agent links are identity, not title.** They are excluded from derived titles and
   block-ID minting, and moves drag the agent note's `parent:`/`task:` along.

Commits: 8e9839b5, 39ed6113, 623e6bc5, f79b2674 in bob-cli.

---

\## Memory update

- **Path:** `decisions/ (bob-cli project, new records)`

Add four decision records: #agent family reservation + agent-signature refusal; agent note species; bind as the one task-line write with lane raise; agent links are identity, not title.

## Lineage

```mermaid
flowchart TD
    n0["beads-7: bob-cli: decision records for the agent identity loop (#agent family, agent notes, bind, agent links) [ready]"]
```
