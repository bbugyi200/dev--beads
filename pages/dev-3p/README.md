# Bead: dev-3p — bob agents list/show: name the machine that dispatched a run

[Bead Pages](../README.md) / dev-3p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:38:32 EST

## Description

Proposed by dev-35.1.5 (note 3).

sase-bob has to know which machine dispatched a run, for example to settle a logged run that its ledger does not have. No bob view of an agent note names it, so `BobClient.owns_note` sends an `agents update` without any facts and reads the refusal code.

`bob agents requests` already reports `owner` for logged runs. Give `bob agents list` and `show` the same value, and let `owns_note` read it when bob has it.

---

\## Feature proposal

Add the owner of a dispatched run to the JSON of bob agents list and show, with the same meaning as owner in logged_runs, and use it in sase-bob BobClient.owns_note when present.

dev-35.1 works correctly with the update that changes nothing. This only makes the contract simpler, in two repositories.

## Lineage

```mermaid
flowchart TD
    n0["dev-3p: bob agents list/show: name the machine that dispatched a run [open]"]
```
