# OpenGraph - Default Priv Escalation Mode

This page describes what "default" OpenGraph output emphasizes before you add `--include-all`.

## Table of Contents

- [Default Behavior](#user-content-default-behavior)
- [Default Dangerous Rule Set](#user-content-default-dangerous-rule-set)
- [Collapsed Role Edges](#user-content-collapsed-role-edges)

## Default Behavior

By default, OpenGraph builds a high-signal privilege-escalation graph — the fastest mode for operator triage. Each default behavior and the flag that changes it:

| What default mode does | How to change it |
| --- | --- |
| Emits dangerous single- and multi-permission rule edges (the `priv_escalation` category) | `--edge-categories` adds `sensitive_resource_access` / `storage_read_access` / `all` |
| Emits collapsed high-signal role edges (`ROLE_OWNER`, `ROLE_EDITOR`) | see [Collapsed Role Edges](#user-content-collapsed-role-edges) |
| Trims lower-signal noise outside the dangerous-rule pathing model | `--include-all` keeps the generic (non-escalation) IAM binding edges |
| Includes exactly one data-read edge — `CAN_READ_SECRET_DATA` (via its `default_include` flag); every other `sensitive_resource_access` and all `storage_read_access` edges stay opt-in | `--edge-categories sensitive_resource_access,storage_read_access` (or `all`) |
| Hides resource-only `setIamPolicy` edges (grant resource control but don't reach the attached SA without `actAs`) | `--include-resource-iam` |
| Fans out `ROLE_OWNER` / `ROLE_EDITOR` only to service accounts and org/folder/project scopes (owner/editor hold `actAs` + key-create, so the SA edge and self-grant-at-scope edges are the real escalation) | `--include-resource-iam` keeps their fan-out to other resources |

Default dangerous-edge definitions come from `gcpwn/mappings/og_defined_edges.json`. To modify those routes or add your own, see [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

> The "32 single-permission rules / 52 combo rules" line printed at run time counts rules **evaluated**, not edge kinds **graphed** — the 6 resource-only `setIamPolicy` rules are matched (so owner/editor fan-out works) then trimmed from the default graph unless `--include-resource-iam` is passed.

## Default Dangerous Rule Set

The default graph's edges come from a rule set of single- and multi-permission attack techniques. The full, authoritative inventory — every edge kind, permission, and target, across all categories — lives on the [Dangerous Rule Edges](OpenGraph-Node-Edge-Tables#user-content-dangerous-rule-edges) section of the Node/Edge Tables page. A representative subset is shown here.

### Single-permission rules (priv_escalation)

The emitted edge kind equals the rule name. Rules marked *(include-all only)* are suppressed unless `--include-all` is passed.

| Edge Kind | Permission |
| --- | --- |
| `CAN_MODIFY_PROJECT_IAM` | `resourcemanager.projects.setIamPolicy` |
| `CAN_IMPERSONATE_SA` | `iam.serviceAccounts.implicitDelegation` |
| `CAN_CREATE_SA_ACCESS_TOKEN` | `iam.serviceAccounts.getAccessToken` |
| `CAN_CREATE_SA_KEY` | `iam.serviceAccountKeys.create` |
| `CAN_CREATE_SA_OIDC_TOKEN` *(include-all only)* | `iam.serviceAccounts.getOpenIdToken` |
| `IMPERSONATE_SYSTEM_MASTERS_GROUP` ¹ | `container.clusters.impersonate` |
| `CREATE_GKE_POD_STEAL_NODE_SA` ¹ | `container.pods.create` |

See the [full single-permission table](OpenGraph-Node-Edge-Tables#user-content-default-single-permission-rule-edges) for the complete list (the `CAN_MODIFY_*_IAM` setIamPolicy family, access-policy bindings, Composer, Fleet gateway, Developer Connect, Workstations, and more).

¹ **`require_node_sa` filter** — these edges are only emitted for clusters that have a non-default service account configured on at least one node pool. Clusters whose node pools run as the Compute Engine default SA are excluded: that SA has minimal permissions by default and is rarely a useful escalation target.

`CAN_READ_SECRET_DATA` (`secretmanager.versions.access`) is a single-permission rule in the **`sensitive_resource_access`** category, not `priv_escalation`. It is the one data-read edge on by default (it carries a `default_include` flag); the rest of that category, and all of `storage_read_access`, are opt-in, as the [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories) section lays out.

### Multi-permission rules (combo rules)

Combo rules require permissions from multiple distinct IAM bindings (a resource-level capability plus `iam.serviceAccounts.actAs` on a target SA). The edge kind for every hop equals the rule name.

| Edge Kind | Summary |
| --- | --- |
| `RESET_COMPUTE_STARTUP_SA` | Inject startup script into a RUNNING VM + reset it to execute as the attached SA |
| `CREATE_AND_INVOKE_CLOUDFUNCTION_AS_SA` | Create + invoke Cloud Function with attached SA |
| `CREATE_CLOUDRUN_SERVICE_AS_SA` | Deploy Cloud Run service bound to target SA |
| `CREATE_BATCH_JOB_AS_SA` | Submit Batch job bound to target SA |
| `CONFIGURE_WORKLOAD_IDENTITY_IMPERSONATION` | Create WIF pool + provider to map an attacker-controlled external identity to the target SA |

52 combo rules in all (46 `via=capability`, 6 `via=resource`). See the [full combo-target table](OpenGraph-Node-Edge-Tables#user-content-default-multi-permission-rule-edges-combo-targets).

## Collapsed Role Edges

For broad basic roles, default mode prefers a single collapsed edge over many individual dangerous edges:

| Role | Emitted Edge |
| --- | --- |
| `roles/owner` | `ROLE_OWNER` |
| `roles/editor` | `ROLE_EDITOR` |

The collapsed edge keeps the folded rules in its properties — the rule names, their edge types and descriptions, and the collapsed role name. Combo (`*_AS_SA`) edges are **exempt** from collapsing, so they stay visible even when the grant source is `roles/owner` / `roles/editor`. By default these edges fan out only to service accounts and org/folder/project scopes; `--include-resource-iam` keeps their fan-out to other resources.

The [Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges) section of the Node/Edge Tables page has the collapse mechanics and the fan-out rationale in full.

If you need denser/raw graph coverage, use [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All).
