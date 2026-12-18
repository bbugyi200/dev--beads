# Bead: dev-p.4 — Build standalone snipstop CLI and acceptance tests

[Bead Pages](../README.md) / [dev-p](README.md) / dev-p.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.75.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.75.plan.md) · **Assignee:** `dev-p.4` · **Size:** medium
**Created:** 2026-12-18 08:23:59 EST · **Closed:** 2026-12-18 09:40:55 EST
**Plan:** [202612/snipstop\_v0\_1\_0.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_v0_1_0.md)

## Description

cli-binary: build the 15-verb snipstop CLI, terminal styling, smoke tests, and live sase.yml dry-run verification.

## Notes

[2026-12-18T14:40:55Z · dev-p.4] Verified just check (fmt, clippy -D warnings, cargo test --workspace). CLI covers all 15 verbs, NO_COLOR/non-TTY, --json, digest conflict exit 3, and expand with no trailing newline. Live chezmoi sase.yml dry-run: 105 single-line global + 2 multiline cb/cbb + 23 scopes.sase, prs/compare skipped as parameterized_macro_overlay, check --scope sase 0, check --profile capture 0 omitting cb/cbb as multiline, export --profile capture --format json --offsets utf16 emitted 105 canonical / 209 spellings with valid UTF-16 bounds, and bob capture-parse -f json reported zero diagnostics on every unique single-line expansion.

## Dependencies

- **Depends on:** [dev-p.3](dev-p.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-p.5](dev-p.5.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-p.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md) | [dev-p.4](dev-p.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-p.4][1] | Confirm close status before finalizer resubmit | 3 |
| read-by | [agent:research.79.gem][2] | Check live status and notes on dev-p phases | 1 |
| read-by | [agent:research.79.grk][3] | Need phase status and scope of the in-flight v0.1.0 epic | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.gem/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.grk/README.md

<!-- sase:referenced-by:end -->
