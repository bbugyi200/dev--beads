# Bead: dev-1f — Host-resolved links for agent evidence in Bob notes (v1)

[Bead Pages](../README.md) / dev-1f

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.land`
**Created:** 2026-12-21 13:45:05 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_evidence_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md

<!-- sase:links:end -->

## Description

Every SASE reference or commit in an agent note's Evidence list that the dispatch host can verify becomes a plain Markdown link stored in the note's bytes, so it is clickable in Live Preview and Reading view, with plugins off, and on every synced machine. Every other item keeps the agent's exact text and gets an honest status. A relink command backfills and repairs old notes.

## Notes

[2026-12-21T21:23:57Z · sase-21z.land] DISCOVERED ISSUE (sase-21z.land): just _lint-symvision on master 0e140835f4 (sase tool run 282a443abf23a55645deb7fcc79049a0) reports unused public EvidenceResolver (src/sase/sdd/evidence_resolution.py) and default_tracking_tip / path_at_tip (src/sase/sdd/evidence_resolution_documents.py), introduced by 0e140835f4 (dev-1f.1). They are used only in their defining files and/or tests, so just check stops at lint before docs-lint and its test lane. Likely fix: privatize them, wire up a real cross-module consumer, or re-key an --epic-symbol entry to an open dev-1f phase that still needs them.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-1f.1](dev-1f.1.md) | Read-only \`sase artifact resolve\` batch command (sase) | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [dev-1f.2](dev-1f.2.md) | Renderer-owned evidence links in agent notes (bob-cli) | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [dev-1f.3](dev-1f.3.md) | Enrich evidence at harvest and record time (sase-bob) | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [dev-1f.4](dev-1f.4.md) | sase bob evidence relink for backfill and repair (sase-bob) | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [dev-1f.5](dev-1f.5.md) | Install gate, research links, and Bryan's check list (dev + docs) | ✓ closed | small | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["dev-1f: Host-resolved links for agent evidence in Bob notes (v1) [in_progress]"]
    n1["dev-1f.1: Read-only `sase artifact resolve` batch command (sase) [closed]"]
    n2["dev-1f.2: Renderer-owned evidence links in agent notes (bob-cli) [closed]"]
    n3["dev-1f.3: Enrich evidence at harvest and record time (sase-bob) [closed]"]
    n4["dev-1f.4: sase bob evidence relink for backfill and repair (sase-bob) [closed]"]
    n5["dev-1f.5: Install gate, research links, and Bryan's check list (dev + docs) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.1/README.md) | [dev-1f.1](dev-1f.1.md) | 0 |
| [bbugyi200.athena.dev-1f.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md) | [dev-1f.2](dev-1f.2.md) | 0 |
| [bbugyi200.athena.dev-1f.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md) | [dev-1f.3](dev-1f.3.md) | 0 |
| [bbugyi200.athena.dev-1f.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md) | [dev-1f.4](dev-1f.4.md) | 0 |
| [bbugyi200.athena.dev-1f.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.5/README.md) | [dev-1f.5](dev-1f.5.md) | 1 |
| [bbugyi200.athena.dev-1f.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.land/README.md) | [dev-1f](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--research | [`dev--research@3941b8a`](https://github.com/bbugyi200/dev--research/commit/3941b8a00120738051c65d38da8a673b0743fe67) | docs(research): index evidence link study | [dev-1f.5](dev-1f.5.md) | 2026-12-21 17:03:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.3][1] | need epic context for phase 1f.3 | 1 |
| read-by | [agent:dev-1g--esc_7c7d4920][2] | Does this epic own deploying the sase-bob plugin that also carries dev-1g? | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
