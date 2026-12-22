# Bead: dev-z.5.1.1 — Gate grammar 52 and decode Bob's sase payload spans and existing-block fields

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.1` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-20 16:35:26 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

grammar-contract: Add CaptureGrammarGate.saseBlockRevision = 52, decode sase_payload_source spans plus existing_sase_block and inferred_route, add a pure payload model that rebuilds each item's dedented recipe and maps draft UTF-16 offsets to LSP positions, give payloads a quiet recipe tint without vetoing snippets, and record grammar-52 fixtures.

## Notes

[2026-12-20T19:52:03Z · dev-z.5.1.1] Implemented grammar-contract in bob-mac-capture from 44d257aa, following mac-capture-is-a-thin-client and capture-edits-sase-blocks. Grammar 52 gates the payload model, tint and incomplete hints, minimum stays 15. Bob 0.10.0+110.g3cdda7c produced 11 parse and 7 dry-run fixtures. Regeneration was identical, fake-bob replayed all 18 byte-for-byte and upstream parse.json matched cmp. CaptureCore built on Swift 6.0.3, 183 focused tests passed, all changed Swift parsed, just docs-test passed (9), just docs-check passed (449 passed, 1 optional font test skipped), git diff --check and shellcheck passed. No phase epic symbols. Pending verification only: full portable-check, scratch Mac bundle/typecheck and apply-parse-ui + keystroke-to-paint A/B, precommit CI and exact-SHA watch.

[2026-12-20T20:53:29Z · dev-z.5.1.1--1] Mac verification for decisions:capture-keystrokes-have-latency-budgets, claim 6. Only the parse-apply lane changes. No new process, request, or vault scan per key. Release headless panel with instrumentation at the apply-parse-ui and keystroke-to-paint (parse) signposts, debounce disabled, Bob 0.10.0+111.gd1cc9b8 grammar 52 in a synthetic scratch vault. ABBA against 44d257aa, two runs of 60 samples per build and draft after 12 warmups per run. Milliseconds p50/p95/max, base → phase (p95 change).
Plain apply-parse-ui 0.284792/0.362334/0.399417 → 0.282833/0.336459/0.378959 (−7.1%).
Plain keystroke-to-paint 7.506708/8.700709/9.536250 → 7.549500/8.248208/9.681958 (−5.2%).
Recipe apply-parse-ui 0.301250/0.366083/0.425917 → 0.291875/0.384291/0.879750 (+5.0%).
Recipe keystroke-to-paint 7.679833/8.693625/10.749791 → 7.589416/9.009208/9.667042 (+3.6%).
No p95 regression exceeded 20%. These are parse-paint timings, separate from the installed-app menu and preview budgets. Monitor swp4h0hcqb3q passed the scratch Mac bundle and just typecheck-tests, just portable-check (3596 tests, 1 skipped for missing move-complete-mc1 fixture, 0 failures) and Scripts/macos-ci-check on 9321783670f5f16899b9eadd9910096719ee04b2, including Swift lint, Build, Test, Bundle, signature, smoke, install/reinstall. https://github.com/bobs-org/bob-mac-capture/actions/runs/50674599768

[2026-12-20T20:54:01Z · dev-z.5.1.1--1] PROPOSED FOLLOW-UP: Restore the move-header fixture test in bob-mac-capture — just portable-check skips ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader because Bundle cannot find the tracked Tests/Fixtures/move-complete-mc1.json. Even when found the test only checks for its presence. Load it relative to #filePath and assert the decoded header fields.

[2026-12-20T21:35:26Z · dev-z.5.1.1--2] Grammar 52 landed in bobs-org/bob-mac-capture at 8b43ed51a1382d977ff0c6dd15a121d43c99b362. Verified the live origin/master tip and expected tree abddc5bc848d30aabc9eb7c0e53e95f0015c8c19 on parent 1ef592cb. The exact-SHA master push passed macOS 26 SwiftPM in monitor cpw1n0z2v51h, including script checks, Swift formatting, Build, Test, render fixtures, Bundle, plist and signature verification, launch smoke test and install/reinstall.
https://github.com/bobs-org/bob-mac-capture/actions/runs/50678739430

Precommit macOS CI passed on 93217836 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50674599768). All 37 changed paths matched the tested patch after integrating the parallel transport work. Scratch Mac bundle and test typecheck, docs-test, docs-check and fixture replay passed. Portable ran 3,596 tests with zero failures and one unrelated move-header fixture skip recorded in note 3.

Mac release headless parse measurements, p95 in ms against 44d257aa, ABBA with 120 samples per build per draft after warmups. Plain apply-parse-ui 0.362334 → 0.336459 (−7.1%), keystroke-to-paint 8.700709 → 8.248208 (−5.2%). Recipe apply-parse-ui 0.366083 → 0.384291 (+5.0%), keystroke-to-paint 8.693625 → 9.009208 (+3.6%). All below the 20% regression threshold per decisions:capture-keystrokes-have-latency-budgets. Full measurements in note 2. No outstanding phase epic symbols.

## Dependencies

- **Blocks:** [dev-z.5.1.3](dev-z.5.1.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.1.md) | [dev-z.5.1.1](dev-z.5.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.1--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
