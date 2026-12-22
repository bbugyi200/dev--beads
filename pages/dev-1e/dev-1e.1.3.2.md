# Bead: dev-1e.1.3.2 — Apply both separator edits and preserve full spelling anywhere in a draft

[Bead Pages](../README.md) / [dev-1e.1.3](dev-1e.1.3.md) / dev-1e.1.3.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.land.md) · **Assignee:** `dev-1e.1.3.2` · **Size:** medium
**Created:** 2026-12-21 23:34:51 EST · **Closed:** 2026-12-22 05:48:37 EST
**Plan:** [202612/capture\_shortcut\_repairs.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/capture_shortcut_repairs.md)

## Description

editor: Record fixtures from the repaired Bob commit, fix the Mac shortcut and undo behavior, integrate machine selection, and verify hosted typing and latency.

## Notes

[2026-12-22T07:52:22Z · dev-1e.1.3.2] Work state (uncommitted in linked repo bob-mac-capture, on local scratch branch scratch/dev-1e132-b = master 9b1d49c8 + the bob-cli-122.10 CI snapshot b5a6aa67; that scratch base commit must never land). Done: recorded shortcut fixtures from landed Bob f79ac433 (empty and two-machine configs, explicit cursors), byte-exact checks of all three Bob replies, one undo group, Backspace and undo restore text and caret, full spelling reconciled mid-draft, scoped payload state, docs. Waiting on bob-cli-122.10 to land (it owns the MACHINE UI; a cross-project bead dependency cannot be recorded).

[2026-12-22T07:52:27Z · dev-1e.1.3.2] Finding: the red cc531abc push run 50970567794 was one test, SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix, timing out on the sase menu. The same test alone also failed master 19affd81 and snapshots f4e19c1c and 64da6226. It is a real race, not a slow runner: when the server rejects the project label after the menu asked for rows, the document reopens as v2, the v1 reply is dropped, and nothing asks again, so the recipe menu stays open and empty until the next key. Fixed in SaseLspStore (re-ask after the reopen) with a test that forces the order: 3 of 3 fail without the fix, and the whole class then ran 30 times with 0 failures. This also answers note 2 on bob-cli-129.1.3.

[2026-12-22T07:52:30Z · dev-1e.1.3.2] Checks on the combined tree 810aba6c: just portable-check 3735 tests, 0 failures, 2 skipped; just docs-check passed with BOB_CLI_DIR; git diff --check clean; 24 recorded fixtures replay through fake-bob with 0 mismatches. Mac scratch copy (now removed): 513 hosted SASE, completion, rewrite and highlight tests, 0 failures, run through a throwaway XCTest stand-in, not real XCTest; just typecheck-tests and Scripts/bundle.sh passed. macOS CI on this tree is still pending.

[2026-12-22T07:52:34Z · dev-1e.1.3.2] Latency on the 8 GB M1 Mac, release app builds without and with this change, real Bob f79ac433, synthetic vault, key to state, n=79-80 per cell, ms p50/p95, two interleaved passes. Pictured draft settled preview: 19.1/28.2 and 18.9/22.8 before, 18.9/19.9 and 18.9/20.5 after. Pictured parse: 9.4/12.5 and 9.3/11.1 before, 9.3/9.8 and 9.3/10.6 after. Percent menu: 21.5/29.8 and 19.4/28.0 before, 19.5/27.9 and 19.5/27.1 after. Machine menu from the a key: 27.4/33.4 and 27.2/30.1 before, 27.1/29.4 and 27.1/28.7 after. The a key to expanded text, n=20: 10.5/11.9 after. All inside 50 ms menus and 150 ms preview. Caveat: an earlier n=80 pair ran under heavy outside load and was slow for both builds, up to 206 ms p95 after the change; four later runs in reverse order did not repeat it. Measured with a small harness, not capture-perf-report on the installed app.

[2026-12-22T07:52:38Z · dev-1e.1.3.2] Bob alone on the Mac, installed d68ca21 against f79ac433, both copied to one folder, n=200, ms p50/p95 under load: rewrite pictured 11.7/17.1 to 11.6/17.5, rewrite at draft end 11.0/16.4 to 12.2/18.6, plain typing 11.2/15.8 to 11.9/16.8, bare --version 10.7/15.2 to 11.2/16.6, so nearly all of it is process start-up. Quieter n=60 run: percent completion 9.5/11.6 to 9.8/12.1, machine slot 7.5/9.5 to 8.9/10.8, parse 8.1/10.6 to 9.0/12.1, dry-run 9.0/11.3 to 9.9/12.2. No p50 regression above 20 percent.

[2026-12-22T07:54:20Z · dev-1e.1.3.2] Correction to note 1 and to step 2 of the staged follow-up: the bob-mac-capture checkout is now clean on master, and the change is not uncommitted there. It is parked as the single local commit scratch/dev-1e132-mine (3a9b5330, 38 files, parent f12188fe = master 9b1d49c8 + the bob-cli-122.10 snapshot), because the host soft-reset the scratch base and mixed 122.10 files into the working tree. After 122.10 lands, run /tmp/dev-1e132/rebase.sh (arguments are ignored): it moves master to origin/master and applies only this change, uncommitted, with git cherry-pick -n. If /tmp is gone, run those two git steps by hand. Do not land scratch commits or any 122.10 file. The 14 paths in step 2 expand to these 38 files.

[2026-12-22T09:07:55Z · dev-1e.1.3.2--1] macOS CI passed on the exact files being landed: tree 810aba6c, run https://github.com/bobs-org/bob-mac-capture/actions/runs/51004900532 (job macOS 26 SwiftPM: lint, build, test, bundle, launch smoke, install). This is the first run of these tests under real XCTest, so it settles the stand-in caveat in note 3. bob-cli-122.10 landed as a78a96f8 with exactly the files of the snapshot base, so the change applied to master without conflicts and gives the same tree hash. Next: land it, then watch the macOS run of the landed SHA before closing.

[2026-12-22T09:57:39Z · dev-1e.1.3.2--2] Landed on bob-mac-capture master as 7381c60f: 38 files, tree 810aba6c, the same tree that passed macOS CI in run 51004900532 before landing; no machine menu files. The landed SHA's own run 51018535496 did not test anything on attempt 1: GitHub cancelled the job with no steps after 44 minutes (annotation: not acquired by Runner of type hosted). macos-ci-check refused to rerun it because master had moved to 64eb0e17, so I requested attempt 2 with gh run rerun; it is queued on the same SHA. A monitor watches it and allows one more rerun if no runner appears again. Local scratch branches and the scratch worktree are removed; everything in them is landed. Remaining: exact-SHA green, then close.

[2026-12-22T10:48:37Z · dev-1e.1.3.2--3] Landed on bob-mac-capture master as 7381c60f2e6db39869bf090ee6455a25c630aa99 (38 files, tree 810aba6c). macOS CI passed on that tree before landing (run 51004900532) and on the landed SHA itself: run 51018535496, attempt 2, success, with lint, build, test, bundle, signature, launch smoke and install all passing. Attempt 1 of that run got no hosted runner and was cancelled before any step. epic-symbols is empty for this bead.

## Dependencies

- **Depends on:** [dev-1e.1.3.1](dev-1e.1.3.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.3.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.2.md) | [dev-1e.1.3.2](dev-1e.1.3.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.3.1][1] | See what the dependent editor phase needs from this commit | 1 |
| read-by | [agent:dev-1e.1.3.2--1][2] | Resume after monitor: need notes and evidence so far | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.2.md

<!-- sase:referenced-by:end -->
