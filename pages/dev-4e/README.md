# Bead: dev-4e — chezmoi: macrec\_ship keystroke subtitles can run early when closing raw.mov takes time

[Bead Pages](../README.md) / dev-4e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4c--code](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4c.md) · **Size:** medium
**Created:** 2026-12-30 14:20:44 EST

## Description

\## Bug

- **Location:** `chezmoi: home/bin/executable_macrec_ship (keys_track_stage) and home/bin/executable_macrec (cmd_wrapper)`

In home/bin/executable_macrec (cmd_wrapper), ended_at is stamped with now_s after wait "$REC_PID" returns, which includes the time screencapture spends flushing and closing raw.mov after SIGINT. In home/bin/executable_macrec_ship (keys_track_stage), subtitle cue offsets are computed as offset = ended_at - duration_s, assuming the last video frame aligns with ended_at. Measurements in plan:202612/macrec_slow_start_uploads.md show shutdown takes ~0.15 s typically and reached 1.5 s for clip 20261230_120543.

Keystroke cues in the muxed Keystrokes subtitle track run early by the file-close duration (about 0.15 s normally and up to 1.5 s on slow stops), drifting ahead of the on-screen keycast overlay.

## References

- [plan:202612/macrec\_slow\_start\_uploads.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/macrec_slow_start_uploads.md)

## Lineage

```mermaid
flowchart TD
    n0["dev-4e: chezmoi: macrec_ship keystroke subtitles can run early when closing raw.mov takes time [open]"]
```
