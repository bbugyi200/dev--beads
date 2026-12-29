# Bead: dev-3u — chezmoi: doctl\_login\_test.sh waits for ever when it runs in a terminal

[Bead Pages](../README.md) / dev-3u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 09:39:32 EST

## Description

Proposed by dev-35.1.11 (note 3) and reproduced by the dev-35.1 land agent. Not caused by that epic.

`run_doctl_login` in `tests/bash/doctl_login_test.sh` runs the script with the caller's stdin when `USE_INPUT=0`. The cases "without terminal" rely on that stdin not being a terminal. From a real terminal, `doctl_login` sees `-t 0`, prompts, and waits for ever.

Fix: redirect `</dev/null` in the `USE_INPUT=0` branch.

---

\## Bug

- **Location:** `tests/bash/doctl_login_test.sh, run_doctl_login`

bashunit tests/bash/doctl_login_test.sh </dev/null passes in 4 seconds. The same command under a pseudo-terminal with a silent stdin (script -qec) was still waiting after 25 seconds.

just test-bash and just check never end in a terminal.

## Lineage

```mermaid
flowchart TD
    n0["dev-3u: chezmoi: doctl_login_test.sh waits for ever when it runs in a terminal [open]"]
```
