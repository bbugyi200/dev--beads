# Bead: beads-a — bob-cli: extend the agent-request refusal to vault\_rewrite and other direct writers

[Bead Pages](../README.md) / beads-a

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** medium
**Created:** 2026-12-15 09:17:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.2 (PROPOSED FOLLOW-UP #3), triaged by the beads-2 land agent.

The beads-2 epic made agent-signed bob writers refuse to add `#agent`/`#agent_plan`/`#agent_research`.
The plan scoped this to capture, task edits, and records notes, and that is what
`agent_tags::refuse_added_for_agent` guards: capture, `task_status_hooks_write`
`apply_plan`/`apply_reconcile_plan` (tasks move/merge/split/relate, collect_done,
randomize, highlights_ref, status hooks), and records new/update.

These writers do not scan for added family tags, so an agent-signed run can still add
one through them:

- writers built on `src/native/vault_rewrite` (notebooks, task_drawer_rename, task_tidy,
  projects, prose, albums, areas);
- other direct writers (task_reqs, gap_notes, gcal/gmail sync).

Extend the refusal, or apply it once at a shared write chokepoint, so the rule
"agents cannot request agents" holds for every writer. This matters before epic 2's
dispatch loop treats `#agent` as a launch request.

---

\## Feature proposal

Every bob writer refuses to add an #agent family tag when agent.name_env resolves, via per-writer checks or one shared write chokepoint.

The beads-2 plan explicitly scoped the refusal to capture, task edits, and records notes, which shipped; covering every other writer is a separate hardening pass.

## Lineage

```mermaid
flowchart TD
    n0["beads-a: bob-cli: extend the agent-request refusal to vault_rewrite and other direct writers [ready]"]
```
