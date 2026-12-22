# Bead: dev-z.5 — Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.5` · **Size:** xlarge
**Created:** 2026-12-19 15:50:05 EST · **Closed:** 2026-12-21 07:18:21 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

mac-capture-sase: Deliver Phase 4b in bob-mac-capture — gate capture grammar rev 52, run lazy resident SaseLspClient over bob SaseBlockPayload spans, add Cmd+E/Tab existing-block preload, Shift+Enter fence promotion, BlockDiffCard Zone 3 preview, and sase-scope Snipstop expansion, benchmarked against capture latency budgets and verified via exact-SHA macOS CI.

## Notes

[2026-12-20T11:39:13Z · dev-z.2.1.land--code] Handoff from dev-z.2.1 / bob-cli-foundation (Phase 2).

Capture grammar 52 is live in bob-cli (GRAMMAR_REVISION = 52, schema_version: 1). Client contract vectors: tests/fixtures/capture_sase/parse.json. Spans: sase_block_payload + sase_payload_source. Dry-run fields: existing_sase_block + inferred_route. Forms: %sase:, child ```sase fence, %sase!, optional %o:agent. This turn's isolation landing keeps those payloads opaque to Gmail URL spans, relation_grammar, and template stamps (attach_gmail_spans masks then skips SaseBlockPayload; relation_grammar_for and new_template use the SASE-masked view).

Reference Mac baseline p95s from the paired 0fd86da8 → 59eb46b5 A/B (n=60/lane): max menu 18.353/50 ms, post-commit 8.532/25 ms, preview 53.177/150 ms, zero pooled regressions > 20%. Gate capture grammar rev 52 and lazy resident SaseLspClient over bob SaseBlockPayload spans against those budgets. just check and just docs-check passed on the isolation landing (see dev-z.3 note for the full contract).

[2026-12-21T11:11:41Z · dev-z.5.1.land] FOLLOW-UPS from child epic dev-z.5.1 (already triaged by dev-z.5.1.land; full reasons in the dev-z.5.1 LAND TRIAGE note): created dev-1b (bob-mac-capture testResponseDecodesMoveHeader always skips; pre-existing). Corroborated dev-x (+1: installed-build signposts, including the new sase-lsp intervals, via Scripts/capture-perf-report after Bryan installs). Declined three: bob-plugins plugin-apis.md word count (deliberate warning-level develop budget; the gating capture-panel budget was fixed in-epic), the stale 'finish landing evidence' note (superseded), and Bob budget misses (reproduce on base, already recorded in bob-cli docs/develop/capture-performance.md). One epic-caused defect remains: the bare-target Shift-Command-E preload/hint mismatch, handed to a lander-authored tale that also closes dev-z.5.1, posts the ROLLOUT MANIFEST here, and closes this phase.

[2026-12-21T12:18:11Z · dev-z.5.1.land--code] ROLLOUT MANIFEST · mac-capture-sase

Landed state: bob-mac-capture master = 28d9bff1 plus this tale's host commit (working tree 3fceaabb5f4501b87d164b9541315cd62c0dd3c3), whose tree passed Scripts/macos-ci-check https://github.com/bobs-org/bob-mac-capture/actions/runs/50791869166 (macOS 26 SwiftPM: Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall). 28d9bff1 itself passed exact-SHA CI https://github.com/bobs-org/bob-mac-capture/actions/runs/50778900854. Epic commits 44d257aa..28d9bff1 plus the bare-target preload tale.

Requires: bob reporting capture grammar 52 or later (bob 0.10.0+110 or later). Also sase whose sase lsp serves sase-block:// virtual documents with bob_block=1 (verified with 0.46.13).

Bryan's human-only install steps: in his own checkout, run git pull --ff-only, ./Scripts/install.sh --check-signing, then ./Scripts/install.sh --target ~/Applications. Agents never install.

Live checks (tracked by dev-x): exercise plain drafts, recipe typing, completion, snippets and preview, then run Scripts/capture-perf-report --last 1h --format json --sase apply-parse-ui preview-settled snippet-tab snippet-paint. Compare keystroke-to-paint and the sase-lsp intervals with the headless numbers in dev-z.5.1.7 notes 5-6.

Rollback: reinstall from 44d257aa.

[2026-12-21T12:18:48Z · dev-z.5.1.land--code] Phase mac-capture-sase delivered. Grammar-52 gate, lazy resident sase lsp over sase_block_payload spans, existing-block preload by Shift-Command-E and by Tab on an empty %sase: tail (child decision preload_key = shift_cmd_e supersedes the phase text's Cmd+E), Shift-Return fence promotion, BlockDiffCard Zone 3 preview, sase-scope Snipstop expansion, benchmarks against capture budgets, and macOS CI. Landed bob-mac-capture master 28d9bff1 plus tale working tree 3fceaabb5f4501b87d164b9541315cd62c0dd3c3. CI: exact-SHA https://github.com/bobs-org/bob-mac-capture/actions/runs/50778900854 for 28d9bff1; macos-ci-check https://github.com/bobs-org/bob-mac-capture/actions/runs/50791869166 for the tale tree. Latency (dev-z.5.1.7 notes 5-7): no persistent Capture regression over 20%, zero SASE work on plain drafts, previews under 150 ms; Bob budget misses reproduce on base. ROLLOUT MANIFEST posted on this bead. No --epic-symbol entries. Legend dev-z and sibling phase dev-z.6 left open.

## Dependencies

- **Depends on:** [dev-z.3](dev-z.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.6](dev-z.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) | [dev-z.5](dev-z.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check phase progress for dev-z vs bob-cli-11d conflict analysis | 1 |
| read-by | [agent:dev-z.2.1.land--code][2] | Need current Phase 5 status before appending capture-client handoff note | 1 |
| read-by | [agent:dev-z.5.1.land--code][3] | Confirm whether parent phase auto-closed and if legend stayed open | 2 |
| read-by | [agent:dev-z.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:k5][5] | Determine which sase block user surfaces have landed | 2 |
| read-by | [agent:k5--review][5] | Verify conditions for the bare-target Mac Capture hint and preload workaround | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.k5.md

<!-- sase:referenced-by:end -->
