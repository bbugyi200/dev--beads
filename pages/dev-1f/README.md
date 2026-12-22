# Bead: dev-1f — Host-resolved links for agent evidence in Bob notes (v1)

[Bead Pages](../README.md) / dev-1f

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.land`
**Created:** 2026-12-21 13:45:05 EST · **Closed:** 2026-12-21 19:57:53 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_evidence_links.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-1k][2] | Proposed by dev-1f.2 and triaged by the dev-1f land agent |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1k/README.md

<!-- sase:links:end -->

## Description

Every SASE reference or commit in an agent note's Evidence list that the dispatch host can verify becomes a plain Markdown link stored in the note's bytes, so it is clickable in Live Preview and Reading view, with plugins off, and on every synced machine. Every other item keeps the agent's exact text and gets an honest status. A relink command backfills and repairs old notes.

## Notes

[2026-12-21T21:23:57Z · sase-21z.land] DISCOVERED ISSUE (sase-21z.land): just _lint-symvision on master 0e140835f4 (sase tool run 282a443abf23a55645deb7fcc79049a0) reports unused public EvidenceResolver (src/sase/sdd/evidence_resolution.py) and default_tracking_tip / path_at_tip (src/sase/sdd/evidence_resolution_documents.py), introduced by 0e140835f4 (dev-1f.1). They are used only in their defining files and/or tests, so just check stops at lint before docs-lint and its test lane. Likely fix: privatize them, wire up a real cross-module consumer, or re-key an --epic-symbol entry to an open dev-1f phase that still needs them.

[2026-12-21T22:20:32Z · dev-1f.land] LANDING HELD (dev-1f.land): the epic is not complete; a tale finishes it and closes this bead.
FOUND on athena with installed sase 8b050c90ac, read-only: dev's own published research and plan refs resolve to unverified/no_remote_tip because 16 of 23 hosted sidecar clones have no origin/HEAD; pushed sase commit 0e140835f4 resolves to missing/absent once the 8s budget runs out; pushed sase-bob commit 8acf93c resolves to missing/ambiguous because two projects list that repo; batches take 10.6-11.4s against sase-bob's 10s limit. Also open: three unused public symbols (note #1), diff residue in bob agents relink help, missing README and docs research links, and the install gate that dev-1f.5 never staged.
VERIFIED: bob-cli master 2b948187 or later passes 219 agents-filtered tests and a real-binary relink round trip on a scratch vault; sase-bob evidence, relink and bridge tests pass (66). No child has a NO COMMIT note. No later commit in sase, bob-cli, sase-bob or bob-plugins needed integration.
FOLLOW-UPS: dev-1f.1 #1 -> +1 dev-10. dev-1f.2 #1 -> new task dev-1k. dev-1f.2 #2 -> +1 dev-b. dev-1f.4 #1 -> +1 dev-15 (test-setup mismatch; with the matching core only 11 research_swarm cases fail). dev-1f.5 #2 -> epic work, in the tale. Also +1 dev-y (missing bob-cli row) and a note on dev-o.

[2026-12-22T00:57:53Z · dev-1f.land--1] Step 5 proved on athena with the edited sase checkout CLI (-p dev -j, twice): research:202612/public_repositories.md linked (40-char pin), plan:202612/agent_evidence_links.md linked (40-char pin), plan:202612/definitely_not_here.md missing/absent, sase commit 0e140835 linked_other, sase-bob commit 8acf93c linked_other, bead:dev-1f linked; both runs 6.1s wall. Relink proof on scratch BOB_DIR only (live vault untouched) with master-built bob: dry run changed indexes 0,1,2; write stored open-link, not-found, and bead-link suffixes; second write unchanged (idempotent). Triage: dev-1f.1 #1 sase-bob URI pragmas added to dev-10; dev-1f.2 #1 decision record filed as dev-1k; dev-1f.2 #2 docs word budgets added to dev-b; dev-1f.4 #1 failures are a pre-existing research/linker test-setup mismatch (identical 15 failures with changes stashed), added to dev-15; dev-1f.5 #2 and epic symvision note done here. Two symvision unused symbols (projected_detail_row_version, provider_badge_markup) are pre-existing master findings, untouched.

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
    n0["dev-1f: Host-resolved links for agent evidence in Bob notes (v1) [closed]"]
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
| [bbugyi200.athena.dev-1f.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1f.land.md) | [dev-1f](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--research | [`dev--research@3941b8a`](https://github.com/bbugyi200/dev--research/commit/3941b8a00120738051c65d38da8a673b0743fe67) | docs(research): index evidence link study | [dev-1f.5](dev-1f.5.md) | 2026-12-21 17:03:15 EST |
| dev | [`06bf311`](https://github.com/bbugyi200/dev/commit/06bf31181eeb9cfb25bf2a5d336c79e41420df43) | docs(readme): link public research index headings for bob-cli and sase-bob | [dev-1f](README.md) | 2026-12-21 20:07:30 EST |
| dev--plans | [`dev--plans@8f7d4e1`](https://github.com/bbugyi200/dev--plans/commit/8f7d4e1fb17fbcd9a716f880c0a127999cba0bed) | chore(plans): mark agent\_evidence\_links done after dev-1f landing | [dev-1f](README.md) | 2026-12-21 20:11:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.3][1] | need epic context for phase 1f.3 | 1 |
| read-by | [agent:dev-1f.land--1][2] | Need plan path and status before closing epic | 1 |
| read-by | [agent:dev-1g--esc_7c7d4920][3] | Does this epic own deploying the sase-bob plugin that also carries dev-1g? | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1f.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
