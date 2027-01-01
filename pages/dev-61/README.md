# Bead: dev-61 — bob-cli: say "not entered" for a blank daily number you type by hand

[Bead Pages](../README.md) / dev-61

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 12:50:30 EST

## Description

Proposed by dev-4y.1.3 (note 2), triaged by the dev-4y.1 land agent.

A daily number that you type by hand, such as `pages_read`, can be blank. `bob stats show` and the day brief then give the reason `field "pages_read" is absent`. Beside it, a collected number says `not collected`, and the Obsidian band already says `not entered` for the same blank.

The text comes from `evaluate_fields` in `src/native/stats/metrics.rs`. Use `not entered` there for a number listed in `stats.numbers` that has no source. Keep the current text for ordinary `stats.metrics` fields, and check the docs and the plugin's `numbersBandDayGap`, which reads `collected` and not this text.

---

\## Feature proposal

Use the words "not entered" in bob stats and day briefs when a hand-typed daily number is blank.

dev-4y.1 set wording only for collected numbers, and none of the four configured numbers is typed by hand.

## Lineage

```mermaid
flowchart TD
    n0["dev-61: bob-cli: say \"not entered\" for a blank daily number you type by hand [open]"]
```
