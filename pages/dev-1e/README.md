# Bead: dev-1e — Add syntax highlighting and auto-completion for \`%sase\` capture directive!

[Bead Pages](../README.md) / dev-1e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `dev-1e` · **Size:** large
**Created:** 2026-12-21 12:52:52 EST · **Closed:** 2026-12-22 10:44:50 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Add syntax highlighting and auto-completion for `%sase` capture directive!
Task: dev.md#^sase-capture-dir · in dev ‹ root
Created: 2026-12-21

Notes:
- Namely, when `%sa` is typed (at a valid location), it should be expanded to `%sase: `.
- image-1.png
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

[2026-12-21T17:52:52Z · bryanbugyi34@gmail.com] Attachments mirrored from the Bob task.

[image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/56/5619f5594a00dca6b81a234f2faac59c2c429cded231fb464372ccbdeeabdfa8.png)

## Attachments

- 🌐 [image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/56/5619f5594a00dca6b81a234f2faac59c2c429cded231fb464372ccbdeeabdfa8.png) · image/png · 2880×1740 · 529.736 KiB
![image-1.png](https://raw.githubusercontent.com/bbugyi200/dev--attachments/main/files/objects/sha256/56/5619f5594a00dca6b81a234f2faac59c2c429cded231fb464372ccbdeeabdfa8.png)

## Lineage

```mermaid
flowchart TD
    n0["dev-1e: Add syntax highlighting and auto-completion for `%sase` capture directive! [closed]"]
    n1["dev-1e.1: Highlight and complete the SASE recipe directive in Bob Mac Capture [closed]"]
    n2["dev-1e.1.1: Author SASE marker spans and the safe edit in bob-cli [closed]"]
    n3["dev-1e.1.2: Apply the edit in the Mac capture panel [closed]"]
    n4["dev-1e.1.3: Repair SASE shortcut eligibility and Mac editing across machine configurations [closed]"]
    n5["dev-1e.1.3.1: Make Bob prove the actual caret and target before expanding [closed]"]
    n6["dev-1e.1.3.2: Apply both separator edits and preserve full spelling anywhere in a draft [closed]"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n1 --> n4
    n4 --> n5
    n4 --> n6
    n2 -.-> n3
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.md) | [dev-1e](README.md) | 0 |
| [bbugyi200.athena.dev-1e.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.1.md) | [dev-1e.1.1](dev-1e.1.1.md) | 0 |
| [bbugyi200.athena.dev-1e.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.2.md) | [dev-1e.1.2](dev-1e.1.2.md) | 0 |
| [bbugyi200.athena.dev-1e.1.3.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md) | [dev-1e.1.3.1](dev-1e.1.3.1.md) | 0 |
| [bbugyi200.athena.dev-1e.1.3.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.2.md) | [dev-1e.1.3.2](dev-1e.1.3.2.md) | 0 |
| [bbugyi200.athena.dev-1e.1.3.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.land.md) | [dev-1e.1.3](dev-1e.1.3.md) | 1 |
| [bbugyi200.athena.dev-1e.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.land.md) | [dev-1e.1](dev-1e.1.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@ef4815a`](https://github.com/bbugyi200/dev--plans/commit/ef4815afca23ac9e41d6e4ba9b94115379431682) | docs(plans): mark the SASE capture directive and shortcut repair plans done | [dev-1e.1.3](dev-1e.1.3.md) | 2026-12-22 13:28:51 EST |
