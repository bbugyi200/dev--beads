# Bead: dev-z.5.1.3 — Paint semantic tokens and diagnostics over sase payloads in the capture editor

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.3` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-20 18:27:38 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

lsp-paint: Add a main-actor SaseLspStore that starts sase lsp on the first grammar-52 payload span, syncs one virtual document per payload item on its own latest-wins lane, paints semantic tokens with the 18-hue project palette, shows diagnostics, binds the project per lsp_project_context, adds Settings and signposts, and proves zero cost on payload-free drafts.

## Notes

[2026-12-20T21:57:03Z · dev-z.5.1.3] Implemented lsp-paint against bob-mac-capture 8b43ed51 in the opened checkout. Per decisions:mac-capture-is-a-thin-client and capture-edits-sase-blocks, Bob grammar 52 owns every recipe range. SaseLspStore has separate sync, latest-wins token and resolved-target preview lanes, uses project labels per decisions:project-labels-never-keys, and caches preview_backfill by inferred route, block ID and revision. Editor adds post-pass colors, underlines and advisory footer hints, Settings controls and three signposts. The production default is enabled with lazy executable discovery. No Bob RPC was added to the keystroke path. Downstream phases can use model.saseLspStore, store.session and store.recipes[itemIndex] with payload, document and generation checks.
Swift 6.0.3 built CaptureCore. Both new range tests passed. A temporary Linux store harness with only UI/instrumentation stubs passed fake-server fallback, close, cache, stale generation and crash checks and replayed five drafts through fake-bob. just check-scripts passed all 81 tests, just docs-check passed (449 passed, optional font dependencies skipped), changed Swift parsed, new sources linted, git diff --check clean. No phase epic symbols. Outstanding verification only: full just portable-check, scratch Mac bundle and test typecheck, Mac keystroke-to-paint and sase lane timing against base under decisions:capture-keystrokes-have-latency-budgets, precommit macOS CI, host commit and exact-SHA watch. The monitor continuation must keep this phase open until the exact push passes.

[2026-12-20T22:35:20Z · dev-z.5.1.3--1] Monitor xt7nn4sefdfb passed on the patch based on 8b43ed51. All 18 file hashes match the precommit snapshot 07a52041fb05e189fc19b9238b0146598793cd7d. [Precommit macOS CI](https://github.com/bobs-org/bob-mac-capture/actions/runs/50685393177) passed lint, Build, Test, bundle, signature, launch, and install checks. Scratch Mac ad hoc bundle and all four test targets typechecked. The scratch copy was removed. No local install. just portable-check ran 3,611 tests with zero failures and two skips (missing move fixture and opt-in real server).

Mac editor timings for decisions:capture-keystrokes-have-latency-budgets. Swift 6.3.2 release, Bob 0.10.0+114.gb32cd7c, real Bob with a synthetic scratch vault, headless panel, zero debounce. Alternating base / patch / patch / base, 12 warmups and 60 edits per draft per run, 120 measured per build. Values are p50 / p95 / max in ms. First paint uses the parse event. Token paint ends after the store callback repaints.

| Draft and interval | 8b43ed51 | Patch | p95 change |
| --- | --- | --- | --- |
| Plain apply-parse-ui | 0.286 / 0.350 / 0.716 | 0.275 / 0.303 / 0.347 | −13.50% |
| Plain keystroke-to-paint | 7.672 / 9.818 / 28.593 | 7.642 / 7.867 / 8.126 | −19.88% |
| Recipe apply-parse-ui | 0.283 / 0.333 / 0.384 | 0.324 / 0.395 / 0.416 | +18.52% |
| Recipe keystroke-to-paint | 7.626 / 8.206 / 8.501 | 7.838 / 8.901 / 9.452 | +8.47% |
| Recipe keystroke to token paint | — | 9.083 / 10.236 / 10.860 | new |

The plain path never started a session. Hosted counters also showed zero spawns, requests, or backfills on plain and old-grammar drafts. No Bob read lane changed.

Initial Mac capture-sase-lsp-bench, server 0.46.13, 60 cycles per context, base → patch. Cold initialize 1190.92 → 1244.38 ms, RSS 46848 → 47056 KiB.

| Context | First tokens ms | First cycle ms | Warm p50 / p95 / max ms |
| --- | --- | --- | --- |
| Default | 163.72 → 168.36 | 167.48 → 172.15 | 2.54 / 2.65 / 3.17 → 2.75 / 3.04 / 3.66 |
| sase | 28.92 → 30.36 | 31.19 → 32.95 | 2.84 / 2.89 / 2.93 → 3.30 / 18.01 / 54.44 |

The named-project warm p95 exceeds the 20% regression threshold in this single pair. The bench, transport and session are byte-identical. The editor store is outside this executable and neither new CaptureCore helper runs on its cycle. Holding the patch for a repeated alternating Mac comparison of the two release builds before landing.

[2026-12-20T22:47:14Z · dev-z.5.1.3--2] The named-project spike did not reproduce. Monitor 5aecwff9ac6a passed on the Mac with Swift 6.3.2 release and sase 0.46.13. A was 8b43ed51 and B was the verified precommit snapshot 07a52041. The scratch builds ran ABBA BAAB twice, eight runs per build and 240 warm cycles per context per run. Samples were printed after timing. Recomputing from all 1,920 samples per context per build confirmed the following times in ms, base → patch.

| Context | Pooled p50 | Pooled p95 | p95 change | Median run p50 | Median run p95 | Median p95 change |
| --- | --- | --- | --- | --- | --- | --- |
| Default | 2.596 → 2.577 | 3.111 → 2.881 | −7.41% | 2.601 → 2.578 | 2.826 → 2.826 | +0.02% |
| sase | 2.939 → 2.885 | 3.628 → 3.513 | −3.18% | 2.926 → 2.884 | 3.393 → 3.122 | −8.00% |

Across eight runs, median cold initialization was 1064.540 → 1036.650 ms and median RSS was 46,888 → 47,208 KiB. Median first tokens and first cycle were 148.265 → 150.185 and 150.675 → 152.670 ms for default, 28.055 → 27.640 and 30.375 → 29.910 ms for sase.

The highest named-project run p95 was 4.328 ms on base and 4.321 ms on the patch, well below the initial 18.01 ms observation. Neither pooled nor median run p95 showed a regression over 20%. The editor timings in note 2 also pass. All 18 working paths, modes and hashes match the tested snapshot and git diff --check passed. Ready for the host commit. Keep this phase in progress until exact master push CI passes.

[2026-12-20T23:27:38Z · dev-z.5.1.3--3] Verified Capture master commit 60aa84f41bd6d0ccd294c770451d8ef8e7e8b2d6. Monitor e95c1varrr5r exited 0. The monitor log and exact-run.json identify the same [ci.yml push on master](https://github.com/bobs-org/bob-mac-capture/actions/runs/50690697897) as HEAD and origin/master. Rechecked with Scripts/macos-ci-check. The macOS 26 SwiftPM job passed all seven required steps including Swift formatting, Build, Test, Bundle, plist and signature verification, launch smoke test, and install and reinstall. Only failure diagnostics were skipped.

All 18 changed paths, blob IDs and file modes matched the tested snapshot 07a52041fb05e189fc19b9238b0146598793cd7d. The full Git trees were identical and the checkout was clean. Notes 1–3 document portable and Mac verification, zero LSP activity on plain drafts, and the balanced latency repeat within the 20% limit. No local install. The phase has no epic symbols. Confirmed dev has no Justfile at the current origin/main tip and Capture has no matching entries.

## Dependencies

- **Depends on:** [dev-z.5.1.1](dev-z.5.1.1.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [dev-z.5.1.2](dev-z.5.1.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.4](dev-z.5.1.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.5](dev-z.5.1.5.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.3.md) | [dev-z.5.1.3](dev-z.5.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.3--2][1] | Check the phase scope and notes 1 and 2 before evaluating the balanced Mac recheck and preparing the exact push watch | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.3.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
