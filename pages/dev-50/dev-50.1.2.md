# Bead: dev-50.1.2 — Let bob resume a declined run that returned nothing

[Bead Pages](../README.md) / [dev-50.1](dev-50.1.md) / dev-50.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-50--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-50.md) · **Assignee:** `dev-50.1.2` · **Size:** small
**Created:** 2026-12-31 14:20:11 EST · **Closed:** 2027-01-01 00:21:10 EST
**Plan:** [202612/bead\_work\_tale\_plans.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_work_tale_plans.md)

## Description

resume: in bob-cli, accept `bob agents update --resume` on a declined agent note without an outcome, and say so in the help.

## Notes

[2027-01-01T05:21:10Z · dev-50.1.2] bob-cli: `bob agents update --resume` now accepts a `declined` note with no `outcome` (clears and appends as from `failed`); a declined note with an outcome, and logged/dropped/replaced notes, stay refused. Long help, option help and refusals updated; the option help contains the phrase 'declined without an outcome' (asserted in tests/cli/agents_claim.rs, whitespace-normalized) for the card phase's support probe. Verified: unit tests in agents/dispatch_tests.rs, CLI resume tests, just docs-gen, just docs-check, and sase tool run check (run 14dcc85fe9ffe1e86a4b561c0755e753, exit 0). Changes are uncommitted in the opened bob-cli checkout until this run's finalizer commits them. No version or CHANGELOG edits.

## Dependencies

- **Blocks:** [dev-50.1.3](dev-50.1.3.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-50.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.2/README.md) | [dev-50.1.2](dev-50.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-50.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-50.1.3][2] | Check what the sibling phase landed in sase-bob | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.3/README.md

<!-- sase:referenced-by:end -->
