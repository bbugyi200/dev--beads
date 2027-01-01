# Bead: dev-56 — sase: a bare %if or %proc in prose counts as a typed launch directive

[Bead Pages](../README.md) / dev-56

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 20:50:18 EST

## Description

Proposed by dev-4f.1.1 (#1) and reproduced by dev-4f.1.land on sase b25e0b4049.

`has_typed_launch_directive` counts a bare `%if` or `%proc` in ordinary prose as a directive. `_directive_collect_code.py` and `docs/reference/macros/directive-syntax.md` treat them as plain text unless `(`, `:` or `+` follows. The function only excludes the parenthesized `%if(` form.

Root cause: `_active_directives` matches the bare token, and the check looks at the name alone. Fix: require an argument form, as the collector does, and test both prose lines.

---

\## Bug

- **Location:** `src/sase/macro/_directive_scan.py: has_typed_launch_directive`

has_typed_launch_directive("Fix %proc timeout handling") and has_typed_launch_directive("%if is plain text") both return True; the collector treats both as prose.

A prompt that only mentions %if or %proc takes the typed launch path, or is refused where that path is not allowed.

## Lineage

```mermaid
flowchart TD
    n0["dev-56: sase: a bare %if or %proc in prose counts as a typed launch directive [open]"]
```
