# Bead: dev-1c — Add support to bob-sase plugin for auto-rendering links to sidecar repos!

[Bead Pages](../README.md) / dev-1c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `research.dev-1c.final` · **Size:** large
**Created:** 2026-12-21 12:43:36 EST · **Closed:** 2026-12-21 13:24:50 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Add support to bob-sase plugin for auto-rendering links to sidecar repos!
Task: dev.md#^bob-sase-evidence-links · in dev ‹ root
Created: 2026-12-21

Requirements:
1. [ ] Think hard about other ways that we can make agent evidence links more robust and useful in Obsidian.

Notes:
**Notes**
  - Try not to impose too many restrictions on sase agents (e.g. how they submit the evidence), but that's always an option (if you think this is preferred, feel free to overrule this opinion of mine).
  - See the bob-cli and sase projects for context.
  - image-1.png
\```

Research mode delivery (mandatory canonical artifact registration):
- Register the canonical plain-Markdown report `<YYYYMM>/<name>/<name>.md` with `sase artifact create` (never `--move`):
  `sase artifact create -p "<absolute-report-path>" -l "research:<YYYYMM>/<name>/<name>.md"`
- Cite both the printed `file:explicit:<id>` reference and `research:<YYYYMM>/<name>/<name>.md` in `sase bead return` (never `--no-evidence` when a report exists) before closing this bead.
- Missing or non-canonical explicit artifact registration is treated as Failed (`report not registered`), never Review.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Notes

[2026-12-21T17:43:36Z · bryanbugyi34@gmail.com] Attachments mirrored from the Bob task.

[image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/10/10af79b19549cdbb07443208ddb907c40806f51cd2203cb6500093d5742fdf75.png)

[2026-12-21T18:24:50Z · research.dev-1c.final] Consolidated research registered as research:202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md (file:explicit:8455c6daa879d6d50ad383ba). Verdict: build, re-scoped to host-side resolution at harvest with pinned links stored in agent notes.

## Attachments

- 🌐 [image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/10/10af79b19549cdbb07443208ddb907c40806f51cd2203cb6500093d5742fdf75.png) · image/png · 2880×1740 · 303.042 KiB
![image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/10/10af79b19549cdbb07443208ddb907c40806f51cd2203cb6500093d5742fdf75.png)

## Lineage

```mermaid
flowchart TD
    n0["dev-1c: Add support to bob-sase plugin for auto-rendering links to sidecar repos! [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.research.dev-1c.final](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.dev-1c.final/README.md) | [dev-1c](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--research | [`dev--research@5ac5656`](https://github.com/bbugyi200/dev--research/commit/5ac56565eaafd99cfdafca01beb2ef2e5e2d96f6) | docs(research): consolidate agent evidence link resolution study | [dev-1c](README.md) | 2026-12-21 13:25:18 EST |
