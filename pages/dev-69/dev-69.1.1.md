# Bead: dev-69.1.1 — Stop completion from deleting text in a fork (sase-core)

[Bead Pages](../README.md) / [dev-69.1](dev-69.1.md) / dev-69.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-69.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-69.plan.md) · **Assignee:** `dev-69.1.1` · **Size:** medium
**Created:** 2027-01-01 21:10:34 EST · **Closed:** 2027-01-02 02:41:40 EST
**Plan:** [202701/recipe\_forks\_and\_steps.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/recipe_forks_and_steps.md)

## Description

edits: end every completion at the edge of its branch, and complete values inside %m:%{…}, named branches and = shortcuts.

## Notes

[2027-01-02T07:41:36Z · dev-69.1.1] PROPOSED FOLLOW-UP: sase-core flake: catalog_cache::tests::snippet_cache_uses_rust_fallback_when_helper_unavailable (sase_macro_lsp) failed once in a full check, then 0 of 100 repeats (50 with and 50 without the new fork tests) — likely because its loader runs in spawn_blocking, where the thread-local TestEnvGuard does not apply, so it reads the real home directory while other agents change it

[2027-01-02T07:41:40Z · dev-69.1.1] Completion now ends at the edge of its fork branch for directive values, = shortcuts, macro arguments, #gh refs, @ references and placeholders, and never replaces a fork that opens behind the caret. Models and efforts complete inside %m:%{…} and %e:%{…}, in named branches, and = works in any branch. Verified: sase tool run check passed in sase-core (run 500ebb7e1bf234d1abdc781981ac6492), including a server test that accepts every row at every caret position in 19 forks (quotes, nesting, %(…), non-ASCII, unclosed) and checks that only the current value is replaced.

## Dependencies

- **Blocks:** [dev-69.1.4](dev-69.1.4.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-69.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-69.1.1/README.md) | [dev-69.1.1](dev-69.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-69.1.2][1] | See overlap with my phase | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-69.1.2/README.md

<!-- sase:referenced-by:end -->
