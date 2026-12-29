# Bead: dev-2z.1.1 — Read a report from any project (sase)

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.1` · **Size:** medium
**Created:** 2026-12-27 22:19:03 EST · **Closed:** 2026-12-28 16:51:36 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Previously Closed

> ↺ Closed 2026-12-28T14:23:13Z · done
>
> (none)
>
> Reopened 2026-12-28T15:53:59Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:dev-3c][1] | This phase saw the clone during its check. |
| related | [bead:dev-3d][2] | The bead that stayed closed while its commit had not landed. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3c/README.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3d/README.md

<!-- sase:links:end -->

## Description

reader: add `-p/--project` to `sase artifact read`, `show`, `path`, and `open`; fall back to SASE's hidden sidecar clone when a document is missing; accept project names that leftover folders make ambiguous today; and audit reads of another project's report without publishing a link for them.

## Notes

[2026-12-28T03:48:19Z · dev-2z.1.1] PROPOSED FOLLOW-UP: Type-checking older sase tests explicitly finds 22 existing mypy errors outside the configured src gate — mypy --follow-imports=silent on the changed Python files reports the identical messages and counts with HEAD shadow files (11 in test_legend_proposal_gates.py, 5 in test_project_display_names.py, 4 in test_artifact_cli_open.py and 2 in test_artifact_cli_read.py). Changed source and the new integration test pass.

[2026-12-28T09:51:28Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Isolate commit-publication tests from live research clones — during sase check 1ab387a87f933f47e0d44ec124d51a89, the git clone child carrying PYTEST_CURRENT_TEST=tests/test_commit_workflow_publication_outcomes.py::test_deferred_prompt_archive_rides_the_durable_agent_publication fetched the real research sidecar over SSH for over six minutes in a temporary test home. Use a local fixture or stub the machine publication path. This is distinct from the long-path assertion in dev-t.

[2026-12-28T11:06:04Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Pinned reboot claim incorrectly cleaned up — tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned line 183 returned 1 instead of 0 in scoped run 1ab387a87f933f47e0d44ec124d51a89 and clean b8077c8fa2 run c2b969f1bc00fd95bd212bdbd4c68972. No matching dev task found. The suggested dev-12 covers a different IPC issue.

[2026-12-28T11:06:09Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Existing dev-t and dev-w reproduced in scoped run 1ab387a87f933f47e0d44ec124d51a89 and on clean b8077c8fa2 with sase tool run check c2b969f1bc00fd95bd212bdbd4c68972 — publication assertion at test_commit_workflow_publication_outcomes.py:308 sees Rich wrap external mid-path. ACE test_refresh_warmup_gc.py:507 retains Agent and _LazyInstructionBundleFiles objects on both trees (800/72 vs 512/47 on clean). The clean run selected these and the reboot case and disabled Git SSH to avoid live sidecar clones.

[2026-12-28T13:26:50Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Review the reboot marker path in sase — tests/test_agent_artifact_marker_path_passing_audit.py:676 reports extra src/sase/reboot/facts.py:_finished in broad check 32d520ef5342c8a56103f154df77144c and clean eeb8468b9c check 4bbf8f05ca7ddc6847053aad01c52b03. No matching dev task found. Both runs also reproduced the pinned reboot claim, dev-t long-path and dev-w GC issues from notes 3 and 4.

[2026-12-28T13:56:33Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Investigate TUI responsiveness timing sensitivity in tests/ace/tui/test_statistics_pane_loading.py:174 — group p95 was 16.94 ms against a 16 ms limit in 32d520ef5342c8a56103f154df77144c. The same test passed on clean eeb8468b9c (4bbf8f05ca7ddc6847053aad01c52b03) and on the unchanged reader patch in focused check dd33534b76e6796ef49ed9d590165d41. No matching dev task found.

[2026-12-28T14:22:48Z · dev-2z.1.1--1] PROPOSED FOLLOW-UP: Existing dev-2h reproduced at tests/tool/_admission_settlement.py:105 — check 32d520ef5342c8a56103f154df77144c had execution 232 ms versus admission wait 158 ms after the child, status and exactly-once assertions passed. The same test passed on clean eeb8468b9c (4bbf8f05ca7ddc6847053aad01c52b03) and on the unchanged patch when explicitly selected via sase tool run check 9eade82ae9a8a2e574537a79d0b433e6.

[2026-12-28T14:23:13Z · dev-2z.1.1--1] Implemented -p/--project on artifact read, show, path and open, including state-only name collisions, workspace-first resolution, verified hidden clones with an 8-second transfer budget and project-specific supersession data. Process-level reads of identical paths in two projects returned the correct reports and footers. Both were audited in the caller and only the local one queued a link. Verified offline fallback, failed-audit withholding, privacy in suggestions and plan checks, generated docs and snapshots. Broad sase check 32d520ef5342c8a56103f154df77144c had 72,460 passes, 39 skips and 19 failures. Four reproduced on clean eeb8468b9c (4bbf8f05ca7ddc6847053aad01c52b03) and are in follow-up notes. All 13 local SSH fixture failures cleared after removing the Git transport restriction and both timing flakes passed on the unchanged patch. Focused named checks dd33534b76e6796ef49ed9d590165d41 and 9eade82ae9a8a2e574537a79d0b433e6 passed, including lint, mypy, validation and docs. git diff --check and epic-symbol checks clear.

[2026-12-28T15:52:30Z · dev-2z.1.1] CLOSED-BEAD LAUNCH: agent dev-2z.1.1 launched against this closed bead; status left closed.
Launch submitted 2026-12-28T15:51:21.211888Z; run 20261228105123.
Prior close: 2026-12-28T14:23:13Z · done.

[2026-12-28T21:50:59Z · dev-2z.1.1] PROPOSED FOLLOW-UP: A bead can close while its commit never lands — this bead was closed at 14:23Z, commit f79c15f9a9 was made at 14:24Z, and its rebase onto master stopped on a conflict in the generated src/sase/footprint/catalog.jsonl header. Nothing was pushed, the rebase was left paused in the earlier workspace checkout, and the bead stayed closed as done. Close only after the push, or reopen on a failed landing, and regenerate the catalog on conflict instead of merging it.

[2026-12-28T21:51:05Z · dev-2z.1.1] PROPOSED FOLLOW-UP: tests/test_docs_heading_anchors.py::test_page_heading_ids_match_python_markdown_toc fails in a fresh dev venv — it installs pymdown-extensions 14.1, which needs Pygments 2.20+, while pyproject pins pygments==2.19.2 (uv.lock has pymdown-extensions 10.21.2). Reproduced on clean cb5a3708e2.

[2026-12-28T21:51:11Z · dev-2z.1.1] PROPOSED FOLLOW-UP: Timing-sensitive test tests/ace/tui/widgets/test_prompt_next_word_inline_tail.py::test_typing_through_ghost_restarts_reveal_beat failed once in a full run on a loaded host and passed alone on the same tree.

[2026-12-28T21:51:36Z · dev-2z.1.1] The first close was early: commit f79c15f9a9 never reached sase master because its rebase stopped on a conflict in the generated footprint catalog. Carried the same patch onto cfed2bef47 and regenerated the catalog and CLI spec. Live check from a workspace that never opened a research repo: sase artifact read printed this project's report, and read -p sase printed another project's report, audited with target_project and no link; an unknown project exits 1. On the final tree 467 reader and completion tests, mypy, symvision, ruff, epic-symbol, footprint and completion checks pass. The other check stages passed on 3bf7d2135b. sase tool run check was not used: its stages ran separately, and the full suite ran on cb5a3708e2 in 8 shards because two larger parallel shards ran the host out of memory. Result: 72,533 passed, 6 failed. Four fail identically on clean cb5a3708e2 (dev-t, dev-w, the pinned reboot claim, and a Pygments version mismatch) and two timing tests pass alone. All are in the notes. The commit is made by the host after this turn, so confirm it is on origin/master before relying on it.

## Dependencies

- **Blocks:** [dev-2z.1.4](dev-2z.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.1.md) | [dev-2z.1.1](dev-2z.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2z.1.1][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-2z.1.6][2] | Check landed commit and notes for rollout verification | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.6.md

<!-- sase:referenced-by:end -->
