# Bead: dev-5i — sase: just fix should also refresh the feature flag schema

[Bead Pages](../README.md) / dev-5i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:42:45 EST

## Description

After an edit to `src/sase/feature_flags/registry.py`, `just fix` leaves the generated part of `src/sase/config/sase.schema.json` stale. The gate then fails until someone runs `just sync-feature-flags-schema` by hand.

The `fix` recipe (Justfile line 649 at 75b0ec03bc) already runs `sync-footprint-catalog` and `sync-completion-spec`, which are the same kind of generated file. It does not run `sync-feature-flags-schema` (line 397). dev-4s.1.7 lost a gate run to this.

**Wanted.** Add `sync-feature-flags-schema` to `fix`, before the docs are generated, and drop the separate step from the feature-flag instructions if they mention it.

---

\## Feature proposal

Run sync-feature-flags-schema as part of the fix recipe.

The epic is about bead followers and only ran into this; fixing it changes a tool every sase agent uses.

## Lineage

```mermaid
flowchart TD
    n0["dev-5i: sase: just fix should also refresh the feature flag schema [open]"]
```
