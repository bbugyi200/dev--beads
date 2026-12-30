# Bead: dev-44.1 — Show a Bob task's approved plans on its bead

[Bead Pages](../README.md) / [dev-44](README.md) / dev-44.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-44--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-44.md) · **Assignee:** `dev-44.1.land`
**Created:** 2026-12-29 19:57:57 EST · **Closed:** 2026-12-30 02:28:17 EST
**Plan:** [202612/bob\_bead\_approved\_plans.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_bead_approved_plans.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_approved_plans.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_bead_approved_plans.md

<!-- sase:links:end -->

## Description

Publish a Bob task's plan link about a minute after approval. Once a machine syncs, an agent reading the bead sees the plan's title, goal and the command that opens it.

## Notes

[2026-12-30T06:07:23Z · dev-44.1.land] Landing review. All four phases' commits are on master/main: sase 480a411ccf and 8d23e6a56c, sase-bob bcc5cf8 and d544367. I read their source and found one defect to fix before closing.

REMAINING WORK: the one-time approved plan scan in the hourly artifact_link_backfill job loads every link event before it can finish. For bob-cli that check took 28 s, 25 s of it on events, and all projects share 45 s. The 23:59 run finished its Git scan, timed out in that check and dropped the result. (The "2072/4782" in dev-44.1.4's note is the full plan scan: the other entries are not plans in the current tree.) On 2026-12-30 at 01:05 EST, 83 of 84 eligible bob-cli plans, 22 of 23 in dev and 3 of 77 in sase had no link. dev and sase are cheap enough to finish on their own. bob-cli-1ap, dev-41 and dev-2z do not show their plans yet. A tale with the fix and this epic's closeout is being proposed.

INTEGRATION: no later commit in either repo needs a change for this epic. sase-bob's claim path (e12a70b) already passes its beads client to the linked task finder.

FOLLOW-UPS:
- dev-44.1.1 #1 (dev-3m.1.7 exemptions): declined, already removed by sase 88654079b8.
- dev-44.1.2 #1 (stale checkout): declined, fixed upstream by sase 94034e7910.
- dev-44.1.2 #2 (sase-bob URI pragmas): +1 on dev-10.
- dev-44.1.3 #1 (mypy with sase 0.20.0): +1 on dev-3t.
- Found while landing: slow link event loads make some approved plan workers run out of their five minutes. +1 on dev-3g. The hourly sweep picks those links up.

No phase left a NO COMMIT note, and there are no epic-symbol entries.

[2026-12-30T07:28:17Z · dev-44.1.land--code] Fixed the one-time approved plan backfill scan in sase: split PlanLinkPass into candidates (store, bead read, and visibility checks only) and missing (candidates filtered by manual_events), used candidates in run_artifact_link_backfill_batch's upgrade scan, routed verified plans through evidence.missing in _run_pending_batch before writing (deferring on failure), and preserved completed upgrade scans with remaining pending work when the sweep budget passes. Added three regression tests in tests/sdd/test_approved_plan_links.py. Verified: 71 passed across tests/sdd/test_approved_plan_links.py, tests/sdd/test_artifact_link_backfill.py, and tests/test_axe_chop_artifact_link_backfill_*.py; sase tool run check (9dfc105298553a662b33ee47d016c26e) passed all 20 lint/format/Symvision/docs/validation stages with verdict no_new_failures (1 KNOWN test failure in test_three_clone_epic_launch_collision_chain[published-recreation-relocates], possible owner dev-12). Checked bob-cli-1ap via sase bead read: APPROVED PLANS is still absent until sase updates and the hourly backfill runs, so recorded a partial return on dev-44. Phase follow-up triage results are recorded in this epic's notes (#1).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-44.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-44.1.land.md) | [dev-44.1](dev-44.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@b65414d`](https://github.com/bbugyi200/dev--plans/commit/b65414d04e2f2338b00e508d262fc3cc6ae69433) | chore(plans): mark bob\_bead\_approved\_plans epic plan done | [dev-44.1](dev-44.1.md) | 2026-12-30 02:31:13 EST |
