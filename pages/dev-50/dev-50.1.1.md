# Bead: dev-50.1.1 — Launch a tale's coder from sase bead work

[Bead Pages](../README.md) / [dev-50.1](dev-50.1.md) / dev-50.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-50--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-50.md) · **Assignee:** `dev-50.1.1` · **Size:** medium
**Created:** 2026-12-31 14:20:11 EST · **Closed:** 2027-01-01 03:34:15 EST
**Plan:** [202612/bead\_work\_tale\_plans.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_work_tale_plans.md)

## Description

route: in sase, send tale plan files to the direct-approval launcher, with bead checks, a summary, JSON, tests and docs.

## Notes

[2027-01-01T08:33:56Z · dev-50.1.1] PROPOSED FOLLOW-UP: `sase bead work <task-id>` stops with "multiple existing owners match one bead-work logical slot" when a dead worker and a differently named assignee both exist — seen with `sase bead work sase-2a8 --dry-run` on installed sase while 1px held the task. The new tale route reports the running agent in the same situation; the task-ID route does not.

[2027-01-01T08:34:00Z · dev-50.1.1] PROPOSED FOLLOW-UP: the agent ownership lookup of `sase bead work` scans all ~31,000 agent artifact folders — a task or tale dry run took 20 s to over 100 s on athena while the disk was busy (load 40-50). The tale route reuses the first scan for its later checks (about 3 s each), but the first scan in load_agent_owner_view is as slow as before for both routes.

[2027-01-01T08:34:04Z · dev-50.1.1] PROPOSED FOLLOW-UP: `just _lint-symvision` fails with 9 false "external repository sase-bob does not reference symbol" errors in a sase checkout that was opened as an external repo — sase/repos/linked/sase-bob does not exist there. It passes with SYMVISION_EXTERNAL_REPO_PATHS pointing at a current sase-bob checkout.

[2027-01-01T08:34:15Z · dev-50.1.1] sase bead work <tale> now starts the coder of a tale on its task bead. Verified: `sase tool run check` passed in the sase checkout (run d1ee1cfc431744d5336e6063b45b2e80, all lint and docs gates plus the scoped tests), with SYMVISION_EXTERNAL_REPO_PATHS set to a current sase-bob checkout. 75 new tests in tests/test_bead/test_cli_work_tale*.py cover the refusal table, running and queued agents, changes while confirming, retries, selectors, proof of approval, JSON and both reviewer decisions. Dry runs on real plans from ~: plan:202612/main_deck_flicker.md shows the coder prompt with bead sase-21q; stats_range_yesterday reported 1px as running and, after sase-2a8 closed, refused with its close reason. An epic file preview is identical to installed sase. No real agent or bead was launched, stopped or closed. Docs: the tale details are on a new page, reference/work-units/bead-work-tales.md, because bead-work.md is at its 6000-word limit; the planned section there links to it.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-50.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.1/README.md) | [dev-50.1.1](dev-50.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-50.1.1][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-50.1.2][2] | Check sibling phase context | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.2/README.md

<!-- sase:referenced-by:end -->
