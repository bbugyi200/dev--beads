# Bead: dev-z.4.1.9 — Edit and preset task recipes from Task Card Delegate

[Bead Pages](../README.md) / [dev-z.4.1](dev-z.4.1.md) / dev-z.4.1.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) · **Assignee:** `dev-z.4.1.9` · **Size:** medium
**Created:** 2026-12-20 14:19:13 EST
**Plan:** [202612/obsidian\_sase\_surfaces.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_sase_surfaces.md)

## Description

task-card-sase: Add Edit sase block to Task Card Delegate, implement the delegate_presets choice with one undoable transaction and an explicit merge preview that never clobbers authored recipe text, show the current recipe in Delegate, and keep g toggling #agent in Task Card Tags.

## Notes

[2026-12-20T20:44:35Z · dev-z.4.1.9] Implemented block_recipes in bob-plugins. Delegate d → e focuses or creates the Zone 3 payload, Do keeps it, Plan and Research merge markers with mandatory Before/After confirmation for arguments or framing, and all arm #agent through the tag twin without legacy tags. Guarded against note changes and invalid fences. Tags g also toggles #agent alongside the catalog accelerator without stealing a configured g sequence. Documented docs/task-card.md. No memory or vault notes edited.
npm ci and npm run build ran on 1c65d6c60147a522abb86545e597cb16e641f2c9. Focused rebuild with scripts/build-plugins.mjs buildPlugins after isolating undo in CM6 and supporting live a plus g. 342/342 focused tests passed with BOB_CLI_DIR at 959327b3bf3e504a8b70d233ad5c5a32c0438b8d (Task Card, editor, copies, startup harness). node --experimental-websocket scripts/obsidian-task-card-delegate-e2e.cjs -e /snap/bin/obsidian -r node_modules/.cache/dev-z.4.1.9-e2e.json passed 4/4 real Obsidian cases with stubbed config/preview, including separate undos of immediate disarm and Research. Initial clean deployed-vault precheck only failed on missing bob-sase, now resolved by sibling rollout and git merge --ff-only to c7bd28b633c538b6dc40e9a50784a21683c255d4. Navigation SHA256 756337d692db72987f6fe787d072b2299e519d75e560ded8793b7dcad87c7d0c main.js and a827eab0712f8bc4aacf84864b05304353a8b422b4676f228371606fc7713ad1 styles.css unchanged by fast-forward. git diff --check clean. No epic symbols. Remaining work is integrated verification, scoped deploy and phase closure via the monitor continuation.

## Dependencies

- **Depends on:** [dev-z.4.1.2](dev-z.4.1.2.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.4.1.9](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.9.md) | [dev-z.4.1.9](dev-z.4.1.9.md) | 0 |
