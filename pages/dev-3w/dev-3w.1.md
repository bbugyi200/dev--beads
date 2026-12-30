# Bead: dev-3w.1 — Move the SASE area repos to bugyi-life

[Bead Pages](../README.md) / [dev-3w](README.md) / dev-3w.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-3w.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.plan.md) · **Assignee:** `dev-3w.1.land`
**Created:** 2026-12-29 13:08:02 EST · **Closed:** 2026-12-30 08:44:24 EST
**Plan:** [202612/move\_area\_repos\_to\_bugyi\_life.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/move_area_repos_to_bugyi_life.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-4a][2] | This epic moved the repos and found the resolver gap |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-4a/README.md

<!-- sase:links:end -->

## Description

All 43 area and sidecar repos belong to the bugyi-life organization, `+<area>` still launches on athena, apollo and the Mac with the same SASE project keys, and bugyi-life/life has a good public README.

## Notes

[2026-12-30T13:38:52Z · dev-3w.1.land] Land agent review, 2026-12-30. Rechecked: 43/43 repos at bugyi-life with 0 problems and every old name redirecting; 18/18 local checks clean on athena, apollo and the Mac; all 21 test agents completed with PASS under the original keys; the shared projects: change is live on all three machines and gtd still has its old key; the life README opens signed out; all 38 tool tests pass. No link added since the links phase names the old owner.

One correction to the evidence report: read-only agents publish no page, so not all 21 published one. The areas other than fleet have published since the move. fleet has published only from the Mac. Its pages have been stuck on apollo and athena since 2026-12-25, before this epic (sase-26m).

REMAINING EPIC WORK: the committed move tool misses bare attachment stores (dev-3w.1.4 note 1). The switch phase used a local copy with that support, and it was never committed. dev has two such stores on each machine, so its own switch would miss them. A tale covers this and the closeout.

FOLLOW-UPS: (1) launching by the new repo name creates a second project (file_sase_fix): filed dev-4a. (2) Stuck page requests (dev-3w.1.1 note 2): same cause as sase-26m, added +1. (3) Refused pushes from nested plans clones (dev-3w.1.8 note 1): same as sase-1sz, added +1. (4) Workspaces lost after a rename: added this move's evidence to fleet-4j. (5) Bare stores (dev-3w.1.4 note 1): no separate task, because this epic owns it.

[2026-12-30T13:44:24Z · dev-3w.1.land--code] Verified epic completion: 43/43 repos belong to bugyi-life with 0 problems and all old names redirecting; 18/18 local checks clean across athena, apollo, and the Mac; all 21 test agents passed under the original project keys (read-only agents publish no page; non-fleet areas published since the move, fleet published from the Mac with apollo/athena tracked in sase-26m); shared projects: config is live on all three machines with gtd keeping its old key; bugyi-life/life README opens signed out; follow-ups recorded (dev-4a filed, +1 on sase-26m and sase-1sz, evidence added to fleet-4j). Tool fix landed: git_config_path in tools/area_move/area_move.py now detects bare attachment stores and test_area_move.py covers a bare store across preview, switch, interruption, and rollback. All 38 tests pass (38 tests, 0 failed), and read-only switch dev previews on athena (63 clones), apollo (38 clones), and the Mac (27 clones) each list both bare attachment stores with 0 problems.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-3w.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.1.land.md) | [dev-3w.1](dev-3w.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`a5a0349`](https://github.com/bbugyi200/dev/commit/a5a0349dc5cd0509f7796531f70ed92076852cf8) | fix(area-move): detect bare attachment stores in git\_config\_path | [dev-3w.1](dev-3w.1.md) | 2026-12-30 08:47:01 EST |
| dev--plans | [`dev--plans@39bdce2`](https://github.com/bbugyi200/dev--plans/commit/39bdce27fb750312cd7a7e9702aa7fadd91933fa) | docs(plans): mark move\_area\_repos\_to\_bugyi\_life epic plan done | [dev-3w.1](dev-3w.1.md) | 2026-12-30 08:47:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3w.1.1][1] | Need sibling phase context | 1 |
| read-by | [agent:dev-3w.1.3][2] | Need parent epic context and notes | 1 |
| read-by | [agent:dev-3w.1.6][3] | Check parent epic notes for any context affecting phase life | 1 |
| read-by | [agent:dev-3w.1.7][4] | Check parent epic notes and sibling phase status | 1 |
| read-by | [agent:dev-42][5] | Count plans that use the cross-repo memory decision workaround (dev-1p) | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.6/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.7/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-42/README.md

<!-- sase:referenced-by:end -->
