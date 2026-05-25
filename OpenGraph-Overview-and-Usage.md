# OpenGraph Overview and Usage

If you are new to GCPwn, read [Getting Started](Getting-Started) first.

Use this section to build BloodHound-compatible OpenGraph output from enumerated GCP data.

TLDR module split:

- `process_og_gcpwn_data` builds and exports the OpenGraph JSON.
- `process_og_node_color_images` updates BloodHound custom node colors/icons.

## Table of Contents

- [Graphing Strategy](#graphing-strategy)
- [Main Command](#main-command)
- [OpenGraph Node Customize TLDR](#opengraph-node-customize-tldr)
- [Core Flags](#core-flags)
- [Step-Selective Flags](#step-selective-flags)
- [OpenGraph Reference Pages](#opengraph-reference-pages)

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

Service-account principal sets are also expanded in resource expansion mode:

```text
serviceAccount:<email>
  -> GCP_PRINCIPAL_SET
  -> principalSet://cloudresourcemanager.googleapis.com/projects/<PROJECT_NUMBER>/type/ServiceAccount
```

Equivalent principal-set membership expansion is emitted for folder and organization scopes as well.

This expansion is a current-membership snapshot based on the discovered resource hierarchy in the workspace. If projects move into or out of folders or organizations, the emitted principal-set membership will change on the next rebuild.

IAM Workload Identity Pools and Providers are also expanded in resource expansion mode:

```text
project -> EXISTS_IN_PROJECT -> workload identity pool
project -> EXISTS_IN_PROJECT -> workload identity provider
workload identity provider -> WIF_PROVIDER_IN_POOL -> workload identity pool
```

This is currently an inventory/topology layer. It helps blue teams see which pools and providers exist and how they are related before deeper federation-path logic is added.

If IAM bindings reference workload identity pool principals, OpenGraph also links those principal members back to their pool:

```text
principal://.../subject/<value>
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principalSet://.../group/<value>
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principalSet://.../attribute.<name>/<value>
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principalSet://.../*
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principal://.../kubernetes.serviceaccount.uid/<uid>
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principalSet://.../namespace/<namespace>
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

principalSet://.../kubernetes.cluster/https://container.googleapis.com/v1/projects/.../locations/.../clusters/...
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool

serviceAccount:<project_id>.svc.id.goog[<namespace>/<ksa>]  (legacy GKE format)
  -> WIF_PRINCIPAL_IN_POOL
  -> workload identity pool
```

Provider nodes are also enriched with attribute mappings and attribute conditions. If a provider has no attribute condition, OpenGraph emits a broad-trust source node such as `GitHubNoCondition` or `GitLabNoCondition`:

```text
GitHubNoCondition -> GCP_FEDERATION_POSSIBLE -> workload identity provider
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

## Main Command

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output.json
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
[*] Saved graph JSON to Bloodhound_Output.json
```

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
| `--out <path>` | Write exported OpenGraph JSON to a specific path |
| `--reset` | Clear existing OpenGraph rows before rebuild |
| `--include-all` | Keep broader IAM-derived edges (more complete, noisier output) |
| `--expand-inherited` | Expand inherited IAM scope fan-out across org/folder/project/resource hierarchy |
| `--cond-eval` | Conditional evaluation mode (currently pass-through behavior) |

## Step-Selective Flags

If no step-selective flags are passed, all stages run.

| Flag | What It Runs |
| --- | --- |
| `--groups` | Users/groups mapping stage |
| `--iam-bindings` | IAM bindings stage |
| `--inferred-permissions` | Inferred-permissions stage |
| `--resource-expansion` | Resource-expansion stage |

## OpenGraph Reference Pages

- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- [OpenGraph - Default Priv Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode)
- [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
- [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
