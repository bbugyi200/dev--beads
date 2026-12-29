# Bead: dev-2z.1 — Show a Bob task's research reports on its bead

[Bead Pages](../README.md) / [dev-2z](README.md) / dev-2z.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.land`
**Created:** 2026-12-27 22:19:03 EST · **Closed:** 2026-12-29 09:19:50 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_report_links.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-3i][2] | Measures whether agents use what this epic added. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3i/README.md

<!-- sase:links:end -->

## Description

When a Bob task links to a research report that another agent wrote, its bead names the report on the row it already shows, and `sase artifact read -p <project> <ref> "<why>"` opens that report from a fresh workspace of any project. No bead lists its own report, no public bead names a private one, and no dispatch is held or failed by a lookup.

## Notes

[2026-12-29T14:19:50Z · dev-2z.1.land] VERIFIED: read all six phases, their notes and the code of sase ca13106c9f, bob-cli f4c545f1a and 07fc93b67, sase-bob cca57b9, f751723 and 277a1c7, and research 46592d5. They match the plan and the five reviewer decisions. No NO COMMIT notes and no epic symbols. The early close of .1 is resolved: ca13106c9f is on master.

LIVE, with the installed code: `sase bob mirror sase:release-train` shows one row for each of two reports and leaves out the task's own. `sase_bob_done:live-bob-task-bead-mirroring` shows the bob_sase_block_launch_latency report and leaves out its own. `sase artifact read -p sase` prints a sase report, records target_project and records no link. An unknown project exits 1.

INTEGRATED: bob-cli 110867466 landed during the epic and writes the configured label (`closed after` here) on agents' own report links. That defeated the hide_likely_own rule, which relies on such links having no label. bob now marks that label with `default_label`, and sase-bob treats it as no label. Both edits are in this turn's commits. On the real vault, exactly the three labelled report links carry the flag.

CHECKS: the full sase-bob check passes with the edits, and so do 8 end-to-end tests with the new bob. The full bob-cli check passes with 8 test threads. With 16 threads it failed on tests unrelated to the edit (dev-3h). After that pass only one docs row changed, and docs-check passes.

FOLLOW-UPS FILED: dev-3c (unit test clones over SSH), dev-3d (bead closed while its commit never landed), dev-3e (pymdown-extensions and Pygments), dev-3f (broken sase-core-rs copies in apollo's cache), dev-3g (slow link loading), dev-3h (bob-cli vault-lock timeouts), dev-3j and dev-3k (two timing flakes). dev-3i measures use of the rows and is snoozed for 30 days.
CORROBORATED: +1 on dev-t, dev-w, dev-2h and dev-15. The pinned-claim failure is noted on sase-252.1, whose phase added the test.
DECLINED: the 22 mypy errors in older tests, because tests are outside the configured mypy gate. The marker-path audit of facts.py, because sase master already fixes it.

LEFT FOR BRYAN: reports linked before this epic need `bob ref recatalog` once per machine. Agents may not run it on the vault.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) | [dev-2z.1](dev-2z.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@496bdef`](https://github.com/bbugyi200/dev--plans/commit/496bdefea86e78b7ee799c35060ce83bb67f3dc3) | docs(plans): mark the Bob task report links plan done | [dev-2z.1](dev-2z.1.md) | 2026-12-29 09:21:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2z.1.5][1] | Epic notes and decisions | 1 |
| read-by | [agent:dev-2z.1.6][2] | Need parent epic context and sibling phase outcomes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.6.md

<!-- sase:referenced-by:end -->
