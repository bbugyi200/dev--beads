# Bead: dev-60 — bob-plugins: the Day strip preview fails at 410px on apollo

[Bead Pages](../README.md) / dev-60

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 12:50:24 EST

## Description

Proposed by dev-4y.1.4 (note 2) and reproduced by the dev-4y.1 land agent on apollo, at 7348a778 and at 3ca3b662, the commit before that epic's plugin work.

`node scripts/preview-day-strip.cjs` ends with four failures, all at 410px: `screenshot-day` and `screenshot-day-roots`, in light and dark, show 2 roots in the legend where the check wants at least 3.

Likely cause: the template's font is `system-ui, sans-serif`, and the check's minimum assumes the font of the machine it was written on. apollo has no such font and falls back to DejaVu Sans, which is wider than the Noto Sans that athena uses. I did not run the preview on athena.

Load one font with the preview so that widths are the same on every machine, or make the minimum depend on measured text. Check the other width budgets in `preview-day-strip.cjs` and `preview-period-strip.cjs` at the same time.

---

\## CI failure

- **Node:** `scripts/preview-day-strip.cjs: screenshot-day and screenshot-day-roots at 410px`

The same four failures appear on every run on apollo, before and after the dev-4y.1 plugin commit.

## Lineage

```mermaid
flowchart TD
    n0["dev-60: bob-plugins: the Day strip preview fails at 410px on apollo [open]"]
```
