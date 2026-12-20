# Bead: dev-z.4.1.2 — Place, tidy and set the sase block in the layout and writer twins

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.2` · **Size:** medium
**Created:** 2026-12-20 14:19:12 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

zone3-twins: Refresh the task_reqs layout.json and writes.json mirrors and add Zone 3 SaseBlock to the block-layout, block-tidy and reqs-writers twins: slots, violations, tidy moves, note homes and a lossless set-sase writer with bare fences and fence lengthening (RL76-RL86, RW100-RW108).

## Notes

[2026-12-20T20:08:48Z · dev-z.4.1.2] Zone 3 implemented in both plugin twins on bob-plugins 98d195ff943c93ba96ba045dbcb0cfebabc96e0f. For Delegate, taskSaseBlockSet(contents, taskLine, payload[, options]) takes a zero-based owner line and returns {ok:true, updated} or {ok:false, code, message}. An empty string clears. For a missing block, taskSaseBlockSlot(contents, taskLine[, options]) returns {ok:true, lineIndex, indent, offset, insert, caret}. Insert at offset and use caret as the absolute UTF-16 position in the edited document. Use taskSaseFences to focus an existing valid block (slot refuses with sase_exists). Both helpers refuse invalid candidates with sase_invalid. npm ci and npm run build succeeded. BOB_CLI_DIR set to the opened bob-cli d1cc9b86f79d9050137fe43230c03b5147f1aec6 gave 465/465 focused tests including every RL and RW case, both bundles, every copies suite, open-line, drawer, split-carry, req identity and smoke harness. cmp verified all eight task_reqs fixture files across the two plugins. An additional 468 mutation round-trips, git diff --check and scoped sync previews passed. Remaining work is full verification, scoped rollout and close.

## Dependencies

- **Depends on:** [dev-z.4.1.1](dev-z.4.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.4.1.9](dev-z.4.1.9.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.2.md) | [dev-z.4.1.2](dev-z.4.1.2.md) | 0 |
