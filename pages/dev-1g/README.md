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

## Notes

[2026-12-21T21:48:25Z · dev-1g--esc_7c7d4920] ROLLOUT PENDING (stays open behind a gate): implementation landed as sase-bob 10f461a and chezmoi 62153193, but athena still runs the old plugin (e9a7716) and the old config, so nothing is live yet. Global installs are human-only, so the deploy is proposed through a custom gate: pause intake, chezmoi update, sase update, check live config, resume. Its follow-up verifies the live state, records the return, and closes this bead.
VERIFIED on candidate code rebased on 3c95e00: ruff, format, mypy strict clean; 1695 fake tests pass at 90% coverage; 72 of 85 real-binary e2e pass. The 13 failures are all the research e2e importing sase.bead.work_research, which sase c36f70375d deleted (noted on dev-z.6.1). area-check body cash job love exits 0 with all stores private and sentinels clean. Candidate merged config has no issues. Candidate preview routes job tasks to the private job project with direct allowed.
FIXED this turn (tests only): the refused-destination mirror proof ran with public output on, two fake tests failed, and the schema test read the globally installed plugin. Added text-only private-scope versus fresh public or unknown beads cases for draft, retry and redo, plus area and child-project intake.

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1g--code][1] | Need bead state before return and close after implementing dispatch plan | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
