# Bead: dev-q.4.1 — Integrate Snipstop into Bob Mac Capture

[Bead Pages](../README.md) / [dev-q.4](dev-q.4.md) / dev-q.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.md) · **Assignee:** `dev-q.4.1.land`
**Created:** 2026-12-18 11:29:26 EST · **Closed:** 2026-12-18 19:48:21 EST
**Plan:** [202612/bob\_mac\_capture\_snipstop.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_mac_capture_snipstop.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_mac_capture_snipstop.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_mac_capture_snipstop.md

<!-- sase:links:end -->

## Description

Integrate Snipstop UTF-16 JSON exports, pure-Swift CaptureCore tabstop sessions and prose-safe direct-Tab guard, background snapshot store and watcher, AppKit key chain, single-step Undo, 1/N footer capsule, Ctrl-G S searchable card, signposts, docs, and verified macos-26 CI into bobs-org/bob-mac-capture.

## Notes

[2026-12-18T23:02:20Z · dev-q.4.1.land] Land audit & follow-up triage (landing remains open for a repair tale):

Verified baseline at gh:bobs-org/bob-mac-capture@560fb4f184126dc96d8af3d956d109b84ac0e291:
- All 5 child phases closed done with 0 NO COMMIT notes and 0 --epic-symbol entries (dev-q.4.1 and dev-q.4).
- golden_vectors.json SHA-256 matches frozen contract (53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50); public hygiene clean across a9551d7d..560fb4f1; no sase/memory/ or chezmoi edits.
- Post-start non-epic commits (d0f46d72, 2551fef0, 8670935d for Highlights link hints) integrate cleanly with SettingsView section order, AppDelegate panel visibility hooks, docs/keyboard.md, and docs/settings.md.
- Current checks green on 560fb4f1: macos-26 CI run 50394776392 (all 7 required steps), just portable-check (3562 passed, 1 skipped, 0 failed), just check-scripts (9+43+10+18 passed), and just docs-check (all gates green including strict Zensical build and 449 docs unit tests).

Follow-up triage (checked via /sase_new_task):
1. dev-q.4.1.4 #1 (CaptureSnippetSessionIntegrationTests.swift allowsUndo, location 6, undo caret): DECLINED — already resolved within this epic by dev-q.4.1.5 commit 560fb4f1 and verified green in macos-26 CI run 50394776392.
2. dev-q.4.1.5 #1 (just docs-check strict Zensical build bob-cli plugin link warnings): DECLINED — already resolved upstream on bob-cli master (e6c9a303); full just docs-check passed all gates with 0 errors.
No task beads created and no follow-ups forwarded to dev-q.4.

Unresolved defects caused by dev-q.4.1 (planned in repair tale):
1. CapturePanelModel.canExpandSnippet(replacing:) blocks all nested direct-Tab expansions (including -- -> —) inside bare $1 stops (stop.length == 0) and blocks out-of-session triggers while a session is active, even though CaptureSnippetSession.expandRich already handles containment nesting, stop-less preservation, out-of-session replacement, and maxSessionDepth = 8 overflow.
2. CaptureSnippetProseGuard.wordLeftBoundaryAllows checks prefix.unicodeScalars.last != '[' when scalar == '[', which is always false and violates the single-'[' word left-boundary spec.
3. CaptureSnippetResolver.resolve returns nil instead of continuing when a longer word trigger fails CaptureSnippetProseGuard, letting an unmatched longer word trigger (e.g. foo-- on barfoo--) shadow the shorter -- suffix.
4. CapturePanelController.applySnippetExpansion assigns model.attributedDraft = AttributedString(textView.string) directly instead of adoptEditorPlainTextIfChanged + syncing editorSelection, bumping plainDraftReconstructionCount and risking SwiftUI TextEditor selection stomp (also sync editorSelection on advance/retreat).
5. Minor warning cleanup: silence unused createFile results in SnipstopProcessClient.swift:100-101 and fix the single swift-format AddLines warning in CaptureSnippetPickerTests.swift:319.

[2026-12-19T00:48:21Z · dev-q.4.1.land--2] Done: 4 direct-Tab fixes (nested direct-Tab, prose boundary, shadow fallback, selection sync) with regression tests; portable-check green (3564 tests, 0 failures, prior turn); macos-26 CI green https://github.com/bobs-org/bob-mac-capture/actions/runs/50416044327; tested tree c8f7d13137277ad774dd4807b2022211fbf3d117; golden_vectors sha256 53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50; diff hygiene clean (no personal triggers/bodies/vault paths); flake triage: BobProcessClient background-lane timeout from failed run 50409854079 did not recur on green re-run, no task filed. All 5 phases closed, no epic-symbols leftovers.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md) | [dev-q.4.1](dev-q.4.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@67f0a28`](https://github.com/bbugyi200/dev--plans/commit/67f0a28ecf301d67dd2a2c3101044f1fb7a3906c) | docs(plans): mark bob\_mac\_capture\_snipstop status done | [dev-q.4.1](dev-q.4.1.md) | 2026-12-18 19:50:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.4.1.2][1] | Need epic DECISIONS rendered as agents see them | 3 |
| read-by | [agent:dev-q.4.1.3][2] | Need inherited epic decisions and phase dependencies before implementation | 1 |
| read-by | [agent:dev-q.4.1.4][3] | Need parent epic decisions and overall context | 1 |
| read-by | [agent:dev-q.4.1.5--1][4] | Need epic DECISIONS before repairing CI test failures | 2 |
| read-by | [agent:dev-q.4.1.land--2][5] | Verify dev-q.4.1 closed done | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.5.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md

<!-- sase:referenced-by:end -->
