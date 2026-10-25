# OpenGraph - Inheritance & Include-All

This page covers the two flags that most change OpenGraph size and shape:

- `--expand-inherited`
- `--include-all`

## TLDR

This page documents the two flags that most change graph size and shape:
`--expand-inherited` and `--include-all`. Both are **off by default** — a bare
run builds the high-signal privilege-escalation graph (see
[Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior)).

| Flag | Default | What It Does |
| --- | --- | --- |
| `--expand-inherited` | Off | Fans org/folder bindings **down** to every descendant folder/project so inherited grants draw real edges at descendants. Each descendant gets its **own** binding node with a `#src:<source>` provenance suffix. |
| `--include-all` | Off | Keeps generic (non-escalation) IAM binding edges and the `include_all_only` rules (currently just `CAN_CREATE_SA_OIDC_TOKEN`). Does **not** by itself reveal resource-only setIamPolicy edges — use `--include-resource-iam` for those. |

The other graph-shaping knobs (`--edge-categories`, `--include-resource-iam`,
`--cond-eval`, `--deny-policies`, `--low-memory`, `--exclude-service-agents`) are
documented in the canonical flag table,
[TLDR: What's in the Graph (and Which Knob to Flip)](OpenGraph-Overview-and-Usage#user-content-tldr-whats-in-the-graph-and-which-knob-to-flip).

## `--expand-inherited`

Use this when you want inheritance-aware pathing. For example, if a binding is
attached at the organization level, you might not see the privilege escalation in
the graph if you don't factor in inheritance. `--expand-inherited` makes sure
that the organization binding propagates downwards to the projects, which in turn
can register privilege-escalation edges as they fall within an expected scope.

How it behaves:

- **With** `--expand-inherited`: each ancestor (org/folder) binding is fanned out
  to every descendant scope. Each descendant gets its **own** binding node with a
  provenance suffix `@<scope>#src:<source>` on the binding id, and that node
  carries its **own** dangerous edges. Folder bindings inherit **only downward**
  (to child folders/projects), never up or sideways.
- **Without** it (default): an ancestor binding stays attached to the ancestor
  only. There is no `#src:` suffix and descendants are not materialized for that
  binding, so escalations that only become visible after fan-out won't appear.

A binding that is **both inherited and conditioned** carries **both** suffixes,
source first then condition (see
[OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)):

```
iambinding:roles/owner@project:PROJECT_ID#src:<source-scope>#cond:<hash>
```

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

Typical use cases:

- parent-scope IAM binding blast-radius validation
- hierarchy-aware escalation review

## `--include-all`

By default the pipeline **keeps** the dangerous rule edges (and collapses a grant
via `roles/owner` / `roles/editor` into a single `ROLE_OWNER` / `ROLE_EDITOR`
edge — see [Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges))
but **trims** the generic, non-escalation IAM binding edges. Use
`--include-all` when you want broader IAM relationship coverage — it keeps those
generic binding edges too, so you can see all bindings attached to
`user:alice@example.com` even where the binding does not lead to privilege
escalation. It also surfaces the `include_all_only` rules (currently just
`CAN_CREATE_SA_OIDC_TOKEN`).

`--include-all` does **not** by itself reveal the resource-only setIamPolicy
edges (bucket/compute/KMS/Cloud Run) — those stay hidden until you pass
`--include-resource-iam`.

```bash
modules run process_og_gcpwn_data --include-all --reset --out Bloodhound_Output
```

Typical use cases:

- engineering/debug validation
- custom research where you want lower-signal paths preserved

## Combined Mode

```bash
modules run process_og_gcpwn_data --expand-inherited --include-all --reset --out Bloodhound_Output
```

This is maximum coverage and maximum noise.

## Practical Guidance

1. Start with default mode for fast triage and `--expand-inherited` to get the best results.
2. Add `--include-all` only when you explicitly need exhaustive graph relationships.
3. Add `--cond-eval` to apply IAM-condition scoping — it narrows conditioned grants
   to the resources matching recognized `resource.name` / `resource.type` predicates
   (conservative; it never drops a half-understood condition). Conditioned bindings
   are emitted with a `#cond:<hash>` suffix regardless of the flag; `--cond-eval`
   changes *which resources* those grants reach. See
   [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals).
