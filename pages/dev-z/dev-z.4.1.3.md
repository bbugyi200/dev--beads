# Bead: dev-z.4.1.3 — Give the Ledger Tools anatomy model and marks the sase-block role

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.3` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST · **Closed:** 2026-12-20 15:19:47 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

anatomy-twin: Refresh the task_anatomy mirror and teach the bob-ledger-tools anatomy model the sase-block row role (TA13, TA25-TA30), then render it in anatomy marks with the code-bracket stroke glyph while keeping fenced lines out of every other row role.

## Notes

[2026-12-20T20:12:11Z · dev-z.4.1.3] PROPOSED FOLLOW-UP: Review the canonical SASE bracket glyph with the design owner — the prescribed SVG path has overlapping chevrons (x=5.5–10.5 in a 16-unit viewBox), so the exact mask looks crossed at 0.95em in real Obsidian. This phase preserves the approved path and 1.75 stroke. Any change should update the Bob CLI contract and its consumers together.

[2026-12-20T20:13:23Z · dev-z.4.1.3] Anatomy integration evidence for the land and recipe-card workers — Ledger Tools consumes the guarded taskMarkdownIndex and preserves all direct candidates as a single opener row each with row.fence (openIndex through endIndex exclusive). Live Preview uses .bob-anatomy-sase-marker for the opener only. In Reading view, Obsidian places data-line on code, but Tasks replaces li.task-list-item and discards direct pre children. A presentation-only ul.bob-anatomy-sase-list with the original pre inside a source-mapped li survives that replacement. The card worker should check mark coexistence in both views with Tasks enabled. Verified in the real Obsidian synthetic vault with 8/8 scenarios, including glyph geometry, opacity, cursor, toggle and unchanged saved Markdown.

[2026-12-20T20:19:47Z · dev-z.4.1.3--1] Implemented task-owned sase-block opener rows with full fence spans, masked interiors and the prescribed bracket glyph in Live Preview and Reading View. Bob-plugins base 98d195ff943c93ba96ba045dbcb0cfebabc96e0f, phase commit via SASE finalizer. Compared task_anatomy README.md and vectors.json byte-for-byte with bob-cli d1cc9b86f79d9050137fe43230c03b5147f1aec6. npm ci, npm run build, npm run build:check and git diff --check passed. Focused tests 51 passed including TA1–TA30, editor performance 12/12. npm run docs:check 449 passed, one font check skipped. npm test under Node 22 passed with 13,162 unit passes, 27 skips and 53/53 performance passes, zero failures. node scripts/obsidian-task-anatomy-e2e.cjs --report node_modules/.cache/anatomy/report.json passed 8/8 including both themes and unchanged Markdown. xvfb-run -a npm run smoke:obsidian passed 4/4 before sync. bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools copied only main.js and styles.css, no force. Matching --dry-run reported 0 to copy, 3 unchanged. xvfb-run -a npm run smoke:obsidian -- --deployed-vault "$HOME/bob" --report node_modules/.cache/dev-z.4.1.3-post.json passed 4/4, 424 ms layout, 68 MiB peak, zero exceptions, rejections or crash artifacts. Pre/post source hashes identical. bob plugins list --repo "$PWD" --no-pull -f json confirmed 13/13 synced. No vault notes or memory changes. sase bead epic-symbols dev-z.4.1.3 found no entries. Neither local dev nor origin/main has a Justfile.

## Dependencies

- **Depends on:** [dev-z.4.1.1](dev-z.4.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.4](dev-z.4.1.4.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.3.md) | [dev-z.4.1.3](dev-z.4.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.3--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.4.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.3.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
