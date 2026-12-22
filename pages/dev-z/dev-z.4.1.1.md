# Bead: dev-z.4.1.1 — Teach the shared requirement twins container-aware fence ownership

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.1` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST · **Closed:** 2026-12-20 14:56:51 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

fence-twins: Refresh every req_instants and task_reqs vectors.json mirror from landed bob-cli and port its container-aware fence scanner into the byte-identical task-reqs and req-instants twins so fenced decoys never become tasks or reqs while real siblings survive (RF2, RQ6, RQ29-RQ31).

## Notes

[2026-12-20T19:53:28Z · dev-z.4.1.1--1] PROPOSED FOLLOW-UP: Review tracked Bob Emoji files in vault Git — bob plugins list --repo "$PWD" --no-pull reported four tracked files under .obsidian/plugins/bob-emoji/ before the scoped sync. Coordinate any untracking across hosts to avoid deleting live plugin data. No vault Git or Bob Emoji changes were made.

[2026-12-20T19:56:51Z · dev-z.4.1.1--1] Implemented the shared container-aware Markdown scanner in block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys and task-status-cycler on bob-plugins base e24aa2d0a50a2bdc09e1ed84ab492cc6574fd0a6. The host assigns the resulting commit SHA after this turn. cmp confirmed all 16 req_instants and task_reqs vectors.json/README.md mirrors match bob-cli 3cdda7cd4be99459cdd97fa642f52d5ada417867. Fences mask tasks, IDs, requirements, drawer notes and stamps while preserving real siblings. Copy plugins/task-status-cycler/src/021b-task-fences-twin.js verbatim. taskSaseFences(contents[, globalFilter]) returns unique unambiguous closed direct spans, including empty skeletons. Zero-based ownerIndex, openIndex, closeIndex and exclusive endIndex, marker, contentColumn, dedented payloadLines and UTF-16 payloadOffsets are available. taskMarkdownIndex(lines).saseByOwner retains raw candidates for writers and anatomy. Guarded by scripts/test-task-fences-twin-copies.cjs.
npm ci, npm run build, git diff --check, npm run build:check and npm run docs:check passed. Focused node --test on the nine fence, drawer, requirement, instant, Ledger, navigation and naming suites passed 388/389, one checkout comparison skipped and covered by cmp. RF2, RQ6, RQ29–31, all 14 new tests and 4096-task growth check passed. npm test passed 13178 unit tests (9 skipped) and 53 performance tests, zero failures (monitor gaja08zc26m6). No E2E suite changed.
Node 22, xvfb-run -a npm run smoke:obsidian -- --report node_modules/.cache/dev-z.4.1.1-pre.json and again with --deployed-vault "$HOME/bob" --report node_modules/.cache/dev-z.4.1.1-post.json both passed, 4/4 editor cases, no exceptions, rejections or crashes. bob plugins sync --repo "$PWD" --no-pull -p <id> copied each of the four main.js files without force. Scoped --dry-run rechecks each showed 0 to copy, 0 skipped. bob plugins list showed 13 synced and zero drift. No epic symbols found (no Justfile in local or origin/main tree). No vault note or memory edits.

## Dependencies

- **Blocks:** [dev-z.4.1.2](dev-z.4.1.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.3](dev-z.4.1.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.5](dev-z.4.1.5.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.1.md) | [dev-z.4.1.1](dev-z.4.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.1--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.4.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
