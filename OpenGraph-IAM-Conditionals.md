# OpenGraph - IAM Conditionals

Trim conditioned IAM grants down to the resources their condition actually allows:

```bash
modules run process_og_gcpwn_data --cond-eval --reset --out Bloodhound_Output
```

A **conditioned IAM binding** is a grant that only applies when a rule is true — e.g. "only for buckets whose name starts with `prod-`". That rule is written in CEL (Google's small condition language). By default gcpwn ignores the rule and graphs the grant as if it always applies, so you never miss a path. `--cond-eval` turns the rule on and prunes edges to the resources the condition permits.

Leave the flag **off** for the broadest view; turn it **on** for fewer, more precise edges.

## What `--cond-eval` evaluates

It only reads the parts of a condition that pin a grant to specific resources. Everything else is left untouched (the grant keeps its full reach).

| CEL predicate | Effect with `--cond-eval` |
| --- | --- |
| `resource.name.startsWith('...')` | Keep only resources whose path starts with the prefix |
| `resource.name.endsWith('...')` | Keep only resources whose path ends with the suffix |
| `resource.name == '...'` | Keep only that exact resource |
| `resource.type == 'svc/Type'` | Keep only resources of that type |
| `resource.type.startsWith('svc/')` | Keep only resources whose type matches |
| `request.time` / expiry predicates | Recognised but **non-narrowing** (time can't be checked statically) |
| anything else (`&&`, unknown functions, `request.*`, ...) | Left **unresolved** — the grant is **not** narrowed |

**Concrete example.** A binding of `roles/storage.admin` carries this condition:

```
resource.name.startsWith('projects/_/buckets/prod-')
```

- Without `--cond-eval`: the admin edge points at **every** bucket in scope.
- With `--cond-eval`: the edge points only at buckets whose path begins with `prod-`.

**Rule of thumb:** `--cond-eval` only ever *removes* edges it can prove are out of scope. A condition it can't fully parse is left un-narrowed — it never drops a real path by guessing.

## How Conditioned Bindings Appear

Conditioned bindings are always their own node in the graph — with or without `--cond-eval`. A binding with a condition never merges into the plain (unconditioned) binding at the same role/scope. Each one is tagged:

- The binding node id gets a `#cond:<hash>` suffix (`<hash>` = 10-hex SHA1 of the condition text).
- Node properties: `conditional = true`, `condition_expr_raw` (the raw CEL text), `condition_hash`.

The hash is derived from the expression text, so **identical** conditions dedup into one node and **distinct** conditions stay separate.

Example node id:

```
iambinding:roles/owner@project:PROJECT_ID#cond:1a2b3c4d5e
```

A binding that is **both inherited and conditioned** carries **both** suffixes — source first, then condition:

```
iambinding:roles/owner@project:PROJECT_ID#src:org:ORG_ID#cond:1a2b3c4d5e
```

See [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All) for the `#src:` inheritance suffix.

## See also

- [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
