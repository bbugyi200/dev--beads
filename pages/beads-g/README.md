# Bead: beads-g — Agent links still leak into Pomodoro agenda text, successor/offer copies (bob-cli) and task-status-cycler's clock label (bob-plugins)

[Bead Pages](../README.md) / beads-g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** medium
**Created:** 2026-12-15 10:33:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Epic whose agent-link contract these leaks violate; its landing fixes (A2/B) covered the other title and copy surfaces |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Found while landing epic beads-2 (plan:202612/beads2_landing_fixes.md, A2 and B). The epic plan requires that "titles, walk cards, and similar-task matching never read `🤖 <name>`". The landing fixes stripped agent links (`[[<agents.folder>/…|🤖 name]]`) from the surfaces that plan listed. bob-cli got the new `note_tasks::clean_title`. bob-plugins got the `014a-agent-links-twin.js` `stripAgentLinks` in block-id-prompt, bob-navigation-hotkeys, and bob-ledger-tools. Some surfaces outside that list still carry the link:

1. **bob-cli Pomodoro agenda text.** In `src/native/capture_pomodoros_agenda.rs` (~l.1921), the task branch builds `text` from `note_tasks::clean_description(...)`. Only the `filter_cleared` path runs `close_task_text`, which now strips. A bound task in the non-filter-cleared branch shows `[[agents/…|🤖 name]]` in its agenda row.
2. **bob-cli successor and offer copies (needs an audit).**
   - `task_complete/relation_successors/copy.rs:88` and `task_complete/successors.rs` (~l.2845, ~l.3411) build successor text from `clean_description`. A successor copied from a bound task would carry the agent link onto a new task line, so the new task would look bound to the old agent.
   - `capture/note_pull.rs`, `capture/project_note.rs`, `capture/offer_verdicts.rs`, and `task_complete/offer_close.rs` also use `clean_description`.
   - One project-note offer fallback rebuilds a task's own line from offer text (`- [ ] #task {offer.text} ^{id}`). That path must keep the link. Audit each caller: strip with `clean_title` only where text becomes a title or a copy onto a different task, and never where it is written back to the bound task's own line.
3. **bob-plugins task-status-cycler `pomodoroClockTaskLabel`** (`plugins/task-status-cycler/src/062-pomodoro-clock.js:277`). This is a second copy of the ledger-tools helper and was not in the landing list. Its token filter leaves the alias tail of the link, for example `x]]`, in the close-time clock notice. Fix: add the `014a-agent-links-twin.js` twin to task-status-cycler (keep it byte-identical; `scripts/test-agent-links-strip.cjs` checks twin parity), call `stripAgentLinks` at the top, and rebuild.

Tests should mirror the landing fixes: a bound line and an unbound line, the bound task line keeping its link, and successor digests and identities unchanged by binding.

---

\## Bug

- **Location:** `bob-cli src/native/capture_pomodoros_agenda.rs, task_complete/{successors.rs,relation_successors/copy.rs}, capture/{note_pull,project_note,offer_verdicts}.rs; bob-plugins plugins/task-status-cycler/src/062-pomodoro-clock.js pomodoroClockTaskLabel`

Bind an agent to a task with bob agents bind in a BOB_DIR fixture vault (the line gains [[agents/<YYYY>/<stem>|🤖 name]]). Then (a) render the Pomodoro agenda without filter clearing: the row text contains the link; (b) complete the task so it spawns a successor copy: the copied text carries the link; (c) in task-status-cycler, feed the bound line to pomodoroClockTaskLabel: the label keeps the alias tail (e.g. 'x]]').

Agent identity leaks into titles and copies: agenda rows and clock notices show the robot link, and a successor copy can make a brand-new task look bound to the previous agent. This breaks the beads-2 contract that only the bound task line carries its agent link.

## Lineage

```mermaid
flowchart TD
    n0["beads-g: Agent links still leak into Pomodoro agenda text, successor/offer copies (bob-cli) and task-status-cycler's clock label (bob-plugins) [ready]"]
```
