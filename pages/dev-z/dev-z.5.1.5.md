# Bead: dev-z.5.1.5 — Preload, promote, and diff a task's sase block from Capture

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.5` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-20 19:19:03 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

preload-diff: Show a resolved @route+id target's existing highlighted sase block with a quiet preload hint, preload it with the preload_key shortcut or Tab on an empty %sase: tail, promote %sase: to a child fence on Shift-Return, and render exact Zone 3 before/after rows in BlockDiffCard, including %sase! clears.

## Notes

[2026-12-21T00:19:03Z · dev-z.5.1.5] preload-diff done and verified. Shift-Command-E preloads the settled present block (single-line tail or child fence, %o:agent stays on header, caret at payload end); Tab preloads on empty %sase: tails per the sase Tab order; Shift-Return promotes non-empty tails to a split child fence and inserts plain newlines in fences. Existing-block card renders read-only below task blocks (highlighted via a separate sase-block preview doc when warm, neutral monospace otherwise, quiet hint; invalid shows Bob diagnostics, no preload). sase_block_edited blocks show Zone 3 before+after rows inline; %sase! clears render as removals. Verified: portable-check 3626 tests 0 failures (15 new SasePreloadTests), docs-test OK, docs-check exit 0 (keyboard/previews/panel kept under 6000-word caps via tightening), mac scratch bundle.sh exit 0 and typecheck-tests exit 0 with scratch copy deleted. Lane cost: no new keystroke-lane or Bob-lane work; one didOpen plus one tokens request per settled block text on the resident sase lane only.

## Dependencies

- **Depends on:** [dev-z.5.1.3](dev-z.5.1.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.7](dev-z.5.1.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5.1.5/README.md) | [dev-z.5.1.5](dev-z.5.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
