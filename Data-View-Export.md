# Data View/Export

Enumeration saves everything it finds into a local database. This page shows how to **query** it (SQL), **export** it to files, and **wipe** it.

```bash
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 25"   # read what you collected
data export excel                                                  # dump every table to a spreadsheet
```

> These are commands you type at the interactive `gcpwn>` prompt (after launching `python -m gcpwn`). They read data already collected — so run `enum_all` / `enum_gcp` first (see [Getting Started](Getting-Started)), or an empty workspace returns nothing.

## Query Data (SQL)

`data sql` runs an ordinary SQL query against your local collected data. Point `--db` at the database (`service` for resources/IAM, `metadata` for workspace/credential bookkeeping), then pass the statement:

```bash
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 25"
data sql --db metadata "SELECT * FROM workspaces"
```

A few queries worth starting with:

```bash
# which members hold which permissions (materialized after an IAM enumeration)
data sql --db service "SELECT * FROM member_permissions_summary LIMIT 20"

# every bucket discovered, with its location and class
data sql --db service "SELECT name, location, storage_class FROM cloudstorage_buckets"

# every service account discovered
data sql --db service "SELECT email, display_name FROM iam_service_accounts"
```

### Tables added by newer service modules

The newer GCP service modules populate their own workspace-scoped tables. A few you can
query directly:

```bash
data sql --db service "SELECT * FROM logging_sinks LIMIT 25"        # enum_logging
data sql --db service "SELECT * FROM logging_buckets LIMIT 25"
data sql --db service "SELECT * FROM logging_logs LIMIT 25"
data sql --db service "SELECT * FROM logging_metrics LIMIT 25"
data sql --db service "SELECT * FROM billing_accounts LIMIT 25"     # enum_billing
data sql --db service "SELECT * FROM project_billing_info LIMIT 25"
data sql --db service "SELECT * FROM cloudshell_environments LIMIT 25"  # enum_cloudshell
data sql --db service "SELECT * FROM cloudscheduler_jobs LIMIT 25"  # enum_cloudscheduler
data sql --db service "SELECT * FROM spanner_instances LIMIT 25"    # enum_spanner
data sql --db service "SELECT * FROM spanner_databases LIMIT 25"
data sql --db service "SELECT scope_type, scope_name, policy_id, denied_principals, denied_permissions FROM iam_deny_policies"  # enum_gcp_policy_bindings (IAM deny policies)
```

Other new modules (`enum_cloudworkflows`, `enum_alloydb`, `enum_eventarc`,
`enum_workstations`, `enum_orgpolicy`, and the `--clusters`
component of `enum_memorystore`) follow the same per-service table convention.

`enum_asset_inventory` is different: instead of its own table, a single Cloud Asset
Inventory scan **upserts into the shared tables** other modules already use
(`iam_allow_policies`, `abstract_tree_hierarchy`, `iam_service_accounts`/`keys`/`roles`,
`cloudcompute_instances`, WIF pools/providers). It is opt-in inside `enum_all`
(`enum_all --modules asset-inventory`).

## Export Data

Dump the collected tables to a file. Four formats:

- `csv` — one CSV per table
- `json` — all tables in one JSON blob
- `excel` — one spreadsheet, one tab per table
- `treeimage` — an SVG picture of the resource hierarchy (org → folders → projects)

Examples:

```bash
data export csv
data export json
data export excel
data export treeimage
```

Custom output targets:

```bash
data export json --out-file ./exports/gcpwn.json
data export excel --out-file ./exports/gcpwn.xlsx
data export csv --out-dir ./exports/csv
```

Export a single table only:

```bash
data export excel --table iam_allow_policies
data export csv --table cloudstorage_buckets --out-dir ./exports/csv
```

## Wipe Service Data (Destructive)

`data wipe-service` deletes the collected service data from your local workspace. It is destructive, so handle it with care:

```bash
data wipe-service --yes
data wipe-service --all-workspaces --yes
data wipe-service --dry-run          # show what would be deleted without deleting
```

Without `--yes`, GCPwn prompts for confirmation.

## Delete a Workspace (Destructive)

`data delete-workspace` permanently deletes a gcpwn workspace and **everything under it**: stored credentials, recorded permissions, and every enumerated service/OpenGraph row. The FK cascade on `workspaces(id)` removes all dependent data in one operation — this is the only correct way to fully drop a workspace (wiping service tables alone with `wipe-service` leaves the workspace and its credentials behind).

```bash
data delete-workspace --yes                       # delete the current active workspace
data delete-workspace --workspace-id 2 --yes      # delete workspace with id=2
data delete-workspace --workspace-id 2 --dry-run  # preview what would be deleted
```

Without `--yes`, GCPwn prompts for confirmation. `--workspace-id N` selects a specific workspace by its numeric id; omitting it targets the current active workspace. **This action cannot be undone.**

> To list workspace IDs: `data sql --db metadata "SELECT id, name FROM workspaces"`

## Export Output Paths

Default export root:

```text
gcpwn_output/<workspace_id>_<workspace_name_slug>/exports/data/
```

Typical files:

- `sqlite_blob.csv`
- `sqlite_blob.json`
- `sqlite_blob.xlsx`
- `hierarchy_tree.svg`

## Quick Review Flow

A fast end-to-end pass — enumerate, pull the policy bindings, export, then spot-check the results:

```bash
modules run enum_all --iam
modules run enum_gcp_policy_bindings --ensure-tree
data export excel
data sql --db service "SELECT * FROM member_permissions_summary LIMIT 20"
```
