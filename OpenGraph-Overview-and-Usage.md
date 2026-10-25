# OpenGraph Overview and Usage

If you are new to GCPwn, read [Getting Started](Getting-Started) first.

Use this section to build BloodHound-compatible OpenGraph output from enumerated GCP data.

TLDR module split:

- `process_og_gcpwn_data` builds and exports the OpenGraph JSON.
- `process_og_node_color_images` updates BloodHound custom node colors/icons.

## Table of Contents

- [TLDR: What's in the Graph (and Which Knob to Flip)](#user-content-tldr-whats-in-the-graph-and-which-knob-to-flip)
- [Graphing Strategy](#user-content-graphing-strategy)
- [Importing Data (Data Sources)](#user-content-importing-data-data-sources)
- [Main Command](#user-content-main-command)
- [Build From a Cloud Asset Inventory Export File](#user-content-build-from-a-cloud-asset-inventory-export-file)
- [OpenGraph Node Customize TLDR](#user-content-opengraph-node-customize-tldr)
- [Core Flags](#user-content-core-flags)
- [Edge Categories](#user-content-edge-categories)
- [Step-Selective Flags](#user-content-step-selective-flags)
- [Cross-Project Service Account Usage](#user-content-cross-project-service-account-usage)
- [Text-Based Path Analysis (No BloodHound UI)](#user-content-text-based-path-analysis-no-bloodhound-ui)
- [OpenGraph Reference Pages](#user-content-opengraph-reference-pages)

## TLDR: What's in the Graph (and Which Knob to Flip)

By default a bare `process_og_gcpwn_data` builds a high-signal **privilege-escalation graph**: all `priv_escalation` rule edges (SA impersonation, IAM-modification on identity scopes, and the compute/serverless/ML code-execution-as-SA combos), the collapsed `ROLE_OWNER`/`ROLE_EDITOR` edges, plus the single data-read edge `CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges (bucket/compute/KMS/Cloud Run) and the owner/editor fan-out to non-identity resources are **trimmed by default** so the graph stays about *who can become whom*. Everything else is opt-in.

| Knob | What it adds / changes vs the default graph |
| --- | --- |
| *(no flag)* | `priv_escalation` edges + `ROLE_OWNER`/`ROLE_EDITOR` (fanning out only to service accounts + org/folder/project scopes) + `CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges hidden. |
| `--edge-categories priv_escalation,sensitive_resource_access` | Adds the other data-read edges: KMS decrypt/sign, BigQuery export + Storage-Read-API exfil, Cloud SQL connect + SSL cert, API-key strings, Workstation tokens, DeveloperConnect git tokens. |
| `--edge-categories all` | Everything above **plus** `storage_read_access` (`CAN_READ_STORAGE_OBJECT` — high edge volume). |
| `--include-resource-iam` | Reveals the hidden resource-only setIamPolicy edges (`CAN_MODIFY_BUCKET_IAM`, `CAN_MODIFY_COMPUTE_INSTANCE_IAM`, `CAN_MODIFY_KMS_CRYPTOKEY_IAM`, `CAN_MODIFY_CLOUD_RUN_SERVICE_IAM` / `_JOB_IAM` / `CAN_MODIFY_CLOUD_RUN_FUNCTION_IAM`) and the `ROLE_OWNER`/`ROLE_EDITOR` fan-out to VMs/buckets/KMS/etc. |
| `--include-all` | Keeps generic (non-escalation) IAM binding edges and the `include_all_only` rules (currently just `CAN_CREATE_SA_OIDC_TOKEN`). Does **not** by itself reveal resource-only setIamPolicy edges — use `--include-resource-iam` for those. |
| `--expand-inherited` | Fans org/folder bindings **down** to every descendant folder/project so inherited grants draw real edges at descendants. |
| `--cond-eval` | Narrows conditioned grants using recognised `resource.name`/`resource.type` CEL predicates (conservative; a condition it can't fully parse is left un-narrowed, never dropped). |
| `--deny-policies` | Applies IAM v2 Deny Policies as a final allow-minus-deny filter (needs deny policies collected by `enum_gcp_policy_bindings`). |
| `--low-memory` | Streams the multi-permission (combo) edge pass rule-by-rule for lower peak RAM on very large graphs. Byte-identical output (the single-permission pass is not streamed). |
| `--exclude-service-agents` | Drops Google-managed service-agent nodes + their edges. |

> **"Rules evaluated" is not "edges graphed."** Startup prints e.g. `32 single-permission rules` / `52 combo rules` — that is the count of rules the matcher *ran*. Six of those single-perm rules are resource-only setIamPolicy edges that are matched then trimmed unless `--include-resource-iam`, so they do not appear in the default graph.

## Graphing Strategy

You might notice edges go to `role@location` instead of going directly to the project. This preserves authorization fidelity in the graph.

If User A has `compute.admin` on Project A and User B has `storage.admin` on Project A, drawing both users directly to Project A and then Project A to all resources would incorrectly imply both users can reach the same resources, when User A can only get to compute and User B can only get to storage.

The correct model is to route each user through their specific role binding node at that location, and only then fan out to resources that role can actually affect.

Incorrect method (over-broad reach):

```text
User A --> Project A --> Compute & Storage
User B --> Project A --> Compute & Storage
```

Correct method (binding-scoped reach):

```text
User A --> compute_admin@project:A --> Compute Resources in Project A
User B --> storage_admin@project:A --> Storage Resources in Project A
```

### Google Workspace principals and super-admin edges

If Google Workspace data has been enumerated (the `workspace_*` tables populated by the Workspace enum modules — Cloud Identity users/groups, Directory admin roles/role assignments, etc.), the users/groups stage seeds high-confidence identity nodes before any IAM-derived principals are added:

- `workspace_users` rows become `GoogleUser` nodes.
- `workspace_groups` rows become `GoogleGroup` nodes.
- `group_memberships` rows become `member -[MemberOf]-> group` edges.

Seeding Workspace principals first means IAM-derived principals merge into these richer user/group nodes instead of staying generic `GCPPrincipal` objects.

A Workspace **super-admin** can impersonate, and reset the password of, any user in the tenant. When super-admin role data is present (`workspace_admin_roles` flagged super-admin + `workspace_role_assignments`), the stage emits, from each super-admin to every other Workspace user:

```text
super-admin user -> CanImpersonate   -> every other workspace user
super-admin user -> CanResetPassword -> every other workspace user
```

These two edges are **add-only**: with no super-admin role data enumerated they are a no-op, so graphs built before Workspace admin-role enumeration are byte-for-byte unchanged. They matter as an attack path because a super-admin can take over any Workspace user, and that user may in turn hold GCP IAM (`super-admin -> user -> GCP resource`). See the [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables) for the full identity/membership edge list.

Service-account principal sets are also expanded in resource expansion mode:

```text
serviceAccount:<email>
  -> MemberOfPrincipalSet
  -> principalSet://cloudresourcemanager.googleapis.com/projects/<PROJECT_NUMBER>/type/ServiceAccount
```

Equivalent principal-set membership expansion is emitted for folder and organization scopes as well.

This expansion is a current-membership snapshot based on the discovered resource hierarchy in the workspace. If projects move into or out of folders or organizations, the emitted principal-set membership will change on the next rebuild.

IAM Workload Identity Pools and Providers are also expanded in resource expansion mode:

```text
project -> ExistsInProject -> workload identity pool
project -> ExistsInProject -> workload identity provider
workload identity provider -> IdentityProviderInPool -> workload identity pool
```

This is currently an inventory/topology layer. It helps blue teams see which pools and providers exist and how they are related before deeper federation-path logic is added.

If IAM bindings reference workload identity pool principals, OpenGraph also links those principal members back to their pool:

```text
principal://.../subject/<value>
  -> FederatedPrincipalInPool
  -> workload identity pool

principalSet://.../group/<value>
  -> FederatedPrincipalInPool
  -> workload identity pool

principalSet://.../attribute.<name>/<value>
  -> FederatedPrincipalInPool
  -> workload identity pool

principalSet://.../*
  -> FederatedPrincipalInPool
  -> workload identity pool

principal://.../kubernetes.serviceaccount.uid/<uid>
  -> FederatedPrincipalInPool
  -> workload identity pool

principalSet://.../namespace/<namespace>
  -> FederatedPrincipalInPool
  -> workload identity pool

principalSet://.../kubernetes.cluster/https://container.googleapis.com/v1/projects/.../locations/.../clusters/...
  -> FederatedPrincipalInPool
  -> workload identity pool

serviceAccount:<project_id>.svc.id.goog[<namespace>/<ksa>]  (legacy GKE format)
  -> FederatedPrincipalInPool
  -> workload identity pool
```

Provider nodes are also enriched with attribute mappings and attribute conditions. If a provider has no attribute condition, OpenGraph emits a broad-trust source node such as `GitHubNoCondition` or `GitLabNoCondition`:

```text
GitHubNoCondition -> CanFederateWith -> workload identity provider
```

Currently recognized provider/source kinds in the graph are:

- `github`
- `gitlab`
- `terraform`
- `aws`
- `azure`
- `saml`
- `oidc`
- `unknown`

For `subject`, `group`, and `attribute.NAME` WIF principal selectors, OpenGraph also checks whether the currently discovered providers in that pool expose the needed mapping. This helps distinguish:

- selectors that appear usable from provider configuration
- selectors that are present in IAM but currently have no matching provider mapping

For GKE-managed pools (`<PROJECT_ID>.svc.id.goog`), selector kinds for Kubernetes identities are handled as native GKE selectors and treated as supported without requiring external provider mappings.

Basic-role example:

```text
Alice --> roles/owner@project:A --> ROLE_OWNER --> Target Resources
```

Rather than emitting a long list of separate `CAN_*` edges for that same owner binding, default mode collapses those into `ROLE_OWNER` and preserves matched edge detail in edge properties.

## Importing Data (Data Sources)

OpenGraph turns tabular facts about your target (the resource hierarchy, IAM bindings,
service accounts, etc.) into a BloodHound graph. Those facts come from one of two sources —
the resulting graph is identical either way, because both populate the **same tables**
(`iam_allow_policies`, `abstract_tree_hierarchy`, `iam_service_accounts`, service-account keys,
`cloudcompute_instances`, and Workload Identity pools/providers).

**Source 1 — GCPwn's enumerated tables (default).** Run enumeration first; then
`process_og_gcpwn_data` reads the workspace's SQLite tables with no extra flag (and persists
the graph back to the workspace `opengraph_*` tables). For the full graph run `enum_all`; for
just the IAM attack graph you only need the identity + binding data:

```bash
modules run enum_all                                     # everything, or:
modules run enum_all --modules iam,resource-manager      # SAs, roles, hierarchy
modules run enum_gcp_policy_bindings                          # IAM bindings across services
modules run process_og_gcpwn_data --expand-inherited --out Bloodhound_Output
```

**Source 2 — a Cloud Asset Inventory (CAI) export.** CAI returns resources + IAM policies for
a whole org/folder/project in one pull, often with lighter permissions than per-service
enumeration. Get a CAI export three ways, then graph it:

| How you get CAI | Command(s) | Notes |
| --- | --- | --- |
| **In GCPwn** (into the native tables) | `modules run enum_asset_inventory --scope organizations/ORG_ID` (or `folders/ID` / `projects/ID`), then graph exactly as Source 1 — or in one pass `modules run enum_all --modules asset-inventory` (opt-in; alias `cai`) | Populates the same tables; graph persists to the workspace |
| **gcloud SDK** (to a file) | `gcloud asset export --organization ORG_ID --content-type resource --output-path gs://BUCKET/assets.json` (repeat with `--content-type iam-policy`), download the NDJSON, then `modules run process_og_gcpwn_data --cai-file assets.json` | Builds straight from the file — no enum, no DB. See [Build From a CAI Export File](#user-content-build-from-a-cloud-asset-inventory-export-file) |
| **Cloud Console UI** | Console → **Asset Inventory** → **Export** → select **Resource** (and **IAM Policy**) content types → export to a GCS bucket (or BigQuery), download the NDJSON, then `--cai-file` it | Same as the SDK path |

> The in-GCPwn `enum_asset_inventory` path is opt-in inside `enum_all` (`--modules asset-inventory`) and
> writes to the shared tables, so afterwards OpenGraph behaves exactly like Source 1. The
> `--cai-file` path is standalone (export-only, no workspace DB) — see the detailed section below.

## Main Command

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

Example output:

```text
[*] Step 1 [1]: users_groups (Users/Groups graph)
[*] Completed users_groups: +97 nodes, +0 edges
[*] Step 2 [2]: iam_bindings (IAM policy bindings graph)
[*] Completed iam_bindings: +124 nodes, +300 edges
[*] Step 3 [3]: inferred_permissions (Inferred permissions graph)
[*] Completed inferred_permissions: +2 nodes, +2 edges
[*] Step 4 [4]: resource_expansion (Resource expansion graph)
[*] Completed resource_expansion: +57 nodes, +57 edges
[*] Pruned isolated service-account IAM-binding islands (pairs=14, key_islands=9, nodes=49, edges=26).
[*] Pruned orphan implied-IAM-binding nodes (implied_bindings=2, nodes=2, edges=2).
[*] Pruned isolated service-account nodes (service_accounts=43, nodes=43, edges=0).
[*] OpenGraph generation complete. Nodes: 185 | Edges: 328
[*] Saved graph JSON to Bloodhound_Output/opengraph_Bloodhound_Output.json
```

## Build From a Cloud Asset Inventory Export File

`process_og_gcpwn_data --cai-file <export>` builds the BloodHound OpenGraph graph **directly from a Cloud Asset Inventory (CAI) export file** instead of the cached SQLite tables. This means you can graph an environment with **no prior enumeration and no GCPwn workspace data** — you only need a CAI export to read from.

The export file can be:

- NDJSON (one asset per line), as produced by `gcloud asset export` / `exportAssets`, or
- a JSON array of assets.

Internally a `CaiFileSource` maps CAI asset types into the same tables the OpenGraph pipeline normally reads, and the unchanged pipeline runs over them. Both `RESOURCE` and `IAM_POLICY` content types are useful here (resource topology + IAM bindings).

Important behavior:

- The generated graph is **exported to JSON but is NOT persisted** to the current workspace's `opengraph_nodes` / `opengraph_edges` tables. It is export-only.
- `--cai-file` cannot be combined with `--use-existing-opengraph-db`.
- Pair it with `-o`/`--out` to choose the output directory for the exported JSON (and any split outputs).

```bash
# Produce a CAI export with gcloud (RESOURCE + IAM_POLICY), then graph it:
gcloud asset export \
  --project my-project \
  --content-type resource \
  --output-path "gs://my-bucket/cai_resource.json"

# (download the export locally, then build the graph from it)
modules run process_og_gcpwn_data --cai-file cai_resource.json --out cai_graph_output
```

Example output:

```text
[*] Building OpenGraph from CAI export cai_resource.json (1240 assets -> abstract_tree_hierarchy=12, cloudcompute_instances=37, iam_allow_policies=88, ...).
[*] Step 1 [1]: users_groups (Users/Groups graph)
...
[*] CAI-file mode: skipping persist to workspace opengraph tables (export only).
[*] OpenGraph generation complete. Nodes: 185 | Edges: 328
[*] Saved graph JSON to cai_graph_output/opengraph_cai_graph_output.json
```

The same stage-selective and IAM-behavior flags (`--expand-inherited`, `--include-all`, `--cond-eval`, the step-selective flags below) apply in CAI-file mode.

## OpenGraph Node Customize TLDR

Direct flags:

```bash
modules run process_og_node_color_images \
  --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes \
  --custom-node-auth-mode signature \
  --push-custom-node-attributes-token-id <TOKEN_ID> \
  --push-custom-node-attributes-token-key <TOKEN_KEY>
```

Example output:

```text
[*] custom-nodes sync complete: unchanged=42, updated=3, created=1
[*] Saved BloodHound signature credentials to opengraph_ui_config for optional future reuse.
```

Interactive walkthrough:

```text
(None:None)> modules run process_og_node_color_images
[*] No arguments supplied. Launching BloodHound custom-node sync setup.
[*] BloodHound custom-node URL (press Enter to use default: http://127.0.0.1:8080/api/v2/custom-nodes):
> Custom-node sync: choose auth mode
>> [1] Bearer JWT
>> [2] API key signature
> [3] Exit
> Choose an option: 2
> Choose a saved BloodHound API token or enter a new one:
>> [1] Saved Token ID: <TOKEN_ID> (http://127.0.0.1:8080/api/v2/custom-nodes)
>> [2] Enter a new API token ID/key
> [3] Exit
> Choose an option: 1
[*] custom-nodes sync complete: unchanged=46, updated=0, created=0
```

## Core Flags

| Flag | Purpose |
| --- | --- |
| `-o` / `--out <dir>` | Output **directory** for exported OpenGraph JSON (files written as `opengraph_<folder_name>.json` plus any split outputs) |
| `--cai-file <export>` | Build the graph directly from a Cloud Asset Inventory export file (NDJSON or JSON array) instead of SQLite; no prior enum/DB needed, export-only (not persisted). See [Build From a Cloud Asset Inventory Export File](#user-content-build-from-a-cloud-asset-inventory-export-file) |
| `--reset` | Clear existing OpenGraph rows before rebuild |
| `--use-existing-opengraph-db` | Skip the rebuild and re-export from already-persisted `opengraph_nodes`/`opengraph_edges` |
| `--include-all` | Keep broader IAM-derived edges (more complete, noisier output). Also surfaces `include_all_only` rules (currently `CAN_CREATE_SA_OIDC_TOKEN`). Does **not** reveal resource-only setIamPolicy edges — use `--include-resource-iam` |
| `--include-resource-iam` | Show the resource-only edges hidden by default: setIamPolicy on buckets/compute instances/KMS keys/Cloud Run services+jobs+functions, **and** the `ROLE_OWNER`/`ROLE_EDITOR` fan-out to non-identity resources. Hidden by default because reaching the attached SA still needs `actAs` (already captured by the `*_AS_SA` edges) |
| `--low-memory` | Stream the multi-permission (combo) edge pass rule-by-rule to lower peak memory on very large graphs. Output is byte-identical to a normal run; slightly slower. Only the combo pass is streamed |
| `--expand-inherited` | Expand inherited IAM scope fan-out across org/folder/project/resource hierarchy |
| `--cross-sa-project-allowed [PROJECT_ID ...]` | Model attack paths where the `actAs` SA lives in a **different** project than the compute resource (Cloud Run/Build/Scheduler). Off by default. Pass `all` to enable globally, or specific project IDs to limit scope. See [Cross-Project Service Account Usage](#user-content-cross-project-service-account-usage) |
| `--deny-policies` | Factor IAM v2 Deny Policies into the graph as a final filter — allow minus deny. Requires `enum_gcp_policy_bindings` to have collected deny policies |
| `--exclude-service-agents` | Drop service agent nodes and their edges from the output before persistence |
| `--cond-eval` | Turn on the conservative CEL-subset engine that narrows which resources/edges a *conditioned* grant reaches (recognised `resource.name`/`resource.type` predicates only; a half-understood condition is left un-narrowed, never dropped). See [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals). |
| `--edge-categories <CATEGORIES>` | Comma-separated edge categories to include from the edge rule file (default: `priv_escalation` only; plus `CAN_READ_SECRET_DATA`, which is always on via its `default_include` flag). Pass `all` to include every category. See [Edge Categories](#user-content-edge-categories) |

## Edge Categories

GCPwn's attack-path rules live in `gcpwn/mappings/og_defined_edges.json` and are split into named categories. **By default only `priv_escalation` is loaded**, plus the single `CAN_READ_SECRET_DATA` edge (which is flagged `default_include` in the rule file so it always rides along). The rest of `sensitive_resource_access`, and all of `storage_read_access`, are opt-in via `--edge-categories`.

| Category | Default? | Description |
| --- | --- | --- |
| `priv_escalation` | **Yes** | Privilege-escalation edges: IAM modification, SA impersonation, compute/serverless/ML code-execution-as-SA paths, and similar attack techniques that can move laterally or gain higher privilege |
| `sensitive_resource_access` | **No (opt-in)** — except `CAN_READ_SECRET_DATA`, which is always on | Direct data/secret-access edges. Only `CAN_READ_SECRET_DATA` (Secret Manager payload read) loads by default (via `default_include`); the rest are opt-in: API-key string retrieval, BigQuery table export + Storage Read API exfil, KMS decrypt/sign, Cloud SQL connect + SSL cert, DeveloperConnect git tokens, Workstation access tokens. See the full list in [Node/Edge Tables](OpenGraph-Node-Edge-Tables) |
| `storage_read_access` | No (opt-in) | Cloud Storage read-access edges: `CAN_READ_STORAGE_OBJECT` (requires `storage.objects.get` on a bucket). Off by default due to noise in large environments |

**Examples**

```
# Default — all priv-escalation edges + CAN_READ_SECRET_DATA (no flag needed)
modules run process_og_gcpwn_data --expand-inherited --out Bloodhound_Output

# Add the rest of the sensitive data-read edges (KMS, BigQuery, Cloud SQL, API keys, Workstations, DeveloperConnect)
modules run process_og_gcpwn_data --expand-inherited --edge-categories priv_escalation,sensitive_resource_access --out Bloodhound_Output

# Every category (also adds storage object-read edges — noisy in large orgs)
modules run process_og_gcpwn_data --expand-inherited --edge-categories all --out Bloodhound_Output
```

> Note: `--edge-categories priv_escalation` does **not** drop `CAN_READ_SECRET_DATA` — that edge is flagged `default_include` and loads regardless of the selected categories.

## Step-Selective Flags

If no step-selective flags are passed, all stages run.

| Flag | What It Runs |
| --- | --- |
| `--groups` | Users/groups mapping stage |
| `--iam-bindings` | IAM bindings stage |
| `--inferred-permissions` | Inferred-permissions stage |
| `--resource-expansion` | Resource-expansion stage |

## Cross-Project Service Account Usage

By default, GCPwn's OpenGraph only draws `actAs`-based attack paths (Cloud Run, Cloud Build, Cloud Scheduler) when the target service account is in the **same project** as the resource being created. This matches GCP's default constraint: `iam.disableCrossProjectServiceAccountUsage` is enforced at the project level, and most projects block it.

If that constraint has been **disabled** in a project, a principal with `iam.serviceAccounts.actAs` on a SA in project B can create a Cloud Run service in project A pinned to that SA. GCPwn will miss those paths unless you tell it cross-project usage is in play.

### The flag

```bash
# Allow cross-project paths for specific projects (recommended — avoids false positives)
modules run process_og_gcpwn_data --cross-sa-project-allowed proj-a proj-b

# Allow cross-project paths for every project in the workspace (use only if you know the constraint is off everywhere)
modules run process_og_gcpwn_data --cross-sa-project-allowed all
# or equivalently:
modules run process_og_gcpwn_data --cross-sa-project-allowed
```

Pass the project IDs of the **resource-hosting** projects (the ones where Cloud Run / Cloud Build / Scheduler jobs are created), not the SA's home project.

### How to check if it applies to a project

Run this against each project you want to verify:

```bash
gcloud resource-manager org-policies describe \
  iam.disableCrossProjectServiceAccountUsage \
  --project PROJECT_ID \
  --format="value(booleanPolicy.enforced)"
```

| Output | Meaning |
|--------|---------|
| `True` | Constraint is **enforced** — cross-project SA usage is blocked (default). Do NOT pass this project to `--cross-sa-project-allowed`. |
| `False` | Constraint is **disabled** — cross-project SA usage is allowed. Add this project ID to `--cross-sa-project-allowed`. |
| *(empty / not found)* | No project-level override; the constraint inherits from the folder or org. Check the parent. |

To check the org-level default:

```bash
gcloud resource-manager org-policies describe \
  iam.disableCrossProjectServiceAccountUsage \
  --organization ORG_ID \
  --format="value(booleanPolicy.enforced)"
```

### Example

Your workspace covers `proj-app` (hosts Cloud Run services) and `proj-shared-sa` (hosts service accounts). You suspect `proj-app` has the constraint disabled:

```bash
gcloud resource-manager org-policies describe \
  iam.disableCrossProjectServiceAccountUsage \
  --project proj-app \
  --format="value(booleanPolicy.enforced)"
# Returns: False  <-- cross-project SA usage is allowed in proj-app
```

Re-run OpenGraph with that project flagged:

```bash
modules run process_og_gcpwn_data --cross-sa-project-allowed proj-app
```

GCPwn will now include paths like:
```
attacker -> actAs -> sa@proj-shared-sa -> CREATE_CLOUDRUN_SERVICE_AS_SA -> proj-app
```
that would otherwise be hidden.

---

## Text-Based Path Analysis (No BloodHound UI)

If the BloodHound UI is too slow, or the exported graph is simply too large for it to load,
[`process_og_attack_paths`](Process-Module-Reference#user-content-process_og_attack_paths) answers the
same pathfinding questions as text, PMapper-style, straight from the JSON exported above.

It is a read-only consumer of that JSON -- it never rebuilds or changes the graph -- and it needs no
credentials, so it also works on a graph someone else collected and handed to you.

`--graph-json` accepts either the single exported `.json` file **or** a directory of split-JSON parts
(when you built with `--split-json-output`). On large graphs the tool prints progress to **stderr**
(`[*] Loading graph...`, `[*] Enumerating all paths...`, `    searching: N/BUDGET expansions`), so a long
run is visibly working, not stuck; `--json` keeps **stdout** a single parseable document.

```bash
# Build the graph (always --reset so you analyse only fresh data)
modules run process_og_gcpwn_data --reset --expand-inherited -o ./OUTPUT_DIR

# Who can reach roles/owner or roles/editor, shortest path first (the default)
modules run process_og_attack_paths --graph-json ./OUTPUT_DIR/opengraph_OUTPUT_DIR.json

# On a big org, start with the per-target rollup
modules run process_og_attack_paths --graph-json ./GRAPH.json --summary --exclude-service-agents

# Every way to reach roles/owner ON THE ORG ITSELF (not owner inherited into child projects)
modules run process_og_attack_paths --graph-json ./GRAPH.json \
  --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --all-paths

# Who can take over a specific service account (combo *_AS_SA chains included)
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-sa SA_NAME_SUBSTRING --all-paths

# Confirm what a selector matched before searching
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --list-targets

# Drop every path that runs through a known break-glass / benign pivot principal
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-kind GCPServiceAccount --all-paths --exclude-node BREAKGLASS_SA_SUBSTRING
```

### What the output looks like

All identifiers below are placeholders. Start with the per-target rollup (`--summary`) to see how many principals reach each target and how short the shortest path is:

```text
 RESULTS  49 path(s)  |  49 distinct principal(s)  |  3 target(s)
------------------------------------------------------------------------------
 TARGET SUMMARY
------------------------------------------------------------------------------
 Shortest  Principals   Paths  Target
        0          47      47  roles/owner on projects/111111111111 (My Project)
        1           1       1  roles/owner on projects/222222222222 (Target Project)
        1           1       1  roles/resourcemanager.folderAdmin on folders/333333333333 (Shared Folder)
```

Drop `--summary` to list the individual paths. Each path shows the source principal, the hop count, every edge it traverses, and — as the last line — the role it ends up holding. `[direct]` means the principal already holds the target (0 hops); the collapsed default folds binding/capability nodes into one line per logical hop and shows the roles each hop needs via `(via ...)`:

```text
------------------------------------------------------------------------------
 TARGET  roles/owner on projects/222222222222 (Target Project)
------------------------------------------------------------------------------
 3 principal(s) can reach this via 4 path(s); shortest = 0 hop(s)

 [direct] user:analyst@example.com  [holds roles/owner on projects/222222222222 (Target Project)]

 [1 hop ] serviceAccount:ci-runner@my-project.iam.gserviceaccount.com
        └─[CAN_CREATE_SA_ACCESS_TOKEN]─> serviceAccount:deploy-sa@my-project.iam.gserviceaccount.com  (via roles/iam.serviceAccountTokenCreator on projects/111111111111 (My Project))
        └─ holds roles/owner on projects/222222222222 (Target Project)

 [1 hop ] serviceAccount:ci-runner@my-project.iam.gserviceaccount.com
        └─[CREATE_COMPUTE_INSTANCE_AS_SA]─> serviceAccount:deploy-sa@my-project.iam.gserviceaccount.com  (via roles/compute.admin@project:my-project + roles/iam.serviceAccountUser@service-account:deploy-sa@my-project)
        └─ holds roles/owner on projects/222222222222 (Target Project)
```

Above, `ci-runner` doesn't hold owner directly — it can impersonate `deploy-sa` (which does) in two different ways: minting an access token (`CAN_CREATE_SA_ACCESS_TOKEN`) or creating a VM that runs as it (the multi-permission combo `CREATE_COMPUTE_INSTANCE_AS_SA`). Use `--expanded` to see every raw node/edge instead of the collapsed form.

When you target a **basic role**, the tool also surfaces principals who can *grant themselves* that role via setIamPolicy, and spells out the equivalence on the terminal line:

```text
 [direct] serviceAccount:iam-admin-sa@my-project.iam.gserviceaccount.com  [holds roles/resourcemanager.organizationAdmin on organizations/999999999999 -- can set this scope's IAM policy, thus able to grant themselves roles/owner (or any role)]
```

> **Where are my multi-permission (combo / `*_AS_SA`) paths?** A combo edge lands on a **service
> account** (you create a resource that *runs as* the SA). It **does** appear on a path to `roles/owner`
> when that SA in turn reaches owner — e.g. `attacker → CREATE_CLOUDRUN_SERVICE_AS_SA → serviceAccount →
> roles/owner` — and is absent only when the reachable SA doesn't lead to owner. If a query *to
> roles/owner* looks all single-permission, it's usually the **shortest-path-per-principal default**:
> it reports only the one shortest route per principal, so a short direct `ROLE_OWNER`/single-perm edge
> hides a longer combo route. Add **`--all-paths`** to see every route, including the combo ones. To
> enumerate *every* combo `*_AS_SA` chain regardless of where it ends, target the SAs directly:
> `--to-kind GCPServiceAccount --all-paths` (or `--to-sa <name>`).
>
> **"Can become owner" includes the setIamPolicy route automatically.** Becoming owner at a scope is
> really "can set that scope's IAM" — reaching the **scope resource** via `CAN_MODIFY_ORG_IAM` /
> `_FOLDER_IAM` / `_PROJECT_IAM` (or the `*_ACCESS_POLICY_BINDING_*` edges), not a literal `roles/owner`
> node. So when you target a **basic role** (`--to-role roles/owner` / `editor` / `viewer`),
> `process_og_attack_paths` also targets the bindings that can set that scope's IAM — you get **direct
> role holders *and* anyone who can grant themselves the role via setIamPolicy / policy-binding** in one
> query. (Editor-only reach is excluded — `roles/editor` can't `setIamPolicy`, so it can't grant owner.)
> You can still target the scope node directly with `--to-kind GCPOrganization` / `--to-node resource:ORG_NUMBER`
> if you want *every* principal that can reach the org node (including editor-level control).

See [Process Module Reference](Process-Module-Reference#user-content-process_og_attack_paths) for the
full flag list and annotated output.

## OpenGraph Reference Pages

- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- [OpenGraph - Default Priv Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode)
- [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
- [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
- [OpenGraph - Developer Reference](OpenGraph-Developer-Reference)
