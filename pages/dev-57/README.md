# Bead: dev-57 — sase-core: typed launch units empty a model fork and keep only its last model

[Bead Pages](../README.md) / dev-57

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** medium
**Created:** 2026-12-31 20:50:29 EST

## Description

Proposed by dev-4f.1.2 (#1) and reproduced by dev-4f.1.land on sase b25e0b4049 with sase-core 2ef03199.

When a prompt needs typed launch units, sase-core reads `%model` from inside a `%{ | }` fork and cuts it out of the text. The unit keeps an empty fork and only the last model.

The proposal also named project tags inside a fork. That half did not reproduce: `%{+bob-cli | +sase} do x` stays intact. Fix: skip fork bodies when the unit's directives are extracted, and test a fork beside a `%proc` step.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_launch/typed_units.rs`

plan_typed_launch_units("%{%m:opus | %m:sonnet} Build\n---\n%wait %proc(bash=\"echo hi\", cwd=\"/tmp\")", selected_project="sase") gives unit-1 the prompt "%{ | } Build" and model "sonnet".

A prompt that mixes a model fork with %proc or %if does not run the models it names. Blocks in Bob tasks refuse %proc and %if::, so they are not affected.

## Lineage

```mermaid
flowchart TD
    n0["dev-57: sase-core: typed launch units empty a model fork and keep only its last model [open]"]
```
