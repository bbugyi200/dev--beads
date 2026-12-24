# Bead: dev-1y — sase: /sase\_artifact skill uses the removed -n flag and says create moves the file

[Bead Pages](../README.md) / dev-1y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1u--2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1u.md) · **Size:** small
**Created:** 2026-12-23 20:00:31 EST

## Description

\## Memory update

- **Path:** `skills/sase_artifact/SKILL.md`

The `/sase_artifact` skill tells agents to run `sase artifact create -p <path> -n "<label>"`.
SASE 0.19.0 rejects that: `error: unrecognized arguments: -n ...`. The option is
`-l/--label`.

The skill also says the command moves the file. It now copies by default, and `-m/--move`
removes the source. The options `-b/--bead` and `-m/--move` are missing from the list.

Update the skill's source template and republish it.

## Lineage

```mermaid
flowchart TD
    n0["dev-1y: sase: /sase_artifact skill uses the removed -n flag and says create moves the file [open]"]
```
