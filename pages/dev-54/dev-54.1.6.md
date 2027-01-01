# Bead: dev-54.1.6 — The capacity chip in the Obsidian band

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.6` · **Size:** medium
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2027-01-01 14:48:47 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

gauge: build on dev-4y.1.4 to draw the capture panel's chip and fixed-scale bars from both reports, and the chip on the Yesterday line in bob-ledger-tools, with previews, tests, docs, and a plugin sync.

## Notes

[2027-01-01T19:48:36Z · dev-54.1.6] PROPOSED FOLLOW-UP: Three host-load or baseline failures in bob-plugins reproduce on a clean copy of 7348a778: two scripts/test-navigation-prose-task-band.cjs tests and the 410px screenshot-day legend in scripts/preview-day-strip.cjs (both already noted on dev-4y.1.4), plus perf budgets on apollo under load ("synthetic editor updates fit CPU budgets" in test-editor-update-cpu-performance.cjs, "typed keystrokes p95" in test-block-id-prompt-task-links-api-performance.cjs). Five alternating rounds failed about equally with and without this change.

[2027-01-01T19:48:41Z · dev-54.1.6] For turn_on: the chip is deployed to the vault from apollo without -F and stays hidden until the config lands. A marker for bob-host-currency is the string numbersBandRenderChip in main.js. Also fixed here: with five or six tallies, the Yesterday line on panes under 48em was squeezed into one of three columns; that affected plain counts too.

[2027-01-01T19:48:47Z · dev-54.1.6] Capacity chip in bob-ledger-tools: day, Yesterday and period views, fixed-scale bars, queue line, all table states, docs, previews, and bob-cli's own fixtures. Verified: 35 band tests pass; unit suite 16005 pass with only the 2 prose-task-band failures that also fail on clean master; perf suite failed 2 timing tests under host load, and alternating runs against a clean copy failed about equally; build, validate and docs:check pass. Period preview passes; the Day preview's only 4 failures (410px screenshot-day legend) also occur on clean master. All 33 earlier preview images are byte-identical. Painted chip colors were checked in Chromium against percent-gauge.json in light and dark. Deployed with bob plugins sync, without -F; vault files match. Previews only, not viewed in live Obsidian. The commit lands through this turn's /sase_final.

## Dependencies

- **Depends on:** [dev-54.1.5](dev-54.1.5.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-54.1.7](dev-54.1.7.md) ◐ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.6](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.6/README.md) | [dev-54.1.6](dev-54.1.6.md) | 0 |
