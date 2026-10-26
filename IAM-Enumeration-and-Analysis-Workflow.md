# IAM Enumeration and Analysis Workflow

The path to take when your goal is **permission mapping and escalation-path analysis**: enumerate → process → review → graph. Five steps, each led by the command to run.

> **Prerequisite:** launch gcpwn, create/select a workspace, and load a credential first (see [Getting Started](Getting-Started)). Commands below are typed at the `gcpwn>` prompt.

## Step 1: Enumerate resources and policy bindings

Pull the resource hierarchy and every IAM policy binding (who has which role on what) into the local cache:

```bash
modules run enum_gcp --iam
modules run enum_gcp_policy_bindings --ensure-tree
```

**Narrow to specific IDs** (keeps broad discovery, but service modules only act on the allowlist):

```bash
modules run enum_gcp --modules resource-manager --iam --get --project-allowlist-file projects.txt --folder-allowlist FOLDER_ID --org-allowlist-file org_ids.txt
```

**Scope the bindings run to specific services:**

```bash
modules run enum_gcp_policy_bindings --resource-manager --storage --compute --secrets
```

> Allowlists narrow service modules only — `enum_gcp` still discovers the full Resource Manager hierarchy, and `enum_gcp_policy_bindings` reads **all** cached resources. If you enumerated outside the allowlist earlier, reset the cache first or those rows still appear.

### IAM Deny Policies

Deny policies can **revoke** a permission that an allow grant would otherwise give. You don't run anything extra — `enum_gcp_policy_bindings` collects them automatically into the `iam_deny_policies` table (a run prints `[*] IAM deny policies cached: N`). Inspect them with `data`:

```bash
data sql --db service "SELECT scope_type, scope_name, policy_id, denied_principals, denied_permissions FROM iam_deny_policies;"
```

<details>
<summary>What's collected, and current limits</summary>

For every cached org / folder / project node, GCPwn lists attached deny policies (the separate `iam.googleapis.com` **v2** Policies API) and fetches each one's rules: denied principals, denied permissions, exception principals, and the denial condition. The `iam.denypolicies.list` / `iam.denypolicies.get` permissions are recorded as evidence per scope. Best‑effort: if the IAM API is disabled or you lack the permission, deny enumeration is skipped without affecting the allow‑policy pass.

Deny policies **inherit downward** (a policy on an org/folder applies to every descendant). GCPwn *enumerates and stores* them today; subtracting their effect in the OpenGraph effective‑access model is planned but not yet wired into the graph.
</details>

### Fallback: Cloud Asset Inventory

No per-service IAM access but you hold `cloudasset.*`? One scan populates the same IAM tables (allow policies, hierarchy, service accounts/keys/roles, compute instances, WIF):

```bash
modules run enum_asset_inventory --scope organizations/ORG_NUMBER
```

`--scope` accepts `projects/<id>`, `folders/<id>`, or `organizations/<id>` (defaults to the current project). To fold it into a full `enum_gcp` run, add `--modules asset-inventory` (aliases `cai` / `asset`).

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

