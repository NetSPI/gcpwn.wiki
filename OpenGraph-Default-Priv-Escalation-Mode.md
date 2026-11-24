# OpenGraph - Default Priv Escalation Mode

What a bare `process_og_gcpwn_data` run puts in the graph — and which flag widens it. ("Priv escalation" = who can gain higher privilege or move laterally.)

```bash
# Default run = high-signal privilege-escalation graph
modules run process_og_gcpwn_data --reset --out Bloodhound_Output
```

## Table of Contents

- [Default Behavior](#user-content-default-behavior)
- [Default Dangerous Rule Set](#user-content-default-dangerous-rule-set)
- [Collapsed Role Edges](#user-content-collapsed-role-edges)

## Default Behavior

The default graph is tuned for fast operator triage: high-signal escalation edges only, noise trimmed. Each thing default mode does, and the flag that changes it:

| What default mode does | How to change it |
| --- | --- |
| Emits dangerous single- and multi-permission rule edges (the `priv_escalation` category) | `--edge-categories` adds `sensitive_resource_access` / `storage_read_access` / `all` |
| Emits collapsed role edges (`ROLE_OWNER`, `ROLE_EDITOR`) | see [Collapsed Role Edges](#user-content-collapsed-role-edges) |
| Trims lower-signal noise outside the dangerous-rule model | `--include-all` keeps the generic (non-escalation) IAM binding edges |
| Includes exactly one data-read edge — `CAN_READ_SECRET_DATA`; every other data-read edge stays opt-in | `--edge-categories sensitive_resource_access,storage_read_access` (or `all`) |
| Hides resource-only `setIamPolicy` edges (grant resource control but don't reach the attached SA without `actAs`) | `--include-resource-iam` |
| Fans out `ROLE_OWNER` / `ROLE_EDITOR` only to service accounts and org/folder/project scopes | `--include-resource-iam` keeps their fan-out to other resources |

Widen the default graph with those flags:

```bash
# Add the other data-read edges (KMS, BigQuery, Cloud SQL, API keys, Workstations, DeveloperConnect)
modules run process_og_gcpwn_data --edge-categories priv_escalation,sensitive_resource_access --out Bloodhound_Output

# Reveal hidden resource-only setIamPolicy edges + owner/editor fan-out to resources
modules run process_og_gcpwn_data --include-resource-iam --out Bloodhound_Output

# Keep generic (non-escalation) IAM binding edges too
modules run process_og_gcpwn_data --include-all --out Bloodhound_Output
```

The edge definitions come from `gcpwn/mappings/og_defined_edges.json`. To edit routes or add your own: [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

> The `32 single-permission rules / 52 combo rules` line printed at run time counts rules **evaluated**, not edge kinds **graphed** — the 6 resource-only `setIamPolicy` rules are matched (so owner/editor fan-out works) then trimmed unless `--include-resource-iam` is passed.

## Default Dangerous Rule Set

The default graph's edges come from a rule set of single- and multi-permission attack techniques. The full authoritative inventory lives on the [Dangerous Rule Edges](OpenGraph-Node-Edge-Tables#user-content-dangerous-rule-edges) section of the Node/Edge Tables page — a representative subset is below.

### Single-permission rules (priv_escalation)

One permission = one edge; the edge kind equals the rule name. Rules marked *(include-all only)* need `--include-all`.

| Edge Kind | Permission |
| --- | --- |
| `CAN_MODIFY_PROJECT_IAM` | `resourcemanager.projects.setIamPolicy` |
| `CAN_IMPERSONATE_SA` | `iam.serviceAccounts.implicitDelegation` |
| `CAN_CREATE_SA_ACCESS_TOKEN` | `iam.serviceAccounts.getAccessToken` |
| `CAN_CREATE_SA_KEY` | `iam.serviceAccountKeys.create` |
| `CAN_CREATE_SA_OIDC_TOKEN` *(include-all only)* | `iam.serviceAccounts.getOpenIdToken` |
| `IMPERSONATE_SYSTEM_MASTERS_GROUP` ¹ | `container.clusters.impersonate` |
| `CREATE_GKE_POD_STEAL_NODE_SA` ¹ | `container.pods.create` |

Full list (the `CAN_MODIFY_*_IAM` setIamPolicy family, access-policy bindings, Composer, Fleet gateway, Developer Connect, Workstations, and more): [full single-permission table](OpenGraph-Node-Edge-Tables#user-content-default-single-permission-rule-edges).

¹ **`require_node_sa` filter** — these GKE edges are only emitted for clusters with a non-default service account on at least one node pool. Clusters whose node pools run as the Compute Engine default SA are skipped (that SA has minimal permissions and is rarely a useful target).

> `CAN_READ_SECRET_DATA` (`secretmanager.versions.access`) is a single-permission rule in the **`sensitive_resource_access`** category, not `priv_escalation`. It's the one data-read edge on by default (via `default_include`); the rest of that category and all of `storage_read_access` are opt-in — see [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories).

### Multi-permission rules (combo rules)

Combo rules need permissions from **multiple** bindings at once — typically a resource-level capability plus `iam.serviceAccounts.actAs` on a target SA. The edge kind equals the rule name.

| Edge Kind | Summary |
| --- | --- |
| `RESET_COMPUTE_STARTUP_SA` | Inject startup script into a RUNNING VM + reset it to execute as the attached SA |
| `CREATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA` | Create + invoke CF gen1 with attached SA (invoke required; gen1 is not Cloud Run-backed) |
| `UPDATE_AND_INVOKE_CLOUDFUNCTION_V1_AS_SA` | Update + invoke existing CF gen1 with attached SA |
| `CREATE_CLOUDRUN_SERVICE_IMAGE_AS_SA` | Deploy Cloud Run service (pre-built image) bound to target SA; exfil fires at startup, no invoke needed |
| `UPDATE_CLOUDRUN_SERVICE_IMAGE_AS_SA` | Update existing Cloud Run service to swap image/SA; startup thread fires on new revision |
| `CREATE_CLOUDRUN_SERVICE_FUNC_AS_SA` | Deploy CF gen2 (source → Cloud Build → Cloud Run); startup thread fires at deploy, no invoke needed |
| `UPDATE_CLOUDRUN_SERVICE_FUNC_AS_SA` | Update existing CF gen2; new revision rollout fires startup thread, no invoke needed |
| `CREATE_BATCH_JOB_AS_SA` | Submit Batch job bound to target SA |
| `CONFIGURE_WORKLOAD_IDENTITY_IMPERSONATION` | Create WIF pool + provider to map an attacker-controlled external identity to the target SA |

52 combo rules in all (46 `via=capability`, 6 `via=resource`). Full list: [combo-target table](OpenGraph-Node-Edge-Tables#user-content-default-multi-permission-rule-edges-combo-targets).

A combo edge points at the **service account** you'd run the new resource as — so to find who can use these, query service-account takeover directly:

```bash
# Who can take over a service account via a combo (*_AS_SA) edge?
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json \
  --to-kind GCPServiceAccount --all-paths
```

## Collapsed Role Edges

For broad basic roles, default mode draws one collapsed edge instead of dozens of individual dangerous edges:

| Role | Emitted Edge |
| --- | --- |
| `roles/owner` | `ROLE_OWNER` |
| `roles/editor` | `ROLE_EDITOR` |

```bash
# Who can reach roles/owner? (ROLE_OWNER edges are included)
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json \
  --to-role roles/owner
```

The collapsed edge keeps the folded rules in its properties (rule names, edge types, descriptions, the role name). Combo (`*_AS_SA`) edges are **exempt** from collapsing, so they stay visible even when the grant comes from `roles/owner` / `roles/editor`. By default these edges fan out only to service accounts and org/folder/project scopes; `--include-resource-iam` keeps their fan-out to other resources.

Collapse mechanics and fan-out rationale in full: [Collapsed role edges](OpenGraph-Node-Edge-Tables#user-content-collapsed-role-edges) on the Node/Edge Tables page.

For denser/raw graph coverage, see [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All).
