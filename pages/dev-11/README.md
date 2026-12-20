# Bead: dev-11 — sase-core: query\_cache identical\_revalidate\_is\_cheaper\_than\_cold\_decode flakes under parallel load

[Bead Pages](../README.md) / dev-11

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.land/README.md) · **Size:** small
**Created:** 2026-12-19 21:45:30 EST

## Description

Proposed by dev-z.1.1.2 (#1) during the dev-z.1.1 epic. Not caused by the epic.

- `sase tool run check` in sase-core (run 25df30fe91ebfe7f03dfcebf3293d257)
  failed only
  `agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode`
  at `crates/sase_core/src/agent_scan/index/tests/query_cache.rs:238`
  (143.62 ms cold vs 180.34 ms warm).
- It passed twice unchanged in isolation, including on the same binary
  (60.22 ms cold vs 8.21 ms warm).
- A clean `git archive` of sase-core b8e25f7b reproduced the same assertion
  under `just test -p sase_core --lib agent_scan::` (415 passed, 1 failed;
  229.10 ms cold vs 235.70 ms warm despite 40 vs 0 decodes).

So it fails under parallel load and passes serially. The assertion compares
wall-clock times, so contention can invert cold vs warm even though the decode
counts (40 vs 0) prove the cache works. A likely fix is to assert on the decode
counts, or use a load-tolerant comparison.

---

\## Flake report

- **Test:** `crates/sase_core/src/agent_scan/index/tests/query_cache.rs::identical_revalidate_is_cheaper_than_cold_decode`
- **Repro:** `just test -p sase_core --lib agent_scan::`

Proposed by dev-z.1.1.2 (#1) during the dev-z.1.1 epic. Not caused by the epic.

- `sase tool run check` in sase-core (run 25df30fe91ebfe7f03dfcebf3293d257)
  failed only
  `agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode`
  at `crates/sase_core/src/agent_scan/index/tests/query_cache.rs:238`
  (143.62 ms cold vs 180.34 ms warm).
- It passed twice unchanged in isolation, including on the same binary
  (60.22 ms cold vs 8.21 ms warm).
- A clean `git archive` of sase-core b8e25f7b reproduced the same assertion
  under `just test -p sase_core --lib agent_scan::` (415 passed, 1 failed;
  229.10 ms cold vs 235.70 ms warm despite 40 vs 0 decodes).

So it fails under parallel load and passes serially. The assertion compares
wall-clock times, so contention can invert cold vs warm even though the decode
counts (40 vs 0) prove the cache works. A likely fix is to assert on the decode
counts, or use a load-tolerant comparison.

## Lineage

```mermaid
flowchart TD
    n0["dev-11: sase-core: query_cache identical_revalidate_is_cheaper_than_cold_decode flakes under parallel load [open]"]
```
