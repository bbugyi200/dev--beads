# Bead: dev-65 — sase: a project's own macro never expands when the project key contains a double underscore

[Bead Pages](../README.md) / dev-65

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-5x--answer](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-5x.md) · **Size:** small
**Created:** 2027-01-01 12:54:42 EST

## Description

A macro file in a project's own folder gets a name that the expander cannot find when
the project key contains `__`, as every GitHub project's key does.

Cause: `namespace_macro` in `src/sase/macro/_loader_sources_common.py` names the macro
`{project}/{name}`, for example `gh_me__proj/hello`. The expander in
`src/sase/macro/_processor_engine.py` rewrites `__` to `/` in every reference, so it
looks for `gh_me/proj/hello`, finds nothing, and leaves the reference in the prompt.
`_parsing_references.py` and `_processor_lexical.py` make the same replacement.

`raise_on_error=True` reports nothing. A macro chosen by its tag is called by this name,
so a project's override of a tagged bead macro can be picked and then reach the agent as
a bare reference with none of its instructions.

Expected: a macro's own name always resolves, or the launch is refused.

Seen on sase d88eac3e81 with the installed interpreter, for `~/sase/macros/<key>/` and
for a checkout's `sase/macros/`. The test used an isolated home with no project
registry, and no agent was launched. With a registry, a checkout's macros may also load
under the project's display name; that was not checked.

---

\## Bug

- **Location:** `src/sase/macro/_loader_sources_common.py (namespace_macro) and src/sase/macro/_processor_engine.py`

Put hello.md in ~/sase/macros/gh_me__proj/, load get_all_macros(project='gh_me__proj'), then expand '#gh_me__proj/hello' with process_macro_references_with_catalog(..., raise_on_error=True). The reference comes back unchanged.

A per-project override of a tagged macro is silently lost for any project whose key contains a double underscore.

## Lineage

```mermaid
flowchart TD
    n0["dev-65: sase: a project's own macro never expands when the project key contains a double underscore [open]"]
```
