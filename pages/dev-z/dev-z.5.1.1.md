# Bead: dev-z.5.1.1 — Gate grammar 52 and decode Bob's sase payload spans and existing-block fields

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.1` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

grammar-contract: Add CaptureGrammarGate.saseBlockRevision = 52, decode sase_payload_source spans plus existing_sase_block and inferred_route, add a pure payload model that rebuilds each item's dedented recipe and maps draft UTF-16 offsets to LSP positions, give payloads a quiet recipe tint without vetoing snippets, and record grammar-52 fixtures.

## Dependencies

- **Blocks:** [dev-z.5.1.3](dev-z.5.1.3.md) ◐ · ⧖ 2026-12-20
