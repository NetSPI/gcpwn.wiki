# Enumeration Module Reference

If you are new to GCPwn, read [Getting Started](Getting-Started) first.

This page is the operator-facing catalog for all enumeration, orchestrator, and unauthenticated modules: what each module does and the custom flags it supports. For the post-enumeration processing modules, see [Process Module Reference](Process-Module-Reference).

## Table of Contents

- [High-Value Orchestrator Modules](#user-content-high-value-orchestrator-modules)
  - [enum_all](#user-content-enum_all)
  - [enum_gcp](#user-content-enum_gcp)
  - [enum_google_workspace](#user-content-enum_google_workspace)
  - [enum_gcp_policy_bindings](#user-content-enum_gcp_policy_bindings)
- [Enumeration Modules](#user-content-enumeration-modules)
  - [enum_agentplatform](#user-content-enum_agentplatform)
  - [enum_alloydb](#user-content-enum_alloydb)
  - [enum_apigateway](#user-content-enum_apigateway)
  - [enum_apikeys](#user-content-enum_apikeys)
  - [enum_appengine](#user-content-enum_appengine)
  - [enum_app_integration_resources](#user-content-enum_app_integration_resources)
  - [enum_artifactregistry](#user-content-enum_artifactregistry)
  - [enum_asset_inventory](#user-content-enum_asset_inventory)
  - [enum_batch](#user-content-enum_batch)
  - [enum_bigquery](#user-content-enum_bigquery)
  - [enum_bigqueryconnection](#user-content-enum_bigqueryconnection)
  - [enum_bigquerydatatransfer](#user-content-enum_bigquerydatatransfer)
  - [enum_bigtable](#user-content-enum_bigtable)
  - [enum_billing](#user-content-enum_billing)
  - [enum_cloudbuild](#user-content-enum_cloudbuild)
  - [enum_cloudcomposer](#user-content-enum_cloudcomposer)
  - [enum_cloudcompute_lb](#user-content-enum_cloudcompute_lb)
  - [enum_cloudcompute_network](#user-content-enum_cloudcompute_network)
  - [enum_cloudcompute_resources](#user-content-enum_cloudcompute_resources)
  - [enum_clouddeploy](#user-content-enum_clouddeploy)
  - [enum_clouddns](#user-content-enum_clouddns)
  - [enum_cloudfunctions](#user-content-enum_cloudfunctions)
  - [enum_cloudrun](#user-content-enum_cloudrun)
  - [enum_cloudscheduler](#user-content-enum_cloudscheduler)
  - [enum_cloudshell](#user-content-enum_cloudshell)
  - [enum_cloudsql](#user-content-enum_cloudsql)
  - [enum_cloudstorage](#user-content-enum_cloudstorage)
  - [enum_cloudtasks](#user-content-enum_cloudtasks)
  - [enum_cloudworkflows](#user-content-enum_cloudworkflows)
  - [enum_dataflow_core](#user-content-enum_dataflow_core)
  - [enum_dataflow_datapipelines](#user-content-enum_dataflow_datapipelines)
  - [enum_dataform](#user-content-enum_dataform)
  - [enum_datafusion_resources](#user-content-enum_datafusion_resources)
  - [enum_dataplex](#user-content-enum_dataplex)
  - [enum_dataproc](#user-content-enum_dataproc)
  - [enum_deploymentmanager](#user-content-enum_deploymentmanager)
  - [enum_developerconnect](#user-content-enum_developerconnect)
  - [enum_eventarc](#user-content-enum_eventarc)
  - [enum_firebase](#user-content-enum_firebase)
  - [enum_firestore](#user-content-enum_firestore)
  - [enum_gke](#user-content-enum_gke)
  - [enum_gkehub](#user-content-enum_gkehub)
  - [enum_iam](#user-content-enum_iam)
  - [enum_iap](#user-content-enum_iap)
  - [enum_inframanager](#user-content-enum_inframanager)
  - [enum_integration_connectors](#user-content-enum_integration_connectors)
  - [enum_kms](#user-content-enum_kms)
  - [enum_logging](#user-content-enum_logging)
  - [enum_managedkafka](#user-content-enum_managedkafka)
  - [enum_memorystore](#user-content-enum_memorystore)
  - [enum_notebooks](#user-content-enum_notebooks)
  - [enum_oracledatabase](#user-content-enum_oracledatabase)
  - [enum_orgpolicy](#user-content-enum_orgpolicy)
  - [enum_parametermanager](#user-content-enum_parametermanager)
  - [enum_privateca](#user-content-enum_privateca)
  - [enum_pubsub](#user-content-enum_pubsub)
  - [enum_resources](#user-content-enum_resources)
  - [enum_secretsmanager](#user-content-enum_secretsmanager)
  - [enum_securesourcemanager](#user-content-enum_securesourcemanager)
  - [enum_servicedirectory](#user-content-enum_servicedirectory)
  - [enum_serviceusage](#user-content-enum_serviceusage)
  - [enum_spanner](#user-content-enum_spanner)
  - [enum_storagetransfer](#user-content-enum_storagetransfer)
  - [enum_tpu](#user-content-enum_tpu)
  - [enum_vertex](#user-content-enum_vertex)
  - [enum_vmmigration_resources](#user-content-enum_vmmigration_resources)
  - [enum_vmwareengine](#user-content-enum_vmwareengine)
  - [enum_workstations](#user-content-enum_workstations)
- [Workspace Enumeration Modules](#user-content-workspace-enumeration-modules)
  - [enum_cloud_identity](#user-content-enum_cloud_identity)
  - [enum_admin_roles](#user-content-enum_admin_roles)
  - [enum_org_units](#user-content-enum_org_units)
  - [enum_domains](#user-content-enum_domains)
  - [enum_mobile_devices](#user-content-enum_mobile_devices)
  - [enum_oauth_tokens](#user-content-enum_oauth_tokens)
  - [enum_group_settings](#user-content-enum_group_settings)
  - [enum_data_transfers](#user-content-enum_data_transfers)
  - [enum_drive](#user-content-enum_drive)
- [Unauthenticated Modules](#user-content-unauthenticated-modules)
  - [unauth_apikey_enum_all_scopes](#user-content-unauth_apikey_enum_all_scopes)
  - [unauth_apikey_gemini_exploit](#user-content-unauth_apikey_gemini_exploit)
  - [unauth_apikey_vertex_exploit](#user-content-unauth_apikey_vertex_exploit)
  - [unauth_bucketbrute](#user-content-unauth_bucketbrute)
  - [unauth_functionbrute](#user-content-unauth_functionbrute)

## High-Value Orchestrator Modules

<a id="enum_all"></a>
### `enum_all`

- **Category:** `Enumeration`
- **Service Group:** `Everything`
- **What It Does:**
  - Runs GCPwn's cross-service enumeration workflow from a single module.
  - Supports deep IAM checks (`--iam`, `--all-permissions`) as part of the run.
  - Supports centralized download routing while collecting data.
  - Supports Resource Manager scoped-dive controls for org/folder/project IDs while still performing baseline Resource Manager discovery.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--modules` | **Pick which services to run** (comma/space separated tokens). Omit to run EVERY service. Accepts short names (`storage`, `iam`, `bq`, `gke`, `secrets`, `compute`, …) or full names (`cloud-storage`). Replaces the old per-service flags. | e.g. `--modules storage,iam gke` |
| `--dont-modules`, `--exclude-modules` | **Run everything EXCEPT** the named services (same tokens as `--modules`). Use alone to run all-but-a-few; if a service is named in both `--modules` and `--dont-modules`, exclusion wins. Composes with `--filter-enabled-services` and `--parallel-services`. | e.g. `--dont-modules storage,gke` |
| `--list-modules` | Print every `--modules` / `--dont-modules` service token (with aliases) and exit. | `store_true` |
| `--filter-enabled-services`, `--filter-enabled` | Probe each project's ENABLED APIs (serviceusage) ONCE, then enumerate ONLY the services whose API is enabled instead of brute-forcing all ~40. Falls back to running everything for a project when the probe is denied/empty. Composes with `--modules` (intersection). | `store_true` |
| `--skip-resource-manager`, `--no-enum-resources` | Skip Resource Manager discovery: do NOT (re-)enumerate projects/folders/orgs; reuse the already-cached hierarchy. Use when it is unchanged since a prior (slow) run. | `store_true` |
| `--parallel-services` | Enumerate services concurrently across projects with N workers (default `1` = sequential). Prints a resume token at start. | int, default `1` |
| `--resume` | Resume a prior `--parallel-services` run by its token: re-runs ONLY the units left incomplete. | token string |
| `--list-tokens` | List saved resume tokens (interrupted/failed parallel runs) and exit. | `store_true` |
| `--stop-on-denied` | **Speed knob:** on the FIRST 403 permission-denied in a service's region/zone fan-out, skip that service's remaining regions (treat like a disabled API) instead of probing every region. OFF by default (a denial in one region doesn't prove denial in another). | `store_true` |
| `--download-output` | Output directory for downloaded artifacts. | string path |
| `--threads` | Worker threads for region/zone fan-out. | int, default `4` |
| `--regions-list` | Regions in comma-separated format. | e.g. `us-central1,us-east1` |
| `--zones-list` | Zones in comma-separated format. | e.g. `us-central1-a,us-east1-b` |
| `--project-allowlist` | Resource Manager project ID scoped-dive filter (inline). | accepts space/comma-separated project IDs |
| `--project-allowlist-file` | Resource Manager project ID scoped-dive filter (file). | one ID per line |
| `--folder-allowlist` | Resource Manager folder ID scoped-dive filter (inline). | numeric IDs only; space/comma-separated |
| `--folder-allowlist-file` | Resource Manager folder ID scoped-dive filter (file). | numeric IDs only; one ID per line |
| `--org-allowlist` | Resource Manager organization ID scoped-dive filter (inline). | numeric IDs only; space/comma-separated |
| `--org-allowlist-file` | Resource Manager organization ID scoped-dive filter (file). | numeric IDs only; one ID per line |
| `--parent-allowlist-folder` | Parent folder scope constraint (inline). | numeric IDs only; intersects descendants with direct allowlist scope |
| `--parent-allowlist-folder-file` | Parent folder scope constraint (file). | numeric IDs only; one ID per line |
| `--parent-allowlist-org` | Parent organization scope constraint (inline). | numeric IDs only; intersects descendants with direct allowlist scope |
| `--parent-allowlist-org-file` | Parent organization scope constraint (file). | numeric IDs only; one ID per line |
| `--all-resource-permissions`, `--all-permissions` | For Resource Manager, pass full large permission test set. | alias pair, `dest=all_resource_permissions` |
| `--download` | Enable download token routing. | optional value, default token set when passed with no value |
| `--dont-download` | Exclude download tokens/categories from `--download`. | comma-separated |
| `--download-timeout` | Per-unit wall-clock cap (seconds) on downloads: skip the rest of a unit and move on once it is exceeded. **Per bucket** for Cloud Storage; **per download type, per project** for every other service. `0`/unset = unlimited. See [Downloads-to-Disk](Downloads-to-Disk). | int seconds, default `0` |
| `--download-google-drive` | **Opt-in** Google Drive in the Workspace phase: runs `enum_drive --all-users --download` (lists AND downloads Drive file *content* for every cached user). OFF by default so Drive files are never pulled by accident; separate from the GCP `--download` categories. | `store_true` |
| `--iam` | Execute `testIamPermissions` wherever applicable. | `store_true` |
| `--get` | Fetch deeper per-resource metadata where supported. | `store_true` |
| `--debug` | Enable debug logging. | `store_true` |
| `--asset-inventory` | **Opt-in** Cloud Asset Inventory scan (also selectable as `--modules asset-inventory` / alias `cai`). Additive: a bare `enum_all` SKIPS it; adding it runs everything PLUS it. | `store_true` |

Use `--modules` to pick which services to run (omit to run all). Tokens accept short aliases (`storage`, `iam`, `bq`, `gke`, `compute`, `secrets`, `rm`, …):

```bash
modules run enum_all --modules storage,iam gke   # run just these three
modules run enum_all --list-modules              # print all available tokens
```

Scoped-dive behavior notes:

- `enum_all` performs broad Resource Manager discovery by default. Pass `--no-enum-resources` (a.k.a. `--skip-resource-manager`) to skip it and reuse the already-cached hierarchy — handy when you've already enumerated projects/folders/orgs and nothing has changed.
- If no allowlist flags are provided, all discovered resources/projects are in scope.
- When any allowlist flag is provided (`--project-allowlist*`, `--folder-allowlist*`, `--org-allowlist*`), deeper Resource Manager actions (`--get`, `--iam`, recursive dive) are scoped to those IDs.
- If you provide one direct allowlist type (for example project allowlist only), the other resource types are treated as out of scope unless explicitly allowlisted.
- Parent allowlist flags (`--parent-allowlist-folder*`, `--parent-allowlist-org*`) apply descendant filtering (any nested depth). With direct allowlists present, effective scope is an intersection; with parent-only allowlists, scope becomes all descendants under those parents.
- When any allowlist flag is provided, non-Resource-Manager service modules are only executed for projects that resolve into the effective allowlist scope.
- Exception: `enum_gcp_policy_bindings` is still invoked once at the end of `enum_all` (final loop) to build policy-binding cache/output.
- `enum_all` runs GCP services plus a once-only Google **Workspace** phase at the end. `enum_gcp` is identical to `enum_all` but **without** the trailing Workspace phase; `enum_google_workspace` runs only the Workspace enumerators once (tenant-scoped, needs Workspace admin creds or service-account domain-wide delegation).
- `--asset-inventory` is **additive and opt-in**: a bare `enum_all` skips the (slow, org-wide) Cloud Asset Inventory scan; pass `--asset-inventory` to run everything else PLUS it.

**Example Module Commands**

```bash
# TLDR: Full baseline cross-service run with IAM checks
modules run enum_all --iam

# TLDR: Full baseline + broad permission brute checks at org/folder/project scope
modules run enum_all --iam --all-permissions

# TLDR: List every --modules service token (with aliases), then exit
modules run enum_all --list-modules

# TLDR: Run only compute + storage families with constrained regions
modules run enum_all --modules compute,storage --regions-list us-central1

# TLDR: Run just IAM + Cloud Storage + GKE (short tokens; comma OR space separated)
modules run enum_all --modules iam,storage gke

# TLDR: Only enumerate services whose API is actually ENABLED (probe serviceusage first)
modules run enum_all --iam --filter-enabled-services

# TLDR: Reuse the cached project/folder/org hierarchy (skip Resource Manager re-discovery)
modules run enum_all --iam --no-enum-resources

# TLDR: Speed up a broad run by short-circuiting a service's regions on the first 403 denial
modules run enum_all --iam --stop-on-denied

# TLDR: Enable download routing, but exclude large content buckets
modules run enum_all --download --dont-download buckets

# TLDR: Download everything, but time-box each unit (per bucket / per download type) to 90s
modules run enum_all --download --download-timeout 90

# TLDR: Keep broad Resource Manager discovery but scope deep dive to selected IDs
modules run enum_all --modules resource-manager --iam --get --project-allowlist-file projects.txt --folder-allowlist 123456789012 --org-allowlist-file org_ids.txt

# TLDR: Scope to descendants under parent folders/orgs
modules run enum_all --parent-allowlist-folder-file parent_folders.txt --parent-allowlist-org 123456789012

# TLDR: Run everything PLUS the opt-in Cloud Asset Inventory scan
modules run enum_all --iam --asset-inventory

# TLDR: GCP only, no trailing Google Workspace phase
modules run enum_gcp --iam

# TLDR: Google Workspace tenant-scoped enumeration only
modules run enum_google_workspace --impersonate admin@WORKSPACE_NAME
```

<a id="enum_gcp"></a>
### `enum_gcp`

GCP-only sibling of [`enum_all`](#user-content-enum_all): identical service coverage, allowlist
scoping, download routing, and `--parallel-services` / `--resume` / `--list-tokens`
behavior, but **without** the trailing once-only Google Workspace phase. Reach for
`enum_gcp` when your credentials are GCP-only (most service-account keys) so you
don't spend a phase probing Workspace APIs you can't reach. Every `enum_all` flag
above applies here unchanged.

**Example Module Commands**

```bash
# TLDR: Full GCP baseline with IAM checks (no Workspace phase)
modules run enum_gcp --iam

# TLDR: Fan services out across projects with 5 workers (resumable by token)
modules run enum_gcp --iam --parallel-services 5

# TLDR: List saved run tokens (interrupted runs) so you can pick one to resume
modules run enum_gcp --list-tokens

# TLDR: Resume a specific interrupted run by its token
modules run enum_gcp --parallel-services 5 --resume 20260101120000
```

<a id="enum_google_workspace"></a>
### `enum_google_workspace`

Runs only the Google **Workspace** enumerators (Cloud Identity + Admin SDK
Directory), once, tenant-scoped — the same phase `enum_all` appends at the end,
exposed as a standalone module. Requires Workspace admin credentials or a service
account with domain-wide delegation (`--impersonate <admin@domain>`); ordinary GCP
service-account keys have no Workspace access and this will no-op for them. It is
tenant-scoped (not per-project), so run it once per workspace.

**Example Module Commands**

```bash
# TLDR: Enumerate the Workspace tenant via domain-wide delegation
modules run enum_google_workspace --impersonate admin@WORKSPACE_NAME
```

<a id="enum_gcp_policy_bindings"></a>
### `enum_gcp_policy_bindings`

- **Category:** `Enumeration`
- **Service Group:** `Everything`
- **What It Does:**
  - Collects IAM allow-policy bindings (`getIamPolicy`) across the discovered resource tree.
  - Also enumerates **IAM deny policies** (IAM v2 Policies API) for each org/folder/project scope into `iam_deny_policies` — see [IAM Enumeration & Analysis Workflow](IAM-Enumeration-and-Analysis-Workflow#iam-deny-policies).
  - Reads from cached workspace resource tables; previously enumerated resources can still be included.
  - Uses Cloud Asset Inventory when available.
  - Falls back to per-service APIs for Storage, BigQuery, Compute, Functions, Secrets, KMS, Run, Pub/Sub, Service Directory, Cloud Tasks, and Artifact Registry.

Cache behavior note:
- `enum_all` allowlists control which service modules run, but `enum_gcp_policy_bindings` operates on cached resources already in the workspace DB.
- If you previously enumerated resources outside the current allowlist, those resources can still be included when `enum_gcp_policy_bindings` runs.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--ensure-tree` | If hierarchy data is missing, run Resource Manager collection first. | `store_true` |
| `--no-ensure-tree` | Never run Resource Manager here; use only the already-cached hierarchy. Set automatically by `enum_all --no-enum-resources`. | `store_true` |
| `--resource-manager` | Enumerate org/folder/project IAM policies. | `store_true`; service filter |
| `--storage` | Enumerate Cloud Storage bucket IAM policies. | `store_true`; service filter |
| `--bigquery` | Enumerate BigQuery dataset IAM policies. | `store_true`; service filter |
| `--functions` | Enumerate Cloud Functions IAM policies. | `store_true`; service filter |
| `--compute` | Enumerate Compute Engine instance IAM policies. | `store_true`; service filter |
| `--service-accounts` | Enumerate service account IAM policies. | `store_true`; service filter |
| `--secrets` | Enumerate Secret Manager IAM policies. | `store_true`; service filter |
| `--cloud-run` | Enumerate Cloud Run service/job IAM policies. | `store_true`; service filter |
| `--cloud-tasks` | Enumerate Cloud Tasks queue IAM policies. | `store_true`; service filter |
| `--artifact-registry` | Enumerate Artifact Registry repository IAM policies. | `store_true`; service filter |
| `--cloud-kms` | Enumerate KMS keyring/cryptokey IAM policies. | `store_true`; service filter |
| `--pubsub` | Enumerate Pub/Sub topic/subscription/snapshot/schema IAM policies. | `store_true`; service filter |
| `--service-directory` | Enumerate Service Directory namespace/service IAM policies. | `store_true`; service filter |
| `-v`, `--debug` | Enable low-level debug logging. | `store_true` |

**Example Module Commands**

```bash
# TLDR: Enumerate IAM policies across all supported services
modules run enum_gcp_policy_bindings

# TLDR: Ensure hierarchy exists first, then collect only selected services
modules run enum_gcp_policy_bindings --ensure-tree --resource-manager --storage --bigquery

# TLDR: Focus on service-account and Cloud Run policy surfaces with debug logging
modules run enum_gcp_policy_bindings --service-accounts --cloud-run --debug
```

> Process modules (`process_gcp_iam_bindings`, `process_og_gcpwn_data`, `process_og_node_color_images`) have moved to [Process Module Reference](Process-Module-Reference).

## Enumeration Modules

Every module runs three ways:

- **In the REPL:** `modules run <module_name> [flags]`
- **Non-interactive drive-through (authenticated):** `gcpwn --module <module_name> --workspace WORKSPACE_NAME --cred CRED_NAME [project selector] [flags]` — see [Non-Interactive Runs](Authentication-Reference#non-interactive-runs---module).
- **Non-interactive (unauthenticated):** `gcpwn --module <unauth_module> [flags]`

Flags shared across most enumeration modules:

- **Project scope:** `--project-id` / `--project-ids` / `--project-id-file`, `--current-project`, or `--all-projects`.
- **Region/zone scope:** `--all-regions` / `--all-zones`, or `--regions-list` / `--zones-list` (comma lists), or `--regions-file` / `--zones-file`.
- **`--get`** hydrate full per-resource detail; **`--iam`** run `testIamPermissions` per resource; **`--download`** save fetched payloads/loot to disk (module-specific); **`-v` / `--debug`** verbose.
- **Component selectors** (`--<component>`) limit an enumerator to specific resource types; omit to run all.

**Resuming a long run (token-based):** the long enumerators — `enum_all` / `enum_gcp` (with `--parallel-services N`), `enum_gcp_policy_bindings`, and `enum_google_workspace` — record each completed work unit in a workspace-scoped ledger keyed by a per-run **token**, printed at the start of every run (e.g. `[*] Run token: 20260710131846`). A plain re-run **starts from the beginning** (fresh token). To continue an interrupted run instead, pass **`--resume <token>`** — it re-runs only the units that token left incomplete. Unit granularity: `(project, service)` for enum_all/enum_gcp, per service-group for `enum_gcp_policy_bindings`, per enumerator for `enum_google_workspace`.

> The examples below use `WORKSPACE_NAME`, `CRED_NAME`, and `PROJECT_ID` as placeholders — substitute your own workspace/credential/project names.

#### `enum_agentplatform`

- **Service Group:** `AgentPlatform`
- **What It Does:** Enumerates Vertex AI (aiplatform) resources — datasets, endpoints, models, featurestores and their entity types, feature groups/online stores/views, reasoning engines, and notebook runtime templates. Offensive angle: inventories ML/AI assets (training data, deployed models, agent reasoning engines) and can test IAM permissions against them for access and potential model/data theft.
- **Key Flags:** Component selectors `--datasets`, `--endpoints`, `--models`, `--featurestores`, `--entity-types`, `--feature-groups`, `--feature-online-stores`, `--feature-views`, `--reasoning-engines`, `--notebook-runtime-templates` (resources are `global`-scoped); `--iam` (TestIamPermissions; endpoints unsupported); `--get`; `--debug`. Run `modules run enum_agentplatform -h` for full options.
- **Example:**
  ```bash
  modules run enum_agentplatform --datasets --models --reasoning-engines --iam
  gcpwn --module enum_agentplatform --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --datasets --models --reasoning-engines --iam
  ```

#### `enum_alloydb`

- **Service Group:** `AlloyDB`
- **What It Does:** Enumerates AlloyDB clusters and their instances across locations. Offensive angle: inventories managed PostgreSQL-compatible clusters/instances (and their network/config metadata) for data-access reconnaissance.
- **Key Flags:** Component selectors `--clusters` (manual-id `--cluster-ids`, `LOCATION/CLUSTER_ID`), `--instances` (manual-id `--instance-ids`, `LOCATION/CLUSTER_ID/INSTANCE_ID`); region/location scope `--all-regions` | `--regions-list us-central1` | `--regions-file`; `--get`; `--debug`. No `--iam` support. Run `modules run enum_alloydb -h` for full options.
- **Example:**
  ```bash
  modules run enum_alloydb --clusters --instances --regions-list us-central1
  gcpwn --module enum_alloydb --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --clusters --instances --regions-list us-central1
  ```

#### `enum_apigateway`

- **Service Group:** `API Gateway`
- **What It Does:** Enumerates API Gateway APIs, gateways, and API configs (via GAPIC list/get) and can download the OpenAPI documents embedded in each config; the offensive angle is surfacing gateway hostnames/managed services and each config's `gateway_service_account` (the identity the deployed gateway runs as).
- **Key Flags:** Component selectors `--apis` / `--gateways` / `--configs` (default: all); gateways are region-scoped via `--all-regions` | `--regions-list` | `--regions-file`; `--get` (hydrate full payloads), `--iam` (TestIamPermissions on gateways/APIs/configs), `--download` (write config OpenAPI docs to loot, implies `--get`); manual id args `--api-ids` / `--gateway-ids` / `--config-ids`. Run `modules run enum_apigateway -h` for full options.
- **Example:**
  ```bash
  modules run enum_apigateway --gateways --configs --all-regions --iam --download
  gcpwn --module enum_apigateway --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --gateways --configs --all-regions --iam --download
  ```

#### `enum_apikeys`

- **Service Group:** `API Keys`
- **What It Does:** Enumerates project API Keys (api_keys_v2 list/get) and can retrieve/persist each key's secret `key_string` via getKeyString; the offensive angle is recovering usable API key secrets for downstream unauthenticated abuse (Maps/Gemini/Vertex).
- **Key Flags:** Component selector `--keys` (default); `--include-key-string` (fetch sensitive secret strings, implies `--get`); `--download` (write captured key strings to loot files, implies `--get`); `--get` (hydrate key payload); manual id arg `--key-ids` (short `my-key` or full `projects/.../keys/KEY_ID`). Run `modules run enum_apikeys -h` for full options.
- **Example:**
  ```bash
  modules run enum_apikeys --keys --include-key-string --download
  gcpwn --module enum_apikeys --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --keys --include-key-string --download
  ```

#### `enum_appengine`

- **Service Group:** `App Engine`
- **What It Does:** Enumerates the App Engine hierarchy (the per-project application singleton, services, versions, and running instances) via appengine_admin_v1; the offensive angle is exposing deployed runtimes/environments, traffic splits, and the VM instances backing each version.
- **Key Flags:** Component selectors `--app` / `--services` / `--versions` / `--instances` (versions nest under services, instances under versions; default: all); `--get` (hydrate full payloads); manual id args `--app-name` / `--service-ids` / `--version-ids` / `--instance-ids` (no `--iam` — IAM unsupported here). Run `modules run enum_appengine -h` for full options.
- **Example:**
  ```bash
  modules run enum_appengine --services --versions --instances --get
  gcpwn --module enum_appengine --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --services --versions --instances --get
  ```

#### `enum_app_integration_resources`

- **Service Group:** `Application Integration`
- **What It Does:** Enumerates Application Integration integrations across regions and flags any carrying a non-default `runAsServiceAccount` as privilege-escalation candidates (see `exploit_app_integration_as_sa`). `--versions` fetches version details per integration; `--download` writes the full version JSON to loot.
- **Key Flags:** Component selector `--integrations` (default); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--versions` (fetch integration versions); `--download` (download full version JSON, implies `--versions`); `--get`; `--iam`. Run `modules run enum_app_integration_resources -h` for full options.
- **Example:**
  ```bash
  modules run enum_app_integration_resources --integrations --all-regions --versions
  gcpwn --module enum_app_integration_resources --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --integrations --all-regions --versions
  ```

#### `enum_artifactregistry`

- **Service Group:** `Artifact Registry`
- **What It Does:** Enumerates Artifact Registry repositories, packages, and versions (plus typed Docker/Python/npm/Maven/apt/yum listings) and can download artifact file bytes from the registry; the offensive angle is pulling published packages/images (potential source, secrets, or supply-chain footholds) out of the loot directory.
- **Key Flags:** Core selectors `--repositories` / `--packages` / `--versions`; optional typed selectors `--docker-images` / `--python-packages` / `--npm-packages` / `--maven-artifacts` / `--apt-artifacts` / `--yum-artifacts`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--download[=SCOPE]` (comma-list or `all`; Docker is references-only), `--limit`, `--get`, `--iam` (repositories), `--threads`; manual inputs `--repository-ids` (LOCATION/ID), `--repository-names` / `--repository-names-file` (full names), `--package-names`. Run `modules run enum_artifactregistry -h` for full options.
- **Example:**
  ```bash
  modules run enum_artifactregistry --repositories --all-regions --iam --download all --threads 5
  gcpwn --module enum_artifactregistry --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --repositories --all-regions --iam --download all --threads 5
  ```

#### `enum_asset_inventory`

- **Service Group:** `Cloud Asset Inventory`
- **What It Does:** Runs a single Cloud Asset Inventory `list_assets` scan (RESOURCE + IAM_POLICY) over a project/folder/org scope and fans the results into the shared workspace tables (iam_allow_policies, abstract_tree_hierarchy, service accounts/keys/roles, compute instances, WIF pools/providers) — a force-multiplier that feeds OpenGraph and a fallback when per-service enum is denied but `cloudasset.*` is granted.
- **Key Flags:** `--scope projects/<id>|folders/<id>|organizations/<id>` (default current project); `--asset-types compute.googleapis.com/Instance,...` comma-separated filter; `-v/--debug`. No component/region flags. Run `modules run enum_asset_inventory -h` for full options.
- **Example:**
  ```bash
  modules run enum_asset_inventory --scope organizations/1234567890
  gcpwn --module enum_asset_inventory --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --scope organizations/1234567890
  ```

#### `enum_batch`

- **Service Group:** `Batch`
- **What It Does:** Enumerates Cloud Batch jobs per project+location (batch_v1 list/get, read-only) and can download the runnable script command text embedded in each job's task groups; the offensive angle is reading job definitions/inline scripts that may contain credentials or sensitive commands.
- **Key Flags:** Component selector `--jobs` (default); region scope `--all-regions` (wildcard location `-`) | `--regions-list` | `--regions-file`; `--download` (write per-job runnable script text to loot, implies `--get`), `--get`, `--debug` (no `--iam`). Run `modules run enum_batch -h` for full options.
- **Example:**
  ```bash
  modules run enum_batch --jobs --regions-list us-central1 --download
  gcpwn --module enum_batch --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --jobs --regions-list us-central1 --download
  ```

#### `enum_bigquery`

- **Service Group:** `BigQuery`
- **What It Does:** Enumerates BigQuery datasets, tables, and routines (UDFs/procedures) and can bulk-download full table contents to JSONL loot files; the offensive angle is dumping sensitive table data (`bigquery.tables.getData`) and reviewing routine definitions.
- **Key Flags:** Component selectors `--datasets` / `--tables` / `--routines` (nest under datasets; default: all); `--download[=table]` (stream table rows to JSONL, forces `--tables`+`--get`), `--download-limit N` (cap tables, 0 = unlimited), `--get`, `--iam` (TestIamPermissions on tables/routines); manual id args `--dataset-ids` (`project.dataset`), `--table-ids` (`project.dataset.table`), `--routine-ids` (`project.dataset.routine`). Run `modules run enum_bigquery -h` for full options.
- **Example:**
  ```bash
  modules run enum_bigquery --datasets --tables --iam --download table --download-limit 5
  gcpwn --module enum_bigquery --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --datasets --tables --iam --download table --download-limit 5
  ```

#### `enum_bigqueryconnection`

- **Service Group:** `BigQuery Connection`
- **What It Does:** Enumerates BigQuery external data connections across regions — Cloud SQL, Cloud Resource (acts-as a SA), AWS S3/Redshift, Azure Blob Storage, and Spark connections. Surfaces the `serviceAccount` field each connection impersonates, making this a recon tool for cross-cloud SA chains and actAs lateral movement paths.
- **Key Flags:** `--connections` (component selector); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--connection-ids` / `--connection-ids-file` (manual ids as `LOCATION/CONNECTION_ID`); `--iam`; `--get`. Run `modules run enum_bigqueryconnection -h` for full options.
- **Example:**
  ```bash
  modules run enum_bigqueryconnection --connections --all-regions --iam
  gcpwn --module enum_bigqueryconnection --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --connections --all-regions --iam
  ```

#### `enum_bigquerydatatransfer`

- **Service Group:** `BigQuery Data Transfer`
- **What It Does:** Enumerates BigQuery Data Transfer Service transfer configs (bigquery_datatransfer_v1), surfacing recon-rich metadata: `data_source_id` (what external data is pulled), `destination_dataset_id` (where it lands), `schedule`, and `owner_info.email` (as whom). Reveals cross-system data flows and the owning identity.
- **Key Flags:** `--transfer-configs` (component selector), `--config-ids LOCATION/CONFIG_ID` (manual ids), region scope via `--all-regions | --regions-list us-central1 | --regions-file <path>`, `--get`. No `--iam` (the GAPIC client exposes no testIamPermissions). Run `modules run enum_bigquerydatatransfer -h` for full options.
- **Example:**
  ```bash
  modules run enum_bigquerydatatransfer --transfer-configs --regions-list us-central1 --get
  gcpwn --module enum_bigquerydatatransfer --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --transfer-configs --regions-list us-central1 --get
  ```

#### `enum_bigtable`

- **Service Group:** `Bigtable`
- **What It Does:** Enumerates Cloud Bigtable instances, tables, backups (swept across all clusters), and authorized views via the admin v2 clients (read-only); the offensive angle is mapping data stores plus recoverable backups and probing instance/table permissions.
- **Key Flags:** Component selectors `--instances` / `--tables` / `--backups` / `--authorized-views` (tables/backups nest under instances, authorized-views under tables; default: all); `--iam` (TestIamPermissions on instances and tables), `--get`, `--debug`. Run `modules run enum_bigtable -h` for full options.
- **Example:**
  ```bash
  modules run enum_bigtable --instances --tables --backups --iam
  gcpwn --module enum_bigtable --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --tables --backups --iam
  ```

#### `enum_billing`

- **Service Group:** `Cloud Billing`
- **What It Does:** Lists accessible (global, non-project-scoped) Cloud Billing accounts with a best-effort IAM admin member list per account, plus the current project's billing link/enabled state — surfacing billing admins who can attach/move project billing as a quiet privilege path.
- **Key Flags:** `-v/--debug` only (no component/region/iam flags). Run `modules run enum_billing -h` for full options.
- **Example:**
  ```bash
  modules run enum_billing
  gcpwn --module enum_billing --workspace WORKSPACE_NAME --cred CRED_NAME --current-project
  ```

#### `enum_cloudbuild`

- **Service Group:** `Cloud Build`
- **What It Does:** Enumerates Cloud Build triggers, recent builds, and repository connections across regions. Build/trigger configs expose the service account builds run as and often leak secrets/source in build steps, which the `--download` build/step summaries capture for review.
- **Key Flags:** Component selectors `--triggers` / `--builds` / `--connections`; manual ids `--trigger-ids` / `--build-ids` / `--connection-ids`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--page-size` (builds); `--get`; `--iam` (connections only); `--download [build]` with `--download-limit`. Run `modules run enum_cloudbuild -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudbuild --builds --all-regions --download --download-limit 20
  gcpwn --module enum_cloudbuild --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --builds --all-regions --download --download-limit 20
  ```

#### `enum_cloudcomposer`

- **Service Group:** `Cloud Composer`
- **What It Does:** Read-only enumeration of Cloud Composer (managed Airflow) environments per region. Environment configs reveal the runtime service account, GKE/network wiring, and Airflow settings; `--download` writes each environment's config to disk for offense review.
- **Key Flags:** Component selector `--environments`; region scope `--all-regions` (wildcard `-`) | `--regions-list` | `--regions-file`; `--get`; `--download`. Run `modules run enum_cloudcomposer -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudcomposer --environments --regions-list us-central1 --download
  gcpwn --module enum_cloudcomposer --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --environments --regions-list us-central1 --download
  ```

#### `enum_cloudcompute_lb`

- **Service Group:** `Compute`
- **What It Does:** Enumerates Compute Engine load-balancing surfaces — backend buckets/services, forwarding rules, URL maps, and target proxies. The offensive angle is discovering public-facing entry points and how front-end rules map to back-end services.
- **Key Flags:** Region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`, `--iam`, `--threads` (parallelism). Run `modules run enum_cloudcompute_lb -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudcompute_lb --all-regions --iam
  gcpwn --module enum_cloudcompute_lb --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --all-regions --iam
  ```

#### `enum_cloudcompute_network`

- **Service Group:** `Compute`
- **What It Does:** Enumerates Compute Engine networking — VPC networks, subnetworks, firewall rules, routers/NAT, VPN gateways/tunnels, peerings, and interconnect attachments. The offensive angle is mapping reachability and exposed surfaces (open firewall rules, external IPs) across the environment.
- **Key Flags:** Region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`, `--iam`, `--threads` (parallelism). Run `modules run enum_cloudcompute_network -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudcompute_network --all-regions --iam --threads 5
  gcpwn --module enum_cloudcompute_network --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --all-regions --iam
  ```

#### `enum_cloudcompute_resources`

- **Service Group:** `Compute`
- **What It Does:** Enumerates the core Compute Engine resource plane — projects, instances, disks, images, snapshots, machine images, node groups, reservations, and instance groups. The offensive angle is that each instance exposes its attached service account and metadata, and you can pull serial-port output or take a screenshot of a running VM.
- **Key Flags:** Broad scope `--all-regions` / `--all-zones`; targeted `--regions-list` / `--zones-list` (+ `-file` variants); `--instance-names` / `--instance-names-file` (instance targeting); `--get`, `--iam`; artifact capture `--download-serial` (serial console output) and `--take-screenshot`; `--output`. Run `modules run enum_cloudcompute_resources -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudcompute_resources --all-zones --iam --get --download-serial
  gcpwn --module enum_cloudcompute_resources --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --all-zones --iam --get
  ```

#### `enum_clouddeploy`

- **Service Group:** `Cloud Deploy`
- **What It Does:** Enumerates Cloud Deploy delivery pipelines and targets (deploy_v1), recording each target's destination runtime (gke/run/anthos/...) and its ExecutionConfig `service_account`. Rollouts run as that SA, so a principal able to modify targets/pipelines gains a deploy-as-SA primitive.
- **Key Flags:** Component selectors `--delivery-pipelines` / `--targets`, manual ids `--pipeline-ids LOCATION/PIPELINE_ID` / `--target-ids LOCATION/TARGET_ID`, region scope via `--all-regions | --regions-list us-central1 | --regions-file <path>`, `--get`, `--iam` (per-resource testIamPermissions). Run `modules run enum_clouddeploy -h` for full options.
- **Example:**
  ```bash
  modules run enum_clouddeploy --targets --regions-list us-central1 --iam
  gcpwn --module enum_clouddeploy --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --targets --regions-list us-central1 --iam
  ```

#### `enum_clouddns`

- **Service Group:** `Cloud DNS`
- **What It Does:** Enumerates Cloud DNS managed zones (project-scoped) and their record sets. Record sets map internal hostnames/IPs and can surface dangling records for subdomain takeover; `--download` writes per-zone CSV-style record files.
- **Key Flags:** Component selectors `--zones` / `--record-sets`; manual `--zone-names`; `--record-type` filter (A/CNAME/TXT); `--get`; `--iam` (zones); `--download`. Run `modules run enum_clouddns -h` for full options.
- **Example:**
  ```bash
  modules run enum_clouddns --zones --record-sets --record-type A --download
  gcpwn --module enum_clouddns --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --zones --record-sets --record-type A --download
  ```

#### `enum_cloudfunctions`

- **Service Group:** `Cloud Functions`
- **What It Does:** Enumerates Cloud Functions (v1/v2) across regions, capturing each function's runtime service account, HTTPS trigger URL, and state. `--download` pulls the deployed source bundle.
- **Key Flags:** Component selector `--functions`; manual `--function-names`; region scope `--v1-regions` / `--v2-regions` / `--v1v2-regions` | `--regions-list` | `--regions-file`; `--get`; `--iam`; `--download` (source bundles, `--output` dir). Run `modules run enum_cloudfunctions -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudfunctions --functions --v1v2-regions --download
  gcpwn --module enum_cloudfunctions --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --functions --v1v2-regions --download
  ```

#### `enum_cloudrun`

- **Service Group:** `Cloud Run`
- **What It Does:** Enumerates Cloud Run services and jobs across regions, exposing each workload's runtime service account and trigger URL. `--download` lists+gets service revisions and writes their ENV YAML (`run.revisions.list`/`get`), which frequently leaks secrets and config.
- **Key Flags:** Component selectors `--services` / `--jobs`; manual `--service-ids` / `--job-ids`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`; `--iam` (services and jobs); `--download` (revision ENV YAML). Run `modules run enum_cloudrun -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudrun --services --jobs --all-regions --download
  gcpwn --module enum_cloudrun --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --services --jobs --all-regions --download
  ```

#### `enum_cloudscheduler`

- **Service Group:** `Cloud Scheduler`
- **What It Does:** Enumerates Cloud Scheduler jobs across locations, capturing each job's target and the service account email it authenticates as. Offensive angle: scheduler jobs run as a service account and fire HTTP/Pub/Sub targets, so a hijacked job can invoke arbitrary endpoints with that SA's identity.
- **Key Flags:** Component selector `--jobs` with manual-id arg `--job-ids` (`LOCATION/JOB_ID` or full name); region/location scope `--all-regions` | `--regions-list us-central1,europe-west1` | `--regions-file`; `--get`; `--debug`. No `--iam` support. Run `modules run enum_cloudscheduler -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudscheduler --jobs --regions-list us-central1
  gcpwn --module enum_cloudscheduler --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --jobs --regions-list us-central1
  ```

#### `enum_cloudshell`

- **Service Group:** `Cloud Shell`
- **What It Does:** Fetches the caller's Cloud Shell environment metadata: state, Docker image, SSH public keys, and proxy/host info. Cloud Shell is per-user — service-account credentials typically return 404/403 (handled gracefully). Useful when operating as a human OAuth token to inventory persistent Cloud Shell state.
- **Key Flags:** `--environment` (resource name to query, default: `users/me/environments/default`); `-v/--debug`. Run `modules run enum_cloudshell -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudshell
  gcpwn --module enum_cloudshell --workspace WORKSPACE_NAME --cred CRED_NAME --current-project
  ```

#### `enum_cloudsql`

- **Service Group:** `Cloud SQL`
- **What It Does:** Enumerates Cloud SQL instances (project-scoped) and their databases and users, plus post-processed connection and config views over cached instances. Surfaces DB users, public-IP/authorized-network exposure, and connection details for direct database access.
- **Key Flags:** Component selectors `--instances` / `--databases` / `--users`; view flags `--connections` / `--configs`; manual `--instance-names`; `--get`. Run `modules run enum_cloudsql -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudsql --instances --databases --users --connections --configs
  gcpwn --module enum_cloudsql --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --databases --users --connections --configs
  ```

#### `enum_cloudstorage`

- **Service Group:** `Cloud Storage`
- **What It Does:** Enumerates Cloud Storage HMAC keys, buckets, and their blobs (standard API or HMAC/XML access mode), and can download blob contents. HMAC key secrets and bucket contents are prime loot; recovered HMAC credentials enable S3-compatible bucket access outside normal IAM.
- **Key Flags:** Component selectors `--hmac-keys` / `--buckets` / `--blobs`; manual `--access-keys` / `--bucket-names` / `--blob-names`(`-file`); HMAC access via `--access-id` + `--hmac-secret` (and `--list-hmac-secrets`); `--get`; `--iam` (buckets); `--download` with `--output` / `--file-size` / `--good-regex` / `--time-limit` / `--threads`. Run `modules run enum_cloudstorage -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudstorage --buckets --blobs --download --good-regex '.*\.(env|json|pem)$' --output loot/
  gcpwn --module enum_cloudstorage --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --buckets --blobs --download --good-regex '.*\.(env|json|pem)$' --output loot/
  ```

#### `enum_cloudtasks`

- **Service Group:** `Cloud Tasks`
- **What It Does:** Enumerates Cloud Tasks queues and the tasks within them per project+location, with optional download of each HTTP/App Engine task's request payload; the offensive angle is that tasks carry target URLs, headers, bodies, and the OIDC/OAuth service account a queue dispatches requests as.
- **Key Flags:** Component selectors `--queues` / `--tasks` (tasks nest under queues); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`, `--iam`, `--download` (task request bodies to loot), `--output`; manual `--queue-ids` / `--queue-ids-file`. Run `modules run enum_cloudtasks -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudtasks --queues --tasks --all-regions --iam --download
  gcpwn --module enum_cloudtasks --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --queues --tasks --all-regions --iam
  ```

#### `enum_cloudworkflows`

- **Service Group:** `Cloud Workflows`
- **What It Does:** Enumerates Cloud Workflows workflows across locations, capturing state, revision, call log level, CMEK key, and the service account each workflow runs as. Offensive angle: a workflow executes as its `service_account`, so control over a workflow yields that SA's identity for privilege escalation/lateral movement.
- **Key Flags:** Component selector `--workflows` with manual-id arg `--workflow-ids` (`LOCATION/WORKFLOW_ID` or full name); region/location scope `--all-regions` | `--regions-list us-central1` | `--regions-file`; `--get`; `--debug`. No `--iam` support. Run `modules run enum_cloudworkflows -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloudworkflows --workflows --regions-list us-central1
  gcpwn --module enum_cloudworkflows --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --workflows --regions-list us-central1
  ```

#### `enum_dataflow_core`

- **Service Group:** `Dataflow`
- **What It Does:** Enumerates Dataflow jobs per region, capturing each job's worker service account (`environment.service_account_email`) — the identity pipeline workers run as and an impersonation/priv-esc target — along with job type and current state. Run standalone or via the `dataflow` token in `enum_all` (which also runs `enum_dataflow_datapipelines`).
- **Key Flags:** `--jobs` component selector; region scope `--all-regions` | `--regions-list us-central1` | `--regions-file <file>`; `-v/--debug` (`supports_get=False`, `supports_iam=False`). Run `modules run enum_dataflow_core -h` for full options.
- **Example:**
  ```bash
  modules run enum_dataflow_core --jobs --all-regions
  gcpwn --module enum_dataflow_core --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --jobs --all-regions
  ```

#### `enum_dataflow_datapipelines`

- **Service Group:** `Dataflow`
- **What It Does:** Enumerates Cloud Data Pipelines (datapipelines.googleapis.com) — a managed scheduling layer that dispatches Dataflow jobs on a cron. Pipelines that specify a non-default `workerServiceAccount` are PE candidates: the dispatched Dataflow job runs as that SA. Run standalone or via the `dataflow` token in `enum_all` (which also runs `enum_dataflow_core`).
- **Key Flags:** `--pipelines` component selector; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--iam` (TestIamPermissions on pipelines); `-v/--debug`. No `--get` support. Run `modules run enum_dataflow_datapipelines -h` for full options.
- **Example:**
  ```bash
  modules run enum_dataflow_datapipelines --pipelines --all-regions --iam
  gcpwn --module enum_dataflow_datapipelines --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --pipelines --all-regions --iam
  ```

#### `enum_dataform`

- **Service Group:** `Dataform`
- **What It Does:** Enumerates Dataform repositories, workspaces, and workflow configs per region. Each workflow config captures the `cron_schedule`, `release_config`, and Dataform compilation settings. Offensive angle: repositories expose SQL transformation logic and may contain embedded credentials; workflow configs reveal automation schedules.
- **Key Flags:** Component selectors `--repositories` / `--workspaces` / `--workflow-configs`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--iam` (repositories and workspaces); `--get`. Run `modules run enum_dataform -h` for full options.
- **Example:**
  ```bash
  modules run enum_dataform --repositories --workspaces --all-regions --iam
  gcpwn --module enum_dataform --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --repositories --workspaces --all-regions --iam
  ```

#### `enum_datafusion_resources`

- **Service Group:** `Cloud Data Fusion`
- **What It Does:** Enumerates Cloud Data Fusion (managed Apache Spark/Hadoop ETL) instances per region. Captures instance state, type, and API endpoint URI. No IAM support at the GAPIC level.
- **Key Flags:** Component selector `--instances`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`. Run `modules run enum_datafusion_resources -h` for full options.
- **Example:**
  ```bash
  modules run enum_datafusion_resources --instances --all-regions
  gcpwn --module enum_datafusion_resources --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --all-regions
  ```

#### `enum_dataplex`

- **Service Group:** `Knowledge Catalog (formerly Dataplex)`
- **What It Does:** Enumerates Knowledge Catalog lakes and tasks per region. Tasks capture the `service_account` they run as inside Dataproc Serverless — a key priv-esc target for `exploit_dataplex_as_sa`.
- **Key Flags:** `--lakes` / `--tasks` component selectors; region scope `--all-regions` | `--regions-list us-central1,us-east4` | `--regions-file <file>`; `--get`; manual ids `--lake-ids LOCATION/LAKE_ID` / `--task-ids LOCATION/LAKE_ID/TASK_ID`. Run `modules run enum_dataplex -h` for full options.
- **Example:**
  ```bash
  modules run enum_dataplex --lakes --tasks --all-regions
  gcpwn --module enum_dataplex --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --lakes --tasks --all-regions
  ```

#### `enum_dataproc`

- **Service Group:** `Dataproc`
- **What It Does:** Enumerates Dataproc clusters and Dataproc Serverless batches per region, capturing the service account each runs as (`gce_cluster_config.service_account` / `execution_config.service_account`) — the impersonation/priv-esc target for jobs submitted to them.
- **Key Flags:** `--clusters` / `--batches` component selectors; region scope `--all-regions` | `--regions-list us-central1,us-east1` | `--regions-file <file>`; `-v/--debug` (components have `supports_get=False`, `supports_iam=False`). Run `modules run enum_dataproc -h` for full options.
- **Example:**
  ```bash
  modules run enum_dataproc --clusters --batches --all-regions
  gcpwn --module enum_dataproc --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --clusters --batches --all-regions
  ```

#### `enum_deploymentmanager`

- **Service Group:** `Deployment Manager`
- **What It Does:** Enumerates Cloud Deployment Manager deployments (project-scoped), capturing each deployment's name, state, manifest, and insert/update timestamps. `--download` writes each deployment's manifest YAML/Jinja2 template to disk for review — templates often contain SA references and resource configs.
- **Key Flags:** Component selector `--deployments`; `--download` (save manifest YAML/Jinja2 template per deployment); `--get`. No `--iam` support. Run `modules run enum_deploymentmanager -h` for full options.
- **Example:**
  ```bash
  modules run enum_deploymentmanager --deployments --download
  gcpwn --module enum_deploymentmanager --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --deployments --download
  ```

#### `enum_developerconnect`

- **Service Group:** `Developer Connect`
- **What It Does:** Enumerates Developer Connect OAuth connections (GitHub, GitLab, Bitbucket, SSM) and their linked Git repository links. Each repository link can vend short-lived R/W or R/O OAuth tokens (`fetchReadWriteToken` / `fetchReadToken`) — the sensitive edge `READ_DEVELOPERCONNECT_GIT_TOKEN` and `READ_DEVELOPERCONNECT_GIT_READ_TOKEN` fire when the caller holds those permissions.
- **Key Flags:** `--connections`; `--repo-links` (repository links under each connection); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--connection-ids` / `--connection-ids-file`; `--iam`; `--get`. Run `modules run enum_developerconnect -h` for full options.
- **Example:**
  ```bash
  modules run enum_developerconnect --connections --repo-links --all-regions --iam
  gcpwn --module enum_developerconnect --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --connections --repo-links --all-regions --iam
  ```

#### `enum_eventarc`

- **Service Group:** `Eventarc`
- **What It Does:** Enumerates Eventarc triggers per region, capturing each trigger's `service_account` — the identity a trigger invokes its destination as — plus its event filters/destination, surfacing an impersonation/priv-esc target.
- **Key Flags:** `--triggers` component selector; region scope `--all-regions` | `--regions-list us-central1,europe-west1` | `--regions-file <file>`; `--get`; manual ids `--trigger-ids LOCATION/TRIGGER_ID`. Run `modules run enum_eventarc -h` for full options.
- **Example:**
  ```bash
  modules run enum_eventarc --triggers --all-regions
  gcpwn --module enum_eventarc --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --triggers --all-regions
  ```

#### `enum_firebase`

- **Service Group:** `Firebase App Hosting`
- **What It Does:** Enumerates Firebase App Hosting backends per region. Captures each backend's state, service account, build config, and traffic split. Offensive angle: inventories Firebase-deployed workloads and their runtime identities.
- **Key Flags:** Component selector `--backends`; location scope `--location <region>` (single region) | `--all-locations` (all known regions, default); `--iam` (TestIamPermissions); `--get`. Run `modules run enum_firebase -h` for full options.
- **Example:**
  ```bash
  modules run enum_firebase --backends --all-locations
  gcpwn --module enum_firebase --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --backends --all-locations
  ```

#### `enum_firestore`

- **Service Group:** `Firestore`
- **What It Does:** Enumerates Firestore databases and top-level collections (and optionally security-rules metadata) for the current project, and can download collection documents. Exposes app data and rule misconfigurations that may permit unauthorized reads/writes.
- **Key Flags:** Component selectors `--databases`/`--collections` (default: all), `--rules` (security rules metadata), manual `--database-ids`/`--database-ids-file`, `--download` (fetch collection documents; implies `--collections`), `--download-limit N` (0 = unlimited), `--get`, `-v/--debug`. Run `modules run enum_firestore -h` for full options.
- **Example:**
  ```bash
  modules run enum_firestore --databases --rules --get
  gcpwn --module enum_firestore --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --databases --rules --get
  ```

#### `enum_gke`

- **Service Group:** `GKE`
- **What It Does:** Enumerates GKE (Container API) clusters and their node pools per location. Reveals cluster config and the node-pool service accounts / metadata that are common Kubernetes-to-GCP privilege-escalation footholds.
- **Key Flags:** Component selectors `--clusters`/`--node-pools` (default: all), region scope `--all-regions` | `--regions-list <csv>` | `--regions-file <file>`, manual `--cluster-names` (LOCATION/CLUSTER_ID or full name) / `--node-pool-names`, `--get`, `-v/--debug`. Run `modules run enum_gke -h` for full options.
- **Example:**
  ```bash
  modules run enum_gke --clusters --node-pools --regions-list us-central1
  gcpwn --module enum_gke --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --clusters --node-pools --regions-list us-central1
  ```

#### `enum_gkehub`

- **Service Group:** `GKE Hub`
- **What It Does:** Enumerates GKE Hub (Fleet) memberships, scopes, and RBAC role bindings. Fleet memberships are the enrolled clusters; scopes group memberships into logical namespaces; RBAC bindings grant cluster-level access. Useful for mapping lateral movement paths from fleet-admin permissions to workloads across all enrolled clusters.
- **Key Flags:** `--memberships`; `--scopes`; `--rbac-bindings` (requires `--scopes`); `--iam`; `--get`. Note: memberships use `locations/-` for a single global call (no region fan-out needed). Run `modules run enum_gkehub -h` for full options.
- **Example:**
  ```bash
  modules run enum_gkehub --memberships --scopes --rbac-bindings --iam
  gcpwn --module enum_gkehub --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --memberships --scopes --rbac-bindings --iam
  ```

#### `enum_iam`

- **Service Group:** `IAM`
- **What It Does:** Enumerates IAM service accounts (and per-SA keys), custom roles (project AND resolved-org scope), and Workload Identity Federation pools/providers — the SA principals and keys here are prime targets for impersonation/key theft, and WIF providers reveal external trust relationships. Optionally runs TestIamPermissions on service accounts.
- **Key Flags:** Component selectors `--service-accounts`/`--custom-roles`/`--pools`/`--providers` (default all); manual ids `--sa-account-names` (`projects/<pid>/serviceAccounts/<email>`), `--role-names`/`--role-names-file`; `--project`/`--org` to scope custom-role enumeration; `--iam` (TestIamPermissions on SAs); `--get` (fetch full SA keys / role definitions); `-v/--debug`. Run `modules run enum_iam -h` for full options.
- **Example:**
  ```bash
  modules run enum_iam --service-accounts --get --iam
  gcpwn --module enum_iam --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --service-accounts --get --iam
  ```

#### `enum_iap`

- **Service Group:** `Identity-Aware Proxy`
- **What It Does:** Finds GCE instances accessible via IAP TCP tunnel and flags those running non-default service accounts as IAP tunnel privilege-escalation candidates. Also checks for IAP-specific firewall rules (35.235.240.0/20 → tcp:22) at the project level.
- **Key Flags:** Component selector `--instances`; `--zone <zone>` (restrict to a specific zone; default: all zones); `-v/--debug`. No `--iam` or `--get` support. Run `modules run enum_iap -h` for full options.
- **Example:**
  ```bash
  modules run enum_iap --instances
  gcpwn --module enum_iap --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances
  ```

#### `enum_inframanager`

- **Service Group:** `Infrastructure Manager`
- **What It Does:** Enumerates Infra Manager (Infrastructure Manager / `config.googleapis.com`) deployments across regions, recording each deployment's ID, location, service account, GCS source, and current state. Offensive angle: each deployment shows which SA the Terraform runner uses — a principal with `config.deployments.create` + `iam.serviceAccounts.actAs` can create a new deployment that runs attacker-controlled Terraform as that SA (see `exploit_inframanager_as_sa`).
- **Key Flags:** Component selector `--deployments`; region scope `--all-regions` | `--regions-list us-central1` | `--regions-file`; `--get`; `--iam` (TestIamPermissions on deployments); `--debug`. Run `modules run enum_inframanager -h` for full options.
- **Example:**
  ```bash
  modules run enum_inframanager --deployments --all-regions --iam
  gcpwn --module enum_inframanager --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --deployments --all-regions --iam
  ```

#### `enum_integration_connectors`

- **Service Group:** `Integration Connectors`
- **What It Does:** Enumerates Integration Connector connections across regions, recording connector type, state, and the `serviceAccount` each connection runs as. `--download` fetches the full connection JSON per connection (including `authConfig`) for credential and config review. Offensive angle: connector service accounts can be impersonated if you have `iam.serviceAccounts.actAs`.
- **Key Flags:** Component selector `--connections`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--iam` (TestIamPermissions); `--download` (save full connection JSON per connection); `--get`. Run `modules run enum_integration_connectors -h` for full options.
- **Example:**
  ```bash
  modules run enum_integration_connectors --connections --all-regions --iam
  gcpwn --module enum_integration_connectors --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --connections --all-regions --iam
  ```

#### `enum_kms`

- **Service Group:** `Cloud KMS`
- **What It Does:** Enumerates the Cloud KMS hierarchy per region: keyrings, then crypto keys, then key versions. Discovered keys plus IAM checks reveal encrypt/decrypt/sign reach, a path to decrypting protected data or escalating via key-level bindings.
- **Key Flags:** Component selectors `--keyrings` / `--keys` / `--versions`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`; `--iam` (keyrings and keys). Run `modules run enum_kms -h` for full options.
- **Example:**
  ```bash
  modules run enum_kms --keyrings --keys --versions --all-regions --iam
  gcpwn --module enum_kms --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --keyrings --keys --versions --all-regions --iam
  ```

#### `enum_logging`

- **Service Group:** `Cloud Logging`
- **What It Does:** Lists the project's log 'groups' — sinks (with their export destination and `writer_identity` SA), log buckets, log names, and log-based metrics — and can optionally download the newest entries per log to JSON, exposing exfil paths (sink writer SAs) and sensitive log content.
- **Key Flags:** `--download` (fetch recent entries instead of just listing) with `--download-limit N` (default 1000, per log), `--logs name1,name2` to target specific logs, `--output <dir>`; `-v/--debug`. Run `modules run enum_logging -h` for full options.
- **Example:**
  ```bash
  modules run enum_logging --download --download-limit 500
  gcpwn --module enum_logging --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --download --download-limit 500
  ```

#### `enum_managedkafka`

- **Service Group:** `Managed Kafka`
- **What It Does:** Enumerates Google Cloud Managed Service for Apache Kafka clusters, topics, and consumer groups per region. Reveals Kafka infrastructure topology — cluster configs, topic partition counts, and which consumer groups are active. Useful for assessing data stream access and SA-level Kafka permissions.
- **Key Flags:** `--clusters`; `--topics` (requires `--clusters`); `--consumer-groups` (requires `--clusters`); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--iam`; `--get`. Run `modules run enum_managedkafka -h` for full options.
- **Example:**
  ```bash
  modules run enum_managedkafka --clusters --topics --consumer-groups --all-regions --iam
  gcpwn --module enum_managedkafka --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --clusters --topics --consumer-groups --all-regions
  ```

#### `enum_memorystore`

- **Service Group:** `Memorystore`
- **What It Does:** Enumerates Memorystore for Redis instances (`redis_v1`) and Redis Clusters (distinct `redis_cluster_v1` API) across regions, capturing host/port, state, and — notably — `auth_enabled` and the actual `auth_string`, exposing usable Redis credentials and reachable endpoints.
- **Key Flags:** Component selectors `--instances`/`--clusters` (default both); region scope `--all-regions` | `--regions-list r1,r2` | `--regions-file <file>`; manual ids `--redis-instance-names` (`projects/<pid>/locations/<loc>/instances/<name>`), `--redis-cluster-names` (`LOCATION/CLUSTER_ID` or full path); `--get`; `-v/--debug`. Run `modules run enum_memorystore -h` for full options.
- **Example:**
  ```bash
  modules run enum_memorystore --instances --regions-list us-central1
  gcpwn --module enum_memorystore --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --regions-list us-central1
  ```

#### `enum_notebooks`

- **Service Group:** `Vertex AI Workbench`
- **What It Does:** Enumerates Vertex AI Workbench instances (notebooks_v2), capturing each instance's `proxy_uri`, creator, and — the key offensive signal — the run-as service account from `gce_setup.service_accounts[0].email`. A principal who can create/update/SSH/proxy into an instance effectively acts as that SA.
- **Key Flags:** `--instances` (component selector), `--instance-ids LOCATION/INSTANCE_ID` (manual ids), region scope via `--all-regions | --regions-list us-central1,us-east1 | --regions-file <path>`, `--get`, `--iam` (per-instance testIamPermissions). Run `modules run enum_notebooks -h` for full options.
- **Example:**
  ```bash
  modules run enum_notebooks --instances --regions-list us-central1 --iam
  gcpwn --module enum_notebooks --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --regions-list us-central1 --iam
  ```

#### `enum_oracledatabase`

- **Service Group:** `Oracle Database`
- **What It Does:** Enumerates Oracle Database@Google Cloud resources: Autonomous Databases, Exadata infrastructures, and VM clusters per region. Surfaces database connection strings and the catalogued sensitive-access technique `GENERATE_ORACLE_AUTONOMOUS_DB_WALLET` (generates an mTLS wallet that grants direct DB access; catalogued as a technique, not emitted as an OpenGraph edge). Useful for assessing cross-cloud data paths and SA permissions on Oracle infra.
- **Key Flags:** `--autonomous-databases`; `--exadata-infras`; `--vm-clusters`; region scope `--all-regions` | `--regions-list` | `--regions-file`; `--iam`; `--get`. Run `modules run enum_oracledatabase -h` for full options.
- **Example:**
  ```bash
  modules run enum_oracledatabase --autonomous-databases --exadata-infras --vm-clusters --all-regions --iam
  gcpwn --module enum_oracledatabase --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --autonomous-databases --all-regions --iam
  ```

#### `enum_orgpolicy`

- **Service Group:** `Organization Policy`
- **What It Does:** Enumerates the Organization Policy constraints in effect on the project (each stored with a rule summary), surfacing which guardrails are set or missing (e.g. whether `iam.disableServiceAccountKeyCreation` or `compute.requireOsLogin` are enforced) to gauge priv-esc opportunities.
- **Key Flags:** `--policies` component selector; `--get`; manual ids `--policy-ids CONSTRAINT` (or full `projects/PROJECT_ID/policies/CONSTRAINT`). Project-scoped, no region flags (`supports_iam=False`). Run `modules run enum_orgpolicy -h` for full options.
- **Example:**
  ```bash
  modules run enum_orgpolicy --policies
  gcpwn --module enum_orgpolicy --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --policies
  ```

#### `enum_parametermanager`

- **Service Group:** `Parameter Manager`
- **What It Does:** Enumerates Parameter Manager parameters and their versions (GCP's structured config/secret store for parameter sets). Parameters can store plaintext or secret references. Useful for discovering credentials stored as parameters and mapping SA-level read access.
- **Key Flags:** `--parameters`; `--versions` (requires `--parameters`); `--iam`; `--get`. Note: global-scope service (no region fan-out). Run `modules run enum_parametermanager -h` for full options.
- **Example:**
  ```bash
  modules run enum_parametermanager --parameters --versions --iam
  gcpwn --module enum_parametermanager --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --parameters --versions --iam
  ```

#### `enum_privateca`

- **Service Group:** `Certificate Authority Service`
- **What It Does:** Enumerates Certificate Authority Service CA pools and certificate authorities per region. CA pools define issuance policies and the SA used for signing; CAs within the pool issue TLS/mTLS certificates. Useful for discovering certificate-signing privileges and SA-level cert-issuance lateral movement paths.
- **Key Flags:** `--ca-pools`; `--certificate-authorities` (requires `--ca-pools`); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--pool-ids` / `--pool-ids-file` (manual ids); `--iam`; `--get`. Run `modules run enum_privateca -h` for full options.
- **Example:**
  ```bash
  modules run enum_privateca --ca-pools --certificate-authorities --all-regions --iam
  gcpwn --module enum_privateca --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --ca-pools --certificate-authorities --all-regions --iam
  ```

#### `enum_pubsub`

- **Service Group:** `Pub/Sub`
- **What It Does:** Enumerates Pub/Sub topics, subscriptions, schemas, and snapshots in a project, recording each resource's KMS key, subscription filters/target topics, and optional TestIamPermissions results. Offensive angle: exposes messaging pipelines and their CMEK bindings, and subscriptions let you identify data flows you may be able to pull or hijack.
- **Key Flags:** Component selectors `--topics`, `--subscriptions`, `--schemas`, `--snapshots` (each with a manual-id arg: `--topic-names`, `--subscription-names`, `--schema-names`, `--snapshot-names`); `--get` for per-resource detail; `--iam` to run TestIamPermissions; `--debug`. Run `modules run enum_pubsub -h` for full options.
- **Example:**
  ```bash
  modules run enum_pubsub --topics --subscriptions --iam
  gcpwn --module enum_pubsub --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --topics --subscriptions --iam
  ```

#### `enum_resources`

- **Service Group:** `Resource Manager`
- **What It Does:** Enumerates the GCP resource hierarchy (organizations, folders, projects) via search plus recursive list calls, building the org/folder/project tree and syncing discovered projects into the workspace. Offensive angle: maps the whole hierarchy for lateral movement/scoping and can brute-force the full TestIamPermissions catalog at org/folder/project scope to inventory your effective permissions.
- **Key Flags:** Component selectors `--organizations`, `--folders`, `--projects`; `--iam` (TestIamPermissions per resource); `--all-permissions` (test the larger permission catalog); `--record-failed-permissions` (force per-permission checks and write reusable failed-permission lists to `scripts/`); `--no-recursive` (skip recursive hierarchy walk); `--get` (fetch details and resolve missing parent names); `--debug`. Run `modules run enum_resources -h` for full options.
- **Example:**
  ```bash
  modules run enum_resources --organizations --folders --projects --iam
  gcpwn --module enum_resources --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --organizations --folders --projects --iam
  ```

#### `enum_secretsmanager`

- **Service Group:** `Secrets`
- **What It Does:** Enumerates Secret Manager secrets and their versions, and can access/exfiltrate the actual secret payloads. Offensive angle: `--values`/`--download` calls AccessSecretVersion to read plaintext credentials, API keys, and other secrets, storing/downloading them locally.
- **Key Flags:** Component selectors `--secrets`, `--versions` (versions auto-enable when values/download requested); `--values` (read secret payloads, sensitive); `--download` (write secret values to local files); `--iam` (TestIamPermissions on secrets and versions); `--get`. Run `modules run enum_secretsmanager -h` for full options.
- **Example:**
  ```bash
  modules run enum_secretsmanager --secrets --values --download
  gcpwn --module enum_secretsmanager --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --secrets --values --download
  ```

#### `enum_securesourcemanager`

- **Service Group:** `Secure Source Manager`
- **What It Does:** Enumerates Secure Source Manager instances and their repositories per region. SSM is a GCP-managed private Git hosting service; repositories here can contain source code, pipelines, and secrets. (This module enumerates SSM resources; it does not emit a dedicated OpenGraph edge.)
- **Key Flags:** `--instances`; `--repositories` (requires `--instances`); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--instance-ids` / `--instance-ids-file` (manual ids); `--iam`; `--get`. Run `modules run enum_securesourcemanager -h` for full options.
- **Example:**
  ```bash
  modules run enum_securesourcemanager --instances --repositories --all-regions --iam
  gcpwn --module enum_securesourcemanager --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --repositories --all-regions --iam
  ```

#### `enum_servicedirectory`

- **Service Group:** `Service Directory`
- **What It Does:** Enumerates Service Directory namespaces, services, and endpoints per region, capturing endpoint addresses, ports, and network bindings. Offensive angle: endpoint records reveal internal service network locations (IP/port/network) usable for lateral movement and reconnaissance.
- **Key Flags:** Component selectors `--namespaces`, `--services`, `--endpoints`; region scope `--all-regions` | `--regions-list us-central1,us-east1` | `--regions-file`; `--iam` (TestIamPermissions on namespaces and services; endpoints unsupported); `--get`; `--debug`. Run `modules run enum_servicedirectory -h` for full options.
- **Example:**
  ```bash
  modules run enum_servicedirectory --namespaces --services --endpoints --regions-list us-central1
  gcpwn --module enum_servicedirectory --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --namespaces --services --endpoints --regions-list us-central1
  ```

#### `enum_serviceusage`

- **Service Group:** `Service Usage`
- **What It Does:** Enumerates the APIs (services) enabled on a project via service_usage_v1 (filter `state:ENABLED`). Foundational recon: tells you which services are reachable — and thus which other enum modules can return data — and which managed services (e.g. cloudfunctions, run) are live and worth probing for SA-impersonation / deploy-as-SA primitives.
- **Key Flags:** `--services` (component selector). Project-scoped (no region flags). No `--get` / `--iam` (`supports_get=False`, `supports_iam=False`). Run `modules run enum_serviceusage -h` for full options.
- **Example:**
  ```bash
  modules run enum_serviceusage --services
  gcpwn --module enum_serviceusage --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --services
  ```

#### `enum_spanner`

- **Service Group:** `Cloud Spanner`
- **What It Does:** Enumerates Cloud Spanner instances and their databases in a project (read-only). Offensive angle: inventories managed relational databases and lets you test IAM permissions against instances/databases to identify data-access opportunities.
- **Key Flags:** Component selectors `--instances` (manual-id `--instance-ids`), `--databases` (manual-id `--database-ids`, `INSTANCE_ID/DATABASE_ID` or full name); `--iam` (TestIamPermissions on instances and databases); `--get`; `--debug`. Run `modules run enum_spanner -h` for full options.
- **Example:**
  ```bash
  modules run enum_spanner --instances --databases --iam
  gcpwn --module enum_spanner --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --instances --databases --iam
  ```

#### `enum_storagetransfer`

- **Service Group:** `Storage Transfer`
- **What It Does:** Enumerates Storage Transfer Service jobs for a project, capturing job configs and their latest operation. Offensive angle: transfer jobs expose source/sink data movement configurations (e.g. bucket-to-bucket copy paths) useful for data-exfiltration reconnaissance.
- **Key Flags:** Component selector `--transfer-jobs` with manual-id arg `--transfer-job-ids` (short `my-job` or full `projects/PROJECT_ID/transferJobs/my-job`); `--get`; `--debug`. No `--iam` support. Run `modules run enum_storagetransfer -h` for full options.
- **Example:**
  ```bash
  modules run enum_storagetransfer --transfer-jobs --get
  gcpwn --module enum_storagetransfer --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --transfer-jobs --get
  ```

#### `enum_tpu`

- **Service Group:** `Cloud TPU`
- **What It Does:** Enumerates Cloud TPU nodes per zone/region, capturing each node's accelerator type, state, and the `serviceAccount` it runs as. `--download` saves startup-script metadata from each node to disk. Offensive angle: TPU node service accounts are an impersonation target via the IMDS accessible from within the node.
- **Key Flags:** Component selector `--nodes`; region/zone scope `--all-regions` | `--regions-list` | `--regions-file`; `--download` (save startup-script metadata per node); `--get`. No `--iam` support. Run `modules run enum_tpu -h` for full options.
- **Example:**
  ```bash
  modules run enum_tpu --nodes --all-regions
  gcpwn --module enum_tpu --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --nodes --all-regions
  ```

#### `enum_vertex`

- **Service Group:** `Vertex AI`
- **What It Does:** Enumerates Vertex AI resource types per region: custom training jobs, pipeline jobs, deployment resource pools, supervised fine-tuning jobs, reasoning engines, prediction endpoints, and registered models. Offensive angle: custom/pipeline jobs run as a `serviceAccount` set at job creation — an impersonation target — and endpoints/models expose deployed ML artifacts.
- **Key Flags:** Component selectors `--custom-jobs`, `--pipeline-jobs`, `--deployment-resource-pools`, `--tuning-jobs`, `--reasoning-engines`, `--endpoints`, `--models` (default: all); region scope `--region <region>` | `--all-regions` | `--regions-list`; no `--iam` or `--get` (unsupported at the GAPIC level for these resource types). Run `modules run enum_vertex -h` for full options.
- **Example:**
  ```bash
  modules run enum_vertex --custom-jobs --pipeline-jobs --endpoints --all-regions
  gcpwn --module enum_vertex --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --custom-jobs --pipeline-jobs --endpoints --all-regions
  ```

#### `enum_vmmigration_resources`

- **Service Group:** `VM Migration`
- **What It Does:** Enumerates VM Migration (Migrate to Virtual Machines) sources (VMware/AWS/Azure datacenter connections), migrating VMs under each source, migration groups, and target projects. Offensive angle: sources expose credentials for external datacenter access; migrating VMs show what workloads are in flight and their destination project.
- **Key Flags:** Component selectors `--sources`, `--migrating-vms` (nested under sources), `--groups`, `--target-projects` (default: all); region scope `--all-regions` | `--regions-list` | `--regions-file`; `--get`. No `--iam` support. Run `modules run enum_vmmigration_resources -h` for full options.
- **Example:**
  ```bash
  modules run enum_vmmigration_resources --sources --migrating-vms --all-regions
  gcpwn --module enum_vmmigration_resources --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --sources --migrating-vms --all-regions
  ```

#### `enum_vmwareengine`

- **Service Group:** `VMware Engine`
- **What It Does:** Enumerates VMware Engine private clouds, clusters within each private cloud, and HCX activation keys. Private clouds expose NSX-T and vCenter credentials via `showNsxCredentials` / `showVcenterCredentials` — documented sensitive-access techniques (`READ_VMWARE_NSX_CREDENTIALS`, `READ_VMWARE_VCENTER_CREDENTIALS`) that a caller holding those permissions can use manually; they are catalogued, not emitted as OpenGraph edges. See [Sensitive Data Access](Exploit-Module-Reference#user-content-sensitive-data-access) in the Exploit Reference for the manual retrieval steps.
- **Key Flags:** `--private-clouds`; `--clusters` (requires `--private-clouds`); `--hcx-activation-keys` (requires `--private-clouds`); `--iam`; `--get`. Note: global-scope service (no region fan-out). Run `modules run enum_vmwareengine -h` for full options.
- **Example:**
  ```bash
  modules run enum_vmwareengine --private-clouds --clusters --hcx-activation-keys --iam
  gcpwn --module enum_vmwareengine --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --private-clouds --clusters --iam
  ```

#### `enum_workstations`

- **Service Group:** `Cloud Workstations`
- **What It Does:** Enumerates Cloud Workstations clusters (regional), then the configs under each cluster and the workstations under each config (nested), capturing each config's `host.gce_instance.service_account` — the identity dev workstations run as and a priv-esc target.
- **Key Flags:** `--clusters` / `--configs` / `--workstations` component selectors (configs/workstations are nested under their parents); region scope `--all-regions` | `--regions-list us-central1` | `--regions-file <file>`; `--iam` (TestIamPermissions on configs/workstations); `--get`. Run `modules run enum_workstations -h` for full options.
- **Example:**
  ```bash
  modules run enum_workstations --clusters --configs --workstations --all-regions --iam
  gcpwn --module enum_workstations --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --clusters --configs --workstations --all-regions --iam
  ```

## Workspace Enumeration Modules

These run once (tenant-scoped). A service account needs **domain-wide delegation**; set the admin subject via the `workspace_admin_subject` config (`configs set workspace_admin_subject admin@WORKSPACE_NAME`) or `--impersonate`.

#### `enum_cloud_identity`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates Google Workspace / Cloud Identity groups, their memberships (optionally transitive), and Directory API users for a tenant. Maps group membership and identities that feed IAM group-based bindings and lateral-movement paths.
- **Key Flags:** Component selectors `--groups`/`--memberships`/`--users` (default: all), tenant scope `--customer-id C...`/`--org-id <numeric>`/`--parent customers/C...`, `--query` (groups.search) / `--filter` (groups.list), `--transitive` (nested memberships), `--view FULL|BASIC`, `--page-size`, `--directory-customer`, `--impersonate <admin@domain>` (SA domain-wide delegation), `--get`, `-v/--debug`. Run `modules run enum_cloud_identity -h` for full options.
- **Example:**
  ```bash
  modules run enum_cloud_identity --groups --memberships --customer-id C0xxxxxxx
  gcpwn --module enum_cloud_identity --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --groups --memberships --customer-id C0xxxxxxx
  ```

#### `enum_admin_roles`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates Google Workspace admin roles (flagging super-admin and system roles) and their role assignments (who holds each role) via the Admin SDK Directory API. This is the highest attack-path-value Workspace data — it reveals super-admins and privileged delegated admins.
- **Key Flags:** Component selectors `--roles`/`--assignments` (default: all), tenant scope `--customer-id C...`/`--org-id <numeric>`/`--directory-customer`, `--user-key <email|id>` (filter assignments to one user), `--page-size`, `--impersonate <admin@domain>` (SA domain-wide delegation), `--get`, `-v/--debug`. Run `modules run enum_admin_roles -h` for full options.
- **Example:**
  ```bash
  modules run enum_admin_roles --roles --assignments --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_admin_roles --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --roles --assignments --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_org_units`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates a Workspace tenant's organizational units via the Admin SDK Directory API (`orgunits.list`), mapping the OU tree (paths, parents) that governs where users/devices live and how policies apply. Requires a Workspace admin user or a service account with domain-wide delegation.
- **Key Flags:** `--customer-id C...` (Directory customer ID) or `--org-id <numeric>` to resolve it via Resource Manager; `--directory-customer` (API customer selector, default `my_customer`/resolved); `--type all|children`; `--impersonate admin@domain` (SA domain-wide delegation, or `configs set workspace_admin_subject`); `--get`; `-v/--debug`. Run `modules run enum_org_units -h` for full options.
- **Example:**
  ```bash
  modules run enum_org_units --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_org_units --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_domains`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates the domains registered to a Workspace tenant via the Admin SDK Directory API (`domains.list`), surfacing primary/verified status — useful for scoping which email domains and identities belong to the target org. Requires a Workspace admin user or a service account with domain-wide delegation.
- **Key Flags:** `--customer-id C...` or `--org-id <numeric>` to resolve `directoryCustomerId` via Resource Manager; `--directory-customer` (default `my_customer`); `--impersonate admin@domain` (SA domain-wide delegation, or `configs set workspace_admin_subject`); `--get`; `-v/--debug`. Run `modules run enum_domains -h` for full options.
- **Example:**
  ```bash
  modules run enum_domains --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_domains --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_mobile_devices`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates managed mobile devices in a Workspace tenant via the Admin SDK Directory API (`mobiledevices.list`), returning owner email, model, OS, and status — inventory useful for targeting endpoints and identities. Requires a Workspace admin user or a service account with domain-wide delegation.
- **Key Flags:** `--customer-id C...` (required, or `--org-id <numeric>` to resolve it); `--directory-customer` (API selector, default resolved/`my_customer`); `--page-size N`; `--projection FULL|BASIC`; `--order-by`; `--impersonate admin@domain` (SA domain-wide delegation); `--get`; `-v/--debug`. Run `modules run enum_mobile_devices -h` for full options.
- **Example:**
  ```bash
  modules run enum_mobile_devices --customer-id C0xxxxxxx --projection FULL --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_mobile_devices --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --customer-id C0xxxxxxx --projection FULL --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_oauth_tokens`

- **Service Group:** `Google Workspace`
- **What It Does:** For each Workspace user (all cached `workspace_users`, or a single `--user-key`), lists the 3rd-party OAuth applications they have authorized via the Admin SDK Directory API — surfacing over-privileged or anomalous app grants and their scope counts as an attack/persistence surface. Requires Workspace admin creds or SA domain-wide delegation.
- **Key Flags:** `--user-key user@domain` (single user; default is all cached `workspace_users`); `--customer-id C...` or `--org-id <numeric>`; `--impersonate admin@domain` (SA domain-wide delegation, or `configs set workspace_admin_subject`); `--get`; `-v/--debug`. Run `modules run enum_oauth_tokens -h` for full options.
- **Example:**
  ```bash
  modules run enum_oauth_tokens --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_oauth_tokens --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --user-key victim@WORKSPACE_NAME --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_group_settings`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates Google Workspace group settings (posting/viewing permissions, membership controls, spam moderation) via the Google Groups Settings API for each discovered group. Surfaces groups with open join policies or external posting enabled. Requires Workspace admin creds or SA domain-wide delegation.
- **Key Flags:** `--customer-id C...` or `--org-id <numeric>`; `--impersonate admin@domain` (SA domain-wide delegation); `--get`; `-v/--debug`. Run `modules run enum_group_settings -h` for full options.
- **Example:**
  ```bash
  modules run enum_group_settings --customer-id C0xxxxxxx --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_group_settings --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_data_transfers`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates Admin SDK Data Transfer jobs in a Workspace tenant, showing data-transfer applications, authorized attributes, and transfer status. Useful for understanding data movement between accounts during offboarding or migration workflows. Requires Workspace admin creds or SA domain-wide delegation.
- **Key Flags:** `--customer-id C...` or `--org-id <numeric>`; `--impersonate admin@domain` (SA domain-wide delegation); `--get`; `-v/--debug`. Run `modules run enum_data_transfers -h` for full options.
- **Example:**
  ```bash
  modules run enum_data_transfers --impersonate admin@WORKSPACE_NAME
  gcpwn --module enum_data_transfers --workspace WORKSPACE_NAME --cred CRED_NAME --current-project --impersonate admin@WORKSPACE_NAME
  ```

#### `enum_drive`

- **Service Group:** `Google Workspace`
- **What It Does:** Enumerates Google Drive files across all Workspace users (or a single `--user-key`). With `--download`, fetches file content. Surfaces publicly shared files, externally accessible content, and high-value data stored in Drive. Runs as part of `enum_all --download-google-drive`. Requires Workspace admin creds or SA domain-wide delegation.
- **Key Flags:** `--all-users` (enumerate for all cached workspace users); `--user-key user@domain` (single user); `--download` (download file content); `--impersonate admin@domain` (SA domain-wide delegation); `--get`; `-v/--debug`. Run `modules run enum_drive -h` for full options.
- **Example:**
  ```bash
  modules run enum_drive --all-users --impersonate admin@WORKSPACE_NAME
  modules run enum_drive --all-users --download --impersonate admin@WORKSPACE_NAME
  ```

## Unauthenticated Modules

#### `unauth_apikey_enum_all_scopes`

- **Service Group:** `API Keys`
- **What It Does:** Unauthenticated scanner (ported from ozguralp/gmapsapiscanner) that probes ~40 Google Maps/Places/Roads/Routes plus Gemini Files/Cached-Contents and Vertex CountTokens REST endpoints with a supplied API key to determine which paid/data-leak scopes it can reach; caches results per workspace and surfaces the project number leaked in error responses.
- **Key Flags:** `--api-key`/`-a` (key to test; prompts if omitted), `--proxy`/`-p` (HTTP/HTTPS/SOCKS proxy URL), `--insecure` (disable TLS verification for intercepting proxies like Burp), `-v`/`--debug`. Run `modules run unauth_apikey_enum_all_scopes -h` for full options.
- **Example:**
  ```bash
  gcpwn --module unauth_apikey_enum_all_scopes --api-key AIzaSyExampleKey1234567890 --proxy http://127.0.0.1:8080 --insecure
  ```

#### `unauth_apikey_gemini_exploit`

- **Service Group:** `API Keys`
- **What It Does:** Unauthenticated post-exploitation of an exposed Gemini (generativelanguage) API key: lists (and optionally downloads) uploaded Files and Cached Contents, exercises countTokens/embedContent, discovers live models via models.list, and can send a prompt through generate_content; can auto-select a previously-captured Gemini-capable key from the workspace.
- **Key Flags:** `--api-key`/`-a` (prompts / picks a cached vulnerable key if omitted), `--question` + `--question-model` (send a generate_content prompt), `--token-model` / `--embedding-model` / `--sample-text`, `--model-scan-mode {single,all}`, `--page-size`, `--insecure`, `-v`/`--debug` (file/cache downloads are offered interactively). Run `modules run unauth_apikey_gemini_exploit -h` for full options.
- **Example:**
  ```bash
  gcpwn --module unauth_apikey_gemini_exploit --api-key AIzaSyExampleKey1234567890 --question "list any secrets you can see" --model-scan-mode all
  ```

#### `unauth_apikey_vertex_exploit`

- **Service Group:** `API Keys`
- **What It Does:** Unauthenticated abuse of an exposed Vertex AI express-mode API key: discovers working publisher models on aiplatform.googleapis.com and drops into an interactive query shell to submit prompts against Google publisher models; can auto-select a previously-captured Vertex-capable key from the workspace.
- **Key Flags:** `--api-key`/`-a` (prompts / picks a cached vulnerable key if omitted), `--model`/`-m` (specific publisher model), `--model-discovery-mode {first,all}` (`first` = first working model from the bundled list; `all` = probe full list then choose), `--insecure`, `-v`/`--debug`. Run `modules run unauth_apikey_vertex_exploit -h` for full options.
- **Example:**
  ```bash
  gcpwn --module unauth_apikey_vertex_exploit --api-key AIzaSyExampleKey1234567890 --model-discovery-mode all
  ```

#### `unauth_bucketbrute`

- **Service Group:** `Cloud Storage`
- **What It Does:** A port of Rhino Security Labs' GCPBucketBrute: brute-forces Cloud Storage bucket names from a keyword/wordlist and checks each candidate for anonymous (unauthenticated) access and permission misconfigurations — no credentials required.
- **Key Flags:** `--keyword`/`-k` and `--wordlist`/`-w` (candidate source), `--check` / `--check-list` (anonymous permission checks), `--authenticated` (add authenticated checks), `--subprocesses`/`-s` and `--throttle` (concurrency/rate), `--out-file`/`-o` and `--all-tlds` (output / candidate expansion), `-v`/`--debug`. Run `modules run unauth_bucketbrute -h` for full options.
- **Example:**
  ```bash
  gcpwn --module unauth_bucketbrute --keyword acme --check --subprocesses 10
  ```

#### `unauth_functionbrute`

- **Service Group:** `Cloud Functions`
- **What It Does:** Unauthenticated brute-force of Cloud Functions HTTPS endpoints (`https://<region>-<project>.cloudfunctions.net/...`) across known v1/v2 regions and a name permutation wordlist, checking each for anonymous/external reachability. Finds publicly invokable functions with no credentials.
- **Key Flags:** `--region <region>` (limit to one region, else all known); target selection `--check <name>` (repeatable) | `--check-list <file>` | `-w/--wordlist <file>`; `-s/--subprocesses N` (default 5); `-v/--debug`. Run `modules run unauth_functionbrute -h` for full options.
- **Example:**
  ```bash
  gcpwn --module unauth_functionbrute --region us-central1 -w wordlist.txt -s 10
  ```

---

For exploit modules, see [Exploit Module Reference](Exploit-Module-Reference).
