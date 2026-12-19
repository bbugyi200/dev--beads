# Bead: dev-q.8 — Go live 3 · sign and install Bob Mac Capture with snipstop on Mac

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.8` · **Size:** small
**Created:** 2026-12-18 09:48:43 EST · **Closed:** 2026-12-18 20:11:38 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

rollout-capture: cumulative Mac-only gate (parallel-safe with rollout-sase) preflighting install.sh --check-signing, ensuring snipstop and snippets.yml on Mac, building/signing/installing Bob Mac Capture.app, and verifying signpost latency budgets and missing-binary em-dash fallback with graceful sleep/keychain deferral.

## Notes

[2026-12-19T00:50:35Z · dev-q.8] PROPOSED FOLLOW-UP: locate or provision the authorized Bob Mac Capture checkout on the Mac, then rerun --check-signing and complete Go live 3; Mac was reachable but no checkout was found under the home directory, so the required preflight and install provenance could not be established.

[2026-12-19T01:01:48Z · dev-q.8--esc_df5b9637] Preflight update to #1 — checkout issue resolved. The audited bobs-org/bob-mac-capture commit f81cf855258d28ad07d3d722ababccb6abad1178 matches tested tree c8f7d13137277ad774dd4807b2022211fbf3d117 and golden vectors 53274ffaad6297a3. A disposable Mac export reported the correct build commit and ./Scripts/install.sh --check-signing returned 77 (locked login keychain). Existing signed app ec94f7f passes strict verification. Pinned Snipstop 021c9fcc, seed b088278a5711c487, Capture profile and UTF-16 export (221 spellings) verified. Pre-install 4h signposts only, 23 paint samples with p95 83.595 ms, no Tab or picker samples. No live changes. Go live 3 requires a reviewer decision before installation or deferral to dev-q.9.

[2026-12-19T01:11:06Z · dev-q.8--1] ROLLOUT DEFERRAL · Go live 3
{"phase":"rollout-capture","outcome":"deferred","gate":"custom-62e6c639-4517-4421-9c8b-753ec68e1dc3","decision":"approve","status":"keychain_locked","exit_code":77,"installed":false,"carry_to":"dev-q.9","carry_phase":"rollout-finish","live_mutation":false,"capture_sha":"f81cf855258d28ad07d3d722ababccb6abad1178","tested_tree_prefix":"c8f7d1313727","golden_vectors_sha256_prefix":"53274ffaad6297a3","preflight":{"snipstop_sha":"021c9fcc","seed_sha256_prefix":"b088278a5711c487","capture_spellings":221},"baseline_only":{"paint_samples":23,"paint_p95_ms":83.595},"pending":["Recheck signing with ./Scripts/install.sh --check-signing when unlocked. Verify Snipstop and the Capture profile.","Test the missing-binary em-dash fallback in isolation without moving the live binary.","Sign and install via ./Scripts/install.sh --target ~/Applications preserving the draft. Verify the installed commit and signature.","Use Scripts/capture-perf-report --input on fresh signposts from the verified app process after verification. Require nonempty samples for warm snippet-tab <=16 ms, snippet-picker-open <=100 ms and keystroke-to-paint p95 <=50 ms and <=120% of baseline. Report aggregates only."]}

[2026-12-19T01:11:38Z · dev-q.8--1] Go live 3 approved and deferred. The gate returned keychain_locked (77), installed=false, with no live changes. Verified the structured carry to dev-q.9 for signing and install, isolated missing-binary fallback and fresh signpost checks. Capture f81cf855258d28ad07d3d722ababccb6abad1178 matches tested tree c8f7d131 and golden vectors 53274ffaad6297a3. Exact macOS 26 run 50420958564 passed Build with Test still running at close. No live latency or fallback pass claimed.

[2026-12-19T01:28:08Z · dev-q.8--2] Final CI result for bobs-org/bob-mac-capture run 50420958564 on f81cf855258d28ad07d3d722ababccb6abad1178 (tested tree c8f7d131) — macOS 26 SwiftPM passed. 1/1 job succeeded, 14 steps passed including Build and Test, 2 diagnostic uploads skipped, 0 failures.

## Dependencies

- **Depends on:** [dev-q.2](dev-q.2.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.4](dev-q.4.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.9](dev-q.9.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.8](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.8.md) | [dev-q.8](dev-q.8.md) | 0 |
