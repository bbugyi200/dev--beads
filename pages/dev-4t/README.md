# Bead: dev-4t — bob-mac-capture: testACopyDuringTheReadKeepsTheStar times out in macOS CI

[Bead Pages](../README.md) / dev-4t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4p--2](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4p.md) · **Size:** large
**Created:** 2026-12-30 22:54:39 EST

## Description

In `gh:bobs-org/bob-mac-capture`, `CaptureClipExpansionHostedTests.testACopyDuringTheReadKeepsTheStar` often fails macOS CI. One failure turns the whole `macos` job red and costs a rerun of 40 minutes or more.

It always stops at `Tests/BobMacCaptureTests/CaptureClipExpansionHostedTests.swift:194`, "Not met before timeout". The test types the star that finishes `%c*`, changes the fake clipboard counter from 7 to 8, releases fake-bob's reply, and waits for the status "The clipboard changed while Bob read it".

The root cause is not known. Find out whether the reply is dropped before the clipboard check in `CapturePanelModel.swift` (near line 29905), which would be an app bug, or whether only the test is at fault.

---

\## Flake report

- **Test:** `BobMacCaptureTests.CaptureClipExpansionHostedTests::testACopyDuringTheReadKeepsTheStar`
- **Repro:** ``

Failed in 4 `ci.yml` runs in about 4 hours, on different trees: 52858502672, 52871926396, 52881357926 and 52887964619 (master, d4ce0b80). Same line each time. It passed in the green runs in between: 52877109045 (master, b4fd9de6), 52880718332, 52883423517 and 52887573991. Not rerun on an unchanged tree by the reporter, and not reproduced locally: it needs AppKit, so it runs only in CI, where the tests run serially.

## Lineage

```mermaid
flowchart TD
    n0["dev-4t: bob-mac-capture: testACopyDuringTheReadKeepsTheStar times out in macOS CI [open]"]
```
