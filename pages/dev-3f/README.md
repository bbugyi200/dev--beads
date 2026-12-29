# Bead: dev-3f — sase: apollo's uv cache holds sase-core-rs 0.47.4 copies without the compiled module

[Bead Pages](../README.md) / dev-3f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:14:07 EST

## Description

Proposed by dev-2z.1.5 (PROPOSED FOLLOW-UP #1). The dev-2z.1 land agent reproduced it on apollo on 2026-12-29.

uv's cache on apollo holds unpacked copies of the published sase-core-rs 0.47.4 wheel without `sase_core_rs.abi3.so`. Every new environment that takes the wheel from the cache is broken. At least 6 of the first 10 unpacked copies under `archive-v0` lack the file, so it is not one bad download.

`uv pip install --no-cache --reinstall sase-core-rs==0.47.4` fixes one environment, so the published wheel is fine. `uv cache clean sase-core-rs` should clear the bad copies. The cause is unknown. Find out what removes the file, for example a cleanup job that matches large or old build output, or the copies will break again.

---

\## Bug

- **Location:** `~/.cache/uv/archive-v0 on apollo (sase-core-rs 0.47.4)`

On apollo, install sase-core-rs==0.47.4 into a new environment from the cache, then run python -c 'import sase_core_rs'.

Checks in new environments on apollo fail until the package is reinstalled without the cache.

## Lineage

```mermaid
flowchart TD
    n0["dev-3f: sase: apollo's uv cache holds sase-core-rs 0.47.4 copies without the compiled module [open]"]
```
