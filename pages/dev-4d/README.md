# Bead: dev-4d — chezmoi: macrec recording frame can appear before screencapture begins capturing

[Bead Pages](../README.md) / dev-4d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4c--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4c.md) · **Size:** large
**Created:** 2026-12-30 14:20:39 EST

## Description

\## Bug

- **Location:** `chezmoi: home/bin/executable_macrec (wait_until_ready, cmd_start)`

In home/bin/executable_macrec, wait_until_ready only checks that the screencapture PID stays alive for READY_GRACE_SECONDS (1 s) before cmd_start returns success and Hammerspoon shows the recording frame. In hypnos macrec.log measurements documented in plan:202612/macrec_slow_start_uploads.md, estimated screencapture start delay averaged 0.9 s and reached 2.7 s (e.g. the Nov 21 clip), meaning the recording frame could appear about 1.6 s before capture actually began.

Users begin demonstrating actions as soon as the recording frame appears, losing opening actions whenever screencapture startup exceeds the 1 s readiness grace.

## References

- [plan:202612/macrec\_slow\_start\_uploads.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/macrec_slow_start_uploads.md)

## Lineage

```mermaid
flowchart TD
    n0["dev-4d: chezmoi: macrec recording frame can appear before screencapture begins capturing [open]"]
```
