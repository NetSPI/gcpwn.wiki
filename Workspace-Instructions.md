# Workspace Instructions

The commands you type at the `gcpwn>` prompt after startup, grouped by what they do. ("Workspace" here = your local gcpwn session/credential store — *not* Google Workspace the SaaS tenant, which is [a separate page](Google-Workspace-Enumeration).)

New to the tool? Set up a credential first in [Authentication Reference](Authentication-Reference).

## The commands you'll use most

A typical session, start to finish:

```bash
creds list                              # what credentials are loaded
creds swap                              # pick the active one (interactive)
projects add PROJECT_ID                 # tell gcpwn about a project
projects set PROJECT_ID                 # target it
modules run enum_gcp --iam              # enumerate + record your permissions
creds info --csv                        # review what the credential can do
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 20"   # query results
```

Everything below is the full command reference, one group per section.

## Command Map

| Command Group | Purpose | Common Subcommands |
| --- | --- | --- |
| `creds` | Inspect/swap/update credentials | `list`, `info`, `tokeninfo`, `update`, `add`, `replace`, `swap` |
| `modules` | Discover and execute modules | `list`, `search`, `info`, `run` |
| `projects` | Manage project targeting | `list`, `add`, `set`, `rm` |
| `folders`, `orgs` | Print hierarchy views | `list` |
| `data` | Export/query/wipe local SQLite data | `export`, `sql`, `wipe-service`, `delete-workspace` |
| `configs` | Workspace runtime defaults | `list`, `set`, `unset`, `regions list` |
| `workspace` | Target a Google Workspace tenant / admin subject for DWD | `list`, `add`, `swap`, `remove` |
| `delegation` | Explore SA delegation chains in the IAM graph | `list`, `routes`, `explore` |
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
- `creds update [credname] [--email <email>] [--project-id <project_id>]`
  - Update stored credential metadata fields.
- `creds add <credname> --type <adc|oauth2|service> [flags...]`
  - Add a credential from inside the workspace.
- `creds replace [credname] --type <adc|oauth2|service> [flags...] [--assume]`
  - Refresh/replace credential material for an existing credential.
- `creds swap [credname]`
  - Swap active credential (interactive picker if omitted).

Example:

```bash
creds add CRED_NAME --type service --service-file /path/to/key.json   # load a service-account key
creds info CRED_NAME --csv                                            # review its discovered permissions
creds swap CRED_NAME                                                  # make it the active credential
```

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
  - Export collected service data and hierarchy artifacts (credentials are never exported).
- `data sql --db <service|metadata> "<SQL>"`
  - Query the SQLite database directly.
- `data wipe-service [--all-workspaces] [--yes]`
  - Delete rows from service tables (confirmation by default); credentials and the workspace itself are left intact.
- `data delete-workspace [--workspace-id N] [--yes]`
  - Delete a gcpwn workspace **and all of its data**: stored credentials, action evidence, and every service/OpenGraph row. The FK cascade on `workspaces(id)` removes everything in one operation. Defaults to the current workspace if `--workspace-id` is omitted. Use `--dry-run` to preview. **This cannot be undone.**

Example:

```bash
data sql --db service "SELECT * FROM iam_allow_policies LIMIT 20"
data delete-workspace --workspace-id 2 --yes   # permanently delete workspace 2 and all its data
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

Example:

```bash
configs set std_output_format table        # render output as tables instead of text
configs set projects PROJECT_ID             # default project(s) for this workspace
configs list                                # see effective values
```

### `delegation`

Explores IAM delegation chains in the locally cached IAM graph without running a full exploit module. Requires IAM data collected by `enum_iam` or `enum_all` first.

- `delegation list`
  - Show all delegation routes (access-token and impersonation) across all service accounts.
- `delegation routes [--target <SA_EMAIL>]`
  - Find delegation routes ending at a specific SA. Interactive picker if `--target` is omitted. Prompts to generate a token for the chosen route.
- `delegation explore [--start <SA_EMAIL>] [-v]`
  - Step through delegation hops interactively from a starting SA. At each step choose to continue impersonating or terminate the chain with a token generation.

**Example:**

```bash
# Discover all delegation paths:
delegation list

# Find routes to a target SA, then generate a token:
delegation routes --target admin-sa@PROJECT_ID.iam.gserviceaccount.com
```

To **activate** a delegation chain for all subsequent module calls (session-wide), store it on the credential:

```bash
creds update --delegates INTERMEDIATE_SA_EMAIL
```

## Config Keys

| Key | Purpose | Allowed Values | Default |
| --- | --- | --- | --- |
| `std_output_format` | Terminal rendering style | `text`, `table` | `text` |
| `projects` | Preferred project list | comma-separated project IDs | empty |
| `regions` | Preferred region list | comma-separated regions | empty |
| `zones` | Preferred zone list | comma-separated zones | empty |
| `workspace_customer_id` | Directory customer ID (`directoryCustomerId`, e.g. `C0xxxxxxx`) used to scope Google Workspace enumeration | string | empty |
| `workspace_admin_subject` | Workspace admin to impersonate for service-account domain-wide delegation | admin email | empty |

> Note: `configs set`/`unset` wires through `std_output_format`, `projects`,
> `regions`, `zones`, `workspace_customer_id`, and `workspace_admin_subject`. The
> Workspace admin subject used for service-account domain-wide delegation can be
> persisted on the workspace config (`configs set workspace_admin_subject <admin@domain>`,
> or `workspace add --admin`) or overridden per-run via the `--impersonate <admin@domain>`
> module flag (see Google Workspace Enumeration below).

## Google Workspace Enumeration

Google Workspace is a distinct target from GCP — different APIs, different credential model, tenant-scoped (not per-project). **GCP IAM does not grant Workspace access.**

Quick start (run all eight Workspace enumerators at once):

```bash
modules run enum_google_workspace --customer-id C0xxxxxxx --impersonate admin@your-domain.com
```

The command above is the whole story for a one-shot run. Everything else lives on the dedicated [Google Workspace Enumeration](Google-Workspace-Enumeration) page: the two credential paths (admin user vs. service-account domain-wide delegation), setup, per-module flags, Drive enumeration, and the OpenGraph DWD attack path.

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
modules run enum_gcp_policy_bindings --ensure-tree
modules run process_gcp_iam_bindings
data sql --db service "SELECT * FROM member_permissions_summary LIMIT 20"
```

### Enumerate Google Workspace (tenant-scoped)

```bash
modules run enum_google_workspace --customer-id C0xxxxxxx --impersonate admin@your-domain.com
data sql --db service "SELECT * FROM workspace_groups LIMIT 20"
```

### Build OpenGraph output

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

### Export reporting artifacts

```bash
data export json
data export excel
data export treeimage
```
