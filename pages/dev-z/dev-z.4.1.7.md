# Bead: dev-z.4.1.7 — Complete, format and quick-fix inside sase blocks

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.7` · **Size:** medium
**Created:** 2026-12-20 14:19:13 EST · **Closed:** 2026-12-20 16:48:34 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

sase-completion: Add the floating CM6 completion popover with server trigger characters and Ctrl+Space, snippet tabstops and fence re-indentation, Tab/Enter accept, Ctrl+N/Ctrl+P navigation, Esc/Ctrl+[ dismissal, onTypeFormatting spacer collapse and codeAction quick fixes.

## Notes

[2026-12-20T21:48:34Z · dev-z.4.1.7--1] Verified bob-plugins 17a5458d9a0bc6448c202c0fa5ec58f920b65ada on origin/master, directly atop 7b78824c. The CM6 popup and isCompletionOpen API support server triggers, Ctrl+Space, Vim-safe navigation and dismissal, resolved UTF-16 snippet edits, indentation and tabstops, spacer collapse, and diagnostic fixes by command or hover. BOB_SASE_INTEGRATION=1 node --test with the hermetic Bob environment passed all 58 focused checks, including real sase lsp resolution and collapse. Best typing times were 1.873 ms in a recipe and 0.148 ms without a fence. Monitor dd9bdbzyk9kw exited 0. npm run build, npm run build:check, git diff --check, generated bundle comparison and npm run docs:check passed (449 documentation tests passed, 1 skipped). npm test passed 13,220 unit and 55 performance tests with 28 skips and no failures. npm run test:e2e:sase passed in synthetic Obsidian with Vim, including single-step undo. xvfb-run -a npm run smoke:obsidian passed before and after sync (655 ms and 528 ms to layout, zero exceptions or crashes). bob plugins sync -p bob-sase --repo <checkout> --no-pull updated main.js and styles.css only. Repeat dry run found all three files unchanged. Committed hashes match both reports. bob plugins list confirmed the clean deployed SHA, 14/14 synced and zero drift. Live Bob SASE remains disabled and its three files remain tracked in vault Git as previously reported. No vault notes or enablement changes. sase bead epic-symbols dev-z.4.1.7 found no entries. Neither the dev workspace nor origin/main has a Justfile.

## Dependencies

- **Blocks:** [dev-z.4.1.10](dev-z.4.1.10.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [dev-z.4.1.6](dev-z.4.1.6.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.8](dev-z.4.1.8.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.7.md) | [dev-z.4.1.7](dev-z.4.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
