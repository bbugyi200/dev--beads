# Bead: dev-1e.1.2 — Apply the edit in the Mac capture panel

[Bead Pages](../README.md) / [dev-1e.1](dev-1e.1.md) / dev-1e.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.md) · **Assignee:** `dev-1e.1.2` · **Size:** medium
**Created:** 2026-12-21 13:16:27 EST · **Closed:** 2026-12-21 22:03:28 EST
**Plan:** [202612/sase\_capture\_directive.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_capture_directive.md)

## Description

mac: Use the landed Bob responses in Mac Capture, preserve native undo and type-ahead, and verify the screenshot case, recipe assist and scheduling through macOS CI.

## Notes

[2026-12-22T03:03:28Z · dev-1e.1.2--d] Verified Mac scratch build and typecheck (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests) and exact-SHA macOS CI on 2212269e577f94ad0affdcff652e5fdf8ed0a178. Reviewed the Mac diff; git diff --check is clean. Verification wrapper's exit 1 was only docs-check budget overages in bob-cli plugin-apis.md and bob-navigation-hotkeys.md.

## Dependencies

- **Depends on:** [dev-1e.1.1](dev-1e.1.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.2.md) | [dev-1e.1.2](dev-1e.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.2--6][1] | Review phase scope and evidence required before closeout | 1 |
| read-by | [agent:dev-1e.1.2--d][1] | Confirm completed scope and verification before closing the assigned bead | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.2.md

<!-- sase:referenced-by:end -->
