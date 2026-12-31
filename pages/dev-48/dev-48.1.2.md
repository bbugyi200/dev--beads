# Bead: dev-48.1.2 — Accept research with a reason on every plan tier (sase-core)

[Bead Pages](../README.md) / [dev-48.1](dev-48.1.md) / dev-48.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.2` · **Size:** medium
**Created:** 2026-12-30 09:00:00 EST · **Closed:** 2026-12-30 09:32:20 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

## Description

field: add optional research entries with a ref and a reason to tales and epics in the core plan validator.

## Notes

[2026-12-30T14:32:14Z · dev-48.1.2] For dev-48.1.3 (plans): plan.research_entries is [{ref, why}], in the same order as plan.research; why is null for a plain string, and both keys are left out when empty. New diagnostic codes: research-why-missing, research-why-invalid, research-link-overlap. research-inert-field is gone. The schema now lists `research` right after `goal` on every tier, so the exact field list in sase tests/test_plan_validate_tale.py needs `research` added when the core pin moves. The legend schema example is now a {ref, why} list.

[2026-12-30T14:32:20Z · dev-48.1.2] sase-core: research accepted on tales, epics and legends with ref + why; bad values on tales/epics only warn and drop outside authoring; research/links derives-from overlap refused in authoring; research_entries added to the wire (schema version stays 3); schema updated for all tiers; bead listed as a derives-from source. Verified by running the five steps of the check gate (fmt-check, features, clippy, tests for all crates, script-test) as separate parallel commands instead of the 'sase tool run check' wrapper. All passed except query_cache::identical_revalidate_is_cheaper_than_cold_decode, which failed once under parallel load, then passed 3 of 3 alone; it is the known flake dev-11.

## Dependencies

- **Blocks:** [dev-48.1.3](dev-48.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.2/README.md) | [dev-48.1.2](dev-48.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-48.1.3][2] | See what the core phase delivered | 1 |
| read-by | [agent:dev-48.1.7][3] | Check phase notes and outcomes before writing e2e proof tests | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.3/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
