# OpenGraph Overview and Usage

OpenGraph turns the GCP data you enumerated into a BloodHound attack-path graph — a map of *who can escalate to whom*. New to GCPwn? Read [Getting Started](Getting-Started) first.

## Quick Start

Enumerate, build the graph, then (optionally) read the paths as text. Run these at the `gcpwn>` prompt:

```bash
# 1. Collect the identity + binding data the graph needs
modules run enum_all --modules iam,resource-manager
modules run enum_gcp_policy_bindings

# 2. Build the graph -> ./Bloodhound_Output/opengraph_Bloodhound_Output.json
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output

# 3. (optional) Ask "who can reach owner?" without opening BloodHound
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json
```

Two modules do the work:

- `process_og_gcpwn_data` — builds and exports the OpenGraph JSON.
- `process_og_node_color_images` — pushes custom node colors/icons to BloodHound.

## Table of Contents

- [TLDR: What's in the Graph (and Which Flag to Flip)](#user-content-tldr-whats-in-the-graph-and-which-flag-to-flip)
- [Graphing Strategy](#user-content-graphing-strategy)
- [Importing Data (Data Sources)](#user-content-importing-data-data-sources)
- [Main Command](#user-content-main-command)
- [Build From a Cloud Asset Inventory Export File](#user-content-build-from-a-cloud-asset-inventory-export-file)
- [OpenGraph Node Customize TLDR](#user-content-opengraph-node-customize-tldr)
- [Core Flags](#user-content-core-flags)
- [Pentesting with Limited Permissions](#user-content-pentesting-with-limited-permissions)
- [Edge Categories](#user-content-edge-categories)
- [Step-Selective Flags](#user-content-step-selective-flags)
- [Cross-Project Service Account Usage](#user-content-cross-project-service-account-usage)
- [Text-Based Path Analysis (No BloodHound UI)](#user-content-text-based-path-analysis-no-bloodhound-ui)
- [OpenGraph Reference Pages](#user-content-opengraph-reference-pages)

## TLDR: What's in the Graph (and Which Flag to Flip)

A bare `process_og_gcpwn_data` builds a high-signal **privilege-escalation graph** — the edges that answer *who can become whom*. You get the `priv_escalation` rule edges, the collapsed `ROLE_OWNER` / `ROLE_EDITOR` edges, and one data-read edge, `CAN_READ_SECRET_DATA`. Noisier edges (resource-only setIamPolicy, owner/editor fan-out to non-identity resources) are trimmed. Everything else is opt-in with the flags below.

```bash
# The default graph (no extra flags)
modules run process_og_gcpwn_data --reset --out Bloodhound_Output
```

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
| `--low-memory` | Streams the multi-permission (combo) edge pass rule-by-rule for lower peak RAM on very large graphs. Byte-identical output. |
| `--exclude-service-agents` | Drops Google-managed service-agent nodes + their edges. |
| `--add-context` | Opt into pre-condition checks (off by default). Pass tokens (`resource-metadata`, `target-perms`, `service-agent`, `all`) to enforce specific categories. Use after a thorough enum to tighten the graph (see [below](#user-content-pentesting-with-limited-permissions)). |

> **"Rules evaluated" is not "edges graphed."** Startup prints e.g. `32 single-permission rules` / `52 combo rules` — the count of rules the matcher *ran*, not edges drawn. Six single-perm rules are resource-only setIamPolicy edges, matched then trimmed unless `--include-resource-iam`. Full trimming logic: [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior).

## Graphing Strategy

Edges go to a `role@location` node instead of straight to the project. This keeps the graph honest about reach.

If User A has `compute.admin` and User B has `storage.admin` on the same project, drawing both straight to the project would imply both reach the same resources. Routing each through their own role-binding node fixes that:

```text
# Over-broad (wrong):
User A --> Project A --> Compute & Storage
User B --> Project A --> Compute & Storage

# Binding-scoped (what GCPwn draws):
User A --> compute_admin@project:A --> Compute Resources in Project A
User B --> storage_admin@project:A --> Storage Resources in Project A
```

Basic roles collapse into a single edge rather than a long list of `CAN_*` edges:

```text
Alice --> roles/owner@project:A --> ROLE_OWNER --> Target Resources
```

<details>
<summary><strong>Identity, principal-set, and WIF expansion (when the data is present)</strong></summary>

The graph seeds richer structures when the source data supports them:

- **Workspace identities** — if you enumerated Workspace, user/group/membership nodes are built first, so IAM principals merge into them. Each super-admin gets a take-over edge to every other Workspace user (`super-admin -> user -> GCP resource`).
- **Principal sets** — in resource-expansion mode each service account links to its project/folder/org principal set (a point-in-time snapshot; it can change if a project moves between folders/orgs).
- **Workload Identity federation** — pools, providers, and external sources (GitHub, GitLab, etc.) that can impersonate a service account; broad no-condition sources are flagged.

Exact node/edge shapes and the raw `principalSet://` URIs: [Node/Edge Tables](OpenGraph-Node-Edge-Tables). Collapse mechanics and the role-to-edge mapping: [Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges).

</details>

## Importing Data (Data Sources)

The graph is built from the same workspace tables (`iam_allow_policies`, `abstract_tree_hierarchy`, `iam_service_accounts`, SA keys, `cloudcompute_instances`, WIF pools/providers). You can fill those tables two ways — the resulting graph is identical.

**Source 1 — GCPwn enumeration (default).** Enumerate first; `process_og_gcpwn_data` reads the workspace SQLite tables with no extra flag. For just the IAM attack graph you only need identity + binding data:

```bash
modules run enum_all                                     # everything, or:
modules run enum_all --modules iam,resource-manager      # SAs, roles, hierarchy
modules run enum_gcp_policy_bindings                     # IAM bindings across services
modules run process_og_gcpwn_data --expand-inherited --out Bloodhound_Output
```

**Source 2 — a Cloud Asset Inventory (CAI) export.** CAI returns resources + IAM policies for a whole org/folder/project in one pull, often with lighter permissions than per-service enumeration. Three ways to get it:

| How you get CAI | Command(s) | Notes |
| --- | --- | --- |
| **In GCPwn** (into the native tables) | `modules run enum_asset_inventory --scope organizations/ORG_ID` (or `folders/ID` / `projects/ID`), then graph as Source 1 — or in one pass `modules run enum_all --modules asset-inventory` (alias `cai`) | Populates the same tables; graph persists to the workspace |
| **gcloud SDK** (to a file) | `gcloud asset export --organization ORG_ID --content-type resource --output-path gs://BUCKET/assets.json` (repeat with `--content-type iam-policy`), download the NDJSON, then `modules run process_og_gcpwn_data --cai-file assets.json` | Builds straight from the file — no enum, no DB |
| **Cloud Console UI** | Console → **Asset Inventory** → **Export** → pick **Resource** (and **IAM Policy**) → export to GCS (or BigQuery), download the NDJSON, then `--cai-file` it | Same as the SDK path |

> The in-GCPwn `enum_asset_inventory` path is opt-in inside `enum_all` (`--modules asset-inventory`) and writes to the shared tables, so OpenGraph then behaves exactly like Source 1. The `--cai-file` path is standalone (export-only, no workspace DB) — see [below](#user-content-build-from-a-cloud-asset-inventory-export-file).

## Main Command

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

<details>
<summary>Example output</summary>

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

</details>

## Build From a Cloud Asset Inventory Export File

Build straight from a CAI export file (NDJSON or JSON array) with **no prior enumeration and no workspace data**:

```bash
modules run process_og_gcpwn_data --cai-file cai_resource.json --out cai_graph_output
```

A `CaiFileSource` maps the CAI assets into the same tables the pipeline normally reads. The output is **export-only** (not saved to the `opengraph_*` tables), cannot combine with `--use-existing-opengraph-db`, and honours the usual stage-selective and IAM flags (`--expand-inherited`, `--include-all`, `--cond-eval`, etc.).

Full `gcloud asset export` → `--cai-file` recipe: [Common Use Cases → Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).

## OpenGraph Node Customize TLDR

Push custom node colors/icons to a running BloodHound. Supply the connection directly:

```bash
modules run process_og_node_color_images \
  --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes \
  --custom-node-auth-mode signature \
  --push-custom-node-attributes-token-id <TOKEN_ID> \
  --push-custom-node-attributes-token-key <TOKEN_KEY>
```

```text
[*] custom-nodes sync complete: unchanged=42, updated=3, created=1
[*] Saved BloodHound signature credentials to opengraph_ui_config for optional future reuse.
```

Or run it with no flags for an interactive setup (it reuses saved tokens):

```bash
modules run process_og_node_color_images
```

<details>
<summary>Interactive walkthrough</summary>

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

</details>

## Core Flags

Behaviour-shaping flags are in the [TLDR flag table](#user-content-tldr-whats-in-the-graph-and-which-flag-to-flip) above. Three more control output and rebuild:

- `-o` / `--out <dir>` — output directory.
- `--reset` — clear existing OpenGraph rows before building.
- `--use-existing-opengraph-db` — skip the rebuild and just re-export the saved rows.

```bash
# Wipe old rows and rebuild from scratch (the usual first run)
modules run process_og_gcpwn_data --reset --out Bloodhound_Output

# Re-export the already-built graph without rebuilding it
modules run process_og_gcpwn_data --use-existing-opengraph-db --out Bloodhound_Output
```

Every flag with its full description: [Process Module Reference → process_og_gcpwn_data](Process-Module-Reference#user-content-process_og_gcpwn_data).

## Context Checks and Graph Accuracy

Some edges have **pre-conditions** beyond the basic IAM permission check: for example, the Cloud Functions edge requires confirming that the Cloud Build SA has the minimum permissions, and the Dataflow edge checks whether the target SA holds a specific runtime permission. These properties are populated during enumeration; if you ran with limited access or skipped certain modules, the data may not be there.

By default, all pre-condition checks are **off** — edges emit based on IAM bindings alone, giving maximum coverage. Use `--add-context` to opt into one or more categories of stricter filtering:

| Token | What it enforces |
|---|---|
| `all` | All pre-conditions (equivalent to bare `--add-context`) |
| `resource-metadata` | Resource state/configuration flags (`has_node_sa`, `has_workload_pool`, `has_active_execution`) |
| `prereq-sa` | SA capability prerequisites required for the attack chain to work (`is_cf_build_capable`, `is_cf_v2_build_capable`, `is_im_sa_capable`) |
| `target-perms` | Target SA minimum permission checks (`target_requires_permissions`) |
| `service-agent` | Service agent configuration checks (`service_agent_requirements`) |

```bash
# Default — no checks, maximum edge coverage (may include false positives)
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output

# Enforce all checks after a thorough enum (fewer false positives)
modules run process_og_gcpwn_data --expand-inherited --reset --add-context all --out Bloodhound_Output

# Enforce only resource-metadata flags (you have node pool + build SA data but limited service-agent data)
modules run process_og_gcpwn_data --expand-inherited --reset --add-context resource-metadata --out Bloodhound_Output

# Enforce resource-metadata and target-perms but not service-agent
modules run process_og_gcpwn_data --expand-inherited --reset --add-context resource-metadata,target-perms --out Bloodhound_Output
```

**What the tokens enforce:**

- **`resource-metadata`** — resource state/configuration flags, e.g. `has_node_sa` (GKE node pool SA check), `has_workload_pool` (Workload Identity check), `has_active_execution` (Cloud Run Job active execution check).
- **`prereq-sa`** — SA capability prerequisites required for the exploitation chain, e.g. `is_cf_build_capable` (Cloud Functions V1 build SA check), `is_cf_v2_build_capable` (Cloud Functions V2 build SA check), `is_im_sa_capable` (Infrastructure Manager service agent actAs check).
- **`target-perms`** — `target_requires_permissions` filters, e.g. the Dataflow edge requires the target SA to hold `dataflow.jobs.get`, the Vertex KFP edge requires `aiplatform.metadataStores.get`.
- **`service-agent`** — `service_agent_requirements` checks: verifies that a GCP service agent (e.g. the Cloud Deploy or InfraManager service agent) holds the permissions it needs to execute the attack. For `auto_granted: false` agents, the edge is suppressed if no evidence of the grant was collected.

**What is never changed:**

- The core permission requirement (the attacker must still hold the IAM permissions).
- The `act_as` requirement (`iam.serviceAccounts.actAs` on the target SA).
- Scope and project checks.

> **Note:** With no `--add-context` tokens, the graph surfaces all *potential* paths — useful during a pentest or when enumeration was limited. Add tokens after a thorough enum to validate paths more rigorously; edges that fail a check are suppressed, not flagged.

For a full reference on each pre-condition category, its flags, and which edges use them, see [OpenGraph Context Checks](OpenGraph-Context-Checks).

## Edge Categories

Attack-path rules live in `gcpwn/mappings/og_defined_edges.json`, split into named categories. **By default only `priv_escalation` loads**, plus the single `CAN_READ_SECRET_DATA` edge (flagged `default_include`, so it always rides along). The rest are opt-in via `--edge-categories`.

```bash
# Default — priv_escalation edges + CAN_READ_SECRET_DATA (no flag needed)
modules run process_og_gcpwn_data --expand-inherited --out Bloodhound_Output

# Add the rest of the data-read edges (KMS, BigQuery, Cloud SQL, API keys, Workstations, DeveloperConnect)
modules run process_og_gcpwn_data --expand-inherited --edge-categories priv_escalation,sensitive_resource_access --out Bloodhound_Output

# Every category (also adds storage object-read edges — noisy in large orgs)
modules run process_og_gcpwn_data --expand-inherited --edge-categories all --out Bloodhound_Output
```

| Category | Default? | What's in it |
| --- | --- | --- |
| `priv_escalation` | **Yes** | Privilege-escalation edges: IAM modification, SA impersonation, compute/serverless/ML code-execution-as-SA paths, and similar lateral-movement/escalation techniques |
| `sensitive_resource_access` | **No (opt-in)** — except `CAN_READ_SECRET_DATA`, always on | Direct data/secret-access edges. Only `CAN_READ_SECRET_DATA` (Secret Manager payload read) loads by default; the rest are opt-in: API-key strings, BigQuery export + Storage Read API exfil, KMS decrypt/sign, Cloud SQL connect + SSL cert, DeveloperConnect git tokens, Workstation tokens. Full list: [Node/Edge Tables](OpenGraph-Node-Edge-Tables) |
| `storage_read_access` | No (opt-in) | Cloud Storage read edges: `CAN_READ_STORAGE_OBJECT` (needs `storage.objects.get`). Off by default due to noise in large environments |

## Step-Selective Flags

Pass one or more to rebuild only those stages; with none, all stages run.

```bash
# Rebuild only the IAM-bindings stage
modules run process_og_gcpwn_data --iam-bindings --out Bloodhound_Output
```

| Flag | What It Runs |
| --- | --- |
| `--groups` | Users/groups mapping stage |
| `--iam-bindings` | IAM bindings stage |
| `--inferred-permissions` | Inferred-permissions stage |
| `--resource-expansion` | Resource-expansion stage |

## Cross-Project Service Account Usage

```bash
# Allow cross-project actAs paths for specific resource-hosting projects (recommended)
modules run process_og_gcpwn_data --cross-sa-project-allowed proj-a proj-b
```

By default the graph only draws `actAs`-based paths (Cloud Run, Cloud Build, Cloud Scheduler) when the target service account lives in the **same project** as the resource being created. That matches GCP's default: the `iam.disableCrossProjectServiceAccountUsage` org policy blocks cross-project SA usage, and most projects leave it on.

If a project has that policy **disabled**, a principal with `iam.serviceAccounts.actAs` on a SA in project B can create a Cloud Run service in project A pinned to that SA. GCPwn misses those paths unless you flag the resource-hosting project.

```bash
# Allow cross-project paths for EVERY project (only if you know the policy is off everywhere)
modules run process_og_gcpwn_data --cross-sa-project-allowed all
# or equivalently:
modules run process_og_gcpwn_data --cross-sa-project-allowed
```

Pass the project IDs of the **resource-hosting** projects (where the Cloud Run / Build / Scheduler jobs are created), not the SA's home project.

### How to check if it applies to a project

```bash
gcloud resource-manager org-policies describe \
  iam.disableCrossProjectServiceAccountUsage \
  --project PROJECT_ID \
  --format="value(booleanPolicy.enforced)"
```

| Output | Meaning |
|--------|---------|
| `True` | **Enforced** — cross-project SA usage blocked (default). Do NOT pass this project to `--cross-sa-project-allowed`. |
| `False` | **Disabled** — cross-project SA usage allowed. Add this project ID to `--cross-sa-project-allowed`. |
| *(empty / not found)* | No project-level override; it inherits from the folder or org — check the parent. |

```bash
# Check the org-level default instead of a single project
gcloud resource-manager org-policies describe \
  iam.disableCrossProjectServiceAccountUsage \
  --organization ORG_ID \
  --format="value(booleanPolicy.enforced)"
```

<details>
<summary>Worked example</summary>

Your workspace covers `proj-app` (hosts Cloud Run services) and `proj-shared-sa` (hosts service accounts). You suspect `proj-app` has the policy disabled:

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

GCPwn now includes paths like this, which were otherwise hidden:

```text
attacker -> actAs -> sa@proj-shared-sa -> CREATE_CLOUDRUN_SERVICE_AS_SA -> proj-app
```

</details>

---

## Text-Based Path Analysis (No BloodHound UI)

When BloodHound is too slow, or the graph is too large to load, [`process_og_attack_paths`](Process-Module-Reference#user-content-process_og_attack_paths) answers the same pathfinding questions as text, PMapper-style, straight from the exported JSON.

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

# Drop every path through a known break-glass / benign pivot principal
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-kind GCPServiceAccount --all-paths --exclude-node BREAKGLASS_SA_SUBSTRING
```

It is **read-only** — it never rebuilds the graph — and needs **no credentials**, so it works on a graph someone else collected and handed you. `--graph-json` accepts either the single `.json` file **or** a directory of split-JSON parts (from `--split-json-output`). Progress prints to **stderr**; `--json` keeps **stdout** a single parseable document.

### What the output looks like

All identifiers below are placeholders. Start with `--summary` to see how many principals reach each target and how short the shortest path is:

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

Drop `--summary` to list individual paths. Each shows the source principal, the hop count, every edge traversed, and the role it ends up holding. `[direct]` means the principal already holds the target (0 hops):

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

Above, `ci-runner` doesn't hold owner directly — it can impersonate `deploy-sa` (which does) two ways: minting an access token (`CAN_CREATE_SA_ACCESS_TOKEN`) or creating a VM that runs as it (the combo `CREATE_COMPUTE_INSTANCE_AS_SA`). Use `--expanded` to see every raw node/edge instead of the collapsed form.

Targeting a **basic role** also surfaces principals who can *grant themselves* that role via setIamPolicy:

```text
 [direct] serviceAccount:iam-admin-sa@my-project.iam.gserviceaccount.com  [holds roles/resourcemanager.organizationAdmin on organizations/999999999999 -- can set this scope's IAM policy, thus able to grant themselves roles/owner (or any role)]
```

<details>
<summary><strong>Gotchas: combo (<code>*_AS_SA</code>) paths and basic-role targeting</strong></summary>

- **Missing combo paths?** A combo edge lands on a **service account** (you create a resource that *runs as* it); it only appears on a path to `roles/owner` when that SA in turn reaches owner. If a `--to-role` query looks all single-permission, it's the **shortest-path-per-principal default** hiding a longer combo route — add `--all-paths`, or enumerate every `*_AS_SA` chain by targeting SAs directly with `--to-kind GCPServiceAccount --all-paths` (or `--to-sa <name>`).
- **Basic-role targets include the setIamPolicy route.** Becoming owner at a scope means "can set that scope's IAM," so `--to-role roles/owner`/`editor`/`viewer` also returns principals who can grant themselves the role via `CAN_MODIFY_ORG_IAM` / `_FOLDER_IAM` / `_PROJECT_IAM` (or `*_ACCESS_POLICY_BINDING_*`), not just literal holders. (Editor-only reach is excluded — `roles/editor` can't setIamPolicy.) Target the scope node directly with `--to-kind GCPOrganization` / `--to-node resource:ORG_NUMBER` for *every* principal reaching it.

Full flag list and annotated output: [Process Module Reference → process_og_attack_paths](Process-Module-Reference#user-content-process_og_attack_paths).

</details>

## OpenGraph Reference Pages

- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- [OpenGraph - Default Priv Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode)
- [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
- [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
- [OpenGraph - Developer Reference](OpenGraph-Developer-Reference)
