# Bead: beads-2 — Bob → SASE agent loop, epic 1: named agents on Bob tasks

[Bead Pages](../README.md) / beads-2

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.land`
**Created:** 2026-12-14 22:21:04 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_sase_agent_identity.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:beads-3][2] | beads-2's in-flight bob-cli phases (2.3, 2.5) run just docs-check and will hit this pre-existing glossary drift until it is fixed |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-3/README.md

<!-- sase:links:end -->

## Description

Every agent Bryan delegates a Bob task to (a TUI launch, a `sase run`, or a research swarm) is named on that task's own line by a link to a Bob-owned agent note. A chip shows the agent's live state and its return, and the `#agent` request family is reserved and classified by a dry run, ready for the dispatch epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [beads-2.1](beads-2.1.md) | Scheme guard for bug external refs (sase) | ✓ closed | small | 2026-12-14 | 1 | 0 |
| [beads-2.10](beads-2.10.md) | Install, document, and smoke-test the loop (chezmoi + dev) | ✓ closed | small | 2026-12-14 | 1 | 2 |
| [beads-2.2](beads-2.2.md) | Reserve the | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.3](beads-2.3.md) | Read-only bob agents requests contract (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.4](beads-2.4.md) | Agent note species and bob agents update/list/show (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.5](beads-2.5.md) | Line-borne agent link writer (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.6](beads-2.6.md) | Create bobs-org/bob-sase and its bob client (new repo) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.7](beads-2.7.md) | The #bob(\<locator\>) macro (bob-sase) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.8](beads-2.8.md) | sase bob bind, refresh, and scan --dry-run (bob-sase) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.9](beads-2.9.md) | Agent chip and glyph in Obsidian (bob-plugins) | ✓ closed | medium | 2026-12-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["beads-2: Bob → SASE agent loop, epic 1: named agents on Bob tasks [in_progress]"]
    n1["beads-2.1: Scheme guard for bug external refs (sase) [closed]"]
    n2["beads-2.10: Install, document, and smoke-test the loop (chezmoi + dev) [closed]"]
    n3["beads-2.2: Reserve the [closed]"]
    n4["beads-2.3: Read-only bob agents requests contract (bob-cli) [closed]"]
    n5["beads-2.4: Agent note species and bob agents update/list/show (bob-cli) [closed]"]
    n6["beads-2.5: Line-borne agent link writer (bob-cli) [closed]"]
    n7["beads-2.6: Create bobs-org/bob-sase and its bob client (new repo) [closed]"]
    n8["beads-2.7: The #bob(&lt;locator&gt;) macro (bob-sase) [closed]"]
    n9["beads-2.8: sase bob bind, refresh, and scan --dry-run (bob-sase) [closed]"]
    n10["beads-2.9: Agent chip and glyph in Obsidian (bob-plugins) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n6
    n5 -.-> n6
    n5 -.-> n10
    n6 -.-> n8
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n2
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.1/README.md) | [beads-2.1](beads-2.1.md) | 0 |
| [bbugyi200.athena.beads-2.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.10/README.md) | [beads-2.10](beads-2.10.md) | 2 |
| [bbugyi200.athena.beads-2.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.2/README.md) | [beads-2.2](beads-2.2.md) | 0 |
| [bbugyi200.athena.beads-2.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md) | [beads-2.3](beads-2.3.md) | 0 |
| [bbugyi200.athena.beads-2.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md) | [beads-2.4](beads-2.4.md) | 0 |
| [bbugyi200.athena.beads-2.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md) | [beads-2.5](beads-2.5.md) | 0 |
| [bbugyi200.athena.beads-2.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.6.md) | [beads-2.6](beads-2.6.md) | 0 |
| [bbugyi200.athena.beads-2.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md) | [beads-2.7](beads-2.7.md) | 0 |
| [bbugyi200.athena.beads-2.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.8/README.md) | [beads-2.8](beads-2.8.md) | 0 |
| [bbugyi200.athena.beads-2.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md) | [beads-2.9](beads-2.9.md) | 0 |
| [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.land/README.md) | [beads-2](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`6e70640`](https://github.com/bbugyi200/dev/commit/6e706407f86704a595969cc6e2b468c9d0a20287) | docs(readme): bind dev.md tasks to agents with the #bob macro | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:31 EST |
| chezmoi | [`chezmoi@28fb931`](https://github.com/bbugyi200/dotfiles/commit/28fb931d8c7a2fff51d97f039e7b66ba40c6247c) | feat(sase): seed bob\_sase config and link bob-sase as a plugin sibling | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.3][1] | Check epic notes for agents-requests coordination | 1 |
| read-by | [agent:beads-2.4][2] | Check sibling phase statuses for coordination on bob agents noun | 1 |
| read-by | [agent:beads-2.7][3] | Check later phases that the macro docs refer to (sase bob bind/refresh) | 1 |
| read-by | [agent:beads-2.9][4] | Check sibling phase status and notes for context on agent-chip | 1 |
| read-by | [agent:research.9e.cdx][5] | Identify the current epic and its successor roadmap | 2 |
| read-by | [agent:research.9e.cld][6] | Understand beads-2 epic to research follow-on epics | 1 |
| read-by | [agent:research.9e.final][7] | Consolidated research: fresh status snapshot of epic 1 phases | 1 |
| read-by | [agent:research.9e.gem][8] | Understand epic 1 (beads-2) and the roadmap of planned epics after it | 1 |
| read-by | [agent:research.9e.grk][9] | Need full epic bead state, children, notes, and land assignment for readiness | 1 |
| read-by | [agent:research.9e.mus][10] | Research post-beads-2 epics: need epic scope and phases | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cdx/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.final/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.grk/README.md
[10]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
