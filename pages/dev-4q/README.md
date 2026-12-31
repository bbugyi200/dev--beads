# Bead: dev-4q — bob-mac-capture: testShiftLeftExtendsRangeWithoutCollapse times out in macOS CI

[Bead Pages](../README.md) / dev-4q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4p--1](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4p.md) · **Size:** large
**Created:** 2026-12-30 21:36:03 EST

## Description

In `gh:bobs-org/bob-mac-capture`, `CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse` often fails macOS CI, which turns the whole `macos` job red and costs a rerun of about 40 minutes.

In the four runs whose logs were opened it stopped at `Tests/BobMacCaptureTests/CaptureRangeSelectionHostedTests.swift:55`, "Condition not met before timeout". That line moves the selection left once and waits up to 10 seconds for one more `capture-parse` call in fake-bob's record file. The root cause is not known. Find out whether the selection change really starts no new analysis (an app bug) or whether the test takes `parsesBefore` too early and counts a parse that was still on its way.

Seen once beside it, in run 52875231031 only: `CaptureAliasTipPanelTests.testItemStartHashShowsSlashTip` timed out at line 712. It may be the same slow runner or a different cause.

---

\## Flake report

- **Test:** `BobMacCaptureTests.CaptureRangeSelectionHostedTests::testShiftLeftExtendsRangeWithoutCollapse`
- **Repro:** ``

Failed in 6 of the last 24 failed `ci.yml` runs: 52441948868, 52449145395, 52458934494 (master), 52779211261, 52858502672 and 52875231031, on different trees with unrelated changes. It passed in 3.2 s in run 52880718332 in between. Not reproduced locally: it needs AppKit, so it only runs in CI, where the tests run serially.

## Lineage

```mermaid
flowchart TD
    n0["dev-4q: bob-mac-capture: testShiftLeftExtendsRangeWithoutCollapse times out in macOS CI [open]"]
```
