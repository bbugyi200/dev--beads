# Bead: dev-1k — bob-cli: decision record that evidence links are host-resolved

[Bead Pages](../README.md) / dev-1k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1f.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.land/README.md) · **Size:** small
**Created:** 2026-12-21 17:18:16 EST

## Description

Proposed by dev-1f.2 (PROPOSED FOLLOW-UP #1), triaged by the dev-1f land agent. The
epic plan `plan:202612/agent_evidence_links.md` put memory edits out of scope, so no
phase wrote this record.

Root cause: bob-cli 2b948187 shipped renderer-owned evidence links, and no record in
bob-cli's `decisions` web states the rule behind them. A later change could let agent
text or a plugin choose a link target without contradicting any recorded decision.

Write one bob-cli decision record, `evidence-links-are-host-resolved`. Use
`/sase_memory_write`, which needs Bryan's permission. Cite:

- bob-cli 2b948187 and `docs/agents.md`
- sase 0e140835f4 (`sase artifact resolve`)
- sase-bob 3c95e00 and 8acf93c
- `research:202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md`

This is separate from dev-7, which records the agent identity loop.

---

\## Memory update

- **Path:** `decisions/evidence-links-are-host-resolved.md (bob-cli project, new record)`

Add a decision record: evidence links in agent notes are resolved and verified by the dispatch host, and agents never choose link targets. bob stores only policy-checked https URLs on allowlisted hosts as a renderer-owned suffix; agent text stays inert.

## Lineage

```mermaid
flowchart TD
    n0["dev-1k: bob-cli: decision record that evidence links are host-resolved [open]"]
```
