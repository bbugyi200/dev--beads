# Bead: dev-z.4.1.8 — Show at-rest sase blocks as a compact recipe card

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.8` · **Size:** medium
**Created:** 2026-12-20 14:19:13 EST · **Closed:** 2026-12-20 17:24:00 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

sase-card: Render Reading View and unfocused Live Preview sase blocks as the inline_short recipe card: highlighted 1-6 line bodies, a folded chevron over 6 lines, effective project, Public, launch-gate and diagnostic badges from sase bob preview, and click-to-caret mapping.

## Notes

[2026-12-20T22:24:00Z · dev-z.4.1.8--1] Landed bobs-org/bob-plugins 85d9bf186f9e6245a1a0deb215cd25ae28f3262f on origin/master directly atop 8f080785. Reading View and Live Preview now show highlighted 1–6 line task recipes, fold longer recipes, validate preview badges against the payload digest and map clicks to raw UTF-16 positions. Ledger Tools yields the opener during editing.
All 60 focused checks passed including BOB_SASE_INTEGRATION=1 with real sase lsp. Monitor v7ncxs8cyqrv passed on that commit (exit 0). npm run build, bundle diff, npm run build:check and git diff --check clean. npm run docs:check passed (449 passed, 1 skipped). npm test passed (13,250 unit passed, 9 skipped, 55 performance passed, 0 failures). Best monitored typing samples were 0.164 ms/edit without a fence and 1.809 ms/edit inside, below 12.5 ms. npm run test:e2e:sase and node --experimental-websocket scripts/obsidian-task-anatomy-e2e.cjs --executable /snap/obsidian/current/app/obsidian passed in both themes, including card folding, exact clicks, offline badges and marker reveal. xvfb-run -a npm run smoke:obsidian passed with zero exceptions, rejections or crash artifacts.
Ran bob plugins sync -p <id> --repo "$PWD" --no-pull for bob-sase (2 updated) and bob-ledger-tools (1 updated), zero skipped. Repeat --dry-run showed all 6 unchanged. bob plugins list confirmed both synced, Ledger Tools enabled, Bob SASE still disabled and its 3 files tracked by vault Git. No force, note, enablement or Git settings changes. sase bead epic-symbols dev-z.4.1.8 found no entries. Confirmed dev has no Justfile at HEAD or current origin/main.

## Dependencies

- **Depends on:** [dev-z.4.1.7](dev-z.4.1.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.8](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.8.md) | [dev-z.4.1.8](dev-z.4.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.4.1.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
