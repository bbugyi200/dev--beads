# Bead: dev-3z — sase: a #grill reviewer model is taken for the worker's model, so Bob launches fail or use the wrong model

[Bead Pages](../README.md) / dev-3z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.dev-3y](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.kellys_mbp.dev-3y/README.md) · **Size:** medium
**Created:** 2026-12-29 14:14:49 EST

## Description

SASE treats any macro argument of type `model` as the worker's own launch model. `#grill`
takes reviewer models through such an input, so a `sase` block that uses it hits one of
two failures:

- With `%m:<model>` in the block, the launch is refused: "specifies both %model directive
  and a model-setting macro". No agent starts.
- Without `%m`, it launches, but SASE drops the bead's own model line. The worker then runs
  on the size default, and the launch log names a reviewer model that is not running.

Root cause: `dispatch_facts` in sase-core sets `sets_model` when any supplied argument maps
to an input whose `value_role` is `model`. `infer_model_arg_value` in sase repeats that
rule. Neither checks whether the macro really sets the launch model.

Suggested fix: count a macro as model-setting only when it says so (for example a role that
is separate from the `model` type) or when its expansion holds a `%model` directive. Keep
the shared rule in sase-core. Then `sase bob preview` can report a real conflict before
launch; today it shows none for the failing block.

Seen on sase 095228b07 and sase-core 9ce129289, on athena and the Mac.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/editor/sase_block/analyze.rs (dispatch_facts); sase src/sase/bead/_work_sase_block_probe.py (infer_model_arg_value)`

Compile a `bob` task in memory with
`compile_sase_block_task_prompt(..., dry_run=True)`, model `@xlarge`, size `large`:

- `%m:gpt-6.3-astra #grill:agy/gemini-4-neon-xhigh #plan` raises `SaseBlockCompileError`.
  Seen live: bead sase-27p, proc `amzq63mt1ry9`, exit 1.
- `#grill:gpt-6.3-astra,gemini-4-neon-xhigh #plan` compiles with no `%m` line. Seen live:
  sase-27q asks for `@xlarge`, its launch log says `gpt-6.3-astra`, and its agent was
  created on Claude Opus through `@large`.
- With `value_role` cleared on the `#grill` input, both compile as written: the first with
  `%m:gpt-6.3-astra`, the second with `%m:@xlarge`.


Any Bob task whose sase block passes a model to #grill. One task was held and one launched on the wrong model on 2026-12-29.

## Lineage

```mermaid
flowchart TD
    n0["dev-3z: sase: a #grill reviewer model is taken for the worker's model, so Bob launches fail or use the wrong model [open]"]
```
