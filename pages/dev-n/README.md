# Bead: dev-n — sase: render\_browsing\_payload output changes across SASE versions and install paths, churning about 9 dev--agents pages per re-render

[Bead Pages](../README.md) / dev-n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:02:49 EST

## Description

\## Bug

- **Location:** `sase agents-sidecar rendering: render_browsing_payload / render_agent_page`

Source: dev-1.2 note #6, handed off as tailnet-34.4 PROPOSED FOLLOW-UP note #5.

Every re-render of dev--agents browsing pages with `render_browsing_payload` (the agents-sidecar hood/page renderer, reached through `hooks.publish_hood` and `render_agent_page`) changes about 9 pages whose content did not otherwise change. The trigger is a different SASE version or install path between renders.

To reproduce, render the same hood under two installed SASE versions, or from two install paths, and diff the pages. Identify which rendered fields embed version- or path-specific bytes.


Unchanged agent pages get rewritten and pushed to the now-public dev--agents on every re-render after an upgrade or from another host. That adds history noise and makes purge and rename audits, which diff the sidecar, harder to read.

## Lineage

```mermaid
flowchart TD
    n0["dev-n: sase: render_browsing_payload output changes across SASE versions and install paths, churning about 9 dev--agents pages per re-render [open]"]
```
