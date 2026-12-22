# Bead: dev-z.5.1.7 — SASE recipes guide, docs reconciliation, and final reference-Mac latency A/B

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.7` · **Size:** small
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-21 06:01:45 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

guide-acceptance: Write the SASE recipes guide page and nav entry, reconcile keyboard, previews, settings, protocol, diagnostics and architecture docs across all phases, and run the final reference-Mac latency A/B from base 44d257aa covering bob lanes, the sase lsp lane, and zero overhead on payload-free drafts.

## Notes

[2026-12-21T08:40:35Z · dev-z.5.1.7] PROPOSED FOLLOW-UP: Finish phase landing evidence — the guide and navigation are added in the opened Capture repo and docs-test passes, but docs-check currently fails on existing word-budget lint errors (plugin-apis.md 10,737/8,000 and capture-panel.md 6,053/6,000); the required reference-Mac latency A/B and exact-SHA macOS CI remain unverified, so this phase is not closable yet.

[2026-12-21T08:56:10Z · dev-z.5.1.7--esc_7188fb2f] PROPOSED FOLLOW-UP: Collect the installed Mac signposts after Bryan installs the verified build — exercise plain drafts, recipe typing, completion, snippets and preview, then run Scripts/capture-perf-report --last 1h --format json --sase apply-parse-ui preview-settled snippet-tab snippet-paint. Compare keystroke-to-paint and the four sase-lsp intervals with the headless numbers. No agent install.

[2026-12-21T08:56:14Z · dev-z.5.1.7--esc_7188fb2f] PROPOSED FOLLOW-UP: Align the Shift-Command-E hint and preload for a bare resolved target — parse-present.json for @work+preview has no payload. SasePreload.isPreloadAvailable and preloadHint accept the present block, but preloadEdit requires a tail via payloadForTarget, so the shortcut beeps until %sase: is added. The guide documents the tested empty-tail path. Add a bare-target hosted regression case and either support that edit or qualify the hint.

[2026-12-21T08:56:18Z · dev-z.5.1.7--esc_7188fb2f] Guide eec1ddd9 is already on master. Correction to note 1: clean eec1ddd9 just docs-check has ONE blocking lint error (capture-panel 6053/6000, also 6043 at dc588c7c), with a nonblocking plugin-apis warning. The revised panel is 5878 words. Mounted lint, nine docs-test cases and git diff --check passed. Exercised all seven guide drafts using Bob grammar 52 in an isolated vault, including a staged new task and dry-run replace, arm, multi-line fence, empty tail, resolved lookup and clear. Reconciled the guide and all eight references including preview_backfill, Shift-Command-E and the SASE process lane. Scope is docs only. Pending monitored full verification, performance table and final exact-SHA watch.

[2026-12-21T09:37:29Z · dev-z.5.1.7--1] Reference Mac, first series (monitor zkz1zs6ewd4h). Compared 44d257aa with eec1ddd9, the shipping Swift tree for this docs-only change. Release scratch builds with Swift 6.3.2 on arm64, real Bob 0.10.0+116.g12682e3, synthetic vault. A = base and B = final. Ran ABBA BAAB, 12 warmups then 60 changes per draft per run. Timed the same model events as the parse paint, apply and preview signposts. These are headless measurements, excluding screen compositing.

| Lane | Base p50/p95/max ms | Final p50/p95/max ms | p95 change |
| --- | --- | --- | --- |
| plain keystroke-to-paint | 7.771/9.636/16.658 (n=240) | 7.884/10.135/14.702 (n=240) | +5.2% |
| plain apply-parse-ui | 0.300/0.408/2.235 (n=240) | 0.303/0.365/0.992 (n=240) | -10.6% |
| plain preview-settled | 17.166/21.149/31.352 (n=240) | 17.421/22.133/28.307 (n=240) | +4.7% |
| recipe keystroke-to-paint | 7.734/10.084/14.261 (n=240) | 7.822/12.272/16.621 (n=240) | +21.7% |
| recipe apply-parse-ui | 0.306/0.399/0.926 (n=240) | 0.341/0.633/1.210 (n=240) | +58.6% |
| recipe preview-settled | 16.909/22.092/33.840 (n=240) | 17.247/28.502/35.138 (n=240) | +29.0% |
| recipe token-paint | n/a | 8.945/13.875/18.509 (n=240) | new |

All 288 final plain edits including warmups had no SASE session or document. Plain p95 to first paint moved by 0.499 ms, below the 20% regression threshold. Both previews are below 150 ms. The three recipe p95 increases exceed 20% in this series and require a balanced repeat. The token post-pass has no equivalent at 44d257aa.

The new capture-sase-lsp-bench lane has no base at 44d257aa. With server 0.46.13, cold initialize took 1221.78 ms and RSS was 47104 KiB. Each context had 60 warm changes. All times below are ms.

| Project | First tokens / first cycle | Warm cycle p50/p95/max | Warm completion p50/p95/max | Rows |
| --- | --- | --- | --- | --- |
| Default | 149.18 / 154.50 | 2.55 / 2.63 / 2.90 | 1.81 / 1.88 / 1.94 | 110 |
| sase | 28.83 / 31.62 | 2.85 / 2.94 / 3.40 | 2.11 / 2.16 / 2.37 | 131 |

Warm RPC time fits within the 50 ms menu budget. This excludes menu paint and local filtering. See note 2 for installed measurements.

Portable check passed (3,637 tests, 2 skipped, zero failures) and docs-check passed (449 passed, 1 skipped). Exact guide push eec1ddd9 passed https://github.com/bobs-org/bob-mac-capture/actions/runs/50762362572 and Scripts/macos-ci-check passed on snapshot 6d2571eb at https://github.com/bobs-org/bob-mac-capture/actions/runs/50764945269. The hosted Test log explicitly shows SaseLspStoreTests.testPlainDraftAndOldGrammarNeverStartOrSendRequests passed (0.200 s), checking zero spawn, initialize, token and backfill counters and no trace. No install. Final docs push still pending.

[2026-12-21T10:10:12Z · dev-z.5.1.7--2] Reference Mac repeat (monitor w40s1r4ezjzs). The 32 fresh runs used the same headless driver and drafts as note 5, with BAAB ABBA repeated four times. A = 44d257aa, B = eec1ddd9. Each run discarded 12 warmups and measured 60 edits per draft, giving 960 warm samples per arm per draft. Pooled percentiles are in ms.

| Lane | Base p50/p95/max ms | Final p50/p95/max ms | p95 change |
| --- | --- | --- | --- |
| plain keystroke-to-paint | 7.609/8.712/17.546 (n=960) | 7.588/8.596/13.476 (n=960) | -1.3% |
| plain apply-parse-ui | 0.286/0.364/1.014 (n=960) | 0.294/0.363/0.846 (n=960) | -0.1% |
| plain preview-settled | 16.662/19.157/58.904 (n=960) | 16.638/19.013/25.973 (n=960) | -0.7% |
| recipe keystroke-to-paint | 7.660/8.645/16.914 (n=960) | 7.757/8.515/13.747 (n=960) | -1.5% |
| recipe apply-parse-ui | 0.295/0.356/1.130 (n=960) | 0.330/0.387/0.919 (n=960) | +8.5% |
| recipe preview-settled | 16.822/18.888/28.864 (n=960) | 17.180/18.737/24.802 (n=960) | -0.8% |
| recipe token-paint | n/a | 8.896/9.741/17.313 (n=960) | new |

Median of the 16 individual run p95s per arm, in ms

| Lane | Base median run p95 | Final median run p95 | Median p95 change |
| --- | --- | --- | --- |
| plain keystroke-to-paint | 8.272 | 8.230 | -0.5% |
| plain apply-parse-ui | 0.336 | 0.341 | +1.3% |
| plain preview-settled | 18.046 | 18.252 | +1.1% |
| recipe keystroke-to-paint | 8.217 | 8.431 | +2.6% |
| recipe apply-parse-ui | 0.343 | 0.380 | +10.8% |
| recipe preview-settled | 18.059 | 18.495 | +2.4% |

The three recipe p95 increases in note 5 (+21.7%, +58.6%, +29.0%) did not recur at that scale. Across the four 8-run blocks, paint ranged from −5.2% to +7.8% and preview from −4.9% to +7.6%. Applying the parse did cost more in every block (+2.2%, +10.8%, +15.5%, +2.0%), an extra 0.031 ms at pooled p95. No comparable lane exceeded +20% in any repeat block. Both previews stayed below the 150 ms budget. Recipe token paint is new in B.

All 1,152 plain edits in B, including warmups, had zero SASE sessions and documents. Together with the hosted counters in note 5 and plain paint p95 of 8.712 → 8.596 ms, this shows no added SASE work or measurable slowdown on plain drafts. The driver measures model events. Installed rendering remains a follow-up in note 2. The docs diff matches precommit snapshot 6d2571eb exactly and leaves the measured Sources tree unchanged.

[2026-12-21T10:10:17Z · dev-z.5.1.7--2] Reference Mac Bob controls from monitors zkz1zs6ewd4h and w40s1r4ezjzs. The tables join 29 completed lanes with the two corrected dry runs, then report independent repeats separately. Both dry-run-start and dry-run-link failed without Capture because the current daily note was missing. Both smoke checks and timed runs passed with the same day override in A and B.

The installed release Bob 0.10.0+116.g12682e3 is the same in both arms. Capture ships no Bob binary. Used the real vault with Git status guards and private caches. Compared matching arguments in AB then BA order, 5 warmups and 30 measured per batch. For dry-run-start and dry-run-link only, BOB_DAY_FILE selected the existing December 20 note in both arms because December 21 had no daily note. No vault edit.

All 31 lanes, n=60 per arm

| Lane | A p50/p95/max ms | B p50/p95/max ms | p95 change |
| --- | --- | --- | --- |
| parse-plain | 8.083/8.737/10.121 | 8.192/9.924/23.727 | +13.6% |
| parse-typed | 30.964/34.305/43.663 | 31.391/33.857/36.017 | -1.3% |
| parse-link | 8.181/8.864/10.129 | 8.177/8.917/9.434 | +0.6% |
| complete-hash | 19.565/20.775/25.154 | 18.745/20.734/24.610 | -0.2% |
| complete-eq | 18.247/21.072/24.834 | 17.421/19.456/20.027 | -7.7% |
| complete-plus | 120.209/135.335/143.570 | 119.847/127.427/133.372 | -5.8% |
| complete-colon | 119.461/127.283/135.050 | 119.310/124.847/135.214 | -1.9% |
| complete-slash | 120.099/135.272/139.067 | 118.674/125.014/131.125 | -7.6% |
| complete-at | 175.619/184.422/194.631 | 176.784/184.838/195.982 | +0.2% |
| complete-field-key | 9.511/10.043/10.327 | 9.552/10.580/15.264 | +5.3% |
| complete-caret | 30.967/32.670/33.280 | 31.209/34.094/36.855 | +4.4% |
| complete-amp | 89.970/97.015/99.578 | 90.200/105.748/113.935 | +9.0% |
| complete-tilde | 94.977/110.030/181.429 | 95.933/158.995/251.252 | +44.5% |
| complete-bang | 67.424/73.090/77.844 | 69.790/77.932/94.517 | +6.6% |
| complete-star | 71.464/100.546/255.116 | 71.141/74.973/86.248 | -25.4% |
| complete-wikilink-task | 92.261/120.862/235.036 | 90.261/96.144/112.681 | -20.5% |
| complete-wikilink-note | 583.980/608.037/621.828 | 584.761/605.492/625.770 | -0.4% |
| complete-wikilink-note-query | 587.991/620.771/625.319 | 587.746/625.275/630.400 | +0.7% |
| complete-work-log | 8.333/9.334/10.881 | 8.304/8.810/8.950 | -5.6% |
| complete-record-ref | 9.553/11.076/12.273 | 9.561/10.653/14.268 | -3.8% |
| complete-record-wikilink-note | 588.945/719.007/834.551 | 589.279/621.306/639.003 | -13.6% |
| rewrite-alias | 6.591/6.992/7.876 | 6.613/7.104/7.639 | +1.6% |
| rewrite-record-comma | 7.070/7.502/9.864 | 7.133/9.062/14.341 | +20.8% |
| dry

… and 5247 more characters

## Dependencies

- **Depends on:** [dev-z.5.1.5](dev-z.5.1.5.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [dev-z.5.1.6](dev-z.5.1.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.7.md) | [dev-z.5.1.7](dev-z.5.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.7][1] | Need phase notes, remaining work, and acceptance context | 2 |
| read-by | [agent:dev-z.5.1.land--code][2] | Need notes 5-7 latency summary for epic close note | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.7.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
