# Bead: dev-4l — sase: skill init leaves skills unformatted when TMPDIR is under an ignored directory

[Bead Pages](../README.md) / dev-4l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 19:16:11 EST

## Description

Proposed by dev-48.1.5 (PROPOSED FOLLOW-UP #1) and diagnosed by the dev-48.1 land agent. The epic did not cause it.

`format_unique_skill_outputs_batch` writes the skills to a temporary directory and runs `prettier --write` on them from the current directory. Prettier also obeys the current directory's `.gitignore`. sase's `.gitignore` lists `.cache/`, and agents get a `TMPDIR` under `~/.cache/sase/tmp/`. Prettier therefore skips every file, prints nothing and exits 0, and the unformatted text is used as if it had been formatted.

Fix: run prettier with the temporary directory as its working directory, or pass an empty `--ignore-path`. With `--ignore-path=/dev/null` the same file is formatted; with `--ignore-path=.gitignore` it is skipped. Add a test that uses a temporary directory which the current `.gitignore` matches.

---

\## Bug

- **Location:** `src/sase/main/_init_skills_rendering.py format_unique_skill_outputs_batch`

In a sase checkout, with prettier on PATH and `TMPDIR` set to a directory under `~/.cache/`:

    pytest -p no:xdist tests/main/test_init_skills_formatting.py

`test_handler_output_passes_prettier_check` fails (1 failed, 6 passed). With `TMPDIR=/tmp` all 7 pass.


An agent that runs skill init from a sase checkout can deploy unwrapped skill files to every provider, and one test fails in agent shells.

## Lineage

```mermaid
flowchart TD
    n0["dev-4l: sase: skill init leaves skills unformatted when TMPDIR is under an ignored directory [open]"]
```
