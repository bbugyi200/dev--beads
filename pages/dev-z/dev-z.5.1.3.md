# Bead: dev-z.5.1.3 — Paint semantic tokens and diagnostics over sase payloads in the capture editor

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.3` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

lsp-paint: Add a main-actor SaseLspStore that starts sase lsp on the first grammar-52 payload span, syncs one virtual document per payload item on its own latest-wins lane, paints semantic tokens with the 18-hue project palette, shows diagnostics, binds the project per lsp_project_context, adds Settings and signposts, and proves zero cost on payload-free drafts.

## Notes

[2026-12-20T21:57:03Z · dev-z.5.1.3] Implemented lsp-paint against bob-mac-capture 8b43ed51 in the opened checkout. Per decisions:mac-capture-is-a-thin-client and capture-edits-sase-blocks, Bob grammar 52 owns every recipe range. SaseLspStore has separate sync, latest-wins token and resolved-target preview lanes, uses project labels per decisions:project-labels-never-keys, and caches preview_backfill by inferred route, block ID and revision. Editor adds post-pass colors, underlines and advisory footer hints, Settings controls and three signposts. The production default is enabled with lazy executable discovery. No Bob RPC was added to the keystroke path. Downstream phases can use model.saseLspStore, store.session and store.recipes[itemIndex] with payload, document and generation checks.
Swift 6.0.3 built CaptureCore. Both new range tests passed. A temporary Linux store harness with only UI/instrumentation stubs passed fake-server fallback, close, cache, stale generation and crash checks and replayed five drafts through fake-bob. just check-scripts passed all 81 tests, just docs-check passed (449 passed, optional font dependencies skipped), changed Swift parsed, new sources linted, git diff --check clean. No phase epic symbols. Outstanding verification only: full just portable-check, scratch Mac bundle and test typecheck, Mac keystroke-to-paint and sase lane timing against base under decisions:capture-keystrokes-have-latency-budgets, precommit macOS CI, host commit and exact-SHA watch. The monitor continuation must keep this phase open until the exact push passes.

## Dependencies

- **Depends on:** [dev-z.5.1.1](dev-z.5.1.1.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [dev-z.5.1.2](dev-z.5.1.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.4](dev-z.5.1.4.md) ◐ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.5](dev-z.5.1.5.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.3.md) | [dev-z.5.1.3](dev-z.5.1.3.md) | 0 |
