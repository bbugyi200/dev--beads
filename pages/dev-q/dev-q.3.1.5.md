# Bead: dev-q.3.1.5 — Update sase docs, cut over sase-nvim smoke tests, and prove parity

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.5` · **Size:** medium
**Created:** 2026-12-18 11:39:41 EST · **Closed:** 2026-12-19 00:23:00 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Description

docs-nvim-parity: update all sase snippet docs and regenerate generated CLI/config/footprint docs, update sase-nvim README and headless LSP smoke fixtures to seed Snipstop config instead of ace.snippets, verify headless Neovim smoke tests and byte-for-byte parity across all three repos, and record verified SHAs and digests for ROLLOUT MANIFEST · sase-cutover.

## Notes

[2026-12-19T04:26:01Z · dev-q.3.1.5] Docs + nvim cutover landed in working tree (uncommitted): sase docs ace-prompts/snippets/fields/cli-and-editor/editor/integration-apis updated to Snipstop with retired ace keys, scope inference, badges, suffix and braced placeholders, stale-digest conflicts; src docstrings de-aced; sase-nvim README + lsp_snippet_smoke (word/braced/suffix/macro/legacy-absence) + lsp_placeholder_smoke (SNIPSTOP_CONFIG) cut over. BASE SHAs: sase-core 6a8504b4b430803cf113fa680d002f365712c0bd (pin c362cb16), sase cf62396637eb98719611dbc3c1e060b8f809d23d, sase-nvim b0b48f43e63c6be6c2d117d2c8cbe1f815176df9, snipstop be532a5014c0695aa67bd875ac73cee590590ccc (contract 021c9fcc, golden sha256:53274ffaad62). Monitor w2gkw3 cwd is WRONG (workspace root, no Justfile): rerun verification from the sase checkout with SASE_CORE_DIR=<sase-core path> just install-venv && SASE_CORE_DIR=<same> just fix && sase tool run check && .venv/bin/python <parity script> && nvim smoke tests from sase-nvim checkout with SASE_MACRO_LSP_CMD cargo run -p sase_macro_lsp and SASE_MOBILE_HELPER_BRIDGE_COMMAND=<sase>/.venv/bin/sase. Epic-symbols clean.

[2026-12-19T05:22:51Z · dev-q.3.1.5] Verified docs-nvim-parity. SHAs (pre-commit working tree): sase-core 6a8504b4b430803cf113fa680d002f365712c0bd (pin c362cb16 in sase-core-revision.txt, unchanged), sase cf62396637eb98719611dbc3c1e060b8f809d23d + docs/src edits, sase-nvim b0b48f43e63c6be6c2d117d2c8cbe1f815176df9 + README/smoke edits. Contract: snipstop 021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5, golden sha256:53274ffaad62. Parity (synthetic fixture): rust 11 templates, sase 23, helper 23 rows, 11 shared triggers byte-identical, digest sha256:ffd932b4e8f0, 0 diagnostics. Live catalog: 131 effective entries, revision sha256:b088278a5711, 0 diagnostics. Gates: sase tool run check da09b04a584db67a2d9c2ceb5d13be5c all green (lint/mypy/symvision/docs/scoped tests), just fix clean, just docs-check clean, nvim headless lsp_snippet_smoke + lsp_placeholder_smoke + lsp_config all pass against freshly built sase-macro-lsp. sase bead epic-symbols clean.

[2026-12-19T05:23:00Z · dev-q.3.1.5] docs-nvim-parity complete and verified: sase docs cut to Snipstop (retired ace keys, scopes, badges, suffix/braced placeholders, conflict safety), sase-nvim README + headless LSP smoke fixtures on isolated SNIPSTOP_CONFIG, byte-for-byte 3-layer parity (digest sha256:ffd932b4e8f0, 0 diagnostics), sase tool run check da09b04a all green, docs-check green, nvim 3/3 smoke pass, epic-symbols clean

## Dependencies

- **Depends on:** [dev-q.3.1.4](dev-q.3.1.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.5.md) | [dev-q.3.1.5](dev-q.3.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.land--code][1] | Recheck the landed parent descendants, notes, resolutions, and post-child drift before completing dev-q.3.1 | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
