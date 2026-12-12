# OpenGraph Context Checks

By default, `process_og_gcpwn_data` emits edges based solely on IAM bindings — no additional pre-conditions are enforced. Pass `--add-context` (bare = enable all, or comma-separated tokens) to opt into one or more categories of stricter filtering. When a check is enabled, the edge fires only if the required property was confirmed during enumeration; without it, the edge is emitted regardless. See [OpenGraph Overview → Pentesting with Limited Permissions](OpenGraph-Overview-and-Usage#user-content-pentesting-with-limited-permissions) for guidance on when to use each token.

---

## Category 1: Resource State Flags (`resource-metadata`)

These flags describe the actual state or configuration of a resource — did `enum_gke` find node pools with custom SAs? Does the cluster have Workload Identity enabled? When the `resource-metadata` check is enabled and a flag is required by an edge rule but is absent or false on the target, the edge is suppressed.

| Flag | Description | Edges that require it | How it gets set |
|---|---|---|---|
| `has_node_sa` | The GKE cluster has at least one node pool with a non-default service account configured (`config_service_account` in `gke_node_pools`). Edges targeting clusters running as the default Compute SA are not useful. | `CREATE_GKE_POD_STEAL_NODE_SA`, `ATTACH_GKE_POD_STEAL_NODE_SA`, `IMPERSONATE_SYSTEM_MASTERS_GROUP` | Requires `enum_gke` to have enumerated node pools. Read from `gke_node_pools.config_service_account`. |
| `has_workload_pool` | The GKE cluster has Workload Identity enabled (`workload_pool` column is non-empty in `gke_clusters`). | `EXCHANGE_KSA_TOKEN_VIA_WIF` | Requires `enum_gke`. Read directly from `gke_clusters.workload_pool`. |
| `has_active_execution` | The Cloud Run Job currently has at least one running execution. Implemented in the pipeline but no edge currently uses it. | *(reserved)* | Requires `enum_cloudrun`. Computed from `cloudrun_job_executions`. |

**Opt-in token:** `--add-context resource-metadata`

---

## Category 2: SA Capability Prerequisites (`prereq-sa`)

These flags check whether a **prerequisite service account** — not the target SA, but one required for the attack chain to work — has the minimum permissions to do its job. For example, Cloud Functions deployment requires a Cloud Build SA with specific project-level permissions; if that SA doesn't have them, the build fails before you ever reach the target. When this check is enabled, the edge fires only if that capability was confirmed during enumeration.

| Flag | Description | Edges that require it | How it gets set |
|---|---|---|---|
| `is_cf_build_capable` | A service account in the project has the minimum permissions to act as a Cloud Functions V1 build SA: `artifactregistry.repositories.downloadArtifacts`, `artifactregistry.repositories.uploadArtifacts`, `logging.logEntries.create`. | `CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA`, `UPDATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA` | Requires `enum_gcp_policy_bindings` to have run. Computed from SA IAM bindings at project scope in stage 2. |
| `is_cf_v2_build_capable` | Same as `is_cf_build_capable` plus `storage.objects.get` coverage on the `gcf-v2-sources-{PROJECT_NUMBER}-{REGION}` staging bucket — either via a project-scoped storage role or an explicit bucket-level grant. | `CREATE_CLOUDRUN_SERVICE_FUNC_AS_SA`, `UPDATE_CLOUDRUN_SERVICE_FUNC_AS_SA` | Same as above, plus bucket-level policy rows from the GCF V2 staging bucket. |
| `is_im_sa_capable` | The Infrastructure Manager service agent (`service-PROJECT_NUMBER@gcp-sa-config.iam.gserviceaccount.com`) has `iam.serviceAccounts.actAs` on the target SA — either directly or via a broad project-level role. Without this, IM cannot deploy resources as the target SA even if the caller has `actAs`. | `CREATE_INFRA_MANAGER_DEPLOYMENT_AS_SA` | Requires `enum_gcp_policy_bindings`. Computed from SA-level and project-level IAM bindings involving the `gcp-sa-config` agent. |

**Opt-in token:** `--add-context prereq-sa`

---

## Category 3: Target SA Permission Checks (`target-perms`)

These checks verify that the **target SA** (the one being impersonated via `actAs`) actually holds specific permissions observed in `member_permissions_summary`. The rationale: the attack is not exploitable if the target SA lacks a permission needed for the exfiltration step.

If `member_permissions_summary` was not populated (requires `process_gcp_iam_bindings` after `enum_gcp_policy_bindings`), all target SAs fail this check and these edges are suppressed entirely — do not use `--add-context target-perms` in that case.

| Edge | Required permission on target SA | Why |
|---|---|---|
| `CREATE_VERTEX_KFP_JOB_AS_SA` | `aiplatform.metadataStores.get` | Vertex KFP requires the pipeline SA to access the Metadata Store to record execution lineage; without it the pipeline fails before the exfil step. |
| `CREATE_DATAFLOW_JOB_AS_SA` | `dataflow.jobs.get` | The Dataflow worker SDK calls `jobs.get` on its own job to read config; jobs lacking this fail to initialise before user code runs. |
| `CREATE_DATAFLOW_DATAPIPELINE_AS_SA` | `dataflow.jobs.get` | Same — the Data Pipelines surface creates an underlying Dataflow job with the same runtime constraint. |

**Opt-in token:** `--add-context target-perms`

---

## Category 4: Service Agent Requirements (`service-agent`)

GCP service agents are GCP-managed service accounts that orchestrate the execution of an attack primitive on behalf of the user. Many edges have `service_agent_requirements` entries in `og_defined_edges.json` that describe what the service agent must have. These are evaluated as actual graph filters when `--add-context service-agent` is set.

**Filter logic:**
- If `permissions` list is empty → no check performed for that entry.
- Resolve the service agent email by substituting `{PROJECT_NUMBER}` with the actual project number.
- Look up the agent in the collected `member_permissions_summary`.
- If the agent is **not found in enumeration data**:
  - `auto_granted: true` → **assume configured** (don't suppress — the agent exists automatically when the API is enabled, and its data may simply not have been enumerated).
  - `auto_granted: false` → **suppress the edge** (conservative — requires positive evidence of the grant).
- If the agent **is found**: check that all required permissions are present at the declared scope.

**Scope values:**
- `project` — the agent must hold the permissions at project level (covering all SAs in the project).
- `target-sa` — the agent must hold the permissions on the specific target SA being evaluated (binding on that SA directly).

**Examples of non-auto-granted agents (high-value filter):**

| Edge | Service agent | Required | Scope |
|---|---|---|---|
| `CREATE_INFRA_MANAGER_DEPLOYMENT_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-config.iam.gserviceaccount.com` | `iam.serviceAccounts.actAs` | `target-sa` |
| `CREATE_APIGEE_PROXY_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-apigee.iam.gserviceaccount.com` | `iam.serviceAccounts.generateAccessToken` | `target-sa` |

**Examples of auto-granted agents (edge suppressed only if enumerated and found lacking):**

| Edge | Service agent | Auto-granted via |
|---|---|---|
| `CREATE_CLOUDDEPLOY_RELEASE_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-clouddeploy.iam.gserviceaccount.com` | `roles/clouddeploy.serviceAgent` |
| `CREATE_BATCH_JOB_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-cloudbatch.iam.gserviceaccount.com` | `roles/batch.serviceAgent` |
| `CREATE_NOTEBOOKS_EXECUTION_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-notebooks.iam.gserviceaccount.com` | `roles/notebooks.serviceAgent` |
| `CREATE_INFRA_MANAGER_DEPLOYMENT_AS_SA` | `service-PROJECT_NUMBER@gcp-sa-config.iam.gserviceaccount.com` | *(not auto-granted — see above)* |

**Opt-in token:** `--add-context service-agent`

---

## Enabling with `--add-context`

```bash
# Default — no checks enforced, maximum edge coverage (may include false positives)
modules run process_og_gcpwn_data --expand-inherited --reset --out output.json

# Enable all checks (most accurate graph after a full enum)
modules run process_og_gcpwn_data --expand-inherited --reset --out output.json \
  --add-context all
# (same as bare --add-context)
modules run process_og_gcpwn_data --expand-inherited --reset --out output.json \
  --add-context

# Enable resource-metadata and target-perms but not service-agent
modules run process_og_gcpwn_data --expand-inherited --reset --out output.json \
  --add-context resource-metadata,target-perms
```

**When to use each:**
- **`resource-metadata`**: you ran `enum_gke` and want GKE pod-escape / Workload Identity edges to only fire for clusters that actually have custom node SAs or Workload Identity configured.
- **`prereq-sa`**: you ran full IAM enumeration and want Cloud Functions / InfraManager edges to require a confirmed build-capable SA in the project. Without it, the edge fires even if no SA with the right build permissions exists.
- **`target-perms`**: `process_gcp_iam_bindings` was run so `member_permissions_summary` is populated. Enables filtering Vertex/Dataflow edges to target SAs that actually hold the required runtime permissions.
- **`service-agent`**: service agent IAM bindings were enumerated. Enables suppression of edges where the required GCP-managed agent binding is absent.
- **`all`**: use after a thorough enum (policy bindings + node pools + build SA data). Produces the highest-fidelity graph with the fewest false positives. Without thorough enum data, `all` can suppress real paths — start with the default and narrow down.

---

## Example: edge suppressed by `is_cf_build_capable`

**Default (no checks enforced):**

`SRC_SA` has `cloudfunctions.functions.create` + `cloudfunctions.functions.call` + `iam.serviceAccounts.actAs` on `build-sa@PROJECT_ID.iam.gserviceaccount.com`. Even though `build-sa` only has `roles/viewer` and lacks `artifactregistry.repositories.uploadArtifacts`, the edge `SRC_SA → CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA → build-sa` is **emitted** — the IAM binding is present.

**With `--add-context prereq-sa`:**

The pipeline computes `is_cf_build_capable = false` for `build-sa` (missing the required artifact registry permissions). The `CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA` edge is **suppressed**. This avoids a false positive: the deployment would fail at runtime because the build SA cannot push to Artifact Registry.
