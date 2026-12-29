# Bead: dev-3h — bob-cli: library tests time out on a vault lock when they run in parallel

[Bead Pages](../README.md) / dev-3h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:14:20 EST

## Description

Found by the dev-2z.1 land agent while running bob-cli's checks on apollo.

With 16 test threads on a busy machine, a full `cargo test --lib` run often fails one test, and not always the same one. The captured failure waited for a vault lock although each test has its own vault:

    bob: waiting for another vault maintenance run; owner pid=821517 host=apollo command=bob vault-sync held for 322 ms (Unknown)
    bob: timed out waiting for vault lock after 3029 ms (21 probes)

The capture then skipped a best-effort label hide, and the assertion found none.

Likely cause, not proven: `src/native/ob.rs` takes the lock with `flock`. A child that another test thread starts in that moment inherits the open lock file and holds the lock until it closes it. If so, retry longer in tests, or stop children from inheriting the file.

---

\## Flake report

- **Test:** `native::capture::tests::project_relations::one_off_labels_hide_after_the_commit`
- **Repro:** `cargo test --lib -- --test-threads=16`

On c3655a3f2 plus an unrelated JSON field, on apollo: the first check run failed in the library tests (name lost in a cut log). A repeat failed 1 of 11,665 tests, the node above; it then passed 3 of 3 alone. Two runs without the new test: one failed on native::prose::convert::inline::tests::inline_write_recovers_after_an_injected_crash, one passed. A check with RUST_TEST_THREADS=8 passed. GitHub CI is green on c3655a3f2.

## Lineage

```mermaid
flowchart TD
    n0["dev-3h: bob-cli: library tests time out on a vault lock when they run in parallel [open]"]
```
