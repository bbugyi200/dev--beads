# Bead: dev-49 — sase: swarm lead reports no longer link to their drafts automatically

[Bead Pages](../README.md) / dev-49

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.final](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.final/README.md) · **Size:** small
**Created:** 2026-12-30 08:26:41 EST

## Description

`derive_research_swarm_lineage` links a swarm's lead report to its drafts. It looks only for sibling files ending in `__a` and `__b`, and it takes the lead's own file name as the stem. Swarm drafts now end in `__cdx`, `__cld`, `__grk`, `__gem` or `__mus`, and the lead's file ends in `__final`. So the rule matches nothing, and new lead reports get no automatic `derives-from` links to their drafts.

Root cause: `_SWARM_SUFFIXES = ("__a", "__b")`, plus no handling of a lead named `<name>__final.md` whose drafts are `<name>__<suffix>.md`.

Evidence, from each project's local link index on 2026-12-30:

- sase: 214 derived research-to-research links. All target `__a` or `__b` files, and none has a lead report dated after 2026-09.
- bob-cli: 4, all from 2026-08.
- dev: 0, although 25 `__final.md` reports have drafts beside them.

Suggested fix: recognize the current draft suffixes for both `<name>.md` and `<name>__final.md` leads, never treat `__final` as a draft, and keep `__a` and `__b` working with their link descriptions unchanged. Link operation IDs are built from the description, so rewording it would write the old links again. `sase artifact doctor` coverage for "research-swarm filename lineage" uses the same rule.

Found while researching dev-48. It is separate from that work.

---

\## Bug

- **Location:** `src/sase/artifact_links/derive/_research_lineage.py: _SWARM_SUFFIXES`

In dev, run 'sase artifact link list -o derived -R derives-from -l 0'. It lists no research-to-research links, although 25 __final.md reports have __cdx/__cld/__grk/__gem drafts beside them.

A report's page and link neighborhood no longer show which drafts it consolidated. Nothing fails, so the gap is silent.

## References

- file:explicit:bae41a189e4b3733d1237e21

## Lineage

```mermaid
flowchart TD
    n0["dev-49: sase: swarm lead reports no longer link to their drafts automatically [open]"]
```
