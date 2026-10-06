# OpenGraph - Default Priv Escalation Mode

This page describes what "default" OpenGraph output emphasizes before you add `--include-all`.

## Table of Contents

- [Default Behavior](#user-content-default-behavior)
- [Default Dangerous Rule Set](#user-content-default-dangerous-rule-set)
- [Collapsed Role Edges](#user-content-collapsed-role-edges)

## Default Behavior

By default, OpenGraph focuses on high-signal escalation and abuse paths:

- Emits dangerous single-permission rule edges
- Emits dangerous multi-permission rule edges
- Emits collapsed high-signal role edges (`ROLE_OWNER`, `ROLE_EDITOR`)
- Trims lower-signal noise that is not part of the dangerous-rule pathing model

This is the fastest mode for operator triage.

Default dangerous-edge definitions come from `gcpwn/mappings/og_defined_edges.json`.

To modify those routes or add your own, see [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

### Basic Roles (Collapsed High-Signal Output)

For broad built-in roles, default mode prefers collapsed role edges over many individual dangerous edges.

| Role | Emitted Edge | Behavior |
| --- | --- | --- |
| `roles/owner` | `ROLE_OWNER` | Collapses multiple matching dangerous-path edges into one high-signal edge where applicable |
| `roles/editor` | `ROLE_EDITOR` | Collapses multiple matching dangerous-path edges into one high-signal edge where applicable |

This keeps default output readable and reduces duplicate path noise.

#### Example: `roles/owner` collapse behavior

Assume `user:alice@example.com` has `roles/owner` on `project:A`.

In default mode, OpenGraph prefers a single collapsed edge:

```text
alice@example.com -> HAS_IAM_BINDING -> roles/owner@project:A -> ROLE_OWNER -> target resource
```

Instead of emitting many separate dangerous edges (for example `CAN_IMPERSONATE_SA`, `CAN_CREATE_SA_KEY`, and other matched rule edges) for the same binding-target path.

When this collapse happens, the emitted `ROLE_OWNER` edge includes collapsed-rule context in edge properties such as:

- `dangerous_rule_names`
- `dangerous_edge_types`
- `dangerous_rule_descriptions`
- `collapsed_role_name`
- `collapsed_role_edge`

### Single-permission rules (priv_escalation category)

The edge kind emitted equals the rule name. Rules marked *(include-all only)* are suppressed unless `--include-all` is passed.

| Edge Kind | Permission |
| --- | --- |
| `CAN_MODIFY_PROJECT_IAM` | `resourcemanager.projects.setIamPolicy` |
| `CAN_MODIFY_FOLDER_IAM` | `resourcemanager.folders.setIamPolicy` |
| `CAN_MODIFY_ORG_IAM` | `resourcemanager.organizations.setIamPolicy` |
| `CAN_MODIFY_SA_IAM` | `iam.serviceAccounts.setIamPolicy` |
| `CAN_MODIFY_COMPUTE_INSTANCE_IAM` | `compute.instances.setIamPolicy` |
| `CAN_MODIFY_CLOUD_RUN_FUNCTION_IAM` | `cloudfunctions.functions.setIamPolicy` |
| `CAN_MODIFY_SECRET_MANAGER_SECRET_IAM` | `secretmanager.secrets.setIamPolicy` |
| `CAN_IMPERSONATE_SA` | `iam.serviceAccounts.implicitDelegation` |
| `CAN_CREATE_SA_ACCESS_TOKEN` | `iam.serviceAccounts.getAccessToken` |
| `CAN_SIGN_JWT_AS_SA` | `iam.serviceAccounts.signJwt` |
| `CAN_SIGN_BLOB_AS_SA` | `iam.serviceAccounts.signBlob` |
| `CAN_CREATE_SA_OIDC_TOKEN` *(include-all only)* | `iam.serviceAccounts.getOpenIdToken` |
| `CAN_CREATE_SA_KEY` | `iam.serviceAccountKeys.create` |
| `CAN_CREATE_SA_HMAC_KEY` *(include-all only)* | `storage.hmacKeys.create` |
| `CAN_CREATE_CLOUDBUILD_DEFAULT_IDENTITY` | `cloudbuild.builds.create` |

`CAN_READ_SECRET_DATA` (`secretmanager.versions.access`) is a single-permission rule in the **`sensitive_resource_access`** category, which is also included by default. See [Edge Categories](OpenGraph-Overview-and-Usage#edge-categories).

### Multi-permission rules (combo rules)

Combo rules require permissions from multiple distinct IAM bindings (a resource-level capability plus `iam.serviceAccounts.actAs` on a target SA). The edge kind for every hop equals the rule name. The full set is listed in [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables#default-multi-permission-rule-edges-combo-targets).

A representative subset:

| Edge Kind | Summary |
| --- | --- |
| `RESET_COMPUTE_STARTUP_SA` | Inject startup script into a RUNNING VM + reset it to execute as the attached SA |
| `START_COMPUTE_STARTUP_SA` | Inject startup script into a STOPPED VM + start it to execute as the attached SA |
| `IAP_TUNNEL_TO_VM_SA` | IAP-tunnel into a RUNNING VM and steal the SA token from the metadata endpoint |
| `CREATE_AND_INVOKE_CLOUDFUNCTION_AS_SA` | Create + invoke Cloud Function with attached SA |
| `UPDATE_AND_INVOKE_CLOUDFUNCTION_AS_SA` | Update + invoke existing Cloud Function to execute as SA |
| `CREATE_CLOUDSCHEDULER_JOB_AS_SA` | Create Cloud Scheduler job bound to target SA |
| `CREATE_CLOUDRUN_SERVICE_AS_SA` | Deploy Cloud Run service bound to target SA |
| `CREATE_CLOUDRUN_JOB_AS_SA` | Create Cloud Run job bound to target SA |
| `CREATE_BATCH_JOB_AS_SA` | Submit Batch job bound to target SA |
| `CREATE_VERTEX_CUSTOM_JOB_AS_SA` | Submit Vertex AI Custom Training job bound to target SA |
| `CONFIGURE_WORKLOAD_IDENTITY_IMPERSONATION` | Create WIF pool + provider to map an attacker-controlled external identity to the target SA |

(90 total combo rules across all via types — see the full table in Node/Edge Tables.)

## Collapsed Role Edges

Default mode emits collapsed edges for broad basic roles:

- `roles/owner` -> `ROLE_OWNER`
- `roles/editor` -> `ROLE_EDITOR`

These collapse multiple dangerous matches into a single high-signal edge per path.

If you need denser/raw graph coverage, use [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All).
