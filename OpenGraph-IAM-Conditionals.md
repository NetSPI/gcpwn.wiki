# OpenGraph - IAM Conditionals

## Overview

This page explains how gcpwn handles conditioned IAM bindings in the graph, and what the `--cond-eval` flag changes.

A conditioned IAM binding grants a role only when an [IAM Condition](https://cloud.google.com/iam/docs/conditions-overview) (a CEL expression) is true. By default gcpwn **records** the condition on the binding node but does **not** narrow edges with it — a conditioned grant is graphed as if unconditional (a deliberate over-approximation, so you never miss a path).

The `--cond-eval` flag turns on a **conservative CEL-subset engine** that applies the resource-scoping part of a condition to narrow which resources/edges are emitted.

```bash
modules run process_og_gcpwn_data --cond-eval --reset --out Bloodhound_Output
```

## What `--cond-eval` evaluates

The engine understands only the predicates that scope a grant to specific resources. Everything else is left un-narrowed:

| CEL predicate | Effect with `--cond-eval` |
| --- | --- |
| `resource.name.startsWith('...')` | Keep only resources whose path starts with the prefix |
| `resource.name.endsWith('...')` | Keep only resources whose path ends with the suffix |
| `resource.name == '...'` | Keep only that exact resource |
| `resource.type == 'svc/Type'` | Keep only resources of that type |
| `resource.type.startsWith('svc/')` | Keep only resources whose type matches |
| `request.time` / expiry predicates | Recognised but **non-narrowing** (time can't be evaluated statically) |
| anything else (`&&`, unknown functions, `request.*`, ...) | Condition left **unresolved** — the binding is **not** narrowed |

Design principle: **a half-understood condition never drops a real edge.** If the engine cannot fully account for an expression, it leaves that grant un-narrowed rather than guess. So `--cond-eval` only ever *removes* edges it can prove are out of scope; it never adds false negatives from a condition it doesn't understand.

Without `--cond-eval`, none of the above narrowing happens — conditioned grants emit their full (unconditioned) edge set.

## How Conditioned Bindings Appear

Conditioned bindings always stay visible as their own nodes — this happens whether or not `--cond-eval` is set. A binding that carries a non-empty condition `expression` never collapses into the unconditioned binding at the same role/scope, and it is tagged with provenance:

- The binding node id gets a deterministic suffix `#cond:<hash>`, where `<hash>` is a 10-character hex SHA1 of the trimmed condition expression.
- The node carries properties:
  - `conditional = true`
  - `condition_expr_raw` — the raw CEL expression text (truncated for display)
  - `condition_hash` — the same 10-hex hash used in the id suffix

Because the suffix and `condition_hash` are derived deterministically from the expression text:

- The **same** condition expression always produces the **same** hash, so identical conditions on the same role/scope **dedup** into one binding node.
- **Distinct** expressions produce **distinct** hashes, so they stay as separate binding nodes.

Example id shape:

```
iambinding:roles/owner@project:PROJECT_ID#cond:1a2b3c4d5e
```

A binding that is **both inherited and conditioned** carries **both** suffixes, source first then condition:

```
iambinding:roles/owner@project:PROJECT_ID#src:org:ORG_ID#cond:1a2b3c4d5e
```

See [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All) for the `#src:` inheritance suffix.

## When to use it

- Leave it **off** (default) for the broadest view — every conditioned grant shows its full reach.
- Turn it **on** to prune conditioned grants down to the resources their condition actually allows (fewer, more precise edges), accepting that only the recognised `resource.name` / `resource.type` predicates narrow.

See also:

- [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
