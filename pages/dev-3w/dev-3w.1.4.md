# Bead: dev-3w.1.4 — Move and switch gtd, then decide

[Bead Pages](../README.md) / [dev-3w.1](dev-3w.1.md) / dev-3w.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-3w.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.plan.md) · **Assignee:** `dev-3w.1.4` · **Size:** medium
**Created:** 2026-12-29 13:08:02 EST · **Closed:** 2026-12-29 15:41:36 EST
**Plan:** [202612/move\_area\_repos\_to\_bugyi\_life.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md)

## Description

pilot: transfer gtd's six repos, switch its clones on both servers, and pass or stop. It runs the tool and checks state, so it lands no commit of its own.

## Notes

[2026-12-29T19:18:03Z · dev-3w.1.4] PROPOSED FOLLOW-UP: Include bare attachment stores in area_move discovery and tests — both servers have a hidden bare gtd private attachment store omitted from the 17-clone check. Its Git config is at the bare root. The worktree push guard already refuses it before any transfer. The pilot uses a machine-local copy covering that store in the same backup, switch, check and rollback. The later switch and verify phases need equivalent coverage for all areas, including public attachments where present.

[2026-12-29T20:41:36Z · dev-3w.1.4--2] All six private gtd repos passed the ID, visibility, redirect and branch history checks. All three test agents finished, pushed distinct README commits and published pages readable from the other server. The private attachment was verified on both servers. Each server retained one launchable project under the original key, four workspace identities, all store links and 18 correct remotes. All 17 worktree guards passed per server. The bare store had the same pre-existing refusal and passed separate URL and attachment checks. Both cleanup previews left the old workspace link alone on each server with zero workspace errors. The disk previews returned nonzero only for incomplete process observations in unrelated temporary directories. No other area moved in this phase.

## Dependencies

- **Depends on:** [dev-3w.1.3](dev-3w.1.3.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3w.1.5](dev-3w.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-3w.1.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.1.4.md) | [dev-3w.1.4](dev-3w.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3w.1.9--1][1] | Check dev-3w disk note, pilot page publishing behavior, and links chezmoi workflow | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.1.9.md

<!-- sase:referenced-by:end -->
