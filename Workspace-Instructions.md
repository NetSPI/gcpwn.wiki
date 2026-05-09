# Workspace Instructions

This page documents the interactive workspace menu and command groups you use after startup.

If you are still setting up credentials, start with [Authentication Reference](Authentication-Reference) first.

## Command Map

| Command Group | Purpose | Common Subcommands |
| --- | --- | --- |
| `creds` | Inspect/swap/update credentials | `list`, `info`, `tokeninfo`, `set`, `add`, `update`, `swap` |
| `modules` | Discover and execute modules | `list`, `search`, `info`, `run` |
| `projects` | Manage project targeting | `list`, `add`, `set`, `rm` |
| `folders`, `orgs` | Print hierarchy views | `list` |
| `data` | Export/query/wipe local SQLite data | `export`, `sql`, `wipe-service` |
| `configs` | Workspace runtime defaults | `list`, `set`, `unset`, `regions list` |
| `gcloud`, `bq`, `gsutil` | Pass-through cloud CLI execution | `<tool> <args...>` |
| `help`, `?`, `exit`, `quit` | Session control | n/a |

## Workspace Menu Commands

### `creds`

- `creds list`
  - List all stored credentials in the workspace.
- `creds info [credname] [--csv]`
  - Show active/stored credential details and discovered permission summary.
- `creds tokeninfo [credname]`
  - Query token metadata for OAuth-style credentials.
- `creds set [credname] [--email <email>] [--project-id <project_id>]`
  - Update stored credential metadata fields.
- `creds add <credname> --type <adc|oauth2|service> [flags...]`
  - Add a credential from inside the workspace.
- `creds update [credname] --type <adc|oauth2|service> [flags...] [--assume]`
  - Refresh/replace credential material for an existing credential.
- `creds swap [credname]`
  - Swap active credential (interactive picker if omitted).

### `modules`

- `modules list`
  - List available modules.
- `modules search <keyword>`
  - Search module names/descriptions.
- `modules info <module_name>`
  - Show details for one module.
- `modules run <module_name> [module args...]`
  - Run any module with module-specific flags.

Example:

```bash
modules run enum_all --iam --download
```

### `projects`

- `projects list`
  - Print known/current project context.
- `projects add <project_id>`
  - Add a project to the known list.
- `projects set [<project_id>]`
  - Set current project (interactive picker if omitted).
- `projects rm <project_id>`
  - Remove project from known list.

### `folders` and `orgs`

- `folders list`
  - Print folder/project-focused hierarchy.
- `orgs list`
  - Print org/folder/project hierarchy.

### `data`

- `data export <csv|json|excel|treeimage> [--out-dir ...] [--out-file ...]`
  - Export collected service DB data and hierarchy artifacts.
- `data sql --db <service|metadata> "<SQL>"`
  - Query SQLite directly.
- `data wipe-service [--all-workspaces] [--yes]`
  - Delete rows from service DB tables (confirmation by default).

Example:

```bash
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 20"
```

### `configs`

Use `configs` to control workspace defaults and runtime behavior.

- `configs list`
  - Show config keys and effective values.
- `configs set <key> <value>`
  - Set a config value.
- `configs unset <key>`
  - Reset key to default behavior.
- `configs regions list`
  - List known GCP regions in module data.

## Config Keys

| Key | Purpose | Allowed Values | Default |
| --- | --- | --- | --- |
| `std_output_format` | Terminal rendering style | `text`, `table` | `text` |
| `projects` | Preferred project list | comma-separated project IDs | empty |
| `regions` | Preferred region list | comma-separated regions | empty |
| `zones` | Preferred zone list | comma-separated zones | empty |
| `workspace_customer_id` | Workspace metadata value | string | empty |

## Module Save and Cache Behavior

- Enumeration modules persist results into local SQLite tables as they run.
- Re-running modules updates/extends cached data used by later analysis modules.
- Some workflows depend on cached data from prior enumeration (for example IAM processing and OpenGraph output).
- Check module-specific flags before execution (`modules info <module_name>` or module help).

## `gcloud` / `bq` / `gsutil` Pass-Through

You can run cloud CLI commands directly from the GCPwn shell:

```bash
gcloud projects list
bq ls
gsutil ls
```

This executes your local CLI binaries in the current session context.

## Common Workspace Flows

### Baseline setup

```bash
creds info
projects add <PROJECT_ID>
projects set <PROJECT_ID>
configs set std_output_format table
```

### Enumerate and validate

```bash
modules run enum_all --iam
modules run enum_policy_bindings --ensure-tree
modules run process_iam_bindings
data sql --db service "SELECT * FROM member_permissions_summary LIMIT 20"
```

### Build OpenGraph output

```bash
modules run enum_gcp_cloud_hound_data --expand-inherited --reset --out Bloodhound_Output.json
```

### Export reporting artifacts

```bash
data export json
data export excel
data export treeimage
```
