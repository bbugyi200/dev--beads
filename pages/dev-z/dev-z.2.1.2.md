# Bead: dev-z.2.1.2 — Give task readers the same view of literal content

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.2` · **Size:** medium
**Created:** 2026-12-19 16:09:24 EST · **Closed:** 2026-12-19 17:22:50 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

masked-readers: Share the raw-line index across note tasks, IDs, requirements, direct children, anatomy, request facts and tag scans. Remove lossy list stripping, invalidate affected facts and pin decoys plus real siblings.

## Notes

[2026-12-19T22:19:14Z · dev-z.2.1.2] PROPOSED FOLLOW-UP: Include requirement timestamp vectors in the planned bob-plugins parity work — all four req_instants and task_reqs copies in block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys and task-status-cycler, plus the bob-ledger-tools task_anatomy copy, match Bob CLI base 8dd9c34d byte for byte. Refresh these nine mirrors from the landed CLI and run the JavaScript tests for RF2, RQ6, RQ29–31 and TA13 with the plugin scanner changes.

[2026-12-19T22:22:50Z · dev-z.2.1.2] Bob CLI base 8dd9c34d2d9e4ddc2fcd740bd6190d22044ee0f0 includes the prerequisite 51269616. Reused the physical Markdown index for task reads, status links, IDs, requirements, drawers, anatomy, agent tags, request discovery and related cached facts. Added RQ29–31 and aligned the physical list-fence examples in RQ6, TA13 and RF2. Verified masked decoys and real siblings, unclosed recovery, CRLF offsets, cache schema and fingerprint invalidation. A separate synthetic 256-task/512-fence CLI run matched every locator and requirement and produced byte-identical cold, warm and bypass JSON without editing the note. cargo test --locked --lib passed 10,454 with 6 ignored, including the 4,096-owner scan. Filtered cargo test --locked --test cli passed 551 (ToolRun 17dde67ed8064fdacb8206f63fb9fa95). Seven cargo test --test …_cache targets passed 53 (9db400fb7da1f5d96492195df4b61725). cargo fmt --all -- --check, cargo clippy --locked --lib with both justfile gates, just docs-check (449 passed, 1 skipped) and git diff --check passed. No epic symbols remain. Release files and public request schema unchanged. Full workspace check and benchmarks remain with integrated land.

## Dependencies

- **Depends on:** [dev-z.2.1.1](dev-z.2.1.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.3](dev-z.2.1.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.4](dev-z.2.1.4.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.2/README.md) | [dev-z.2.1.2](dev-z.2.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-z.2.1.3][2] | Check prerequisite phases and landed commits/notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md

<!-- sase:referenced-by:end -->
