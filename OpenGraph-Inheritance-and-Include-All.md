# OpenGraph - Inheritance & Include-All

Two flags change the size and shape of your graph the most. Both are **off by default**:

```bash
# See escalations that only appear once org/folder grants flow down to projects
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output

# Keep the lower-signal, non-escalation IAM edges too
modules run process_og_gcpwn_data --include-all --reset --out Bloodhound_Output

# Both at once — maximum coverage, maximum noise
modules run process_og_gcpwn_data --expand-inherited --include-all --reset --out Bloodhound_Output
```

A bare run (no flags) builds the high-signal privilege-escalation graph — see [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior).

| Flag | What it does |
| --- | --- |
| `--expand-inherited` | Pushes org/folder grants **down** to every folder/project under them, so an inherited grant draws real edges where it actually applies. Each descendant gets its own binding node with a `#src:<source>` tag. |
| `--include-all` | Keeps generic (non-escalation) IAM binding edges, plus the `include_all_only` rules (currently just `CAN_CREATE_SA_OIDC_TOKEN`). Does **not** reveal resource-only setIamPolicy edges — use `--include-resource-iam` for those. |

The other graph-shaping flags (`--edge-categories`, `--include-resource-iam`, `--cond-eval`, `--deny-policies`, `--low-memory`, `--exclude-service-agents`) live in the canonical table: [What's in the Graph (and Which Knob to Flip)](OpenGraph-Overview-and-Usage#user-content-tldr-whats-in-the-graph-and-which-knob-to-flip).

## `--expand-inherited`

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

Use it for inheritance-aware pathing. A grant attached at the org level often enables an escalation down at a project — but you won't see that edge unless the grant is pushed down to the project first. This flag does that push.

- **With it:** each org/folder grant is copied to every descendant scope. Each copy is its own binding node, tagged `@<scope>#src:<source>`, carrying its own dangerous edges. Folder grants flow **only downward** (to child folders/projects), never up or sideways.
- **Without it (default):** an ancestor grant stays on the ancestor. No `#src:` tag, descendants aren't materialized, and escalations that only appear after fan-out stay hidden.

Good for: parent-scope blast-radius checks, hierarchy-aware escalation review.

A binding that is **both inherited and conditioned** carries **both** suffixes — source first, then condition (see [IAM Conditionals](OpenGraph-IAM-Conditionals)):

```
iambinding:roles/owner@project:PROJECT_ID#src:<source-scope>#cond:<hash>
```

## `--include-all`

```bash
modules run process_og_gcpwn_data --include-all --reset --out Bloodhound_Output
```

By default the graph keeps the dangerous (escalation) edges but drops the generic IAM binding edges that don't lead anywhere interesting. (Owner/editor grants also collapse into one `ROLE_OWNER` / `ROLE_EDITOR` edge — see [Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges).)

`--include-all` keeps those generic edges too, so you can see **every** binding on a principal — e.g. all grants on `user:alice@example.com`, not just the escalation-relevant ones. It also surfaces the `include_all_only` rules (currently just `CAN_CREATE_SA_OIDC_TOKEN`).

It does **not** reveal resource-only setIamPolicy edges (bucket / compute / KMS / Cloud Run) — pass `--include-resource-iam` for those.

Good for: engineering/debug validation, custom research where you want the low-signal paths kept.

## Combined Mode

```bash
modules run process_og_gcpwn_data --expand-inherited --include-all --reset --out Bloodhound_Output
```

Maximum coverage, maximum noise.

## Practical Guidance

1. Start with a bare run for fast triage, then add `--expand-inherited` for the best results.
2. Add `--include-all` only when you need exhaustive relationships.
3. Add `--cond-eval` to scope conditioned grants to the resources they actually allow — see [IAM Conditionals](OpenGraph-IAM-Conditionals). (Conditioned bindings get a `#cond:<hash>` tag no matter what; the flag only changes *which resources* they reach.)
