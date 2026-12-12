# Database Schema

gcpwn stores all enumeration output in a single SQLite file (`databases/gcpwn.db`).
The schema is declared in `gcpwn/mappings/database_info.json` and built at startup by `DataController.create_service_databases()`.

## Overview

| Stat | Value |
|------|-------|
| Total service tables | 239 |
| Tables with `raw_json` | 186 (78%) |
| Tables without `raw_json` | 53 (22%) |
| Structural/ledger tables (no raw_json by design) | ~29 |
| **Problem tables** (8+ cols, no raw_json, non-structural) | **24** |

## Column Storage Approach

gcpwn uses two patterns:

### Pattern A — `raw_json` + key flat columns (preferred)
The table has a `raw_json` TEXT column holding the full serialized API response.
A handful of key flat columns (`project_id`, `name`, `status`, `location`, etc.) are surfaced for fast filtering and display.
`save_to_table()` auto-fills `raw_json` from the full API object whenever this column exists.

**Example:** `cloudrun_services` — 12 cols including `raw_json`. The flat columns cover display/filter needs; `raw_json` preserves every field for future use and OpenGraph reads.

### Pattern B — flat columns only (no `raw_json`)
The table stores only a declared set of fields. Any API response fields that don't map to a declared column are silently dropped at save time.
This is the legacy pattern for older services.

**Problem:** Dropped fields are unrecoverable without re-enumeration. As GCP adds new fields to their APIs, they're silently lost. The OpenGraph layer already has workarounds for this (e.g. it falls back to `raw_json` when a flat column is missing).

## Table Inventory

### Control-plane tables (not service data)

| Table | Purpose |
|-------|---------|
| `workspaces` | One row per workspace |
| `session` | Per-credential row (creds stored encrypted) |
| `session_actions` | Discovered permissions + provenance trees (JSON blobs per column) |

### Structural / ledger tables (no raw_json by design)

These tables hold framework metadata, not GCP API responses, so raw_json is irrelevant.

| Table | Purpose |
|-------|---------|
| `abstract_tree_hierarchy` | Org/folder/project hierarchy |
| `member_permissions_summary` | Materialized view of `{member → {project → permissions}}` |
| `opengraph_nodes` / `opengraph_edges` / `opengraph_ui_config` | BloodHound OpenGraph output |
| `enum_all_task_ledger` / `workspace_enum_ledger` / `policy_bindings_ledger` | Resume tokens for large enumerations |
| `iam_group_memberships` / `iam_unauth_permissions` | Flat-by-design association tables |
| `unauth_apikey_permissions` / `unauth_apikey_gemini_models` / `unauth_apikey_vertex_models` | Unauthenticated API key test results |

### `iam_allow_policies` — special case

4 columns: `project_id`, `resource_type`, `resource_name`, `policy`.

The `policy` column holds the full IAM policy as a JSON string — functionally equivalent to `raw_json`.
This table is correct as-is; no migration needed.

### Tables with `raw_json` ✓

186 tables. The standard structure is:
- `project_id`, `name` (or equivalent primary key fields)
- 2–10 flat fields for filtering/display (`status`, `location`, `create_time`, etc.)
- `raw_json` TEXT — full API response

This is the target pattern for all new tables.

---

## Problem Tables (no `raw_json`, 8+ columns)

These 24 tables use flat columns only. API fields not matching a declared column are silently dropped.

| Table | Cols | Dead cols | Priority | Notes |
|-------|------|-----------|----------|-------|
| `cloudcompute_instances` | 49 | **26 (53%)** | 🔴 High | Worst offender; heavily used by OpenGraph + exploits |
| `cloudstorage_bucketblobs` | 25 | Unknown | 🟡 Medium | Object metadata; full payload rarely needed |
| `bigquery_tables` | 19 | Unknown | 🟡 Medium | Schema/stats fields |
| `pubsub_subscriptions` | 18 | Unknown | 🟡 Medium | |
| `secretsmanager_secrets` | 17 | Unknown | 🟡 Medium | Has `iam_policy` col |
| `cloudcompute_projects` | 16 | Unknown | 🟡 Medium | |
| `cloudfunctions_functions` | 15 | Unknown | 🟡 Medium | Has `iam_policy` col; used by OpenGraph |
| `secretsmanager_secretversions` | 13 | Unknown | 🟡 Medium | |
| `storagetransfer_transferjobs` | 13 | Unknown | 🟡 Medium | |
| `bigquery_datasets` | 12 | Unknown | 🟡 Medium | |
| `iam_service_accounts` | 12 | Unknown | 🟡 Medium | Has `iam_policy` col; used throughout |
| `cloudstorage_hmac_keys` | 11 | Unknown | 🟡 Medium | |
| `iam_sa_keys` | 10 | Unknown | 🟡 Medium | |
| `pubsub_topics` | 9 | Unknown | 🟢 Low | Has `iam_policy` col |
| `vmmigration_groups` | 9 | Unknown | 🟢 Low | |
| `vmwareengine_private_clouds` | 9 | Unknown | 🟢 Low | |
| `oracle_autonomous_databases` | 9 | Unknown | 🟢 Low | |
| `iam_roles` | 8 | Unknown | 🟢 Low | |
| `iap_instances` | 8 | Unknown | 🟢 Low | |
| `deploymentmanager_deployments` | 8 | Unknown | 🟢 Low | |
| `vmmigration_sources` | 8 | Unknown | 🟢 Low | |
| `vmwareengine_clusters` | 8 | Unknown | 🟢 Low | |
| `vmwareengine_hcx_activation_keys` | 8 | Unknown | 🟢 Low | |
| `oracle_vm_clusters` | 8 | Unknown | 🟢 Low | |

---

## Deep Dive: `cloudcompute_instances`

The worst offender: 49 flat columns, 26 (53%) never read anywhere in the codebase.

**Columns that ARE read** (23):
`project_id`, `name`, `zone`, `status`, `id`, `self_link`, `service_accounts`, `machine_type`, `metadata`, `metadata_enable_os_login`, `network_interfaces`, `disks`, `labels`, `creation_timestamp`, `deletion_protection`, `description`, `fingerprint`, `hostname`, `kind`, `params`, `resource_policies`, `service_accounts`, `status_message`

**Dead columns** (26 — never referenced outside of INSERT/CREATE):
`advanced_machine_features`, `can_ip_forward`, `confidential_instance_config`, `cpu_platform`, `display_device`, `guest_accelerators`, `instance_encryption_key`, `key_revocation_action_type`, `label_fingerprint`, `last_start_timestamp`, `last_stop_timestamp`, `last_suspended_timestamp`, `min_cpu_platform`, `network_performance_config`, `private_ipv6_google_access`, `reservation_affinity`, `resource_status`, `satisfies_pzi`, `satisfies_pzs`, `scheduling`, `shielded_instance_config`, `shielded_instance_integrity_policy`, `source_machine_image`, `source_machine_image_encryption_key`, `start_restricted`, `tags`

Note: `stage_4_resource_expansion.py` already probes `row.get("raw_json")` as a fallback for service account lookup — this code path would become the primary path after migration.

---

## Recommendation

**Option A: Add `raw_json` to the top 5–10 problem tables.**

Keep the flat columns that ARE actively used (they enable fast WHERE queries and display without JSON parsing). Add `raw_json` to capture the full API response. The `save_to_table()` pipeline already auto-fills `raw_json` when the column exists — no module code changes needed.

The dead flat columns in `cloudcompute_instances` can be removed in a follow-on migration once `raw_json` is confirmed landing correctly.

This is the right approach because:
1. `save_to_table()` auto-fills `raw_json` — zero module code changes
2. No data loss going forward
3. Future API fields land in `raw_json` automatically
4. Dead flat columns can be trimmed incrementally (SQLite `ALTER TABLE DROP COLUMN` requires SQLite ≥ 3.35, available on modern Linux)
5. OpenGraph already has `raw_json` fallback code for compute instances (lines 146–188 of `stage_4_resource_expansion.py`)

**Do NOT remove live flat columns** (the ones listed as "read" above) — doing so would require touching dozens of callers.

---

## Migration SQL — Top 5 Tables

> ⚠️ These are documentation-only. Run against a dev/test database first.
> SQLite `ALTER TABLE ADD COLUMN` is safe and additive — it never loses data.
> The new column defaults to `NULL` for existing rows; `save_to_table` fills it on next enumeration.

### 1. `cloudcompute_instances`

```sql
ALTER TABLE cloudcompute_instances ADD COLUMN raw_json TEXT;
```

After confirming `raw_json` is populated on re-enumeration, the 26 dead columns can be dropped:

```sql
-- SQLite ≥ 3.35 only
ALTER TABLE cloudcompute_instances DROP COLUMN advanced_machine_features;
ALTER TABLE cloudcompute_instances DROP COLUMN can_ip_forward;
ALTER TABLE cloudcompute_instances DROP COLUMN confidential_instance_config;
ALTER TABLE cloudcompute_instances DROP COLUMN cpu_platform;
ALTER TABLE cloudcompute_instances DROP COLUMN display_device;
ALTER TABLE cloudcompute_instances DROP COLUMN guest_accelerators;
ALTER TABLE cloudcompute_instances DROP COLUMN instance_encryption_key;
ALTER TABLE cloudcompute_instances DROP COLUMN key_revocation_action_type;
ALTER TABLE cloudcompute_instances DROP COLUMN label_fingerprint;
ALTER TABLE cloudcompute_instances DROP COLUMN last_start_timestamp;
ALTER TABLE cloudcompute_instances DROP COLUMN last_stop_timestamp;
ALTER TABLE cloudcompute_instances DROP COLUMN last_suspended_timestamp;
ALTER TABLE cloudcompute_instances DROP COLUMN min_cpu_platform;
ALTER TABLE cloudcompute_instances DROP COLUMN network_performance_config;
ALTER TABLE cloudcompute_instances DROP COLUMN private_ipv6_google_access;
ALTER TABLE cloudcompute_instances DROP COLUMN reservation_affinity;
ALTER TABLE cloudcompute_instances DROP COLUMN resource_status;
ALTER TABLE cloudcompute_instances DROP COLUMN satisfies_pzi;
ALTER TABLE cloudcompute_instances DROP COLUMN satisfies_pzs;
ALTER TABLE cloudcompute_instances DROP COLUMN scheduling;
ALTER TABLE cloudcompute_instances DROP COLUMN shielded_instance_config;
ALTER TABLE cloudcompute_instances DROP COLUMN shielded_instance_integrity_policy;
ALTER TABLE cloudcompute_instances DROP COLUMN source_machine_image;
ALTER TABLE cloudcompute_instances DROP COLUMN source_machine_image_encryption_key;
ALTER TABLE cloudcompute_instances DROP COLUMN start_restricted;
ALTER TABLE cloudcompute_instances DROP COLUMN tags;
```

### 2. `cloudstorage_bucketblobs`

```sql
ALTER TABLE cloudstorage_bucketblobs ADD COLUMN raw_json TEXT;
```

### 3. `bigquery_tables`

```sql
ALTER TABLE bigquery_tables ADD COLUMN raw_json TEXT;
```

### 4. `pubsub_subscriptions`

```sql
ALTER TABLE pubsub_subscriptions ADD COLUMN raw_json TEXT;
```

### 5. `iam_service_accounts`

```sql
ALTER TABLE iam_service_accounts ADD COLUMN raw_json TEXT;
```

**Implementation steps for each table:**
1. Add the column to `database_info.json` (the `columns` array for the table)
2. The `DataController._ensure_service_table_columns()` migration runs automatically on next startup — no manual `ALTER TABLE` needed in production

---

## `member_permissions_summary` — Staleness Risk

This table is a materialized view populated at the end of `enum_gcp_policy_bindings`. It is **not** automatically refreshed when new IAM bindings are enumerated from other paths (e.g. individual `getIamPolicy` calls). If bindings are added after the last full enumeration, this table may be stale.

Currently queried by: OpenGraph pipeline (`stage_4_resource_expansion.py`), the `data` REPL command.

The table is correctly structured (4 flat columns: `crednames`, `member`, `roles_and_assets`, `permissions_and_assets`) — no schema change needed.

---

## How to Add `raw_json` to a Table

1. Edit `gcpwn/mappings/database_info.json` — add `"raw_json"` to the `"columns"` array for the target table
2. That's it. On next gcpwn startup, `DataController.create_service_databases()` detects the schema version change and runs `ALTER TABLE ... ADD COLUMN raw_json TEXT` automatically
3. Existing rows get `NULL` for `raw_json`; next enumeration fills it
4. `save_to_table()` auto-populates `raw_json` with the full API response — no module code changes needed
