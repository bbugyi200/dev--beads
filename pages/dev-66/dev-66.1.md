# Bead: dev-66.1 — Urgency levels and profiles, with %u

[Bead Pages](../README.md) / [dev-66](README.md) / dev-66.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.land`
**Created:** 2027-01-01 14:21:06 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202701/urgency_profiles.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md

<!-- sase:links:end -->

## Description

Typing %u:2 says how soon a piece of work should start, a profile such as Sleeping loosens every level's limit while Bryan is away, and agents that already wait follow a profile change within seconds.

## Notes

[2027-01-01T20:16:46Z · bob-dispatch] Bob task updated

\```text
+ Note: Actually, can we change the urgency profile windows (for my config in my chezmoi repo) to 7pm-12am (Inactive) and 12am-5am (Sleeping)?
\```

The Bob Task section of dev-66 is the current version.

[2027-01-02T07:42:34Z · sase-2ba.plan--code] DISCOVERED ISSUE: on sase master fcbe7bec4f, symvision fails (just _lint-symvision) because set_urgency_profile and clear_urgency_profile in src/sase/core/runner_slots/urgency.py have no caller outside tests. Came in with a3eba9043e. Add the caller, or an --epic-symbol entry until a later phase uses them.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.land/README.md) | [dev-66.1](dev-66.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.2][1] | Find the cli phase's bead id | 1 |
| read-by | [agent:dev-66.1.6][2] | epic notes | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
