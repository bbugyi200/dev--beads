# Bead: dev-z.5.1 — Author and edit task sase blocks from Bob Mac Capture

[Bead Pages](../README.md) / [dev-z.5](dev-z.5.md) / dev-z.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.land`
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-21 07:18:21 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_capture_sase_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md

<!-- sase:links:end -->

## Description

Bob Mac Capture understands capture grammar 52: it decodes Bob's opaque sase payload spans and existing-block previews, runs one lazy resident sase lsp peer for highlighting, diagnostics and completion inside payloads, preloads, promotes and diffs a task's Zone 3 sase block, and expands sase-scope Snipstop snippets inside payloads, all inside the frozen capture latency budgets and verified by exact-SHA macOS CI.

## Notes

[2026-12-21T11:09:33Z · dev-z.5.1.land] LAND TRIAGE (dev-z.5.1.land) of every child PROPOSED FOLLOW-UP and NO COMMIT note (no child recorded NO COMMIT):
1) dev-z.5.1.1 #3 move-header fixture test always skips -> created dev-1b (task(bug), small, ready). Pre-existing at 44d257aa, so the epic did not cause it.
2) dev-z.5.1.6 #1 + dev-z.5.1.7 #2 installed-build signposts (snippet-tab, snippet-paint, sase-lsp-*, keystroke-to-paint) -> corroborated existing dev-x with +1. dev-x is the human-gated 'sign and install Bob Mac Capture and verify signposts' task with the same remediation. Agents never install. The exact Scripts/capture-perf-report command is carried in the +1 and goes into the dev-z.5 rollout manifest.
3) dev-z.5.1.6 #2 docs budgets -> declined. The blocking part (capture-panel 6043/6000) was fixed inside the epic by dev-z.5.1.7 (5878 words; docs-check green on 28d9bff1). The other part, bob-plugins docs/develop/plugin-apis.md at 10.9k/8000, is a deliberate warning-level budget: bob-cli tools/docs/bob_docs/lint.py sets 'develop': (8000, None, 'warning'). It is a non-gating, pre-existing condition in another repo.
4) dev-z.5.1.7 #1 'finish phase landing evidence' -> declined as superseded by dev-z.5.1.7 notes 4-9 (docs-check green, Mac A/B recorded, exact-SHA CI 50778900854 green).
5) dev-z.5.1.7 #7 Bob budget misses (capture-related 50 ms, picker first open 100 ms, linked preview 150 ms) -> declined. They reproduce identically on base with the same installed Bob, and bob-cli docs/develop/capture-performance.md already records them as known misses ('capture-related ... Missed', 'app paint owed on bob-cli-tq').
6) dev-z.5.1.7 #3 bare-target Shift-Command-E preload/hint mismatch -> EPIC-CAUSED, remaining epic work. SasePreload.preloadHint shows '⇧⌘E Edit sase block' for a bare @work+preview, but preloadEdit requires a %sase: tail (payloadForTarget/payload.isTail), so the shortcut beeps. docs/sase-recipes.md papers over this by telling users to append ' %sase:' first. A lander-authored tale fixes it and finishes this landing.
INTEGRATION: no non-epic commits landed on bob-mac-capture (44d257aa..28d9bff1 are all dev-z.5.1.x) or on dev main since the epic started. bob-cli 3cdda7cd..origin/master touched only gcal and task-tag-marks docs, with no capture grammar, json-capture or capture_sase fixture drift. sase-core had no crates/sase_macro_lsp changes. No integration edits were needed.

[2026-12-21T12:18:07Z · dev-z.5.1.land--code] BARE-TARGET PRELOAD FIX: SasePreload.preloadHint now equals preloadEdit != nil. When the target item has no payload, preloadEdit inserts the recipe on that item's header (single-line " %sase: <text>" or a child fence for multi-line text) from Bob's own offsets via utf16Range + NSString.getLineStart contentsEnd; existing tails still go through tailReplacement. payloadForTarget matches parse.items ordinals (blockID -> index -> SasePayload.itemIndex) so a bare target no longer rewrites another item's only payload. Tab empty-tail (saseEmptyTailPreloadEdit) stays gated on an empty %sase: tail. Tests: 4 new portable SasePreloadTests plus hosted SasePreloadHostedTests (fake-bob stem present). Docs: sase-recipes step 2, keyboard Shift-Command-E row, capture-previews hint. portable-check 3641 tests, 2 skipped, 0 failures. Mac scratch typecheck PASS (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests; XCTest stub). docs-test 9 OK; docs-check gates passed (existing nonblocking plugin-apis.md word-budget warning). macos-ci-check https://github.com/bobs-org/bob-mac-capture/actions/runs/50791869166 on tree 3fceaabb5f4501b87d164b9541315cd62c0dd3c3 == host commit working tree (snapshot SHA 2f6fd876dbd6f9040464338315e460c68e45f76a). lane cost: none (key command + render-time hint only).

[2026-12-21T12:18:21Z · dev-z.5.1.land--code] Epic close. All seven phases (dev-z.5.1.1..7) were audited against source and commits by the land agent; follow-ups were triaged in the LAND TRIAGE note (created dev-1b, +1 on dev-x, declined the rest). Integration found nothing to change (bob-mac-capture 44d257aa..28d9bff1 are epic commits; no capture-contract drift in bob-cli or sase-core). Bare-target Shift-Command-E preload now inserts the recipe on a header with no payload; hint equals edit; payloadForTarget matches item ordinals; Tab empty-tail unchanged. Checks: portable-check 3641 tests 2 skipped 0 failures; Mac scratch typecheck PASS; docs-test 9 OK; docs-check gates passed; macos-ci-check https://github.com/bobs-org/bob-mac-capture/actions/runs/50791869166 on tree 3fceaabb5f4501b87d164b9541315cd62c0dd3c3. Prior exact-SHA CI for 28d9bff1: https://github.com/bobs-org/bob-mac-capture/actions/runs/50778900854. Latency (dev-z.5.1.7 notes 5-7): no persistent Capture regression over 20%, zero SASE work on plain drafts, previews under 150 ms; Bob budget misses reproduce on base. No --epic-symbol entries. Epic plan status set to done. Parent phase close and rollout manifest follow on dev-z.5.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md) | [dev-z.5.1](dev-z.5.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@b33726e`](https://github.com/bbugyi200/dev--plans/commit/b33726e66205e95e4450ff446a1fe24df0406721) | chore(plans): mark mac\_capture\_sase\_blocks done (dev-z.5.1) | [dev-z.5.1](dev-z.5.1.md) | 2026-12-21 07:20:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.land--code][1] | Confirm epic closed with the intended close note | 2 |
| read-by | [agent:dev-z.land][2] | Need the child epic notes and close evidence | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
