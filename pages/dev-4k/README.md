# Bead: dev-4k — sase: a fake Rust binding leaks from test\_bead\_fast\_path and fails three plan gate tests

[Bead Pages](../README.md) / dev-4k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 19:16:04 EST

## Description

Found by the dev-48.1 land agent. The epic did not cause it: the same pair of tests fails on 6496bc11de, the commit before the epic's first one.

`test_fast_path_guards_mutations_but_not_reads` replaces `sase.core.rust.require_rust_binding` with a fake. If `sase.config.local_trust` and `sase.config._local_trust_store` have not been imported yet, they are imported while the fake is in place. Both take the function with a `from ... import` at the top of the module, so they keep the fake after the test ends. Later tests on the same worker then can't read local command trust. Three plan gate tests see `settling` where they expect `pending`.

Fix: stop the fake from reaching modules that are imported during the test. Either patch the lookup that `bead_fast_path` itself uses, or import the two trust modules at the top of `tests/main/test_bead_fast_path.py`. Importing them first makes all four tests pass. Eighteen other lines in `tests/` patch the same name, so check whether they need the same care.

---

\## CI failure

- **Node:** `tests/fakey/test_gate_capacity_plan_e2e.py::test_full_capacity_plan_gate_answers_complete_without_waiting`

It fails every time the two files run in this order on one worker, and passes every time the gate tests run alone. This takes about 10 seconds:

    pytest -p no:xdist tests/main/test_bead_fast_path.py::test_fast_path_guards_mutations_but_not_reads tests/fakey/test_gate_capacity_plan_e2e.py

Result: 3 failed, 1 passed, on 6496bc11de and on 91851c0a76. It also failed the scoped test stage of `sase tool run check` twice in a row. The failing log names the fake: `test_fast_path_guards_mutations_but_not_reads.<locals>.fake_binding() missing 4 required positional arguments`.

## Lineage

```mermaid
flowchart TD
    n0["dev-4k: sase: a fake Rust binding leaks from test_bead_fast_path and fails three plan gate tests [open]"]
```
