# Bead: dev-1g — Remove any and all restrictions around which area/project notes an Obsidian task can be defined in to ensure that sase-bob picks it up!

[Bead Pages](../README.md) / dev-1g

**Status:** ◐ in_progress · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `dev-1g` · **Size:** large
**Created:** 2026-12-21 14:35:17 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Remove any and all restrictions around which area/project notes an Obsidian task can be defined in to ensure that sase-bob picks it up!
Task: sase_bob.md#^remove-area-prj-allowlists · in sase_bob ‹ dev ‹ root
Created: 2026-12-21

Notes:
- I should be able to define a task with `#agent` in any area/project note file to trigger the appropriate agent launches on my athena machine.
\```

Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Lineage

```mermaid
flowchart TD
    n0["dev-1g: Remove any and all restrictions around which area/project notes an Obsidian task can be defined in to ensure that sase-bob picks it up! [in_progress]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1g](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md) | [dev-1g](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@6215319`](https://github.com/bbugyi200/dotfiles/commit/621531934dcbabf0b3ed09b428f0c31abf8a39e7) | feat(sase-bob): update athena dispatch and privacy settings | [dev-1g](README.md) | 2026-12-21 15:44:55 EST |
