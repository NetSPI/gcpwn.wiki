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

By default a bare `process_og_gcpwn_data` builds a high-signal **privilege-escalation graph**: `priv_escalation` rule edges + the collapsed `ROLE_OWNER`/`ROLE_EDITOR` edges + the single data-read edge `CAN_READ_SECRET_DATA`, with resource-only setIamPolicy edges and the owner/editor fan-out to non-identity resources trimmed so the graph stays about *who can become whom*. For the full derivation of exactly what is trimmed and why, see [OpenGraph - Default Priv Escalation Mode -> Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior). Everything else is opt-in via the knobs below.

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

> **"Rules evaluated" is not "edges graphed."** Startup prints e.g. `32 single-permission rules` / `52 combo rules` — the count of rules the matcher *ran*, not edges drawn. Six single-perm rules are resource-only setIamPolicy edges matched then trimmed unless `--include-resource-iam`. Full trimming logic: [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior).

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

### Identity, principal-set, and WIF expansion

Beyond the role@location model, the stage seeds extra identity and topology structure when the data is present. The full node/edge definitions and raw `principalSet://` URI shapes live on the Node/Edge Tables page; summarised here:

- **Workspace principals & super-admin edges.** If Workspace data is enumerated, `workspace_users` / `workspace_groups` / `group_memberships` seed `GoogleUser` / `GoogleGroup` / `MemberOf` nodes *first*, so IAM-derived principals merge into these richer nodes instead of staying generic `GCPPrincipal`. Each enumerated super-admin then emits add-only `CanImpersonate` + `CanResetPassword` edges to every other Workspace user (a no-op until admin-role data exists, so older graphs are byte-for-byte unchanged) — an attack path because `super-admin -> user -> GCP resource`. Definitions: [Node/Edge Tables -> Identity / Membership Edges](OpenGraph-Node-Edge-Tables#user-content-identity--membership-edges).
- **Service-account principal sets.** In resource-expansion mode each SA is linked via `MemberOfPrincipalSet` to its project/folder/organization `.../type/ServiceAccount` principal set. This is a current-membership snapshot — it changes on the next rebuild if projects move between folders/orgs. Details: [Node/Edge Tables -> Cloud Resource Manager ServiceAccount Principal Sets](OpenGraph-Node-Edge-Tables#user-content-cloud-resource-manager-serviceaccount-principal-sets).
- **Workload Identity pools/providers.** Pools, providers, and their `ExistsInProject` / `IdentityProviderInPool` / `FederatedPrincipalInPool` / `CanFederateWith` edges are built here, including no-condition broad-trust source nodes (`GitHubNoCondition`, `GitLabNoCondition`, ...), the recognized provider kinds, and selector-vs-provider mapping checks. Full shapes, selector URIs, provider-kind list, and the exposure badge: [Node/Edge Tables -> Workload Identity Pools and Providers](OpenGraph-Node-Edge-Tables#user-content-workload-identity-pools-and-providers).

Basic-role example:

```text
Alice --> roles/owner@project:A --> ROLE_OWNER --> Target Resources
```

Rather than emitting a long list of separate `CAN_*` edges for that same owner binding, default mode collapses those into `ROLE_OWNER` and preserves matched edge detail in edge properties. Collapse mechanics and the role->edge-type mapping: [Node/Edge Tables -> Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges).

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

`process_og_gcpwn_data --cai-file <export>` builds the graph **directly from a Cloud Asset Inventory (CAI) export file** (NDJSON or a JSON array) with **no prior enumeration and no workspace data** — a `CaiFileSource` maps CAI assets into the same tables the pipeline normally reads. The output is **export-only** (not persisted to `opengraph_nodes`/`opengraph_edges`), cannot be combined with `--use-existing-opengraph-db`, and honours the usual stage-selective and IAM flags (`--expand-inherited`, `--include-all`, `--cond-eval`, etc.). Pair with `-o`/`--out` for the output directory.

```bash
modules run process_og_gcpwn_data --cai-file cai_resource.json --out cai_graph_output
```

Full step-by-step — producing the CAI export with `gcloud` or the Console, then graphing it — is in [Common Use Cases -> Use Case 5: OpenGraph from a Cloud Asset Inventory Export File](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).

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

The [TLDR knob table](#user-content-tldr-whats-in-the-graph-and-which-knob-to-flip) above covers the behaviour-shaping flags (`--include-all`, `--include-resource-iam`, `--expand-inherited`, `--cond-eval`, `--deny-policies`, `--low-memory`, `--exclude-service-agents`). Output/rebuild control adds `-o`/`--out <dir>` (output directory), `--reset` (clear existing OpenGraph rows first), and `--use-existing-opengraph-db` (skip the rebuild and re-export persisted rows). The cross-project SA flag is covered in [Cross-Project Service Account Usage](#user-content-cross-project-service-account-usage); edge selection in [Edge Categories](#user-content-edge-categories).

The **authoritative per-flag reference** — every flag with its full description — lives in [Process Module Reference -> process_og_gcpwn_data](Process-Module-Reference#user-content-process_og_gcpwn_data).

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

<details>
<summary><strong>Gotchas: combo (<code>*_AS_SA</code>) paths and basic-role targeting</strong></summary>

- **Missing combo paths?** A combo edge lands on a **service account** (you create a resource that *runs as* it); it only appears on a path to `roles/owner` when that SA in turn reaches owner. If a `--to-role` query looks all single-permission, it is the **shortest-path-per-principal default** hiding a longer combo route — add `--all-paths`, or enumerate every `*_AS_SA` chain by targeting SAs directly with `--to-kind GCPServiceAccount --all-paths` (or `--to-sa <name>`).
- **Basic-role targets include the setIamPolicy route.** Becoming owner at a scope really means "can set that scope's IAM," so targeting `--to-role roles/owner`/`editor`/`viewer` also returns principals who can grant themselves the role via `CAN_MODIFY_ORG_IAM` / `_FOLDER_IAM` / `_PROJECT_IAM` (or `*_ACCESS_POLICY_BINDING_*`), not just literal role holders. (Editor-only reach is excluded — `roles/editor` can't setIamPolicy.) Target the scope node directly with `--to-kind GCPOrganization` / `--to-node resource:ORG_NUMBER` for *every* principal reaching it.

Full flag list and annotated output: [Process Module Reference -> process_og_attack_paths](Process-Module-Reference#user-content-process_og_attack_paths).

</details>

## OpenGraph Reference Pages

- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- [OpenGraph - Default Priv Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode)
- [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
- [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
- [OpenGraph - Developer Reference](OpenGraph-Developer-Reference)
