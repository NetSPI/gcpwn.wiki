# IAM Enumeration and Analysis Workflow

This is the recommended path if your goal is permission mapping and escalation-path analysis.

> **Prerequisite:** launch gcpwn, create/select a workspace, and load a credential first —
> see [Getting Started](Getting-Started) and [Authentication Reference](Authentication-Reference).
> The commands below are typed at the gcpwn interactive prompt.

## Step 1: Enumerate resources and policy bindings

```bash
modules run enum_gcp --iam
modules run enum_gcp_policy_bindings --ensure-tree
```

If you need to constrain deep Resource Manager checks to specific IDs while retaining broad discovery:

```bash
modules run enum_gcp --modules resource-manager --iam --get --project-allowlist-file projects.txt --folder-allowlist FOLDER_ID --org-allowlist-file org_ids.txt
```

With allowlists present: `enum_gcp` still performs broad Resource Manager discovery; only service modules narrow to the effective allowlist scope. `enum_gcp_policy_bindings` still runs once at the end of the `enum_gcp` loop and reads all cached workspace resources — if you previously enumerated outside the allowlist, those rows can still appear unless you reset the cache first.

`enum_gcp_policy_bindings` supports service scoping:

```bash
modules run enum_gcp_policy_bindings --resource-manager --storage --compute --secrets
```

### IAM Deny Policies

Alongside the allow-policies (`getIamPolicy`), `enum_gcp_policy_bindings` also enumerates **IAM
deny policies** (the `iam.googleapis.com` **v2** Policies API — a *separate* API that can
**revoke** permissions an allow grant would otherwise give). For every cached
organization / folder / project node it lists the attached deny policies and fetches each
one's rules (denied principals, denied permissions, exception principals, denial
condition), caching them into the **`iam_deny_policies`** table. The
`iam.denypolicies.list` / `iam.denypolicies.get` permissions are recorded as evidence per
scope. It's best-effort: if the IAM API is disabled or you lack the permission, deny
enumeration is skipped without affecting the allow-policy pass (a run prints
`[*] IAM deny policies cached: N`).

```bash
# deny policies land automatically with the bindings run — inspect them via `data`:
data sql --db service "SELECT scope_type, scope_name, policy_id, denied_principals, denied_permissions FROM iam_deny_policies;"
```

> Deny policies **inherit downward**: a policy attached to an org or folder applies to
> every descendant folder / project / resource (like allow-policy inheritance). GCPwn
> currently *enumerates and stores* them; folding their effect into the OpenGraph
> effective-access model (subtracting denied permissions down the hierarchy) is planned
> but not yet wired into the graph.

### Fallback: Cloud Asset Inventory

If direct per-service IAM enumeration is denied but you hold `cloudasset.*`, a single
Cloud Asset Inventory scan can populate the same IAM tables (`iam_allow_policies`,
hierarchy, service accounts/keys/roles, compute instances, WIF) in one call:

```bash
modules run enum_asset_inventory --scope organizations/ORG_ID
```

`--scope` accepts `projects/<id>`, `folders/<id>`, or `organizations/<id>` (defaults to the
current project). Inside `enum_gcp` this is opt-in — add `--modules asset-inventory` (aliases `cai`/`asset`) to run it in
addition to everything else.

## Step 2: Process IAM bindings into principal-centric summaries

```bash
modules run process_gcp_iam_bindings
```

Optional outputs:

```bash
modules run process_gcp_iam_bindings --csv --txt
modules run process_gcp_iam_bindings --silent --csv --txt
modules run process_gcp_iam_bindings --force-refresh-bindings
```

What this gives you:

- flattened member-to-role/resource summaries
- inheritance-aware organization/folder/project context
- per-member rows stored for downstream reporting

## Step 3: Review credential-effective permissions

```bash
creds info
creds info --csv
```

`--csv` is useful when terminal truncation hides long permission sets.

## Step 4: Build OpenGraph

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out ./bh_out
```

`--out`/`-o` is an output **directory**; files are written as `opengraph_<folder>.json`.

Key behaviors:

- By default a bare `process_og_gcpwn_data` builds a high-signal PRIVILEGE-ESCALATION
  graph: all `priv_escalation` rule edges (SA impersonation, IAM-modification on identity
  scopes, and the compute/serverless/ML code-execution-as-SA combos), the collapsed
  `ROLE_OWNER`/`ROLE_EDITOR` edges, plus the single data-read edge `CAN_READ_SECRET_DATA`.
  Other sensitive reads (KMS decrypt/sign, BigQuery/Storage-Read-API exfil, Cloud SQL,
  API-key strings, Workstation/DeveloperConnect tokens) are opt-in via
  `--edge-categories priv_escalation,sensitive_resource_access` (or `--edge-categories all`
  to also add high-volume `CAN_READ_STORAGE_OBJECT`). Resource-only setIamPolicy edges
  (bucket/compute/KMS/Cloud Run) and the owner/editor fan-out to non-identity resources are
  trimmed by default — add `--include-resource-iam` to reveal them.
- `--expand-inherited` fans ancestor (org/folder) bindings **down** to every descendant
  scope. Each descendant binding node gets a `@<scope>#src:<source>` provenance suffix and
  its own dangerous edges. Without it, an ancestor binding stays attached to the ancestor
  only and descendants are not materialized.
- Conditioned bindings always carry a `#cond:<hash>` suffix (see the conditionals FAQ in
  [Troubleshooting](Troubleshooting-and-FAQ)). Inherited + conditioned bindings carry both:
  `...#src:<source>#cond:<hash>`.
- Default mode collapses dangerous `CAN_*` edges into `ROLE_OWNER`/`ROLE_EDITOR`. Add
  `--include-all` to keep the generic binding edges as well.

You can also build the graph directly from a Cloud Asset Inventory export file with
`--cai-file <export>` (no prior enumeration / no SQLite); that output is exported but not
persisted to the workspace.

Then import the JSON into BloodHound CE — see [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage) for the output location and the import procedure.

## Step 5: Analyze attack paths offline

BloodHound CE's UI struggles with very large graphs. `process_og_attack_paths` does
PMapper-style pathfinding directly over the exported OpenGraph JSON — point `--graph-json`
at either a single JSON file **or** a split-JSON directory.

```bash
# Every way any principal can reach roles/owner ON THE ORG ITSELF (not owner inherited into child projects):
modules run process_og_attack_paths --graph-json <graph.json | split_json_dir/> \
  --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --all-paths

# Owner on a specific project AND everything under it (inherited targets included; drop --exact-scope):
modules run process_og_attack_paths --graph-json <graph.json> --to-role roles/owner --at-scope projects/PROJECT_ID

# Who can reach a specific service account (exclude Google service agents as noisy sources):
modules run process_og_attack_paths --graph-json <graph.json> \
  --to-sa CRED_NAME@PROJECT_ID.iam.gserviceaccount.com --exclude-service-agents --all-paths

# Confirm what a selector matched before searching, and inspect the graph:
modules run process_og_attack_paths --graph-json <graph.json> --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --list-targets
modules run process_og_attack_paths --graph-json <graph.json> --stats
```

On large graphs this prints stderr progress (`[*] Loading graph...`,
`[*] Enumerating all paths...`, `    searching: N/BUDGET expansions`) so a long run is
visibly working, not stuck. `--json` keeps stdout a single parseable document (progress
stays on stderr).

