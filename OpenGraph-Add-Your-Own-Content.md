# OpenGraph - Add Your Own Content

Use this page to add your own privilege-escalation route definitions to GCPwn OpenGraph.

## Table of Contents

- [Files You Edit](#files-you-edit)
- [Allowed Scope Tokens](#allowed-scope-tokens)
- [Add Necessary Permission Mapping](#add-necessary-permission-mapping)
- [Base JSON Keys (Rule File Format)](#base-json-keys-rule-file-format)
- [Common `target_selector` Keys](#common-target_selector-keys)
- [Single-Permission Edge: Add Your First Rule](#single-permission-edge-add-your-first-rule)
- [Multi-Permission: Simple (No Additional Hop Nodes)](#multi-permission-simple-no-additional-hop-nodes)
- [Multi-Permission Multi-Hop (No Capability Node)](#multi-permission-multi-hop-no-capability-node)
- [Multi-Permission with Capability Node](#multi-permission-with-capability-node)
- [Multi-Permission with N-Nodes](#multi-permission-with-n-nodes)
- [Scope Field Quick Clarification](#scope-field-quick-clarification)
- [Validation Workflow](#validation-workflow)

## Files You Edit

| File | Purpose |
| --- | --- |
| `gcpwn/mappings/og_privilege_escalation_paths.json` | Rule definitions (`single_permission_rules`, `multi_permission_rules`) |
| `gcpwn/mappings/og_permission_to_roles_map.json` | Permission-to-role map used to validate required permissions |

If a required permission is missing from `og_permission_to_roles_map.json`, the rule will be skipped.

## Allowed Scope Tokens

Use these tokens in `resource_scopes_possible` (including group-level `requires_groups[].resource_scopes_possible`):

| Token | Typical Meaning |
| --- | --- |
| `org` | Organization scope |
| `folder` | Folder scope |
| `project` | Project scope |
| `computeinstance` | Compute Engine VM instance |
| `bucket` | Cloud Storage bucket |
| `cloudfunction` | Cloud Function |
| `service-account` | IAM service account |
| `secrets` | Secret Manager secret |
| `kmskeyring` | KMS key ring |
| `kmscryptokey` | KMS crypto key |
| `kmskeyversion` | KMS key version |
| `cloudrunservice` | Cloud Run service |
| `cloudrunjob` | Cloud Run job |
| `artifactregistryrepo` | Artifact Registry repository |
| `pubsubtopic` | Pub/Sub topic |
| `pubsubsubscription` | Pub/Sub subscription |
| `pubsubsnapshot` | Pub/Sub snapshot |
| `pubsubschema` | Pub/Sub schema |
| `servicedirectorynamespace` | Service Directory namespace |
| `servicedirectoryservice` | Service Directory service |
| `spannerinstance` | Cloud Spanner instance |
| `spannerdatabase` | Cloud Spanner database |
| `cloudtasksqueue` | Cloud Tasks queue |
| `cloudsqlinstance` | Cloud SQL instance |
| `bigquerydataset` | BigQuery dataset |
| `bigquerytable` | BigQuery table |
| `bigqueryroutine` | BigQuery routine |

## Add Necessary Permission Mapping

Before you add a new OpenGraph rule, make sure each permission in that rule exists in `gcpwn/mappings/og_permission_to_roles_map.json`. Otherwise the tool can't determine if a role contains the permission.

If a permission is missing, generate a mapping with the helper script in `scripts/`:

1. Add the missing permission(s), one per line, to:

```text
scripts/build_predfined_perm_to_role_input.txt
```

2. Run the mapping script from the repo root (authenticated `gcloud` session required). Note you want to run this with the auth in your own GCP project (ex. a free account):

```bash
./scripts/build_predefined_perm_to_roles.sh scripts/build_predfined_perm_to_role_input.txt > perm_to_role_mappings.json
```

3. Review generated output:

```bash
cat perm_to_role_mappings.json
```

4. Update `gcpwn/mappings/og_permission_to_roles_map.json` with the generated mapping entries.

You can merge only the new keys you need, or replace the full file with your generated mapping set if that is your workflow.

## Base JSON Keys (Rule File Format)

Top-level keys in `og_privilege_escalation_paths.json`:

| Key | Required | Purpose |
| --- | --- | --- |
| `single_permission_rules` | Yes | One-permission dangerous routes |
| `multi_permission_rules` | Yes | Multi-permission/combo routes |
| `collapsed_role_edges` | Yes | Collapsed role edge behavior (`ROLE_OWNER`, `ROLE_EDITOR`) |

## Common `target_selector` Keys

Use these keys whenever a rule or group includes `target_selector`:

| Key | Required | Purpose |
| --- | --- | --- |
| `mode` | Yes | Selector mode. Use `resource_types`. |
| `resource_types` | Yes | Resource node types to target (for example `computeinstance`, `service-account`, `kmscryptokey`). |
| `status_in` | Optional | Filter targets by status/state token (for example `RUNNING`). |

## Single-Permission Edge: Add Your First Rule

### Keys for a single-permission rule

| Key | Required | Purpose |
| --- | --- | --- |
| `permission` | Yes | Permission that triggers the edge |
| `description` | Recommended | Human-readable explanation for edge metadata |
| `resource_scopes_possible` | Recommended | Effective scopes where the permission match is allowed |
| `target_selector` | Usually yes | Which destination resource type(s) can receive this edge |
| `target_selector.status_in` | Optional | Restrict matched targets to specific statuses/states (for example `RUNNING`) |

### Example rule

Let's say we want to add `cloudkms.cryptoKeys.update` as a permission edge to graph. Assuming we already ran the steps under "Add Necessary Permission Mapping", add something like this under `single_permission_rules`:

```json
{
  "CAN_DISABLE_KMS_KEY": {
    "permission": "cloudkms.cryptoKeys.update",
    "description": "Can update KMS key configuration including disable operations.",
    "resource_scopes_possible": ["project", "kmscryptokey"],
    "target_selector": {
      "mode": "resource_types",
      "resource_types": ["kmscryptokey"]
    }
  }
}
```

How to read this:

- `resource_scopes_possible` defines where the binding can be evaluated as impactful for this rule.
- `target_selector.resource_types` defines where OpenGraph fans out destination edges.

So this rule checks bindings that include `cloudkms.cryptoKeys.update` and are effective at `project` or `kmscryptokey` scope, then emits edges to `kmscryptokey` resource nodes (not project nodes).

If you run OpenGraph with inheritance expansion (`--expand-inherited`), bindings inherited from org/folder scopes can still evaluate as impactful in lower scopes and contribute to this match.

### What this does

1. Finds bindings that include `cloudkms.cryptoKeys.update`.
2. Ensures the binding scope matches `resource_scopes_possible`.
3. Emits a `CAN_DISABLE_KMS_KEY` edge from binding node to matching KMS key resources.

## Multi-Permission: Simple (No Additional Hop Nodes)

Use `simple` for `multi_permission_type` when you are still working with three nodes: the subject, the IAM binding, and the target resource. There is no intermediate hop node. For paths involving intermediate hop nodes (for example, with `iam.serviceAccounts.actAs`), see the next sections.

If `multi_permission_type` is omitted and no `combo_hop` is provided, behavior defaults to `simple`.

Scope-coordination behavior:

- `same_scope_required`: contributors must resolve to the same exact effective scope (same scope type + same scope ID/name).
- `same_project_required`: contributors can come from different scopes, but must resolve to the same project.

If omitted, current behavior defaults to:
- `same_scope_required: true`
- `same_project_required: false`

| `same_scope_required` | `same_project_required` | Practical effect |
| --- | --- | --- |
| `true` | `true` | Strictest. Example: both required permission groups must resolve to the same project scope `project:prod-a` (or same exact resource scope if resource-scoped). |
| `true` | `false` | Still strict on scope identity. Example: both groups must still resolve to the same scope like `project:prod-a`; this behaves almost the same as above in most project-centric rules. |
| `false` | `true` | Most common for combo paths. Example: one permission can come from `project:prod-a` and another from `service-account:sa1@prod-a`, as long as both are in project `prod-a`. |
| `false` | `false` | Broadest. Example: one permission group could come from project `prod-a` and another from project `prod-b` if both match the rule. |

### Example rule

```json
{
  "CAN_RESET_VM_STARTUP_SIMPLE": {
    "description": "Can modify startup metadata and reset a running VM.",
    "multi_permission_type": "simple",
    "requires_all": [
      "compute.instances.get",
      "compute.instances.setMetadata",
      "compute.instances.reset"
    ],
    "resource_scopes_possible": ["project", "computeinstance"],
    "target_selector": {
      "mode": "resource_types",
      "resource_types": ["computeinstance"],
      "status_in": ["RUNNING"]
    },
    "same_scope_required": false,
    "same_project_required": true
  }
}
```

### How to read this

1. `requires_all` means all listed permissions must be present for the rule to match.
2. `resource_scopes_possible` allows those permissions to be evaluated at project or compute-instance scope.
3. `same_scope_required: false` allows those permissions to come from different scopes.
4. `same_project_required: true` keeps all contributing scopes within the same project.
5. `target_selector` narrows final targets to running `computeinstance` nodes.
6. Because this is `simple` and has no `combo_hop`, OpenGraph emits one direct edge to the target.

Note: `requires_groups` is optional in simple rules. Use it only when you need per-group selectors/scopes or when a later complex rule needs group IDs for hop routing.

Example path shape:

```text
user:alice@example.com
  --HAS_IAM_BINDING-->
iambinding:roles/custom.vmOperator@project:prod-a
  --CAN_RESET_VM_STARTUP_SIMPLE-->
computeinstance:vm-prod-a-01
```

## Multi-Permission Multi-Hop (No Capability Node)

This pattern links through one or more resource hops directly. This assumes all nodes being targeted exist (i.e. existing compute instances, crypto keys, etc.). If a node doesn't exist and you are doing some type of *.create permission for example, check the next section regarding capability  nodes.

### Additional keys for non-capability multi-hop rules

| Key | Required | Purpose |
| --- | --- | --- |
| `multi_permission_type` | Yes | Use `complex` |
| `requires_groups` | Yes | Grouped permission requirements |
| `combo_hop` | Yes | Controls hop chain + final target edge |
| `combo_hop.hops[].node_mode` | Yes | Set to `resource` |
| `combo_hop.hops[].from_groups` | Yes | Which permission group contributes to that hop |
| `combo_hop.target_from_groups` | Yes | Which group determines final target set |
| `requires_groups[].target_selector.status_in` | Optional | Restrict group target matches to specific statuses/states (for example `RUNNING`) |

### Example rule

```json
{
  "RESET_COMPUTE_STARTUP_SA_CUSTOM": {
    "description": "Reset running VM with startup script path + service account actAs path.",
    "multi_permission_type": "complex",
    "requires_groups": [
      {
        "id": "compute_metadata_reset_group",
        "permissions": [
          "compute.instances.get",
          "compute.instances.setMetadata",
          "compute.instances.reset"
        ],
        "resource_scopes_possible": ["project", "computeinstance"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["computeinstance"],
          "status_in": ["RUNNING"]
        }
      },
      {
        "id": "sa_actas_group",
        "permissions": ["iam.serviceAccounts.actAs"],
        "resource_scopes_possible": ["project", "service-account"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["service-account"]
        }
      }
    ],
    "same_scope_required": false,
    "same_project_required": true,
    "combo_hop": {
      "edge_to_target": "RESET_COMPUTE_STARTUP_SA_CUSTOM",
      "target_from_groups": ["sa_actas_group"],
      "hops": [
        {
          "edge_from_subject": "CAN_RESET_COMPUTE_WITH_STARTUP_SCRIPT",
          "node_mode": "resource",
          "from_groups": ["compute_metadata_reset_group"]
        }
      ]
    }
  }
}
```

### How to read this

1. Rule identity:
   - `RESET_COMPUTE_STARTUP_SA_CUSTOM` defines a resource-based multi-hop path (no synthetic capability node).
   - `multi_permission_type: "complex"` tells OpenGraph to evaluate this as a chained multi-step path (not a single direct edge).
2. `requires_groups`:
   - `compute_metadata_reset_group` is the compute-side permission group.
   - `sa_actas_group` is the service-account impersonation group.
   - Each group contains the permissions that can contribute to that stage of the path.
3. Target selectors inside groups:
   - `compute_metadata_reset_group.target_selector` narrows candidates to running `computeinstance` resources.
   - `sa_actas_group.target_selector` narrows candidates to `service-account` resources.
4. Scope coordination:
   - `same_scope_required: false` allows different scope objects (for example `project:prod-a` and `computeinstance:vm-1`).
   - `same_project_required: true` keeps contributors inside one project boundary.
5. Resource hop:
   - `combo_hop.hops[].node_mode: "resource"` means the hop traverses real discovered resources.
   - `edge_from_subject: "CAN_RESET_COMPUTE_WITH_STARTUP_SCRIPT"` is the intermediate hop edge.
6. Final edge:
   - `target_from_groups: ["sa_actas_group"]` uses the service-account group for final target resolution.
   - `edge_to_target: "RESET_COMPUTE_STARTUP_SA_CUSTOM"` is the final emitted edge type.

Practical interpretation: this rule represents “can reset/modify a running VM startup path” chained with “can actAs a service account,” and lands on real discovered targets.

Example path shape:

```text
user:alice@example.com
  --HAS_IAM_BINDING-->
combo_iambinding:RESET_COMPUTE_STARTUP_SA_CUSTOM@project:prod-a
  --CAN_RESET_COMPUTE_WITH_STARTUP_SCRIPT-->
computeinstance:vm-prod-a-01
  --RESET_COMPUTE_STARTUP_SA_CUSTOM-->
service-account:ci-runner@prod-a.iam.gserviceaccount.com
```

## Multi-Permission with Capability Node

This pattern is for multi-permission paths where the intermediate resource does not exist yet.

Example: if you want to model creating a compute instance with a service account (`iam.serviceAccounts.actAs` + `compute.instances.create`), that future VM is not a currently discovered resource node. In this case, OpenGraph inserts an intermediate **capability node** to represent that potential action path.

### Additional keys for capability-based multi-permission rules

| Key | Required | Purpose |
| --- | --- | --- |
| `multi_permission_type` | Yes | Use `complex` |
| `requires_groups` | Yes | Grouped permission requirements |
| `same_scope_required` | Optional | Force all contributors into same effective scope |
| `same_project_required` | Optional | Force all contributors into same project |
| `combo_hop` | Yes | Defines hop behavior and final edge |
| `combo_hop.hops[].node_mode` | Yes | Set to `capability` |
| `combo_hop.hops[].edge_from_subject` | Yes | Edge from combo binding to capability node |
| `combo_hop.edge_to_target` | Yes | Final edge from capability/hop to target |
| `requires_groups[].target_selector.status_in` | Optional | Restrict group target matches to specific statuses/states when applicable |

### Example rule

Add this under `multi_permission_rules`:

```json
{
  "ATTACH_SA_VIA_CREATE_CAPABILITY": {
    "description": "Create compute capability + service account actAs pivot.",
    "multi_permission_type": "complex",
    "requires_groups": [
      {
        "id": "compute_create_group",
        "permissions": ["compute.instances.create"],
        "resource_scopes_possible": ["project"]
      },
      {
        "id": "sa_actas_group",
        "permissions": ["iam.serviceAccounts.actAs"],
        "resource_scopes_possible": ["project", "service-account"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["service-account"]
        }
      }
    ],
    "same_scope_required": false,
    "same_project_required": true,
    "combo_hop": {
      "edge_to_target": "CAN_ATTACH_SERVICE_ACCOUNT",
      "target_from_groups": ["sa_actas_group"],
      "hops": [
        {
          "edge_from_subject": "CAN_CREATE_COMPUTE",
          "node_mode": "capability",
          "from_groups": ["compute_create_group"]
        }
      ]
    }
  }
}
```

### How to read this

1. Rule identity:
   - `ATTACH_SA_VIA_CREATE_CAPABILITY` is the rule name/edge family you are defining.
   - `multi_permission_type: "complex"` tells OpenGraph to build a chained path using `combo_hop` semantics instead of a one-edge simple emission.
2. `requires_groups`:
   - `id` is just a label for that permission group (for example `compute_create_group`).
   - `permissions` is the permission list tied to that group (for example `compute.instances.create`).
   - `resource_scopes_possible` defines where that group can match (for example `project` scope for VM create, or `service-account` scope for `actAs`).
3. Scope coordination:
   - `same_scope_required: false` means contributors do not have to come from the exact same scope object.
   - Real example: one contributor can be effective at `project:prod-a`, and another can be effective at `service-account:ci-runner@prod-a`.
   - `same_project_required: true` means those contributors must still resolve to the same project (for example both in `prod-a`).
4. Capability hop:
   - `combo_hop.hops[].node_mode: "capability"` means use a synthetic intermediate node (because the future VM may not exist yet).
   - `edge_from_subject: "CAN_CREATE_COMPUTE"` is the edge into that capability node from the combo/binding context.
5. Final targeting:
   - `target_from_groups: ["sa_actas_group"]` tells the rule to use that group context for final destination selection.
   - `edge_to_target: "CAN_ATTACH_SERVICE_ACCOUNT"` is the final emitted edge type.

Practical interpretation: this rule models “can create compute + can actAs service account” as a chained path, even when the future VM does not yet exist as a discovered resource node.

Example path shape:

```text
user:alice@example.com
  --HAS_IAM_BINDING-->
combo_iambinding:ATTACH_SA_VIA_CREATE_CAPABILITY@project:prod-a
  --CAN_CREATE_COMPUTE-->
capability:ATTACH_SA_VIA_CREATE_CAPABILITY@project:prod-a
  --CAN_ATTACH_SERVICE_ACCOUNT-->
service-account:ci-runner@prod-a.iam.gserviceaccount.com
```

## Multi-Permission with N-Nodes

Use this pattern when you want a longer chained path with many intermediate nodes. You can make the hop list as large as needed for your use case.

### Example rule (long chain)

```json
{
  "CHAINED_VM_TO_SA_TO_SECRET_PATH": {
    "description": "Example long chain across multiple intermediate nodes.",
    "multi_permission_type": "complex",
    "requires_groups": [
      {
        "id": "vm_create_group",
        "permissions": ["compute.instances.create"],
        "resource_scopes_possible": ["project"]
      },
      {
        "id": "vm_modify_group",
        "permissions": ["compute.instances.setMetadata", "compute.instances.reset"],
        "resource_scopes_possible": ["project", "computeinstance"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["computeinstance"],
          "status_in": ["RUNNING"]
        }
      },
      {
        "id": "sa_actas_group",
        "permissions": ["iam.serviceAccounts.actAs"],
        "resource_scopes_possible": ["project", "service-account"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["service-account"]
        }
      },
      {
        "id": "secret_access_group",
        "permissions": ["secretmanager.versions.access"],
        "resource_scopes_possible": ["project", "secrets"],
        "target_selector": {
          "mode": "resource_types",
          "resource_types": ["secrets"]
        }
      }
    ],
    "same_scope_required": false,
    "same_project_required": true,
    "combo_hop": {
      "edge_to_target": "CAN_REACH_SECRET_DATA_PATH",
      "target_from_groups": ["secret_access_group"],
      "hops": [
        {
          "id": "hop_1_create_capability",
          "edge_from_subject": "CAN_STAGE_VM_CREATION",
          "node_mode": "capability",
          "from_groups": ["vm_create_group"]
        },
        {
          "id": "hop_2_modify_vm",
          "edge_from_subject": "CAN_MODIFY_VM_RUNTIME",
          "node_mode": "resource",
          "from_groups": ["vm_modify_group"]
        },
        {
          "id": "hop_3_attach_sa",
          "edge_from_subject": "CAN_BIND_SERVICE_ACCOUNT",
          "node_mode": "resource",
          "from_groups": ["sa_actas_group"]
        }
      ]
    }
  }
}
```

### How to read this

1. `multi_permission_type: "complex"` enables chained path behavior through `combo_hop.hops`.
2. Each entry in `hops` adds another step in the chain.
3. You can mix hop types:
   - `node_mode: "capability"` for synthetic future-action nodes
   - `node_mode: "resource"` for real discovered resources
4. `target_from_groups` picks which group drives final destination targeting.
5. Add as many hops as needed; OpenGraph processes them in order.

Example 6-node path shape:

```text
user:alice@example.com
  --HAS_IAM_BINDING-->
combo_iambinding:CHAINED_VM_TO_SA_TO_SECRET_PATH@project:prod-a
  --CAN_STAGE_VM_CREATION-->
capability:CHAINED_VM_TO_SA_TO_SECRET_PATH@project:prod-a
  --CAN_MODIFY_VM_RUNTIME-->
computeinstance:vm-prod-a-01
  --CAN_BIND_SERVICE_ACCOUNT-->
service-account:ci-runner@prod-a.iam.gserviceaccount.com
  --CAN_REACH_SECRET_DATA_PATH-->
secret:projects/prod-a/secrets/payroll-api-key
```

## Validation Workflow

1. Add/update your rule in `og_privilege_escalation_paths.json`.
2. Ensure every required permission exists in `og_permission_to_roles_map.json`.
3. Rebuild OpenGraph:

```bash
modules run enum_gcp_cloud_hound_data --expand-inherited --reset --out Bloodhound_Output.json
```

4. Import into BloodHound and verify:
   - edge kind exists
   - path shape matches intended rule pattern
   - target selector and scope filters behave as expected
