# Bead: dev-z.5.1.2 — Portable resident sase lsp client, virtual documents, typed decoders, and bench tool

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.2` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-20 16:24:32 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

lsp-transport: Add a Foundation-only CaptureCore sase executable resolver and resident stdio JSON-RPC sase lsp client (lazy initialize, bounded restart, clean shutdown), sase-block:// virtual documents with invalid_virtual_project fallback, typed token, completion, hover and diagnostic decoders, an LSP snippet parser, a fake-server harness, and a capture-sase-lsp-bench tool.

## Notes

[2026-12-20T19:53:32Z · dev-z.5.1.2] Implemented the portable LSP transport in bob-mac-capture from 44d257aa. All 13 targeted tests passed with CAPTURE_TEST_SASE_LSP=1 (real server 0.46.13 on athena). Three more runs with the existing CaptureSnippetGoldenVectors tests each passed 19 with just the real-server opt-in skipped. New sources, benchmark and tests type-checked in a disposable Mac copy. No changes to editor, Bob lanes, docs, installs or memories. Use SaseLspSession.start(), sync(item:text:project:), semanticTokens(for:), completion(for:at:), resolve(_:), execute(_:), hover(for:at:), close(item:) and shutdown(). onEvent delivers state, reopened snapshots, diagnostics and showMessage. A new project label supplied to sync after preview backfill rebinds the document. Cancelling the Swift request task sends $/cancelRequest. Full verification, release measurements and exact-SHA CI are pending via monitor.

[2026-12-20T20:44:34Z · dev-z.5.1.2--1] Release baseline from monitor w15xk8e25qe0 on base 44d257aa, using swift run -c release capture-sase-lsp-bench --cycles 60 --project sase against server 0.46.13. Each context ran 60 warm didChange + semanticTokens/full + completion cycles. All times below are ms. First tokens and full first cycle include opening the document. Rows are the first completion count.
Reference Mac (disposable scratch copy) — cold initialize 1312.72, resident server RSS 47200 KiB. Default first tokens 183.10, first cycle 186.67, 110 rows, warm p50/p95/max 3.49/4.89/7.24. Project sase first tokens 32.89, first cycle 35.39, 131 rows, warm 3.33/3.71/3.84.
athena — cold initialize 2248.44, resident server RSS 40296 KiB. Default first tokens 243.43, first cycle 252.79, 111 rows, warm p50/p95/max 10.45/14.39/15.07. Project sase first tokens 46.76, first cycle 56.41, 132 rows, warm 11.27/14.06/15.96.
This measures the new portable client. No editor or Bob keystroke lane changed. just portable-check passed (3600 tests, 0 failures, 2 skips for an unrelated missing fixture and the separately passed opt-in real-server test). Scripts/macos-ci-check passed including macOS Build and Test at https://github.com/bobs-org/bob-mac-capture/actions/runs/50673604722 . Verified all 12 changed paths and modes against snapshot 0311c8f0f2f03891eb56827ae28a11468716dc32. Master push verification is still pending.

[2026-12-20T21:24:32Z · dev-z.5.1.2--2] The resident CaptureCore SASE language server client and benchmark landed on bob-mac-capture master at 1ef592cb019192ba1e36403af4eb8d10f37561ac. Confirmed the commit remains on origin/master after the later grammar change. Monitor 66rra621sgzc and GitHub Actions verified the push for this exact SHA at https://github.com/bobs-org/bob-mac-capture/actions/runs/50677878961 . The CI workflow, macOS 26 SwiftPM job, Build, Test, bundle, signature verification, launch smoke test and install checks passed. Precommit CI 50673604722 passed. All 13 focused tests passed including real sase, the scratch Mac typecheck passed, and portable-check reported 3,600 tests with 2 skips and 0 failures. Across 60 release cycles per context, default and sase project warm p95 were 4.89 and 3.71 ms on the Mac and 14.39 and 14.06 ms on athena. Notes 1 and 2 contain the client API and full baselines. No editor or Bob keystroke lane changed. The post-CI epic-symbols check found no entries. Confirmed dev has no Justfile on main and Capture's justfile contains no epic symbols.

## Dependencies

- **Blocks:** [dev-z.5.1.3](dev-z.5.1.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.2.md) | [dev-z.5.1.2](dev-z.5.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.2--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.2.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
