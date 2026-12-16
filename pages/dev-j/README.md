# Bead: dev-j — sase: two dev plans never got their AGENTS header sections (plan links refresh reports drift)

[Bead Pages](../README.md) / dev-j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** xsmall
**Created:** 2026-12-15 23:01:45 EST

## Description

\## Bug

- **Location:** `dev--plans 202612/make_dev_repos_public.md and 202612/bob_sase_agent_identity.md headers`

From the dev primary checkout, `sase plan links refresh -P plan:202612/make_dev_repos_public.md` and `sase plan links refresh -P plan:202612/bob_sase_agent_identity.md` each report `1 of 1 plans would change`: 2 agents and 11 agents respectively, 0 commits. Their AGENTS header sections were never written.

The tailnet-34 land agent rechecked this on 2026-12-15 at about 23:00 EST. tailnet-34.2 saw the same result against the pre-rename plans head e58c0a07f2b8, so the lineage rename did not cause it.

Fix: run `sase plan links refresh --write` for both plans (it commits to dev--plans). Then confirm the dry run reports 0 plans would change.


Readers of the now-public dev--plans pages do not see which agents worked each plan, and every plan links refresh dry run in dev reports drift.

## Lineage

```mermaid
flowchart TD
    n0["dev-j: sase: two dev plans never got their AGENTS header sections (plan links refresh reports drift) [open]"]
```
