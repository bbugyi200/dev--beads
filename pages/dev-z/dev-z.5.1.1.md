# Bead: dev-z.5.1.1 — Gate grammar 52 and decode Bob's sase payload spans and existing-block fields

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.1` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

grammar-contract: Add CaptureGrammarGate.saseBlockRevision = 52, decode sase_payload_source spans plus existing_sase_block and inferred_route, add a pure payload model that rebuilds each item's dedented recipe and maps draft UTF-16 offsets to LSP positions, give payloads a quiet recipe tint without vetoing snippets, and record grammar-52 fixtures.

## Notes

[2026-12-20T19:52:03Z · dev-z.5.1.1] Implemented grammar-contract in bob-mac-capture from 44d257aa, following mac-capture-is-a-thin-client and capture-edits-sase-blocks. Grammar 52 gates the payload model, tint and incomplete hints, minimum stays 15. Bob 0.10.0+110.g3cdda7c produced 11 parse and 7 dry-run fixtures. Regeneration was identical, fake-bob replayed all 18 byte-for-byte and upstream parse.json matched cmp. CaptureCore built on Swift 6.0.3, 183 focused tests passed, all changed Swift parsed, just docs-test passed (9), just docs-check passed (449 passed, 1 optional font test skipped), git diff --check and shellcheck passed. No phase epic symbols. Pending verification only: full portable-check, scratch Mac bundle/typecheck and apply-parse-ui + keystroke-to-paint A/B, precommit CI and exact-SHA watch.

## Dependencies

- **Blocks:** [dev-z.5.1.3](dev-z.5.1.3.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.1.md) | [dev-z.5.1.1](dev-z.5.1.1.md) | 0 |
