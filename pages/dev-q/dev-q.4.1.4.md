# Bead: dev-q.4.1.4 — Ctrl-G S and Edit -\> Insert Snippet 5-row searchable auxiliary card

[Bead Pages](../README.md) / [dev-q.4.1](dev-q.4.1.md) / dev-q.4.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.md) · **Assignee:** `dev-q.4.1.4` · **Size:** medium
**Created:** 2026-12-18 11:29:27 EST · **Closed:** 2026-12-18 14:09:31 EST
**Plan:** [202612/bob\_mac\_capture\_snipstop.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_mac_capture_snipstop.md)

## Description

snippet-picker-card: add Ctrl-G S leader binding, Edit -> Insert Snippet menu item, updated editorLeaderStatusHint, 5-row CaptureSnippetPickerView in the existing auxiliary slot preserving panel height and draft eye line, Return/Tab insertion without submitting (including nested fields), Escape restore, and macOS unit tests.

## Notes

[2026-12-18T19:01:22Z · dev-q.4.1.4] PROPOSED FOLLOW-UP: Fix Tests/BobMacCaptureTests/CaptureSnippetSessionIntegrationTests.swift pre-existing failures before macos-26 CI in dev-q.4.1.5 — line 81 misses textView.allowsUndo = true (making textView.undoManager nil), line 125 checks NSRange(location: 5, length: 3) instead of location 6 for "end" in "child end", and lines 133/142 expect collapsed caret selection after AppKit undo()

[2026-12-18T19:09:31Z · dev-q.4.1.4] Implemented Ctrl-G S leader, Edit -> Insert Snippet..., 5-row CaptureSnippetPickerView, Return/Tab insertion without submit, Escape restore, and tests. Verified after final edit: just portable-check (3562 Linux XCTest passed, 1 pre-existing skip ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader, 0 failures), just check-scripts (9+43+9+18 passed), Mac ./Scripts/bundle.sh --identity '-' and ./Scripts/typecheck-tests.sh (PASS BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests via XCTest stub; macOS runtime XCTest execution remains for macos-26 CI). Recorded PROPOSED FOLLOW-UP for pre-existing CaptureSnippetSessionIntegrationTests.swift.

## Dependencies

- **Depends on:** [dev-q.4.1.3](dev-q.4.1.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.4.1.5](dev-q.4.1.5.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.4.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.4/README.md) | [dev-q.4.1.4](dev-q.4.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.4.1.4][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.4/README.md

<!-- sase:referenced-by:end -->
