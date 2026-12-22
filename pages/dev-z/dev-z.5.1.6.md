# Bead: dev-z.5.1.6 — Expand sase-scope Snipstop snippets inside sase payloads

[Bead Pages](../README.md) / [dev-z.5.1](dev-z.5.1.md) / dev-z.5.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) · **Assignee:** `dev-z.5.1.6` · **Size:** medium
**Created:** 2026-12-20 14:36:02 EST · **Closed:** 2026-12-21 03:37:00 EST
**Plan:** [202612/mac\_capture\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/mac_capture_sase_blocks.md)

## Description

snippets-sase: Load a cached snipstop export --scope sase snapshot, lift the code and span vetoes only inside sase payload spans, expand single-line entries on %sase: tails and multiline entries inside fences with structural re-indent, bind #{project} through sase lsp or keep it quarantined, and yield Tab to an open sase menu.

## Notes

[2026-12-21T02:05:27Z · dev-z.5.1.6] PROPOSED FOLLOW-UP: Record installed-build snippet signposts — after Bryan installs this build, run Scripts/capture-perf-report --last 1h --format json snippet-tab snippet-paint and save the Mac measurements; the scratch build is not installed.

[2026-12-21T02:05:30Z · dev-z.5.1.6] PROPOSED FOLLOW-UP: Bring the pre-existing docs budgets within the gate — just docs-check remains at 6043/6000 for capture-panel (same 6181-word source as HEAD) and 10737/8000 for untouched docs/develop/plugins/plugin-apis.md.

[2026-12-21T08:37:00Z · dev-z.5.1.6--a] Verified all requested checks pass: just portable-check; scratch Mac ./Scripts/bundle.sh --identity - followed by just typecheck-tests; Scripts/macos-ci-check (exact SHA 576c8cd2601b368a3d10ce4acc325e4fa0abac9b, macOS 26 SwiftPM required checks passed). Confirmed both existing PROPOSED FOLLOW-UP notes remain unchanged.

## Dependencies

- **Depends on:** [dev-z.5.1.4](dev-z.5.1.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.5.1.7](dev-z.5.1.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.5.1.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.6.md) | [dev-z.5.1.6](dev-z.5.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.5.1.6--2][1] | Review the phase status and preserve all existing follow-up notes while repairing verification | 1 |
| read-by | [agent:dev-z.5.1.6--4][1] | Review the requested phase, its scope, and preserve its existing follow-up notes before closure | 1 |
| read-by | [agent:dev-z.5.1.6--5][1] | Re-read phase scope and preserve its existing proposed follow-ups before closing | 1 |
| read-by | [agent:dev-z.5.1.6--6][1] | Re-read assigned phase before retaining its follow-ups and closing it | 1 |
| read-by | [agent:dev-z.5.1.6--7][1] | Verify phase follow-up notes remain unchanged while final exact-SHA CI runs | 2 |
| read-by | [agent:dev-z.5.1.6--8][1] | Re-read the assigned phase and compare its existing proposed follow-ups before closure | 1 |
| read-by | [agent:dev-z.5.1.6--9][1] | Re-read the assigned phase, its scope, and follow-up notes before repairing and closing it | 1 |
| read-by | [agent:dev-z.land][2] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.6.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
