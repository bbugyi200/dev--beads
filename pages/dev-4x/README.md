# Bead: dev-4x — Retire bead\_contributions

[Bead Pages](../README.md) / dev-4x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `bead_contributions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.7](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md) · **Size:** small
**Created:** 2026-12-31 10:40:54 EST

## Flag

- **Key:** `bead_contributions`
- **Remove by date:** `2027-03-31`
- **Remove by release:** `v0.22.0`
- **Due states:** `live`, `soon`, `due`

## Description

SASE saves what each bead follower did on the bead when the follower ends.

---

\## Feature flag `bead_contributions` · beta

- **On:** When a follower of a bead ends, SASE saves its contribution (outcome, sentence, commits, diffs and reports) on the bead as a contribution_recorded event.
- **Off:** SASE writes no contribution event. sase bead show still lists what the local run records hold, including the sentence from sase bead contribute.

**Remove when:** Every machine that shares these bead stores has an installed sase that reads contribution_recorded events. An older core refuses a store with an event it does not know.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["dev-4x: Retire bead_contributions [open]"]
```
