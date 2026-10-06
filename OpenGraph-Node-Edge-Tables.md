# OpenGraph - Node/Edge Tables

Table reference for the node and edge types emitted by GCPwn OpenGraph.

Coverage note:

- Some edge kinds are rule-driven from `og_defined_edges.json`.
- Some node types are generated dynamically from resource types.
- This page documents the families emitted by the pipeline stages (`stage_1_principals` -> `stage_5_allowlist_trim`) plus the built-in rule kinds. The `principal_type()` / `gcp_resource_node_type()` helpers in `core_helpers.py` decide identity/resource node kinds; the dangerous-rule edge kinds come from `og_defined_edges.json` via `iam_bindings_shared_helpers.py`.

## Table of Contents

- [Node Types](#user-content-node-types)
- [Edge Types](#user-content-edge-types)
- [Identity / Membership Edges](#user-content-identity--membership-edges)
- [Inferred Permission Edges](#user-content-inferred-permission-edges)
- [Dangerous Rule Edges](#user-content-dangerous-rule-edges)

## Node Types

### Identity / principal node types

`principal_type()` (`core_helpers.py`) maps a canonical IAM member token to its primary BloodHound `kind`. A principal first seen as the generic `GCPPrincipal` is upgraded in place when its prefix becomes known.

| Node Type | Triggered by (principal token) | Emitted By |
| --- | --- | --- |
| `GoogleUser` | `user:<email>` | Workspace users stage + IAM binding stages |
| `GoogleGroup` | `group:<email>` | Workspace groups stage + IAM binding stages |
| `GoogleWorkspaceTenant` | tenant hub node `workspace_tenant:<customer>` | domain-wide-delegation stage (SA→tenant, users→tenant) |
| `PrincipalsInOrg` | `principals_in_org:<customer>` (any authenticated user in the tenant) | group-settings stage (all-in-domain-can-join origin) |
| `GCPServiceAccount` | `serviceAccount:<email>` | IAM binding + resource expansion + principal-set stages |
| `GCPDomainPrincipal` | `domain:<domain>` | principal stage (only meaningful once a `domain:` node exists) |
| `GCPAllUsers` | the literal `allUsers` member | IAM binding stage |
| `GCPAllAuthenticatedUsers` | the literal `allAuthenticatedUsers` member | IAM binding stage |
| `GCPPrincipalSet` | `principalSet://...` (CRM SA sets, WIF group/attribute/`*` sets) | IAM binding + resource expansion stages |
| `GCPConvenienceMember` | `projectOwner:` / `projectEditor:` / `projectViewer:` | fallback type only; these are expanded to concrete principals and not materialized as standalone identity nodes |
| `GCPPrincipal` | generic fallback, including `principal://...` selector members not matched above | IAM binding stage; upgraded to a specific kind when the prefix is learned |

### Resource and IAM-structure node types

| Node Type | Meaning | Emitted By |
| --- | --- | --- |
| `GCPProject` | Project resource node | IAM binding + resource expansion stages |
| `GCPFolder` | Folder resource node | IAM binding stage |
| `GCPOrganization` | Organization resource node | IAM binding stage |
| `GCPIamSimpleBinding` | Binding node for the `principal -> binding -> resource` model (one grant satisfies a path) | IAM binding stage (single-permission); also the implied-grant node in the inferred stage |
| `GCPIamMultiBinding` | Combo binding node when several distinct-role bindings together satisfy a rule | IAM binding multi-permission (combo) stage |
| `GCPIamCapability` | Intermediate capability node for combo-hop rules (`node_mode: capability`) | IAM binding multi-permission stage |
| `GCPServiceAccountKey` | Service account key node | resource expansion stage |
| `GCPExternalIdentitySource` | Synthetic external-identity source highlighting broad/no-condition federation trust (e.g. `GitHubNoCondition`) | resource expansion stage |
| `GCPResource` | Generic resource fallback when the resource type is known-but-unmapped | resource/edge target helpers |
| `GCPUnknown` | Last-resort node kind when no type can be derived | node-kind helper |
| `GCPIamBinding` / `GCPIamGrant` | Compatibility/internal IAM node aliases used by styling and export logic | internal compatibility layer |

### Service-specific resource node types

Resource node kinds come from `gcp_resource_node_type()` (`RESOURCE_TOKEN_TO_NODE_TYPE` plus a `GCP<Token>` fallback). Major families:

| Node Type | Example resource family |
| --- | --- |
| `GCPBucket` | Cloud Storage |
| `GCPComputeInstance` | Compute Engine |
| `GCPCloudFunction` | Cloud Functions |
| `GCPCloudRunService`, `GCPCloudRunJob` | Cloud Run |
| `GCPWorkloadIdentityPool`, `GCPWorkloadIdentityProvider` | IAM Workload Identity Federation |
| `GCPCloudSQLInstance` | Cloud SQL |
| `GCPArtifactRegistryRepo` | Artifact Registry |
| `GCPBigQueryDataset`, `GCPBigQueryTable`, `GCPBigQueryRoutine` | BigQuery |
| `GCPPubSubTopic`, `GCPPubSubSubscription`, `GCPPubSubSchema`, `GCPPubSubSnapshot` | Pub/Sub |
| `GCPServiceDirectoryNamespace`, `GCPServiceDirectoryService` | Service Directory |
| `GCPCloudTasksQueue` | Cloud Tasks |
| `GCPKmsKeyRing`, `GCPKmsCryptoKey`, `GCPKmsCryptoKeyVersion` | KMS |
| `GCPSpannerInstance`, `GCPSpannerDatabase` | Spanner |
| `GCPSecret` | Secret Manager |
| `GCPServiceAccountResource` | A service account modeled as a resource target — emitted **only** when the SA's resource name has no email (a numeric unique-id SA). An email-named SA that is the target of an edge (e.g. `CAN_IMPERSONATE_SA`) instead collapses onto its `serviceAccount:<email>` principal node, so a service account is a single node that is both actor and object. |
| `GoogleDriveFile` | Public / anyone-with-link Google Drive file (`drive_file_<id>`; from `enum_drive`) |

## Edge Types

| Edge Type | Meaning | Emitted By |
| --- | --- | --- |
| `HAS_IAM_BINDING` | Principal contributes to a (single) binding node | IAM binding stage |
| `HAS_COMBO_BINDING` | Principal contributes to a combo (`GCPIamMultiBinding`) node | IAM binding multi-permission stage |
| `HasImpliedPermissions` | Principal contributes to an inferred/implied-permission binding node | inferred-permissions stage |
| `ROLE_OWNER` / `ROLE_EDITOR` | Collapsed high-signal role edges for `roles/owner` and `roles/editor` (collapse all matched dangerous rule edges for the same grant->target path) | IAM binding stage |
| `ExistsInProject` | Resource is modeled inside a project | resource expansion stage |
| `RunsAs` | Resource (Compute instance, Cloud Run service/job, Cloud Function) runs as its attached service account | resource expansion stage |
| `ServiceAccountKeyFor` | Service account key belongs to a service account | resource expansion stage |
| `MemberOfPrincipalSet` | Service account is a member of a Cloud Resource Manager service-account principal set | principal stage |
| `IdentityProviderInPool` | Workload Identity Provider belongs to a Workload Identity Pool | resource expansion stage |
| `FederatedPrincipalInPool` | WIF principal/principal set belongs to a workload identity pool | resource expansion stage |
| `CanFederateWith` | No-condition external identity source can federate into a provider | resource expansion stage |

## Identity / Membership Edges

Seeded in `stage_1_principals.py` from Workspace and IAM data:

| Edge Type | Meaning | Triggered by |
| --- | --- | --- |
| `MemberOf` | Principal (`member`) is a member of a Google Group (`group_member`) | explicit `group_memberships` rows |
| `InDomain` | Principal maps into a `domain:<suffix>` node by email suffix | inferred only when the destination domain node already exists |
| `CanImpersonate` | A Workspace super-admin can impersonate any user in the tenant (super-admin -> every other user node) | requires enumerated `workspace_admin_roles` (super-admin) + `workspace_role_assignments`; no-op otherwise |
| `CanResetPassword` | A Workspace super-admin can reset the password of any user | same super-admin trigger as `CanImpersonate` |
| `DomainWideDelegateTo` | A service account with domain-wide delegation can impersonate a Workspace user (SA -> every user in the tenant) | `workspace_delegations` (proven when a SA credential impersonates an admin); no-op otherwise |
| `DelegatesInto` | A domain-wide-delegation service account -> the `GoogleWorkspaceTenant` hub | same `workspace_delegations` trigger |
| `WorkspaceMember` | A Workspace user -> the `GoogleWorkspaceTenant` hub it belongs to | emitted alongside `DomainWideDelegateTo` |
| `CanJoin` | A self-join-open group can be joined by the broadest allowed principal (`GCPAllUsers` for `ANYONE_CAN_JOIN`, `PrincipalsInOrg` for `ALL_IN_DOMAIN_CAN_JOIN`) -> group | `workspace_group_settings`; no-op otherwise |
| `CanRead` | A public / anyone-with-link Drive file is readable by anyone (`GCPAllUsers` -> `GoogleDriveFile`) | `workspace_drive_files` (from `enum_drive`); no-op otherwise |

Notes:

- `CanImpersonate` / `CanResetPassword`, `DomainWideDelegateTo` / `DelegatesInto` / `WorkspaceMember`, `CanJoin`, and `CanRead` are all add-only and stay absent until their source Workspace data has been enumerated, so older graphs are byte-for-byte unchanged.
- Convenience members (`projectOwner/Editor/Viewer`) are skipped as group-membership endpoints; they are already expanded to concrete principals upstream.

## Inferred Permission Edges

The inferred-permissions stage (`stage_3_inferred_permissions.py`) re-runs the dangerous-rule matcher over *implied* permissions and emits a parallel family. Shape:

```text
principal
  -> HasImpliedPermissions
  -> implied IAM binding node (role IMPLIED_PERMISSIONS@<scope>, kind GCPIamSimpleBinding)
  -> INFERRED_<RULE_NAME>
  -> resource
```

Every dangerous rule edge kind has an `INFERRED_<RULE_NAME>` counterpart minted by prefixing the original rule name with `INFERRED_`. Examples:

- `INFERRED_RESET_COMPUTE_STARTUP_SA`
- `INFERRED_START_COMPUTE_STARTUP_SA`
- `INFERRED_CREATE_AND_INVOKE_CLOUDFUNCTION_AS_SA`
- `INFERRED_UPDATE_AND_INVOKE_CLOUDFUNCTION_AS_SA`
- `INFERRED_CREATE_CLOUDSCHEDULER_JOB_AS_SA`
- `INFERRED_CAN_MODIFY_PROJECT_IAM`

## Cloud Resource Manager ServiceAccount Principal Sets

OpenGraph expands Cloud Resource Manager principal sets for service accounts into explicit membership edges:

- `principalSet://cloudresourcemanager.googleapis.com/projects/<PROJECT_NUMBER>/type/ServiceAccount`
- `principalSet://cloudresourcemanager.googleapis.com/folders/<FOLDER_NUMBER>/type/ServiceAccount`
- `principalSet://cloudresourcemanager.googleapis.com/organizations/<ORG_NUMBER>/type/ServiceAccount`

Graph shape:

```text
serviceAccount:<email>
  -> MemberOfPrincipalSet
  -> principalSet://cloudresourcemanager.googleapis.com/.../type/ServiceAccount
```

Interpretation note:

- `MemberOfPrincipalSet` only models principal-set membership, not permission grants by itself. The edge is emitted only when the principal set already appears in IAM members, and carries `membership_dynamic=true`.
- Effective access still comes from the IAM binding path:
  `serviceAccount:<email> -> MemberOfPrincipalSet -> principalSet://... -> HAS_IAM_BINDING -> binding -> target resource`
- So even when a folder/org principal set member is bound at project scope, the grant still applies to that bound project resource (not arbitrary resources in other projects).
- Membership is dynamic with hierarchy changes. If a project moves into or out of a folder or organization, the service accounts included by that principal set change as well.

Reference: [Google Cloud principal identifiers](https://docs.cloud.google.com/iam/docs/principal-identifiers)

## Workload Identity Pools and Providers

OpenGraph also expands cached IAM Workload Identity Federation resources into explicit nodes:

```text
project
  -> ExistsInProject
  -> workload identity pool

project
  -> ExistsInProject
  -> workload identity provider

workload identity provider
  -> IdentityProviderInPool
  -> workload identity pool
```

Interpretation note:

- This first-pass model is inventory/topology only.
- It shows that a provider exists and which pool it belongs to.
- It does not yet imply that any external identity can actually federate or that any service account impersonation path exists.

OpenGraph also enriches workload identity pool principals seen in IAM bindings:

- `principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/subject/<SUBJECT>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/group/<GROUP_ID>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/attribute.<ATTRIBUTE_NAME>/<ATTRIBUTE_VALUE>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/*`
- `principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/kubernetes.serviceaccount.uid/<SERVICEACCOUNT_UID>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/namespace/<NAMESPACE>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/kubernetes.cluster/https://container.googleapis.com/v1/projects/<PROJECT_ID>/locations/<LOCATION>/clusters/<CLUSTER_NAME>`
- Legacy GKE format: `serviceAccount:<PROJECT_ID>.svc.id.goog[<NAMESPACE>/<KSA>]`

Graph shape:

```text
principal://... or principalSet://...
  -> FederatedPrincipalInPool
  -> workload identity pool
```

Provider nodes are also enriched with configuration metadata such as:

- `provider_source_kind`
- `provider_type`
- `issuer_uri`
- `allowed_audiences`
- `attribute_mapping`
- `attribute_condition`
- `has_attribute_condition`

Currently recognized `provider_source_kind` values in the graph:

- `github`
- `gitlab`
- `terraform`
- `aws`
- `azure`
- `saml`
- `oidc`
- `unknown`

For providers that have no attribute condition, OpenGraph emits a broad-trust external-source warning node and a `CanFederateWith` edge. The external-source node kind depends on the provider classification:

```text
GitHubNoCondition / GitLabNoCondition / TerraformNoCondition / AWSNoCondition /
AzureNoCondition / SAMLNoCondition / OIDCNoCondition / ProviderNoCondition
  -> CanFederateWith
  -> workload identity provider
```

(All of these external-source nodes carry kind `GCPExternalIdentitySource`; `ProviderNoCondition` is the fallback when the source kind is unknown.)

Selector interpretation note:

- `subject`, `group`, and `attribute.NAME` selectors are only fully satisfiable when at least one provider in the pool maps the corresponding value.
- For GKE-managed pools (`<PROJECT_ID>.svc.id.goog`), GKE selector kinds are treated as natively supported (`kubernetes.serviceaccount.name`, `kubernetes.serviceaccount.uid`, `kubernetes.namespace`, `kubernetes.cluster`) even when external-provider mappings are not present.
- OpenGraph records whether the selector appears supported by the currently discovered provider mappings with properties such as:
  - `wif_selector_supported`
  - `wif_selector_support_status`
  - `wif_selector_support_reason`
  - `wif_supporting_provider_names`

Practical provider-classification note:

- GitHub detection is based on the GitHub Actions OIDC issuer.
- GitLab detection is based on GitLab OIDC issuer strings.
- Terraform detection is based on Terraform Cloud issuer strings.
- Azure detection is based on Microsoft Entra / Azure AD issuer strings.
- Other OIDC providers fall back to `oidc`.
- Providers that do not match the current heuristics fall back to `unknown`.

## Dangerous Rule Edges

These edge kinds come from `gcpwn/mappings/og_defined_edges.json`. Every dangerous edge hangs off a binding/combo node (`principal -[HAS_IAM_BINDING|HAS_COMBO_BINDING]-> binding-node -[dangerous edge]-> resource`), never directly off the principal.

The emitted edge kind equals the rule name (SCREAMING_SNAKE_CASE). No separate `edge_type` field exists in the rule definitions — the rule name is the edge kind.

### Default single-permission rule edges

Each maps one IAM permission to a `binding-node -> target` edge.

**priv_escalation category** (default):

| Edge Kind | Permission | Target |
| --- | --- | --- |
| `CAN_MODIFY_PROJECT_IAM` | `resourcemanager.projects.setIamPolicy` | project |
| `CAN_MODIFY_FOLDER_IAM` | `resourcemanager.folders.setIamPolicy` | folder |
| `CAN_MODIFY_ORG_IAM` | `resourcemanager.organizations.setIamPolicy` | org |
| `CAN_MODIFY_SA_IAM` | `iam.serviceAccounts.setIamPolicy` | service account |
| `CAN_MODIFY_COMPUTE_INSTANCE_IAM` | `compute.instances.setIamPolicy` | compute instance |
| `CAN_MODIFY_CLOUD_RUN_FUNCTION_IAM` | `cloudfunctions.functions.setIamPolicy` | cloud function |
| `CAN_MODIFY_SECRET_MANAGER_SECRET_IAM` | `secretmanager.secrets.setIamPolicy` | secret |
| `CAN_IMPERSONATE_SA` | `iam.serviceAccounts.implicitDelegation` | service account |
| `CAN_CREATE_SA_ACCESS_TOKEN` | `iam.serviceAccounts.getAccessToken` | service account |
| `CAN_SIGN_JWT_AS_SA` | `iam.serviceAccounts.signJwt` | service account |
| `CAN_SIGN_BLOB_AS_SA` | `iam.serviceAccounts.signBlob` | service account |
| `CAN_CREATE_SA_OIDC_TOKEN` *(include-all only)* | `iam.serviceAccounts.getOpenIdToken` | service account |
| `CAN_CREATE_SA_KEY` | `iam.serviceAccountKeys.create` | service account |
| `CAN_CREATE_SA_HMAC_KEY` *(include-all only)* | `storage.hmacKeys.create` | service account |
| `CAN_CREATE_CLOUDBUILD_DEFAULT_IDENTITY` | `cloudbuild.builds.create` | Cloud Build default SA |
| `CAN_UPDATE_CLOUDBUILD_BUILD` | `cloudbuild.builds.update` | Cloud Build build |
| `CAN_MODIFY_CLOUD_RUN_SERVICE_IAM` | `run.services.setIamPolicy` | Cloud Run service |
| `CAN_MODIFY_CLOUD_RUN_JOB_IAM` | `run.jobs.setIamPolicy` | Cloud Run job |
| `CAN_MODIFY_BUCKET_IAM` | `storage.buckets.setIamPolicy` | bucket |
| `CAN_MODIFY_KMS_CRYPTOKEY_IAM` | `cloudkms.cryptoKeys.setIamPolicy` | KMS crypto key |
| `CAN_CREATE_ACCESS_POLICY_BINDING_PROJECT` | `resourcemanager.projects.createPolicyBinding` | project |
| `CAN_CREATE_ACCESS_POLICY_BINDING_FOLDER` | `resourcemanager.folders.createPolicyBinding` | folder |
| `CAN_CREATE_ACCESS_POLICY_BINDING_ORG` | `resourcemanager.organizations.createPolicyBinding` | org |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_PROJECT` | `resourcemanager.projects.updatePolicyBinding` | project |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_FOLDER` | `resourcemanager.folders.updatePolicyBinding` | folder |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_ORG` | `resourcemanager.organizations.updatePolicyBinding` | org |

Rules marked *(include-all only)* are gated behind `--include-all` and suppressed in default output.

**sensitive_resource_access category** (default):

| Edge Kind | Permission | Target |
| --- | --- | --- |
| `CAN_READ_SECRET_DATA` | `secretmanager.versions.access` | secret |
| `EXPORT_BQ_TABLE_TO_GCS` | `bigquery.tables.export` | BigQuery table |
| `BQ_STORAGE_READ_API_EXFIL` | `bigquery.readsessions.create` | BigQuery table |
| `DECRYPT_WITH_KMS_KEY` | `cloudkms.cryptoKeyVersions.useToDecrypt` | KMS crypto key version |
| `SIGN_WITH_KMS_KEY` | `cloudkms.cryptoKeyVersions.useToSign` | KMS crypto key version |
| `ACCESS_BACKUP_RESTORE_POINT` | `backupdr.restorePoint.access` | Backup DR restore point |
| `GENERATE_ORACLE_AUTONOMOUS_DB_WALLET` | `oracledatabase.autonomousDatabases.generateWallet` | Oracle Autonomous DB |
| `RESET_ALLOYDB_ADMIN_PASSWORD` | `alloydb.clusters.resetAdminPassword` | AlloyDB cluster |
| `CONNECT_TO_CLOUD_SQL_DB` | `cloudsql.instances.connect` | Cloud SQL instance |
| `CREATE_CLOUDSQL_SSL_CERT` | `cloudsql.sslCerts.create` | Cloud SQL instance |
| `READ_DEVELOPERCONNECT_GIT_READ_TOKEN` | `developerconnect.gitRepositoryLinks.fetchReadToken` | git repo link |
| `READ_DEVELOPERCONNECT_GIT_TOKEN` | `developerconnect.gitRepositoryLinks.fetchReadWriteToken` | git repo link |
| `READ_WORKSTATION_ACCESS_TOKEN` | `workstations.workstations.use` | workstation |
| `READ_VMWARE_NSX_CREDENTIALS` | `vmwareengine.privateClouds.showNsxCredentials` | VMware private cloud |
| `READ_VMWARE_VCENTER_CREDENTIALS` | `vmwareengine.privateClouds.showVcenterCredentials` | VMware private cloud |
| `READ_DATAFUSION_SECURE_KEY` | `datafusion.secureKeys.getSecret` | Data Fusion instance |
| `MINT_DATAPROC_NODE_OAUTH_TOKEN` | `dataprocrm.nodes.mintOAuthToken` | Dataproc node |
| `READ_API_KEY_STRING` | `apikeys.keys.getKeyString` | API key |

**storage_read_access category** (opt-in):

| Edge Kind | Permission | Target |
| --- | --- | --- |
| `CAN_READ_STORAGE_OBJECT` | `storage.objects.get` | bucket |

### Collapsed role edges

When a binding satisfies dangerous rules via a broad role, the individual dangerous edges collapse to a single high-signal edge:

| Role | Collapsed edge type |
| --- | --- |
| `roles/owner` | `ROLE_OWNER` |
| `roles/editor` | `ROLE_EDITOR` |

The collapsed edge keeps `dangerous_rule_names` / `dangerous_edge_types` properties listing the individual rules it folded. Multi-permission workflow edge types are exempt from collapsing (see below) so owner/editor can still feed combo paths.

### Default multi-permission rule edges (combo targets)

These rules require permissions from multiple roles simultaneously. The graph path is:

```
principal -[HAS_COMBO_BINDING]-> GCPIamMultiBinding -[RULE_NAME]-> resource or GCPIamCapability -[RULE_NAME]-> target SA
```

The `via` field in the rule determines the intermediate node type:
- `via=resource`: the hop edge goes to a real resource node (e.g. Compute instance); the same rule name is used again as the terminal edge from the resource to the target SA.
- `via=capability`: the hop edge goes to a synthetic `GCPIamCapability` node; the same rule name is used again as the terminal edge from the capability to the target SA.

Both the intermediate hop and the terminal edge use the rule name as the edge kind. No separate `edge_type` is defined in any current rule.

| Edge Kind (= Rule Name) | Description | via |
| --- | --- | --- |
| `RESET_COMPUTE_STARTUP_SA` | Inject startup script + reset RUNNING VM → execute as attached SA | resource |
| `START_COMPUTE_STARTUP_SA` | Inject startup script + start STOPPED VM → execute as attached SA | resource |
| `INJECT_SSH_KEY_PROJECT_METADATA` | Inject SSH key via project-level common instance metadata → SSH into any project VM | capability |
| `IAP_TUNNEL_TO_VM_SA` | IAP-tunnel into RUNNING VM + steal SA token from metadata endpoint | resource |
| `CREATE_AND_INVOKE_CLOUDFUNCTION_AS_SA` | Create + invoke Cloud Function with attached SA | capability |
| `UPDATE_AND_INVOKE_CLOUDFUNCTION_AS_SA` | Update + invoke existing Cloud Function → retrieve SA token | capability |
| `CREATE_CLOUDSCHEDULER_JOB_AS_SA` | Create Cloud Scheduler job bound to target SA | capability |
| `CREATE_CLOUDBUILD_AS_SA` | Submit Cloud Build build pinned to target SA | capability |
| `CREATE_CLOUDRUN_SERVICE_AS_SA` | Deploy Cloud Run service bound to target SA | capability |
| `UPDATE_CLOUDRUN_SERVICE_AS_SA` | Update existing Cloud Run service to attach target SA + invoke | capability |
| `CREATE_CLOUDRUN_JOB_AS_SA` | Create Cloud Run job bound to target SA | capability |
| `UPDATE_CLOUDRUN_JOB_AS_SA` | Update existing Cloud Run job to attach target SA + run | capability |
| `CREATE_CLOUDRUN_WORKERPOOL_AS_SA` | Create Cloud Run worker pool bound to target SA | capability |
| `CREATE_CLOUDTASKS_TASK_AS_SA` | Enqueue Cloud Tasks task that runs as target SA | capability |
| `CREATE_CLOUDWORKFLOWS_EXECUTION_AS_SA` | Create Cloud Workflows execution as target SA | capability |
| `CREATE_BATCH_JOB_AS_SA` | Submit Batch job bound to target SA | capability |
| `CREATE_DATAPROC_BATCH_AS_SA` | Submit Dataproc Serverless batch bound to target SA | capability |
| `CREATE_DATAPROC_WORKFLOW_TEMPLATE_AS_SA` | Instantiate Dataproc Workflow Template bound to target SA | capability |
| `CREATE_DATAFLOW_JOB_AS_SA` | Launch Dataflow streaming/batch job bound to target SA | capability |
| `CREATE_DATAFLOW_DATAPIPELINE_AS_SA` | Create + trigger Dataflow Data Pipeline bound to target SA | capability |
| `CREATE_DATAPLEX_TASK_AS_SA` | Create Dataplex Spark task bound to target SA | capability |
| `CREATE_VERTEX_CUSTOM_JOB_AS_SA` | Submit Vertex AI Custom Training job bound to target SA | capability |
| `CREATE_VERTEX_PIPELINE_JOB_AS_SA` | Run Vertex AI Pipeline bound to target SA | capability |
| `CREATE_VERTEX_REASONING_ENGINE_AS_SA` | Deploy Vertex AI Reasoning Engine bound to target SA | capability |
| `CREATE_VERTEX_ENDPOINT_AS_SA` | Deploy model to Vertex AI Endpoint bound to target SA | capability |
| `CREATE_APPENGINE_VERSION_AS_SA` | Deploy App Engine version bound to target SA | capability |
| `UPDATE_APPENGINE_APPLICATION_AS_SA` | PATCH App Engine application-level service account field to swap in target SA | capability |
| `CREATE_COMPOSER_ENV_AS_SA` | Create Cloud Composer environment with target SA attached | capability |
| `CREATE_APP_INTEGRATION_AS_SA` | Create Application Integration workflow that runs as target SA | capability |
| `CREATE_FIREBASE_BACKEND_AS_SA` | Create Firebase App Hosting backend bound to target SA | capability |
| `CREATE_WORKBENCH_INSTANCE_AS_SA` | Create Vertex AI Workbench instance with target SA attached | capability |
| `CREATE_NOTEBOOKS_EXECUTION_AS_SA` | Submit Notebooks execution bound to target SA | capability |
| `CREATE_TPU_NODE_AS_SA` | Create TPU node with target SA attached | capability |
| `CREATE_WORKSTATION_AS_SA` | Create Cloud Workstation with target SA in startup script | capability |
| `CREATE_DATAFUSION_INSTANCE_AS_SA` | Create Cloud Data Fusion instance with target SA as Dataproc SA | capability |
| `CREATE_CLOUDDEPLOY_RELEASE_AS_SA` | Create Cloud Deploy release that executes as target SA | capability |
| `CREATE_DEPLOYMENTMANAGER_DEPLOYMENT_AS_SA` | Create Deployment Manager deployment that runs as target SA | capability |
| `CREATE_INFRAMANAGER_DEPLOYMENT_AS_SA` | Create Infrastructure Manager deployment bound to target SA | capability |
| `CREATE_VMMIGRATION_IMAGE_IMPORT_AS_SA` | Create VM Migration image import job bound to target SA | capability |
| `CREATE_VMMIGRATION_MIGRATING_VM_AS_SA` | Create migrating VM resource bound to target SA | capability |
| `CONFIGURE_WORKLOAD_IDENTITY_IMPERSONATION` | Create a WIF pool + provider configured to map an attacker-controlled external identity to the target SA | capability |
| `CREATE_CLOUDBUILD_TRIGGER_AS_SA` | Create Cloud Build trigger that runs as target SA | capability |
| `CREATE_APIGATEWAY_OIDC_AS_SA` | Create API Gateway with OIDC SA binding to target SA | capability |
| `CREATE_CLOUDTASKS_TASK_ON_EXISTING_QUEUE_AS_SA` | Enqueue a task on an existing Cloud Tasks queue that runs as target SA | resource |
| `UPDATE_SCHEDULER_JOB_AS_SA` | Update existing Cloud Scheduler HTTP job's OIDC service account to target SA | resource |
| `SSH_CLOUDRUN_JOB_AS_SA` | SSH into Cloud Run Job execution environment + steal SA token | resource |
| `SSH_CLOUDRUN_WORKERPOOL_AS_SA` | SSH into Cloud Run Worker Pool instance + steal SA token | resource |
| `CREATE_RUN_WORKERPOOL_AS_SA` | Create persistent Cloud Run Worker Pool bound to target SA | capability |
| `CREATE_EVENTARC_TRIGGER_AS_SA` | Create Eventarc trigger with target SA as OIDC service account | capability |
| `UPDATE_EVENTARC_TRIGGER_AS_SA` | Update existing Eventarc trigger to attach target SA | resource |
| `CREATE_EVENTARC_PIPELINE_OAUTH2_AS_SA` | Create Eventarc pipeline with oauth_token_authentication.service_account_email=target SA | capability |
| `UPDATE_COMPOSER_ENV_AS_SA` | ConfusedComposer: update Composer environment to swap in target SA | resource |
| `EXEC_COMPOSER_ENV_AS_SA` | Execute arbitrary Airflow CLI command in Cloud Composer environment as target SA | resource |
| `CREATE_VERTEX_TRAINING_PIPELINE_AS_SA` | Create Vertex AI Training Pipeline with custom container + steal SA token | capability |
| `CREATE_VERTEX_NOTEBOOK_RUNTIME_AS_SA` | Create Colab Enterprise runtime configured to run as target SA | capability |
| `CREATE_VERTEX_TUNING_JOB_AS_SA` | Create Vertex AI TuningJob with serviceAccount=target SA | capability |
| `DEPLOY_VERTEX_ENDPOINT_CUSTOM_CONTAINER_AS_SA` | Create Vertex AI Endpoint + register custom prediction container running as target SA | capability |
| `UPDATE_VERTEX_REASONINGENGINE_AS_SA` | PATCH existing Reasoning Engine spec.serviceAccount to target SA | resource |
| `CREATE_VERTEX_NOTEBOOK_EXECUTION_AS_SA` | Create Vertex AI Workbench Notebook Execution (notebookExecutionJob) bound to target SA | capability |
| `SWAP_COMPUTE_INSTANCE_SA` | Stop VM, swap its attached SA to target SA, restart it | resource |
| `OS_ADMIN_LOGIN_COMPUTE_AS_SA` | SSH as root via OS Login + steal SA token from metadata service | resource |
| `OS_LOGIN_COMPUTE_AS_SA` | SSH (non-root) via OS Login + access metadata SA token if VM has metadata server binding | resource |
| `CREATE_COMPUTE_INSTANCE_AS_SA` | Create new Compute VM with target SA attached + startup script exfil | capability |
| `ACCESS_VM_VIA_IAP_TUNNEL` | Use IAP TCP tunneling to SSH into existing GCE VM without external IP | resource |
| `SET_SA_COMPUTE_STARTUP_SA` | Swap stopped instance's service account to target SA without modifying startup script | resource |
| `UPDATE_CUSTOM_ROLE_ADD_PERMISSIONS` | Update existing custom IAM role (that source holds) to add escalating permissions | resource |
| `CREATE_GKE_CLUSTER_AS_SA` | Create GKE cluster with high-privilege SA as node service account | capability |
| `ESCALATE_GKE_RBAC_AS_SA` | Escalate K8s ClusterRole to include broader permissions than caller holds | resource |
| `CREATE_GKE_CLUSTERROLEBINDING_AS_SA` | Create K8s ClusterRoleBinding granting cluster-admin to an entity controlled by the caller | resource |
| `EXCHANGE_GKE_SA_TOKEN_VIA_WIF` | Create K8s ServiceAccount token; if SA has WIF binding, exchange for target SA GCP token | resource |
| `EXEC_GKE_POD_AS_SA` | Attach to running container (stdin/stdout) to steal SA token | resource |
| `IMPERSONATE_SYSTEM_MASTERS_GROUP` | container.clusters.impersonate enables kubectl --as=system:masters escalation | resource |
| `CREATE_POD_STEAL_SA_TOKEN` | Create pod in GKE cluster namespace; pod runs on node's SA + exposes token | capability |
| `CREATE_DATAPROC_CLUSTER_AS_SA` | Create Dataproc cluster with target SA as node service account | capability |
| `CREATE_DATAPROC_SESSION_AS_SA` | Create Dataproc Interactive Session (Spark/Jupyter) bound to target SA | capability |
| `CREATE_BQ_SPARK_PROCEDURE_AS_SA` | Create BigQuery Spark connection + run Spark stored procedure as the connection's managed SA | capability |
| `DELEGATE_BQ_CONNECTION_AS_SA` | Use existing BigQuery Spark connection configured with target SA | resource |
| `CREATE_BQ_DATATRANSFER_CONFIG_AS_SA` | Create BigQuery Data Transfer Service scheduled query running as target SA | capability |
| `CREATE_WORKSTATION_CONFIG_AS_SA` | Create Cloud Workstations WorkstationConfig with target SA in host config | capability |
| `CREATE_INFRA_MANAGER_DEPLOYMENT_AS_SA` | Infrastructure Manager deployment with serviceAccount=target SA | capability |
| `CREATE_VM_MIGRATION_IMAGE_IMPORT_AS_SA` | VM Migration Image Import with serviceAccount=target SA | capability |
| `CALL_API_AS_SA_VIA_INTEGRATION` | Create + deploy + invoke Application Integration workflow configured with target SA | capability |
| `EXECUTE_APP_INTEGRATION_AS_SA` | Create Application Integration version with runAsServiceAccount=target SA | capability |
| `CREATE_RESOURCE_VIA_FLEET_GATEWAY` | POST to create K8s resources through GKE Connect Gateway REST API | resource |
| `MODIFY_FLEET_CLUSTER_RESOURCE_PUT` | PUT (create/replace) any K8s resource on fleet-enrolled cluster through Connect Gateway | resource |
| `MODIFY_FLEET_CLUSTER_RESOURCE_PATCH` | PATCH any existing K8s resource on fleet-enrolled cluster through Connect Gateway | resource |
| `CREATE_APIGEE_PROXY_AS_SA` | Deploy Apigee API proxy with ?serviceAccount=target SA query parameter | capability |
| `CREATE_DATAFORM_WORKFLOW_AS_SA` | Create Dataform repository + SQL workflow configured to run as target SA | capability |
| `CREATE_HYPERCOMPUTE_CLUSTER_AS_SA` | Create HyperCompute Cluster (Slurm HPC) with SlurmNodeSet.serviceAccount=target SA | capability |
| `CREATE_RBE_WORKER_POOL_AS_SA` | Create Remote Build Execution worker pool with target SA as worker SA | capability |

These combo rule edges are excluded from the `ROLE_OWNER`/`ROLE_EDITOR` collapse, so they remain visible even when the binding originates from `roles/owner` or `roles/editor`.

For rule definitions and customization workflow, see [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

## Conditions and Inheritance (effect on emitted nodes/edges)

- **IAM conditions are pass-through.** A conditioned binding gets a deterministic node-id suffix `#cond:<10-hex-hash>` and carries `conditional=true`, `condition_expr_raw`, and `condition_hash`, but the CEL expression is not evaluated. The same expression always yields the same hash (deduplication); distinct expressions yield distinct nodes. `--cond-eval` does not yet narrow resources, so output is identical with it on or off.
- **Inheritance fan-out.** With `--expand-inherited`, an ancestor (org/folder) binding is fanned down to every descendant scope; each descendant binding node id gets a `@<scope>#src:<source>` provenance suffix and its own dangerous edges. Without it, the ancestor binding stays attached to the ancestor only. A binding that is both inherited and conditioned carries both suffixes: `...#src:<source>#cond:<hash>`.

## Get Exact Types from Your Run

Because some edge kinds are rule-driven and some node types are data-driven, the exact set can vary by environment and flags.

Use SQL to enumerate what your current workspace actually emitted:

```bash
data sql --db service "SELECT DISTINCT node_type FROM opengraph_nodes ORDER BY node_type;"
data sql --db service "SELECT DISTINCT edge_type FROM opengraph_edges ORDER BY edge_type;"
```
