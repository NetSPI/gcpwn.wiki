# IAM Enumeration and Analysis Workflow

This is the recommended path if your goal is permission mapping and escalation-path analysis.

> **Prerequisite:** launch gcpwn, create/select a workspace, and load a credential first —
> see [Getting Started](Getting-Started) and [Authentication Reference](Authentication-Reference).
> The commands below are typed at the gcpwn interactive prompt.

## Step 1: Enumerate resources and policy bindings

Start by pulling the resource hierarchy and every policy binding into the local cache.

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

`enum_gcp_policy_bindings` collects more than allow grants. Alongside the allow policies it
reads via `getIamPolicy`, it also enumerates **IAM deny policies** — a separate
`iam.googleapis.com` **v2** Policies API that can **revoke** permissions an allow grant
would otherwise give. For every cached organization / folder / project node it lists the
attached deny policies and fetches each one's rules: the denied principals, the denied
permissions, any exception principals, and the denial condition. Those rows cache into the
**`iam_deny_policies`** table, and the `iam.denypolicies.list` / `iam.denypolicies.get`
permissions are recorded as evidence per scope. It's best-effort: if the IAM API is disabled
or you lack the permission, deny enumeration is skipped without affecting the allow-policy
pass (a run prints `[*] IAM deny policies cached: N`).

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

`--out`/`-o` is an output **directory**; files are written as `opengraph_<folder>.json`. By default this is a high-signal privilege-escalation graph (plus `CAN_READ_SECRET_DATA`), and `--expand-inherited` fans ancestor bindings down to descendants. To go deeper, the [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior) page documents the full default set, [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories) explains the edge types, and the [per-flag table](Process-Module-Reference#user-content-process_og_gcpwn_data) lists every flag. You can also build straight from a Cloud Asset Inventory export with `--cai-file` (no enumeration/SQLite) — see [Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).

Then import the JSON into BloodHound CE — see [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage) for the output location and the import procedure.

## Step 5: Analyze attack paths offline

BloodHound CE's UI struggles with very large graphs. `process_og_attack_paths` does
PMapper-style pathfinding directly over the exported OpenGraph JSON (point `--graph-json`
at a single JSON file **or** a split-JSON directory). For example, who can reach owner on the org itself:

```bash
modules run process_og_attack_paths --graph-json <graph.json> \
  --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --all-paths
```

For the full flag list and more query recipes (`--to-sa`, `--exclude-node`, `--summary`, `--json`, sample output), see [Text-Based Path Analysis](OpenGraph-Overview-and-Usage#user-content-text-based-path-analysis-no-bloodhound-ui) and the [`process_og_attack_paths` reference](Process-Module-Reference#user-content-process_og_attack_paths).

