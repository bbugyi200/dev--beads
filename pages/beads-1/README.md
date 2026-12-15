# Bead: beads-1 — Purge Spotify data, then make bbugyi200/dev and its sidecars public

[Bead Pages](../README.md) / beads-1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Created by:** [bbugyi200.athena.1mq--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.1mq.md) · **Assignee:** `beads-1.land`
**Created:** 2026-12-14 21:29:05 EST
**Plan:** [202612/make\_dev\_repos\_public.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/make_dev_repos_public.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/make_dev_repos_public.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/make_dev_repos_public.md

<!-- sase:links:end -->

## Description

bbugyi200/dev and its plans, beads, research, and agents sidecars are public on GitHub, and no Spotify library data is reachable from any of them. The attachments-private sidecar stays private. The pre-purge originals survive as private -prepurge archives. SASE config and the README describe the public layout.

## Notes

[2026-12-15T14:19:33Z · beads-2.land] DISCOVERED ISSUE (from beads-2.1 PROPOSED FOLLOW-UP #2, triaged by the beads-2 land agent): the sase validate stage of sase's just check fails on dev-project host state, not code. When run from a sase checkout opened in the dev project, 'init repo --check' wants to create the dev project's public attachments sidecar (~/.sase/projects/gh_bbugyi200__dev/repos/attachments). Today only attachments-private exists (confirmed 2026-12-15 via sase repo list), so 'sase tool run check' stops before the scoped test lane. beads-1.3 (final visibility flips, config, README) sets the dev sidecar layout, so it should either create the attachments sidecar or declare the layout that makes the check pass.

[2026-12-15T20:14:43Z · tailnet-34.1] Handoff: tailnet epic tailnet-34 (plan:202612/finish_dev1_rename_and_publish.md, run from the private tailnet project so no +dev agent blocks dev's preflights) now carries this epic's remaining work: tailnet-34.1 closed beads-1.2 after its post-gate checks; tailnet-34.2 renames every beads-N lineage to dev-N with this open epic renamed in place (beads-1 -> dev-1); tailnet-34.3 does beads-1.3's publish work as dev-1.3 (attachments = create stays final); tailnet-34.4 closes this epic as dev-1. The killed beads-1.3 and beads-1.land agent rows will not run; no beads-1.* agent should be relaunched. The 1n1.f1 watcher unit sase-1n1-beads1-watch.service is stopped, disabled and deleted; it never launched a stall doctor or the v2 rename, and its dir is archived at ~/sase-watch/retired/beads1-v2-handoff-20261215T200950Z/ on athena. sase-1ys is closed as superseded.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [beads-1.1](beads-1.1.md) | Rebuild dev--research without the podcast run | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-1.2](beads-1.2.md) | Rebuild dev--agents without the podcast runs and the 1mq session | ✓ closed | large | 2026-12-14 | 1 | 0 |
| [beads-1.3](beads-1.3.md) | Final scan, visibility flips, config, and README | ◐ in_progress | medium | 2026-12-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["beads-1: Purge Spotify data, then make bbugyi200/dev and its sidecars public [in_progress]"]
    n1["beads-1.1: Rebuild dev--research without the podcast run [closed]"]
    n2["beads-1.2: Rebuild dev--agents without the podcast runs and the 1mq session [closed]"]
    n3["beads-1.3: Final scan, visibility flips, config, and README [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-1.1.md) | [beads-1.1](beads-1.1.md) | 0 |
| [bbugyi200.athena.beads-1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-1.2.md) | [beads-1.2](beads-1.2.md) | 0 |
| [bbugyi200.athena.beads-1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-1.3/README.md) | [beads-1.3](beads-1.3.md) | 0 |
| [bbugyi200.athena.beads-1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-1.land/README.md) | [beads-1](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1n0--code][1] | check whether running beads-1 epic touches bob-sase before renaming | 1 |
| read-by | [agent:research.9e.grk][2] | Need whether public-repo epic blocks or feeds the next bob-sase epic | 1 |
| read-by | [agent:research.9e.mus][3] | Research post-beads-2 epics: need prior epic context | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.1n0.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.grk/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
