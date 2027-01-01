# Bead: dev-5n — bob-cli: only\_changed\_agent\_notes\_are\_opened\_again fails when its module runs in parallel

[Bead Pages](../README.md) / dev-5n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.land/README.md) · **Size:** large
**Created:** 2027-01-01 03:04:56 EST

## Description

Found by the dev-55.1 land agent while running bob-cli's full check on athena. The epic did not cause it: the test came with 7e1173acd or 3e40f4ec4 (2026-12-30), and no epic commit touches `src/native/task_agent_ids*` or `src/native/vault_cache.rs`.

`only_changed_agent_notes_are_opened_again` loads the agent notes twice and expects the second load to reuse the cache. Sometimes the second load opens all three notes again:

    assertion `left == right` failed: warm
      left: ["agents/2026/k3.md", "agents/2026/k4.md", "agents/2026/k5.md"]
     right: []

The cause is not proven. `vault_cache::is_racy` refuses to reuse an entry whose file changed just before it was read, and this test writes its notes right before loading them without setting an older time. The test also sets no environment guard, so state shared with parallel tests is the other candidate.

---

\## Flake report

- **Test:** `native::task_agent_ids::tests::only_changed_agent_notes_are_opened_again`
- **Repro:** `RUST_TEST_THREADS=16 cargo test -p bob-obsidian --lib native::task_agent_ids`

On bob-cli 24bcadf86 plus two lines of Markdown, athena, 16 test threads. The full check failed 1 of 11,878 library tests, this one (sase tool run 8aad362ba2f0e14cc09e066f01e48063). A second full library run on the same tree passed. Running only `native::task_agent_ids` in parallel failed 43 of 70 runs. With one thread it failed 0 of 30, and alone it failed 0 of 30. GitHub CI passed on 24bcadf86.

## Lineage

```mermaid
flowchart TD
    n0["dev-5n: bob-cli: only_changed_agent_notes_are_opened_again fails when its module runs in parallel [open]"]
```
