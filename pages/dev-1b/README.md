# Bead: dev-1b — bob-mac-capture: testResponseDecodesMoveHeader always skips because Bundle cannot find move-complete-mc1.json

[Bead Pages](../README.md) / dev-1b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5.1.land/README.md) · **Size:** small
**Created:** 2026-12-21 06:08:06 EST

## Description

Proposed by dev-z.5.1.1 (PROPOSED FOLLOW-UP #3), triaged by the dev-z.5.1 land agent.

`ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader`
(`Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:158`) in
`gh:bobs-org/bob-mac-capture` looks up `move-complete-mc1.json` through
`Bundle(for: Self.self)`. The CaptureCoreTests target does not bundle
`Tests/Fixtures/`, so the lookup returns nil and the test throws
`XCTSkip("move-complete-mc1 fixture missing")` on every `just portable-check`
run (visible as the "1 skipped" count). Even when the URL resolves, the test only
checks that the file exists and never decodes or asserts anything.

The skip predates epic dev-z.5.1 (present at base 44d257aa).

Fix: load `Tests/Fixtures/move-complete-mc1.json` relative to `#filePath` (the
pattern other fixture tests in this repo use), decode it as the move completion
response, and assert the move header fields. Verify with `just portable-check`
(the skip count should drop by one) and macOS CI.

---

\## Bug

- **Location:** `Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:158 (gh:bobs-org/bob-mac-capture)`

Run just portable-check in bob-mac-capture: the summary reports 1 skipped test, ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader, with XCTSkip("move-complete-mc1 fixture missing"), although Tests/Fixtures/move-complete-mc1.json is tracked.

Move picker header decoding has no test coverage; a regression in the move-complete response header would not be caught.

## Lineage

```mermaid
flowchart TD
    n0["dev-1b: bob-mac-capture: testResponseDecodesMoveHeader always skips because Bundle cannot find move-complete-mc1.json [open]"]
```
