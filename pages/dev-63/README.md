# Bead: dev-63 — bob-cli: decision record for how daily numbers are stored and added up

[Bead Pages](../README.md) / dev-63

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 12:50:45 EST

## Description

Planned as a follow-up in plan:202612/bob_daily_numbers.md and triaged by the dev-4y.1 land agent. That plan could not ask a review question about bob-cli's memory, so the record was left for a task.

Write one decision record in bob-cli's `decisions` web for the daily numbers that landed in bob-cli 30fb4eb37 and 361b9b817:

- A collected number is stored as a property of the finished day's note, not the next day's, so that a week adds up the right days.
- Period totals are always worked out on read and never stored.
- A number Bob could not confirm stays blank. It is never written as zero.
- Only the host in `stats.collect.host` writes, from `bob nightly` or `bob stats collect`. Each run recounts the last 2 finished days and only fills blanks before that.

Say what was rejected: writing to the next day's note, storing totals in period notes, and writing zero for a failed source. Cite the plan and research:202612/bob_daily_tally/bob_daily_tally__final.md.

dev-54.1 adds percent tallies, which take the mean of their days instead of a sum, and may add its own record about capacity days. Write this one after that epic lands, and word the totals rule so that it covers both.

---

\## Memory update

- **Path:** `decisions/daily-numbers-stay-in-the-finished-day.md`

Add one decision record: numbers go in the finished day's note, totals are worked out on read, an unconfirmed number stays blank, and one host writes.

## Lineage

```mermaid
flowchart TD
    n0["dev-63: bob-cli: decision record for how daily numbers are stored and added up [open]"]
```
