# Bead: dev-64 — bob-cli: add the daily numbers band to the Day Strip and Stats Strip glossary terms

[Bead Pages](../README.md) / dev-64

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 12:50:52 EST

## Description

Planned as a follow-up in plan:202612/bob_daily_numbers.md and triaged by the dev-4y.1 land agent.

bob-cli's glossary terms Day Strip and Stats Strip list everything a strip contains, and neither mentions the daily numbers band that bob-plugins 7348a778 added under the six facts. Add one sentence to each:

- **Day Strip:** a finished day shows the configured daily numbers in a tinted band under the facts. Today's note shows yesterday's numbers on one line that opens that note. With no `stats.numbers`, there is no band.
- **Stats Strip:** on periods, the band shows each number's total and says when days are missing.

dev-54.1 adds a Daily Tally term that describes the band and links to both terms. Write this after that epic lands and link back to it. Then regenerate `docs/reference/glossary.md` with `just docs-gen`.

---

\## Memory update

- **Path:** `glossary/day-strip.md, glossary/stats-strip.md`

Add one sentence to each term about the daily numbers band, and the Yesterday line on today's note.

## Lineage

```mermaid
flowchart TD
    n0["dev-64: bob-cli: add the daily numbers band to the Day Strip and Stats Strip glossary terms [open]"]
```
