# Bead: dev-z.5 — Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.5` · **Size:** xlarge
**Created:** 2026-12-19 15:50:05 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

mac-capture-sase: Deliver Phase 4b in bob-mac-capture — gate capture grammar rev 52, run lazy resident SaseLspClient over bob SaseBlockPayload spans, add Cmd+E/Tab existing-block preload, Shift+Enter fence promotion, BlockDiffCard Zone 3 preview, and sase-scope Snipstop expansion, benchmarked against capture latency budgets and verified via exact-SHA macOS CI.

## Notes

[2026-12-20T11:39:13Z · dev-z.2.1.land--code] Handoff from dev-z.2.1 / bob-cli-foundation (Phase 2).

Capture grammar 52 is live in bob-cli (GRAMMAR_REVISION = 52, schema_version: 1). Client contract vectors: tests/fixtures/capture_sase/parse.json. Spans: sase_block_payload + sase_payload_source. Dry-run fields: existing_sase_block + inferred_route. Forms: %sase:, child ```sase fence, %sase!, optional %o:agent. This turn's isolation landing keeps those payloads opaque to Gmail URL spans, relation_grammar, and template stamps (attach_gmail_spans masks then skips SaseBlockPayload; relation_grammar_for and new_template use the SASE-masked view).

Reference Mac baseline p95s from the paired 0fd86da8 → 59eb46b5 A/B (n=60/lane): max menu 18.353/50 ms, post-commit 8.532/25 ms, preview 53.177/150 ms, zero pooled regressions > 20%. Gate capture grammar rev 52 and lazy resident SaseLspClient over bob SaseBlockPayload spans against those budgets. just check and just docs-check passed on the isolation landing (see dev-z.3 note for the full contract).

## Dependencies

- **Depends on:** [dev-z.3](dev-z.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.6](dev-z.6.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5/README.md) | [dev-z.5](dev-z.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check phase progress for dev-z vs bob-cli-11d conflict analysis | 1 |
| read-by | [agent:dev-z.2.1.land--code][2] | Need current Phase 5 status before appending capture-client handoff note | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md

<!-- sase:referenced-by:end -->
