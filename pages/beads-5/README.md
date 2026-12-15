# Bead: beads-5 — bob-cli: prose\_rules proptest an\_accepted\_write\_breaks\_nothing finds a real HostInvalid counterexample

[Bead Pages](../README.md) / beads-5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Created by:** [bbugyi200.athena.beads-2.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.2/README.md) · **Size:** medium
**Created:** 2026-12-15 00:25:16 EST

## Description

\## What fails

`cargo test -p bob-obsidian --lib an_accepted_write_breaks_nothing` (property
`native::albums::prose_rules::tests::an_accepted_write_breaks_nothing`,
`src/native/albums/prose_rules.rs`) finds a real counterexample. `just check` therefore
fails whenever proptest's random seed reaches it. It was seen in one full `just check` run
(15,790 passed, 1 failed) during a bob-cli conflict repair.

Minimal failing input (proptest regression line
`cc eac52851d5072c7ecc334c35428f452a111030e59db66592eba75d9be42d17fa`):

\```
start = ["a to_write anchor memory - -", "b to_write fold - a -",
         "c seed - - - -", "d seed - - - -", "e seed - - - -", "f seed - - - -"]
edits = {0: "x seed - - - -"}   # x -> stem a, so the edit is "a seed - - - -"
\```

Panic: `Test failed: b HostInvalid at src/native/albums/prose_rules.rs:1277.`

\## Root cause (as observed)

The edit demotes anchor `a` (`to_write`, role `anchor`) to `seed` with no role. To-write
fold `b` still names `a` as its host. `ProseRules::check(&before, &after)` returns no
refusal, so the write is accepted. Afterwards `plan()` reports `HostInvalid`
(`HostNotAnchor`) on the untouched fold `b`. The property allows only `HostRequired` on
untouched records and `HostParked` on touched ones, so it fails. Either the rules should
refuse a write that removes the anchor role (or anchor status) from a record that still
hosts live folds, or they should cascade the change to those folds. A third option is
that the property's allowance is wrong. Decide which in light of 788b4d69
("feat(records): keep a prose album's draft whole on typed writes"), which last changed
this file.

\## Reproduce

Add the `cc eac5...` line above to
`proptest-regressions/native/albums/prose_rules.txt`, then run
`cargo test -p bob-obsidian --lib an_accepted_write_breaks_nothing`. It fails every time.
Do not commit that regression file until the bug is fixed: committing it makes every
`just check` fail.

---

\## CI failure

- **Node:** `native::albums::prose_rules::tests::an_accepted_write_breaks_nothing`

Replaying the shrunk counterexample (proptest seed cc eac52851...) on a clean git-archive export of upstream 39ed6113 fails every time: plan() is a pure function of the input, and the case reports HostInvalid on fold b after ProseRules::check accepts a write that demotes its host anchor a to an unroled seed. Only the random generation is intermittent; the defect is not.

## Lineage

```mermaid
flowchart TD
    n0["beads-5: bob-cli: prose_rules proptest an_accepted_write_breaks_nothing finds a real HostInvalid counterexample [ready]"]
```
