# Bead: dev-z.5.1.2 — Portable resident sase lsp client, virtual documents, typed decoders, and bench tool

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.2` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

lsp-transport: Add a Foundation-only CaptureCore sase executable resolver and resident stdio JSON-RPC sase lsp client (lazy initialize, bounded restart, clean shutdown), sase-block:// virtual documents with invalid_virtual_project fallback, typed token, completion, hover and diagnostic decoders, an LSP snippet parser, a fake-server harness, and a capture-sase-lsp-bench tool.

## Notes

[2026-12-20T19:53:32Z · dev-z.5.1.2] Implemented the portable LSP transport in bob-mac-capture from 44d257aa. All 13 targeted tests passed with CAPTURE_TEST_SASE_LSP=1 (real server 0.46.13 on athena). Three more runs with the existing CaptureSnippetGoldenVectors tests each passed 19 with just the real-server opt-in skipped. New sources, benchmark and tests type-checked in a disposable Mac copy. No changes to editor, Bob lanes, docs, installs or memories. Use SaseLspSession.start(), sync(item:text:project:), semanticTokens(for:), completion(for:at:), resolve(_:), execute(_:), hover(for:at:), close(item:) and shutdown(). onEvent delivers state, reopened snapshots, diagnostics and showMessage. A new project label supplied to sync after preview backfill rebinds the document. Cancelling the Swift request task sends $/cancelRequest. Full verification, release measurements and exact-SHA CI are pending via monitor.

## Dependencies

- **Blocks:** [dev-z.5.1.3](dev-z.5.1.3.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.2.md) | [dev-z.5.1.2](dev-z.5.1.2.md) | 0 |
