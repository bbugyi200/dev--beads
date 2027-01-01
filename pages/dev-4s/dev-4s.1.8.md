# Bead: dev-4s.1.8 — Add the Contributions callout to agent pages (bob-cli)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.8` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 01:34:06 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

page: a folded callout below Evidence, an agent count, and an input for both that an older bob ignores safely.

## Notes

[2026-12-31T06:34:06Z · dev-4s.1.8] bob-cli: `bob agents update -j/--contributions-json @FILE` writes the folded Contributions callout between Evidence and the change request, plus sparse `agent_count`; both are in `bob agents show -f json` (schema 1).
For bridge (.9): detect support by `--contributions-json` in `bob agents update --help`. Input is a list, or {"agent_count": N, "contributions": [...]}. Entries: name and outcome (done|failed|stopped) required; model, duration (ready text such as 6m), tries, summary, refs ({text, link} with evidence link objects, or strings), more_refs. A bare list sets agent_count to entries + 1, so send agent_count explicitly while members still work. [] clears both. Shape: docs/agents.md#contributions-json.
For card (.10): read frontmatter agent_count (whole swarm, owner included); missing, empty or 1 shows nothing.
Limit: an older bob that rewrites the page drops the callout but keeps agent_count; the next -j write restores it.
Verified: sase tool run check passed (run a603ff57bb886e41d676c737109ad7d2), docs-check passed, and the installed older bob (0.10.0+381) read a page with the callout and still counted only the real evidence.

## Dependencies

- **Blocks:** [dev-4s.1.10](dev-4s.1.10.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4s.1.9](dev-4s.1.9.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.8](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.8/README.md) | [dev-4s.1.8](dev-4s.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.7][1] | Sibling state and notes for the contribute phase | 2 |
| read-by | [agent:dev-4s.1.8][2] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4s.1.9][3] | Sibling notes needed for the bridge phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.8/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.9/README.md

<!-- sase:referenced-by:end -->
