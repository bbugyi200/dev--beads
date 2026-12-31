# Bead: dev-4v — bob-mac-capture: a late template list overwrites a newer answer on the Control-T shelf

[Bead Pages](../README.md) / dev-4v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4p--3](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4p.md) · **Size:** small
**Created:** 2026-12-30 23:44:48 EST

## Description

In `gh:bobs-org/bob-mac-capture`, a list of named templates that was requested earlier
can overwrite a newer answer about one template on the Control-T shelf. The row then
shows an old "not added yet" mark until the next refresh. It also fails macOS CI now and
then, and each failure costs a rerun of about 40 minutes.

**Cause, read from the code and not reproduced by forcing the order:**

1. Opening the shelf calls `TaskTemplateStore.refresh()`, which asks Bob for the list.
2. Using a template asks Bob about that one, and `TaskTemplateStore.update(_:)` puts the
   answer in its row.
3. If the list reply comes last, `finish` calls `show(response.templates)`, which
   replaces every row, including the newer one. `generation` changes only with the
   process client, so it does not catch this.

`CaptureNamedTemplateShelfTests.testTheSameKeysOpenTheLastTaskWhenEveryTaskExists` then
fails at line 100, "the row takes over the answer". The fake list says the week review
task is `missing`, and the newer answer says it is `open`.

**Possible fix:** when `update(_:)` runs during a refresh, keep that row when the older
list arrives, and ask for the list once more. Add a test that holds the list reply until
after the answer.

---

\## Bug

- **Location:** `Sources/BobMacCapture/TaskTemplateStore.swift`

Failed in `ci.yml` runs 52888770375 and 52887786306 (master 02962796, attempt 2), same
assertion both times. It passed on the same tree in attempt 1 of 52887786306, and in
master runs 52887964619 (attempt 2) and 52897569607. It needs AppKit, so it runs only in
macOS CI.


A shelf row can say a template's task is not added yet when it is. The same race fails the macOS CI job at random.

## Lineage

```mermaid
flowchart TD
    n0["dev-4v: bob-mac-capture: a late template list overwrites a newer answer on the Control-T shelf [open]"]
```
