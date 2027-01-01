# Bead: dev-5q — sase-bob: a delivered epic's card never reaches Review when its land agent's run ended without done.json

[Bead Pages](../README.md) / dev-5q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-5p](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-5p/README.md) · **Size:** large
**Created:** 2027-01-01 08:20:52 EST

## Description

Found while planning dev-5p. It is not the same bug as dev-46: nothing was retried here.

`bob-cli-19o` was delivered. Its land agent recorded a `done` return, and the bead and its
epic closed `done` on 2026-12-29. The Agent Card on apollo still says
`Failed · phase failed`, with `Epic · 1/3`, three days later.

The late correction (7 days) should have moved it to Review. It only does that when the
land agent's host verdict is `settled`. This one reads verdict `unknown`, outcome
`abandoned`, because the run has no `done.json`. Its other files show that it got far:
`commit_result.json`, `final_submission.json` and `finalizer_result.json` are all there.

A card that never failed would be stuck as well: it would say Queued for good.

Open questions for the worker:

- Why did the run end without `done.json` after its finalizers ran?
- Should harvest accept a finished bead with a return from that very run as proof, when the
  host calls the run `abandoned`?

---

\## Bug

- **Location:** `sase-bob src/bob_sase/harvest.py (_map_plan, closed-epic branch; _write_plan_note)`

On apollo, SaseHostCompletion().lookup("bob-cli-19o.1.land") returns verdict unknown, outcome abandoned. In the tests/test_harvest.py harness, close an epic and its sponsor as done with a return from <epic>.land, seed that land agent as unknown with outcome abandoned, and harvest: the card never reaches review.

Bryan sees Failed, or Queued for good, on work that was delivered and returned.

## Lineage

```mermaid
flowchart TD
    n0["dev-5q: sase-bob: a delivered epic's card never reaches Review when its land agent's run ended without done.json [open]"]
```
