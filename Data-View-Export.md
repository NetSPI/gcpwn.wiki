# Data View/Export

Use this page for SQL queries, export commands, and wipe operations against local workspace data.

## Query Data (SQL)

```bash
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 25"
data sql --db metadata "SELECT * FROM workspaces"
```

## Export Data

Supported formats:

- `csv`
- `json`
- `excel`
- `treeimage`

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

## Wipe Service Data (Destructive)

```bash
data wipe-service --yes
data wipe-service --all-workspaces --yes
```

Without `--yes`, GCPwn prompts for confirmation.

## Export Output Paths

Default export root:

```text
gcpwn_output/<workspace_slug>/exports/
```

Typical files:

- `sqlite_blob.csv`
- `sqlite_blob.json`
- `sqlite_blob.xlsx`
- `hierarchy_tree.svg`

## Quick Review Flow

```bash
modules run enum_all --iam
modules run enum_policy_bindings --ensure-tree
data export excel
data sql --db service "SELECT * FROM member_permissions_summary LIMIT 20"
```
