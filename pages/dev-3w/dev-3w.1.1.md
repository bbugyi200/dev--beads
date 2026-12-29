# Bead: dev-3w.1.1 — Build and test the move tool

[Bead Pages](../README.md) / [dev-3w.1](dev-3w.1.md) / dev-3w.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-3w.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.plan.md) · **Assignee:** `dev-3w.1.1` · **Size:** medium
**Created:** 2026-12-29 13:08:02 EST · **Closed:** 2026-12-29 13:47:09 EST
**Plan:** [202612/move\_area\_repos\_to\_bugyi\_life.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md)

## Description

tool: write one script that records, transfers, switches, checks and rolls back an area, and test it in a throwaway home folder.

## Notes

[2026-12-29T18:46:55Z · dev-3w.1.1] For the later phases, about tools/area_move/area_move.py: (1) rollback leaves a link at the new workspace path on purpose, so paths recorded while switched still resolve; a later switch replaces it. (2) Agent-page requests older than 30 minutes do not count as unfinished publishing. One area here has 15 that never drain, so waiting for an empty queue would never end; they carry over unchanged. (3) SASE already refuses pushes from some clones today: nested plans clones inside other sidecars, and the retired project. A switch records those first and reports them as "already broken"; only "newly broken" fails. (4) Exit 75 means the area stayed busy and nothing changed. (5) If a preview says "cannot classify", look at that clone; --leave PATH skips it. (6) compare also fails if a recorded branch was deleted.

[2026-12-29T18:47:03Z · dev-3w.1.1] PROPOSED FOLLOW-UP: Some agent-page publication requests never drain — one area has 15 requests with 0 attempts and no error, the oldest two days old. They are not quarantined, retired or parked, so SASE still treats them as pending. Worth checking before the verify phase, which needs pages to publish.

[2026-12-29T18:47:09Z · dev-3w.1.1] Wrote tools/area_move/area_move.py and 38 tests; all pass on apollo and the Mac. Tests use a throwaway home, local bare repos and SASE's own code, and cover interruption at 7 points (finish and roll back), stashes, a root path with a space, and a workspace held for an approval. Read-only: switch previews found 0 problems for gtd and fleet on apollo, gtd, fleet and dev on athena, and fleet and dev on the Mac; record, compare and a transfer dry run worked against GitHub. No repo was transferred and no real clone was switched.

## Dependencies

- **Blocks:** [dev-3w.1.3](dev-3w.1.3.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-3w.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.1/README.md) | [dev-3w.1.1](dev-3w.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`44e6572`](https://github.com/bbugyi200/dev/commit/44e65725f5a2865e1c8c8558124a0669776efa9e) | feat(area-move): add a tool that moves area repos to bugyi-life | [dev-3w.1.1](dev-3w.1.1.md) | 2026-12-29 13:48:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3w.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-3w.1.3][2] | Check what dev-3w.1.1 produced | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.3/README.md

<!-- sase:referenced-by:end -->
