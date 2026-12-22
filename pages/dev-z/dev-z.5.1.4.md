# Bead: dev-z.5.1.4 — Serve sase lsp completion rows in the Capture menu inside payloads

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.4` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-20 20:24:30 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

lsp-completion: Request sase lsp completion on server trigger characters and continued typing inside payloads, show rows with resolved docs in the Capture menu, accept with Tab/Return (textEdit, snippet tabstops, fence re-indent, single-line filter on %sase: tails), navigate with Ctrl-N/P and arrows, dismiss with Esc/Ctrl-[, and bench the menu lane.

## Notes

[2026-12-21T00:11:10Z · dev-z.5.1.4] VERIFY: Linux just portable-check 3616 tests 0 failures. Mac scratch rsync+/Scripts/bundle.sh+/Scripts/typecheck-tests.sh PASS (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests). just docs-check pass (keyboard.md 6000, capture-panel.md 5983). Mac capture-sase-lsp-bench --sase /Users/bbugyi/.local/bin/sase --cycles 60: warm completion n=60 p50 1.95ms p95 2.50ms max 4.20ms (target p95 ≤50ms); warm cycle p95 3.32ms; server 0.46.13. epic-symbols: no leftovers. macos-ci-check staged next.

[2026-12-21T00:52:50Z · dev-z.5.1.4--1] macos-ci-check snapshot b810c6df Test failed: SaseLspStoreTests.testAcceptAppliesSnippetTabstopsAndRunsTheServerCommand timedOut("sase menu") at load("#p"). Coalesced latest-wins analysis never sees a lone # trigger. Fix: SaseCompletion.shouldRequest opens when the current token contains a server trigger; bare words stay quiet. Linux portable-check 3617 tests 0 failures. Mac scratch bundle.sh + typecheck-tests PASS (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests). epic-symbols: no leftovers. Re-running macos-ci-check.

[2026-12-21T01:24:30Z · dev-z.5.1.4--2] lsp-completion landed in bob-mac-capture. Linux just portable-check: 3617 tests, 0 failures (includes SaseCompletionTests.testShouldRequestOpensOnATriggerInsideTheCurrentToken). Mac scratch rsync + Scripts/bundle.sh + Scripts/typecheck-tests.sh PASS. just docs-check pass. Mac capture-sase-lsp-bench warm completion p95 2.50ms (n=60, target ≤50ms) against /Users/bbugyi/.local/bin/sase. First macos-ci-check snapshot b810c6df failed Test: SaseLspStoreTests.testAcceptAppliesSnippetTabstopsAndRunsTheServerCommand timedOut("sase menu") on coalesced #p. Fix 297b5834: SaseCompletion.shouldRequest opens when the current token still contains a server trigger; SaseLspStore.considerCompletion uses it; bare words stay quiet. Rerun macos-ci-check snapshot 6fba8516 (parent 297b5834, identical tree, GH run 50703924629) green: macOS 26 SwiftPM Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all ok. epic-symbols: no leftover --epic-symbol Justfile entries. Honored lsp_project_context=preview_backfill and preload_key=shift_cmd_e.

## Dependencies

- **Depends on:** [dev-z.5.1.3](dev-z.5.1.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.6](dev-z.5.1.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.4.md) | [dev-z.5.1.4](dev-z.5.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.4--1][1] | Need the phase scope, status, notes, and design after CI failure | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.4.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
