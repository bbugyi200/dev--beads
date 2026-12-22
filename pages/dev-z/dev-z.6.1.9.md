# Bead: dev-z.6.1.9 — Prove Mac Capture follows the new Bob catalog and teaching errors

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.9` · **Size:** medium
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 20:23:20 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

mac-capture: Update the current Mac task-tag examples and add coverage from the new Bob responses while keeping the app a thin client. Verify macOS CI.

## Notes

[2026-12-21T18:47:47Z · dev-z.6.1.9] PROPOSED FOLLOW-UP: bob-cli docs-check lint fails on master ba5652bd — docs/reference/plugins/bob-navigation-hotkeys.md is 9103 words over the 6000-word reference/ cap (plugin-apis.md is a 10737-word develop/ warning). Reproduced with BOB_CLI_DIR at opened bob-cli and this Mac Capture tree; the lint errors are bob-cli pages, not docs/task-tags.md. Mac Capture docs-check cannot go green until bob-cli trims those pages.

[2026-12-21T21:56:50Z · dev-z.6.1.9--4] Landed SHA 34b27d18 macOS Build failed Test (run 50904114602): SaseDirectiveExpansionTests.swift did not compile. CaptureCompletionCandidate has no continuation (use recordContinuation); Int keyCode tuples did not convert to UInt16. Pre-land snapshot fb6963efe2fd omitted this already-committed file, so macos-ci-check Test passed without it. Fixing the two compile errors and re-running macos-ci-check. Bead stays open; parent stays open.

[2026-12-21T22:17:52Z · dev-z.6.1.9--5] macos-ci-check snapshot 3ca6a7d61522 run 50908960644 failed: GitHub did not acquire a macos-26 hosted runner (annotation: job not acquired after multiple attempts); job cancelled with no steps and empty logs. Not a compile failure. origin/master already has ed34dbaa (bob-cli-121.1) which dropped row.continuation and typed UInt16 keys. Fast-forwarded to acad9c1d; restored XCTAssertNil(row.recordContinuation) and re-running macos-ci-check. Bead stays open; parent stays open.

[2026-12-21T23:09:46Z · dev-z.6.1.9--6] macos-ci-check snapshot dab6f1d62a5e run 50912882751 failed the same way as 50908960644: GitHub cancelled macOS 26 SwiftPM with no steps and empty logs (hosted runner not acquired). Not a compile failure; XCTAssertNil(row.recordContinuation) stays. origin/master Test on acad9c1d (run 50910128193) was actually red: 6852 tests, 14 failures. Fast-forwarded onto 7d2ea54a (sibling closed-scope empty-state restore; dropped our overlapping wikilink dirty). Kept remaining Test fixes: highlight uses supportsSaseBlocks, preload 53→51, parse-agent-percent fixture + fake-bob stem, expansion undo attaches NSWindow, submit() waits for a fresh parse and refuses empty %sase:, sasePayloadOwnsCaret skips extra Bob rewrite/complete. just portable-check 3657 tests, 0 failures; Mac scratch bundle.sh then typecheck-tests.sh PASS (BobMacCaptureTests, InstallHelper, CaptureCore, RefsCore). Waiting for in-progress origin 7d2ea54a run 50917490722 (Test in progress; expected still red) to free the macos-26 runner, then re-running macos-ci-check. Bead stays open; parent stays open.

[2026-12-21T23:52:23Z · dev-z.6.1.9--7] macos-ci-check snapshot be95a199f0d2 run 50922309501 failed Test (not runner capacity). Lint and Build passed. Unique failures: testSubmitWithoutResolvedBobSurfacesErrorWithoutCrashing (errorMessage nil because submit() waited for parse with no processClient) and testDelayedBobReplaysImmediateRecipeTextAfterTheExpansion (rewrites.count 3 vs 1: expansion plus xx close-alias probe plus Shift-# alias-tip rewrite). submit() now starts/waits for parse only when Bob is resolved; startAliasTipLane returns when sasePayloadOwnsCaret; delayed-bob counts nonCloseAliasRewriteCalls. XCTAssertNil(row.recordContinuation) stays. just portable-check 3657 tests, 0 failures. Mac scratch bundle.sh --configuration debug then ./Scripts/typecheck-tests.sh PASS for BobMacCaptureTests, InstallHelper, CaptureCore, RefsCore; scratch removed. Re-running macos-ci-check. Bead stays open; parent stays open.

[2026-12-22T00:42:09Z · dev-z.6.1.9--8] macos-ci-check snapshot ff05fd29fa98bb0f1ac94e15a15d6535ead82301 run https://github.com/bobs-org/bob-mac-capture/actions/runs/50929781032 passed (Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall). Host will commit fix(capture): refuse empty SASE recipe after directive expansion on 7d2ea54a; watching that landed SHA macOS Build before close. Bead stays open; parent stays open.

[2026-12-22T01:23:20Z · dev-z.6.1.9--9] Mac Capture grammar-53 catalog/teaching work is verified. just portable-check: 3657 tests, 0 failures. Mac scratch: bundle.sh --configuration debug then ./Scripts/typecheck-tests.sh PASS for BobMacCaptureTests, InstallHelper, CaptureCore, RefsCore. Pre-land macos-ci-check snapshot ff05fd29fa98bb0f1ac94e15a15d6535ead82301 run https://github.com/bobs-org/bob-mac-capture/actions/runs/50929781032 passed (Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall). Landed SHA 9700d631ebc3c053110f163ee1f439140a69e5c3 macOS Build (push, master CI) run https://github.com/bobs-org/bob-mac-capture/actions/runs/50937878641 is green. epic-symbols: no leftovers. Parent stays open.

## Dependencies

- **Blocks:** [dev-z.6.1.10](dev-z.6.1.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-z.6.1.5](dev-z.6.1.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.9](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.1.9.md) | [dev-z.6.1.9](dev-z.6.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.2][1] | Check whether the existing docs budget warning already has a tracking task | 1 |
| read-by | [agent:dev-z.6.1.10][2] | Need epic decisions and predecessor evidence for the round-trip phase | 1 |
| read-by | [agent:dev-z.6.1.9--3][3] | Need phase scope and notes before staging post-commit CI watch and keep-bead commit | 1 |
| read-by | [agent:dev-z.6.1.9--8][3] | Continue assigned bead after macos-ci-check; inspect status, notes, leftovers before close-or-keep | 1 |
| read-by | [agent:dev-z.6.1.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][5] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.1.9.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
