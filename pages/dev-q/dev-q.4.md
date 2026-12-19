# Bead: dev-q.4 — Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit)

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.4` · **Size:** xlarge
**Created:** 2026-12-18 09:48:42 EST · **Closed:** 2026-12-18 19:48:21 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

capture-integration: plan and land a child epic in bob-mac-capture only; build pure-Swift CaptureCore resolver, background UTF-16 snapshot store, and CaptureSnippetSession replaying golden_vectors.json, wire prose-safe Tab/Shift-Tab with bob capture-parse veto, single-step Undo, 1/N footer pill, Ctrl-G S card, signposts, docs, green macos-26 CI, and emit ROLLOUT MANIFEST.

## Notes

[2026-12-19T00:48:11Z · dev-q.4.1.land--2] ROLLOUT MANIFEST capture-integration: tested tree c8f7d13137277ad774dd4807b2022211fbf3d117 (disposable temp index, HEAD + 2 test files). Source blobs: CapturePanelController.swift 5bc67afe690fe578fc4c8fa9bc27d5f8e35e4d78, CapturePanelModel.swift 95ed90088c617471e704c9c2f590060023523d44, CaptureSnippetProseGuard.swift a25c3f541c03892d444c5704949c91119d4662f1, CaptureSnippetResolver.swift 735e1380f1afa492c535e67502a282f0eabeeccc, SnipstopProcessClient.swift a19884fd7bf65d48f4b53ec4b09d02ae84d39029. Test blobs: CaptureSnippetPickerTests.swift bec94a31e218dbcd13f87291dcb321a5249793f4, CaptureSnippetSessionIntegrationTests.swift 40c676d222295dd2e218f7e1583a9b6fb6e2c009. golden_vectors.json sha256:53274ffaad6297a3373d1986508f5316b9ee18eab893f40da930fc1d6d730d50 blob 10af7776c4a623005a4086841cfd01f07faadf1c. Precommit macos-26 CI: https://github.com/bobs-org/bob-mac-capture/actions/runs/50416044327 (all required macOS steps passed, snapshot 7d939bb441dbab10747049e527d3481be73a8642). Snipstop 021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5. Hygiene: no personal triggers/bodies/vault paths in git diff. Prior turn: just portable-check green (3564 tests, 0 failures).

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.6](dev-q.6.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.8](dev-q.8.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.md) | [dev-q.4](dev-q.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.4.1.2][1] | Need parent phase DECISIONS for snipstop integration | 1 |
| read-by | [agent:dev-q.4.1.3][2] | Need inherited epic decisions and phase dependencies before implementation | 1 |
| read-by | [agent:dev-q.4.1.4][3] | Check inherited DECISIONS from parent phase/epic | 1 |
| read-by | [agent:dev-q.4.1.land--2][4] | Verify dev-q.4 state after child close | 2 |
| read-by | [agent:dev-q.6][5] | Check landed capture-integration notes for Capture integration details | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md

<!-- sase:referenced-by:end -->
