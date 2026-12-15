# Bead: beads-9 — bob-mac-capture: recognize the agent\_request span kind and the agent Go To Notes kind

[Bead Pages](../README.md) / beads-9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** small
**Created:** 2026-12-15 09:17:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Consolidates PROPOSED FOLLOW-UPs from beads-2.2 (#2) and beads-2.4 (#2), triaged by the
beads-2 land agent.

bob-mac-capture accepts the beads-2 bob-cli changes unchanged: `CaptureGrammarGate` is
`grammar >= 15`, and span kinds and note kinds decode as strings. It does not yet
recognize the two new kinds:

1. **The `agent_request` span kind (grammar 49, `%a`).** The `CompletionRowContent`
   span-kind switch and `CapturePanelModel.completionSpanKinds` list `off_clock` but not
   `agent_request`. So a typed `%a` renders untinted and does not re-ask
   capture-complete for its Stage-2 row. The Bob-authored `%` menu row itself works.
2. **The Go To Notes kind `agent`.** `NoteGotoPickerPresentation` decodes unknown kinds
   to the generic note fallback, so agent notes show as plain notes. That is safe but
   indistinct. Give them their own SF Symbol and label.

---

\## Feature proposal

Tint and continue %a agent_request spans, and give agent notes their own Go To Notes symbol and label.

beads-2 scoped Mac Capture as a thin client needing no change; these are polish in a separate repo, not part of the epic's deliverables.

## Lineage

```mermaid
flowchart TD
    n0["beads-9: bob-mac-capture: recognize the agent_request span kind and the agent Go To Notes kind [ready]"]
```
