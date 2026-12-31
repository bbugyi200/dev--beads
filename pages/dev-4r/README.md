# Bead: dev-4r — bob-mac-capture: testLateListCannotReplaceNewerChooserGeneration timed out on a busy machine

[Bead Pages](../README.md) / dev-4r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4p--1](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4p.md) · **Size:** large
**Created:** 2026-12-30 21:36:10 EST

## Description

In `gh:bobs-org/bob-mac-capture`, `MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration` timed out once during a full `swift test` on athena while the machine was busy. The test holds back the first list by 0.2 s and waits for the second, so a loaded machine is the likely cause, but this is not proven. It is a portable CaptureCore test and can be rerun on any Linux host with Swift.

---

\## Flake report

- **Test:** `CaptureCoreTests.MeetingNotesSessionTests::testLateListCannotReplaceNewerChooserGeneration`
- **Repro:** `swift test --filter MeetingNotesSessionTests`

2026-12-30 on athena: failed 1 of 2 full serial runs (4247 of 4248 tests passed in the failing one; the later run of 4259 tests had no failure). Passed 3 of 3 when run alone on the unchanged tree. Passed in macOS CI runs 52875231031 and 52880718332.

## Lineage

```mermaid
flowchart TD
    n0["dev-4r: bob-mac-capture: testLateListCannotReplaceNewerChooserGeneration timed out on a busy machine [open]"]
```
