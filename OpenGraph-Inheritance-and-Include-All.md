# OpenGraph - Inheritance & Include-All

This page covers the two flags that most change OpenGraph size and shape:

- `--expand-inherited`
- `--include-all`

## TLDR

This page focuses on `--expand-inherited` and `--include-all`, but they sit
inside the full set of graph-shaping knobs. All are **off by default** except
`--edge-categories`, whose default is `priv_escalation` (plus
`CAN_READ_SECRET_DATA`, which is always on). None of these flags is required —
a bare run builds the high-signal privilege-escalation graph.

| Flag | Default | What It Does |
| --- | --- | --- |
| `--expand-inherited` | Off | Fans org/folder bindings **down** to every descendant folder/project so inherited grants draw real edges at descendants. Each descendant gets its **own** binding node with a `#src:<source>` provenance suffix. |
| `--edge-categories` | `priv_escalation` (+ `CAN_READ_SECRET_DATA`, always on) | Comma-separated edge categories to include from the rule file. `sensitive_resource_access` (KMS decrypt/sign, BigQuery exfil, Cloud SQL, API keys, Workstations, DeveloperConnect) and `storage_read_access` (`CAN_READ_STORAGE_OBJECT` — high edge volume) are opt-in. Pass `all` for every category. |
| `--include-resource-iam` | Off | Shows the resource-only setIamPolicy edges hidden by default (setIamPolicy on buckets/compute instances/KMS keys/Cloud Run services+jobs+functions) **and** the `ROLE_OWNER`/`ROLE_EDITOR` fan-out to non-identity resources. Hidden by default because reaching the attached SA still needs `actAs` (already captured by the `*_AS_SA` edges). |
| `--include-all` | Off | Keeps generic (non-escalation) IAM binding edges and the `include_all_only` rules (currently just `CAN_CREATE_SA_OIDC_TOKEN`). Does **not** by itself reveal resource-only setIamPolicy edges — use `--include-resource-iam` for those. |
| `--cond-eval` | Off | Narrows conditioned grants using recognised `resource.name`/`resource.type` CEL predicates (conservative; a condition it can't fully parse is left un-narrowed, never dropped). |
| `--deny-policies` | Off | Applies IAM v2 Deny Policies as a final allow-minus-deny filter (needs deny policies collected by `enum_gcp_policy_bindings`). |
| `--low-memory` | Off | Streams the multi-permission (combo) edge pass rule-by-rule for lower peak RAM on very large graphs. Byte-identical output (the single-permission pass is not streamed). |
| `--exclude-service-agents` | Off | Drops Google-managed service-agent nodes and their edges from the output before persistence. |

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
edge) but **trims** the generic, non-escalation IAM binding edges. Use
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
