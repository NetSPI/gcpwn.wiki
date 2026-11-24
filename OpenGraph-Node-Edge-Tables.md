# OpenGraph - Node/Edge Tables

Table reference for the node and edge types emitted by GCPwn OpenGraph.

Coverage note:

- Some edge kinds are rule-driven from `og_defined_edges.json`.
- Some node types are generated dynamically from resource types.
- This page documents the families emitted by the pipeline stages (`stage_1_principals` -> `stage_6_deny_policies`) plus the built-in rule kinds. The `principal_type()` / `gcp_resource_node_type()` helpers in `core_helpers.py` decide identity/resource node kinds; the dangerous-rule edge kinds come from `og_defined_edges.json` via `iam_bindings_shared_helpers.py`.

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
| `GCPPrincipalSet` | `principalSet://...` (Cloud Resource Manager (CRM) SA sets, WIF group/attribute/`*` sets) | IAM binding + resource expansion stages |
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
| `GCPIamCapability` | Intermediate capability node for combo rules with `via: capability` | IAM binding multi-permission stage |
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
| `GCPApiKey` | API Keys (`READ_API_KEY_STRING` target) |
| `GCPBigQueryConnection` | BigQuery connections (`DELEGATE_BQ_CONNECTION_AS_SA` target) |
| `GCPDeveloperConnectGitRepoLink` | DeveloperConnect git repo links (`READ_DEVELOPERCONNECT_*` target) |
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
| `CanFederateAs` | No-condition `GCPExternalIdentitySource` can federate **as** a pool-wide (`/*`) principalSet and assume its grants — the confused-deputy blast radius. Only pool-wide selectors are linked; subject/group/attribute-scoped principalSets are not (the external identity can't forge the signed claim they require). | resource expansion stage |

## Identity / Membership Edges

Seeded in `stage_1_principals.py` from Workspace and IAM data. All of these edges are **add-only**: each stays absent until its source Workspace data has been enumerated, so older graphs are byte-for-byte unchanged.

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

Note: convenience members (`projectOwner/Editor/Viewer`) are skipped as group-membership endpoints; they are already expanded to concrete principals upstream.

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
- `INFERRED_CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA`
- `INFERRED_UPDATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA`
- `INFERRED_CREATE_CLOUDRUN_SERVICE_IMAGE_AS_SA`
- `INFERRED_CREATE_CLOUDRUN_SERVICE_FUNC_AS_SA`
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

OpenGraph also enriches workload identity pool principals seen in IAM bindings (subject / group / attribute / pool-wide `/*` selectors, plus GKE `svc.id.goog` forms).

<details>
<summary>Recognized principal / principalSet selector URI forms</summary>

- `principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/subject/<SUBJECT>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/group/<GROUP_ID>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/attribute.<ATTRIBUTE_NAME>/<ATTRIBUTE_VALUE>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/*`
- `principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/kubernetes.serviceaccount.uid/<SERVICEACCOUNT_UID>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/namespace/<NAMESPACE>`
- `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/kubernetes.cluster/https://container.googleapis.com/v1/projects/<PROJECT_ID>/locations/<LOCATION>/clusters/<CLUSTER_NAME>`
- Legacy GKE format: `serviceAccount:<PROJECT_ID>.svc.id.goog[<NAMESPACE>/<KSA>]`

</details>

Graph shape:

```text
principal://... or principalSet://...
  -> FederatedPrincipalInPool
  -> workload identity pool
```

Provider nodes are also enriched with configuration metadata, and classified into a recognized `provider_source_kind`.

<details>
<summary>Provider-node metadata properties and recognized source kinds</summary>

Metadata properties: `provider_source_kind`, `provider_type`, `issuer_uri`, `allowed_audiences`, `attribute_mapping`, `attribute_condition`, `has_attribute_condition`.

Recognized `provider_source_kind` values: `github`, `gitlab`, `terraform`, `aws`, `azure`, `saml`, `oidc`, `unknown`.

</details>

For providers that have no attribute condition, OpenGraph emits a broad-trust external-source warning node and a `CanFederateWith` edge. The external-source node kind depends on the provider classification:

```text
GitHubNoCondition / GitLabNoCondition / TerraformNoCondition / AWSNoCondition /
AzureNoCondition / SAMLNoCondition / OIDCNoCondition / ProviderNoCondition
  -> CanFederateWith
  -> workload identity provider
```

(All of these external-source nodes carry kind `GCPExternalIdentitySource`; `ProviderNoCondition` is the fallback when the source kind is unknown.)

Selector interpretation note:

- `subject`, `group`, and `attribute.NAME` selectors are only fully satisfiable when at least one provider in the pool maps the corresponding value. GKE-managed pools (`<PROJECT_ID>.svc.id.goog`) treat GKE selector kinds (`kubernetes.serviceaccount.name` / `.uid`, `kubernetes.namespace`, `kubernetes.cluster`) as natively supported even without external-provider mappings.
- Whether a selector looks supported by the discovered provider mappings is recorded on properties `wif_selector_supported`, `wif_selector_support_status`, `wif_selector_support_reason`, and `wif_supporting_provider_names`.

At-a-glance exposure badge. Each WIF principalSet node also carries a blue-team **exposure** read — `wif_exposure_tier`, `wif_exposure_source`, and a combined `wif_exposure` (`tier:source`) — that joins the binding's selector breadth with the pool's providers:

| `wif_exposure_tier` | Meaning |
| --- | --- |
| `external_unscoped` | Pool-wide (`/*`) binding **and** at least one provider has no attribute condition → any identity from that IdP can federate in (confused-deputy; the most exposed) |
| `external_conditioned` | Pool-wide binding but every provider narrows via an attribute condition → inspect the condition |
| `external_unresolved` | Pool-wide binding but no provider was enumerated for the pool → breadth undeterminable |
| `external_scoped` | Binding pins a specific repo/attribute/group/GKE workload |
| `external_pinned` | Binding pins a single subject |

`wif_exposure_source` is the IdP (`github`, `gitlab`, `aws`, `oidc`, …). Note: these are federated (signed-identity) sources — the truly anonymous members `allUsers` / `allAuthenticatedUsers` are their own node kinds (`GCPAllUsers` / `GCPAllAuthenticatedUsers`), so no WIF tier is ever labelled "anonymous".

Provider classification is heuristic, by issuer:

| `provider_source_kind` | Detected by |
| --- | --- |
| `github` | GitHub Actions OIDC issuer |
| `gitlab` | GitLab OIDC issuer strings |
| `terraform` | Terraform Cloud issuer strings |
| `azure` | Microsoft Entra / Azure AD issuer strings |
| `oidc` | any other OIDC provider (fallback) |
| `unknown` | matches no current heuristic (fallback) |

## Dangerous Rule Edges

These edge kinds come from `gcpwn/mappings/og_defined_edges.json`. Every dangerous edge hangs off a binding/combo node (`principal -[HAS_IAM_BINDING|HAS_COMBO_BINDING]-> binding-node -[dangerous edge]-> resource`), never directly off the principal.

The emitted edge kind equals the rule name (SCREAMING_SNAKE_CASE) for `priv_escalation` / `sensitive_resource_access` / `storage_read_access` rules — the rule name is the edge kind. Only the `collapsed_role_edges` block uses an explicit `edge_type` field (`ROLE_OWNER` / `ROLE_EDITOR`).

Each rule may also carry a `status` field — `CONFIRMED` (abuse reproduced in a real tenant), `VALIDATED` (mechanism verified), or `PROPOSED` (believed-exploitable, not yet live-tested). Status is informational for triage and does **not** change whether the edge is emitted.

Footnote legend (used in the tables below): **§** = resource-only `setIamPolicy` edge, hidden by default, shown with `--include-resource-iam`; **†** = `require_node_sa` (fires only against GKE clusters with a non-default node-pool SA); **‡** = combo rule with `via: resource`.

> **What's in the default graph.** The default graph is the `priv_escalation` rules plus the single `CAN_READ_SECRET_DATA` edge. The `§`/`--include-resource-iam` trimming and the `default_include` exception are called out per-row in the tables below. For the full default-set rationale (and the note that the 32/52 rules-checked counts printed to stdout count rules *evaluated*, not edge kinds graphed) see [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior); for the opt-in `--edge-categories` tiers see [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories).

### Default single-permission rule edges

Each maps one IAM permission to a `binding-node -> target` edge.

**priv_escalation category** (default):

| Edge Kind | Permission | Target |
| --- | --- | --- |
| `CAN_MODIFY_PROJECT_IAM` | `resourcemanager.projects.setIamPolicy` | project |
| `CAN_MODIFY_FOLDER_IAM` | `resourcemanager.folders.setIamPolicy` | folder |
| `CAN_MODIFY_ORG_IAM` | `resourcemanager.organizations.setIamPolicy` | org |
| `CAN_MODIFY_SA_IAM` | `iam.serviceAccounts.setIamPolicy` | service account |
| `CAN_MODIFY_COMPUTE_INSTANCE_IAM` § | `compute.instances.setIamPolicy` | compute instance |
| `CAN_MODIFY_CLOUD_RUN_FUNCTION_IAM` § | `cloudfunctions.functions.setIamPolicy` | cloud function |
| `CAN_MODIFY_SECRET_MANAGER_SECRET_IAM` | `secretmanager.secrets.setIamPolicy` | secret |
| `CAN_IMPERSONATE_SA` | `iam.serviceAccounts.implicitDelegation` | service account |
| `CAN_CREATE_SA_ACCESS_TOKEN` | `iam.serviceAccounts.getAccessToken` | service account |
| `CAN_CREATE_SA_OIDC_TOKEN` *(include-all only)* | `iam.serviceAccounts.getOpenIdToken` | service account |
| `CAN_CREATE_SA_KEY` | `iam.serviceAccountKeys.create` | service account |
| `CAN_MODIFY_CLOUD_RUN_SERVICE_IAM` § | `run.services.setIamPolicy` | Cloud Run service |
| `CAN_MODIFY_CLOUD_RUN_JOB_IAM` § | `run.jobs.setIamPolicy` | Cloud Run job |
| `CAN_MODIFY_BUCKET_IAM` § | `storage.buckets.setIamPolicy` | bucket |
| `CAN_MODIFY_KMS_CRYPTOKEY_IAM` § | `cloudkms.cryptoKeys.setIamPolicy` | KMS crypto key |
| `CAN_CREATE_ACCESS_POLICY_BINDING_PROJECT` | `resourcemanager.projects.createPolicyBinding` | project |
| `CAN_CREATE_ACCESS_POLICY_BINDING_FOLDER` | `resourcemanager.folders.createPolicyBinding` | folder |
| `CAN_CREATE_ACCESS_POLICY_BINDING_ORG` | `resourcemanager.organizations.createPolicyBinding` | org |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_PROJECT` | `resourcemanager.projects.updatePolicyBinding` | project |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_FOLDER` | `resourcemanager.folders.updatePolicyBinding` | folder |
| `CAN_UPDATE_ACCESS_POLICY_BINDING_ORG` | `resourcemanager.organizations.updatePolicyBinding` | org |
| `UPDATE_CUSTOM_ROLE_ADD_PERMISSIONS` | `iam.roles.update` | project |
| `DELEGATE_BQ_CONNECTION_AS_SA` | `bigquery.connections.delegate` + `bigquery.connections.use` | BigQuery connection |
| `EXCHANGE_KSA_TOKEN_VIA_WIF` | `container.serviceAccounts.createToken` | GKE cluster |
| `ATTACH_GKE_POD_STEAL_NODE_SA` † | `container.pods.attach` | GKE cluster |
| `CREATE_GKE_POD_STEAL_NODE_SA` † | `container.pods.create` | GKE cluster |
| `IMPERSONATE_SYSTEM_MASTERS_GROUP` † | `container.clusters.impersonate` | GKE cluster |
| `UPDATE_COMPOSER_ENV_AS_SA` | `composer.environments.update` | Composer env |
| `EXEC_COMPOSER_ENV_AS_SA` | `composer.environments.executeAirflowCommand` | Composer env |
| `CREATE_RESOURCE_VIA_FLEET_GATEWAY` | `gkehub.gateway.post` | fleet membership |
| `MODIFY_FLEET_CLUSTER_RESOURCE_PUT` | `gkehub.gateway.put` | fleet membership |
| `MODIFY_FLEET_CLUSTER_RESOURCE_PATCH` | `gkehub.gateway.patch` | fleet membership |

Rules marked *(include-all only)* are gated behind `--include-all` and suppressed in default output. Rules marked **†** carry `require_node_sa` — they only fire against GKE clusters that have at least one node pool running a **non-default** service account (clusters on the Compute Engine default SA are skipped as non-actionable).

Rules marked **§** are resource-only `setIamPolicy` edges (`sa_token_theft_without_actas` is `false`, or `"partial"` for `CAN_MODIFY_CLOUD_RUN_JOB_IAM`): they grant control of the resource but not SA-token theft on their own (reaching the attached SA still needs `actAs`), so they are **hidden by default** and shown only with `--include-resource-iam`. Of the `setIamPolicy` rules above, only the org / folder / project / service-account and Secret Manager secret edges (`CAN_MODIFY_ORG_IAM`, `CAN_MODIFY_FOLDER_IAM`, `CAN_MODIFY_PROJECT_IAM`, `CAN_MODIFY_SA_IAM`, `CAN_MODIFY_SECRET_MANAGER_SECRET_IAM`) are graphed in the default output.

**sensitive_resource_access category** (opt-in, except `CAN_READ_SECRET_DATA`):

| Edge Kind | Permission | Target | In default graph? |
| --- | --- | --- | --- |
| `CAN_READ_SECRET_DATA` | `secretmanager.versions.access` | secret | **default** — via `default_include` |
| `EXPORT_BQ_TABLE_TO_GCS` | `bigquery.tables.export` | BigQuery table | opt-in: `--edge-categories sensitive_resource_access` |
| `BQ_STORAGE_READ_API_EXFIL` | `bigquery.readsessions.create` | BigQuery table | opt-in: `--edge-categories sensitive_resource_access` |
| `DECRYPT_WITH_KMS_KEY` | `cloudkms.cryptoKeyVersions.useToDecrypt` | KMS crypto key | opt-in: `--edge-categories sensitive_resource_access` |
| `SIGN_WITH_KMS_KEY` | `cloudkms.cryptoKeyVersions.useToSign` | KMS crypto key | opt-in: `--edge-categories sensitive_resource_access` |
| `CONNECT_TO_CLOUD_SQL_DB` | `cloudsql.instances.connect` | Cloud SQL instance | opt-in: `--edge-categories sensitive_resource_access` |
| `CREATE_CLOUDSQL_SSL_CERT` | `cloudsql.sslCerts.create` | Cloud SQL instance | opt-in: `--edge-categories sensitive_resource_access` |
| `READ_DEVELOPERCONNECT_GIT_READ_TOKEN` | `developerconnect.gitRepositoryLinks.fetchReadToken` | git repo link | opt-in: `--edge-categories sensitive_resource_access` |
| `READ_DEVELOPERCONNECT_GIT_TOKEN` | `developerconnect.gitRepositoryLinks.fetchReadWriteToken` | git repo link | opt-in: `--edge-categories sensitive_resource_access` |
| `READ_WORKSTATION_ACCESS_TOKEN` | `workstations.workstations.use` | workstation | opt-in: `--edge-categories sensitive_resource_access` |
| `READ_API_KEY_STRING` | `apikeys.keys.getKeyString` | API key | opt-in: `--edge-categories sensitive_resource_access` |

The `In default graph?` column above says which rows load by default: `CAN_READ_SECRET_DATA` is the one `sensitive_resource_access` edge that rides along (via `default_include`); the rest need `--edge-categories sensitive_resource_access`. See [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories).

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

By default, `ROLE_OWNER` / `ROLE_EDITOR` fan out only to **service accounts** and to **org / folder / project** scopes. Both roles hold `iam.serviceAccounts.actAs` and `iam.serviceAccountKeys.create`, so the real privilege-escalation paths are the collapsed edge to a service account (identity assumption) and the self-grant-any-role edge at an org/folder/project scope — those are kept. Fan-out to non-identity resources (VMs, buckets, KMS keys, etc.) is pure resource control and is **hidden by default**; show it with `--include-resource-iam`.

### Default multi-permission rule edges (combo targets)

These rules require permissions from multiple roles simultaneously. The graph path is:

```
principal -[HAS_COMBO_BINDING]-> GCPIamMultiBinding -[RULE_NAME]-> resource or GCPIamCapability -[RULE_NAME]-> target SA
```

The `via` field in the rule determines the intermediate node type:
- `via=resource`: the hop edge goes to a real resource node (e.g. Compute instance); the same rule name is used again as the terminal edge from the resource to the target SA.
- `via=capability`: the hop edge goes to a synthetic `GCPIamCapability` node; the same rule name is used again as the terminal edge from the capability to the target SA.

Both the intermediate hop and the terminal edge use the rule name as the edge kind. No separate `edge_type` is defined in any current rule.

The priv_escalation category currently defines **52 combo rules** (46 `via: capability`, 6 `via: resource`). Because the exact set changes as services are added, the authoritative list is `og_defined_edges.json`.

<details>
<summary>Regenerate the current combo-rule list from <code>og_defined_edges.json</code></summary>

```bash
python3 -c "import json;d=json.load(open('gcpwn/mappings/og_defined_edges.json'));\
[print(s+':', ', '.join(n for n,r in rs.items() if 'requires' in r)) \
 for s,rs in d['priv_escalation'].items() if any('requires' in r for r in rs.values())]"
```

</details>

Current combo rules, grouped by service:

| Service | Combo rule edges (= rule names) |
| --- | --- |
| iam | `CONFIGURE_WORKLOAD_IDENTITY_IMPERSONATION` |
| compute | `CREATE_COMPUTE_INSTANCE_AS_SA`, `RESET_COMPUTE_STARTUP_SA` ‡, `START_COMPUTE_STARTUP_SA` ‡ |
| gke | `CREATE_GKE_CLUSTER_STEAL_NODE_SA`, `UPDATE_GKE_CLUSTER_STEAL_NODE_SA` |
| cloudrun | `CREATE_CLOUDRUN_SERVICE_IMAGE_AS_SA`, `UPDATE_CLOUDRUN_SERVICE_IMAGE_AS_SA`, `CREATE_CLOUDRUN_SERVICE_FUNC_AS_SA`, `UPDATE_CLOUDRUN_SERVICE_FUNC_AS_SA`, `CREATE_AND_INVOKE_CLOUDRUN_JOB_AS_SA`, `UPDATE_AND_INVOKE_CLOUDRUN_JOB_AS_SA`, `CREATE_CLOUDRUN_WORKERPOOL_AS_SA`, `SSH_CLOUDRUN_SERVICE_AS_SA` ‡, `SSH_CLOUDRUN_JOB_AS_SA` ‡, `SSH_CLOUDRUN_WORKERPOOL_AS_SA` ‡ |
| cloudfunctions | `CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA`, `UPDATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA` (CF V1 only; CF V2 / gen2 edges are under cloudrun as FUNC edges above) |
| cloudbuild | `CREATE_CLOUDBUILD_BUILD_AS_SA` |
| cloudscheduler | `CREATE_CLOUDSCHEDULER_JOB_AS_SA`, `UPDATE_SCHEDULER_JOB_AS_SA` |
| cloudtasks | `CREATE_CLOUDTASKS_TASK_AS_SA`, `CREATE_CLOUDTASKS_TASK_ON_EXISTING_QUEUE_AS_SA` ‡ |
| composer | `CREATE_COMPOSER_ENV_AS_SA` |
| appengine | `CREATE_APPENGINE_VERSION_AS_SA` |
| vertex | `CREATE_VERTEX_CUSTOM_JOB_AS_SA`, `CREATE_VERTEX_KFP_JOB_AS_SA`, `CREATE_VERTEX_REASONING_ENGINE_AS_SA`, `UPDATE_VERTEX_REASONINGENGINE_AS_SA`, `CREATE_VERTEX_TRAININGJOB_AS_SA`, `CREATE_VERTEX_NOTEBOOK_RUNTIME_AS_SA`, `DEPLOY_VERTEX_ENDPOINT_CUSTOM_CONTAINER_AS_SA` |
| notebooks | `CREATE_WORKBENCH_INSTANCE_AS_SA`, `CREATE_NOTEBOOKS_EXECUTION_AS_SA` |
| dataproc | `CREATE_DATAPROC_CLUSTER_AS_SA`, `CREATE_DATAPROC_BATCH_AS_SA`, `CREATE_DATAPROC_WORKFLOW_TEMPLATE_AS_SA` |
| dataflow | `CREATE_DATAFLOW_JOB_AS_SA`, `CREATE_DATAFLOW_DATAPIPELINE_AS_SA` |
| bigquery | `CREATE_BQ_SPARK_PROCEDURE_AS_SA` |
| datafusion | `CREATE_DATAFUSION_INSTANCE_AS_SA` |
| dataplex | `CREATE_DATAPLEX_TASK_AS_SA`, `CREATE_DATAPLEX_LAKE_TASK_AS_SA` |
| batch | `CREATE_BATCH_JOB_AS_SA` |
| workflows | `CREATE_CLOUDWORKFLOWS_EXECUTION_AS_SA` |
| tpu | `CREATE_TPU_NODE_AS_SA` |
| workstations | `CREATE_WORKSTATION_AS_SA` |
| clouddeploy | `CREATE_CLOUDDEPLOY_RELEASE_AS_SA` |
| deploymentmanager | `CREATE_DEPLOYMENTMANAGER_DEPLOYMENT_AS_SA` |
| inframanager | `CREATE_INFRA_MANAGER_DEPLOYMENT_AS_SA` |
| appintegrations | `CREATE_APP_INTEGRATION_AS_SA`, `CALL_API_AS_SA_VIA_INTEGRATION` |
| apigateway | `CREATE_APIGATEWAY_OIDC_AS_SA` |
| apigee | `CREATE_APIGEE_PROXY_AS_SA` |

Rules marked **‡** are `via: resource` (the hop lands on an existing enumerated resource, then the same rule name is the terminal edge to the target SA); all others are `via: capability` (the hop lands on a synthetic `GCPIamCapability` node). Every combo rule carries an `act_as` requirement (`iam.serviceAccounts.actAs` on the target SA); a rule may also carry a `status` of `VALIDATED` / `CONFIRMED` / `PROPOSED` (see below).

These combo rule edges are excluded from the `ROLE_OWNER`/`ROLE_EDITOR` collapse, so they remain visible even when the binding originates from `roles/owner` or `roles/editor`.

For rule definitions and customization workflow, see [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

## Conditions and Inheritance (effect on emitted nodes/edges)

- **IAM conditions.** A conditioned binding gets a `#cond:<10-hex-hash>` node-id suffix (plus `conditional=true`, `condition_expr_raw`, `condition_hash`) and is recorded but not applied by default; `--cond-eval` narrows it to matching resources. Full mechanics: [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals).
- **Inheritance fan-out.** With `--expand-inherited`, an ancestor (org/folder) binding fans down to each descendant scope, each descendant node gaining a `@<scope>#src:<source>` provenance suffix and its own dangerous edges; a binding that is both inherited and conditioned carries both suffixes (`...#src:<source>#cond:<hash>`). Full mechanics: [OpenGraph - Inheritance and Include-All](OpenGraph-Inheritance-and-Include-All).

## Get Exact Types from Your Run

Because some edge kinds are rule-driven and some node types are data-driven, the exact set can vary by environment and flags.

Use SQL to enumerate what your current workspace actually emitted:

```bash
data sql --db service "SELECT DISTINCT node_type FROM opengraph_nodes ORDER BY node_type;"
data sql --db service "SELECT DISTINCT edge_type FROM opengraph_edges ORDER BY edge_type;"
```
