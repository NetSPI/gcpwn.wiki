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
  - Export collected service data and hierarchy artifacts (credentials are never exported).
- `data sql --db <service|metadata> "<SQL>"`
  - Query the SQLite database directly.
- `data wipe-service [--all-workspaces] [--yes]`
  - Delete rows from service tables (confirmation by default); credentials and the workspace itself are left intact.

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
| `workspace_customer_id` | Directory customer ID (`directoryCustomerId`, e.g. `C0xxxxxxx`) used to scope Google Workspace enumeration | string | empty |

> Note: `configs set`/`unset` currently wires through `std_output_format`, `projects`,
> `regions`, `zones`, and `workspace_customer_id`. The Workspace admin subject used
> for service-account domain-wide delegation lives on the workspace config
> (`workspace_admin_subject`) and is most reliably supplied per-run via the
> `--impersonate <admin@domain>` module flag (see Google Workspace Enumeration below).

## Google Workspace Enumeration

Google **Workspace** (Cloud Identity + Admin SDK Directory) is a distinct target
from GCP: different APIs, different credentials/scopes, and a **tenant** scope
rather than a project scope. The Workspace enumerators therefore run **once per
tenant** (not once per project), and they use their own credential model —
**GCP IAM does not grant Workspace access**.

The module tree under `gcpwn/modules/workspace/` is organized **by API**:

- `workspace/common.py` — shared infrastructure used by every Workspace module:
  the discovery-client builders `build_cloud_identity_service` (Cloud Identity API,
  `cloudidentity.googleapis.com`) and `build_directory_service` (Admin SDK Directory
  API, `admin.googleapis.com`), `ensure_scoped_credentials`, `apply_workspace_delegation`
  (service-account domain-wide delegation via `with_subject`), `resolve_workspace_admin_subject`,
  and `resolve_directory_customer_id` (resolves `directoryCustomerId` from `--customer-id`,
  the `workspace_customer_id` config, or GCP Resource Manager `organizations.get`).
- `workspace/cloud_identity/` — **Cloud Identity API**.
- `workspace/directory/` — **Admin SDK Directory API** (all read-only).
- `workspace/groups_settings/` — **Groups Settings API** (per-group access/posting policy).
- `workspace/data_transfer/` — **Admin SDK Data Transfer API** (offboarding transfers).
- `workspace/apps/drive/` — the **Google Drive** data plane (`enum_drive`: list +
  optional content download); `apps/<product>/` is where per-user Google-app data lives.

### The eight enumerators

`enum_google_workspace` runs these eight tenant-scoped enumerators. (Drive is a separate,
per-user data plane — run `enum_drive` explicitly; see
[Google Workspace Enumeration](Google-Workspace-Enumeration).)

| Module | API | What it enumerates | Tables written |
| --- | --- | --- | --- |
| `enum_cloud_identity` | Cloud Identity + Directory | Groups, group memberships (members per group), and Workspace users | `workspace_groups`, `workspace_group_memberships`, `workspace_users` |
| `enum_admin_roles` | Directory | Admin roles and role assignments (who holds which privileged role; flags super-admin/system roles) | `workspace_admin_roles`, `workspace_role_assignments` |
| `enum_org_units` | Directory | Organizational units (`orgunits.list`) | `workspace_org_units` |
| `enum_domains` | Directory | Registered tenant domains (`domains.list`; `isPrimary`/`verified`) | `workspace_domains` |
| `enum_mobile_devices` | Directory | Managed mobile devices (`mobiledevices.list`) | `workspace_mobile_devices` |
| `enum_oauth_tokens` | Directory | Per-user 3rd-party OAuth app grants (`tokens.list`) | `workspace_oauth_tokens` |
| `enum_group_settings` | Groups Settings | Per-group access/posting policy (`whoCanJoin`/`whoCanPostMessage`/`allowExternalMembers`; flags externally-open + self-join-open groups) | `workspace_group_settings` |
| `enum_data_transfers` | Admin SDK Data Transfer | Data-ownership transfer requests (offboarding old→new owner) | `workspace_data_transfers` |

Notes on individual modules:

- **`enum_cloud_identity`** has three components — `groups`, `memberships`, `users`
  (default: all). Groups are listed via `groups.list` (needs a `--customer-id` or a
  `--parent` like `customers/C0xxxxxxx`) **or** via `groups.search` when you pass a
  `--query`. Memberships are listed per group; `--transitive` uses
  `searchTransitiveMemberships` for nested membership. `users` uses the Directory API
  and requires a resolved customer ID.
- **`enum_admin_roles`** is the highest attack-path-value Workspace data: its
  `assignments` component reveals super-admins and privileged delegated admins.
  Requires a resolved customer ID.
- **`enum_oauth_tokens`** scans a user set: by default the already-cached
  `workspace_users` table (run `enum_cloud_identity --users` first), or a single
  `--user-key user@domain`.

Every enumerator degrades gracefully when access is missing (`403`/`404`) instead of
aborting, and records the Workspace permissions it successfully exercised as
credential evidence (e.g. `groups.read`, `rolemanagement.roles.read`,
`users.security.tokens.read`).

### Credential model: two paths

Google Workspace access is separate from GCP IAM — a plain GCP service account or
ADC credential usually has **no** Workspace access at all. There are two supported
paths:

1. **An admin *user* credential.** If the signed-in credential is a Google Workspace
   admin, the required OAuth scopes attach automatically and the modules work directly.
2. **A service account + domain-wide delegation (DWD).** A service account must have
   **domain-wide delegation** configured in the Workspace Admin console — its OAuth
   client ID authorized for the required scopes (this step happens **outside** GCPwn)
   — **and** it must impersonate an admin user. GCPwn performs the impersonation via
   `credentials.with_subject(admin@domain)`; you only supply the **subject** (the admin
   email):

   ```bash
   modules run enum_cloud_identity --groups --customer-id C0xxxxxxx --impersonate admin@your-domain.com
   ```

Precedence for the admin subject: the per-run `--impersonate <admin@domain>` flag
wins; otherwise the workspace config `workspace_admin_subject` is used
(`configs set workspace_admin_subject admin@your-domain.com`). Supplying no subject
is correct for the admin-*user* path (path 1) — impersonation is simply a no-op on
credentials that have no `with_subject`.

### Tenant scope: resolving `directoryCustomerId`

The Directory-API modules are scoped to a **Directory Customer ID**
(`directoryCustomerId`, e.g. `C0xxxxxxx`). GCPwn resolves it in this order:

1. explicit `--customer-id C...`;
2. the `workspace_customer_id` config (`configs set workspace_customer_id C0xxxxxxx`);
3. derived from the GCP organization: pass `--org-id <numeric>` (or let GCPwn resolve
   the org from the current project's hierarchy) and it calls Resource Manager
   `organizations.get` to read `directoryCustomerId`.

When derived from the org, the resolved value is **auto-persisted** to
`workspace_customer_id` so later runs skip the round-trip. `enum_admin_roles`,
`enum_org_units`, and `enum_mobile_devices` require a resolved customer ID and will
stop with guidance if none is available; `enum_cloud_identity --groups` also accepts a
`--parent`/`--query` instead. The separate `--directory-customer` flag is the raw
Directory-API customer selector (default `my_customer`) used for the actual API call —
usually you do not need to set it.

### Flags per module

Shared across all six: `--customer-id C...`, `--org-id <numeric>` (to resolve
`directoryCustomerId`), `--impersonate <admin@domain>`, `--get`, and `-v`/`--debug`.
Additional flags:

| Module | Additional flags |
| --- | --- |
| `enum_cloud_identity` | `--parent`, `--view` (FULL/BASIC), `--page-size`, `--filter`, `--query`, `--transitive`, `--directory-customer` |
| `enum_admin_roles` | `--user-key`, `--page-size`, `--directory-customer` |
| `enum_org_units` | `--type` (all/children), `--directory-customer` |
| `enum_domains` | `--directory-customer` |
| `enum_mobile_devices` | `--page-size`, `--projection` (FULL/BASIC), `--order-by`, `--directory-customer` |
| `enum_oauth_tokens` | `--user-key` |

`enum_cloud_identity` additionally accepts component selectors `--groups`,
`--memberships`, `--users` (default: all three); `enum_admin_roles` accepts `--roles`
and `--assignments`. Confirm exact flags with `modules info <module_name>`.

### Run everything once

```bash
modules run enum_google_workspace --customer-id C0xxxxxxx --impersonate admin@your-domain.com
```

`enum_google_workspace` runs each registered Workspace enumerator once (tenant-scoped),
in order: `enum_cloud_identity`, `enum_admin_roles`, `enum_org_units`, `enum_domains`,
`enum_mobile_devices`, `enum_oauth_tokens`, `enum_group_settings`, `enum_data_transfers`.
`user_args` are passed straight through, so `--customer-id` / `--impersonate` apply to all
of them. One module failing — or rejecting a flag it doesn't define — does not abort the rest.

### Relationship to `enum_all` / `enum_gcp`

- **`enum_all`** runs GCP enumeration per project and then, **once at the very end**,
  a tenant-scoped Workspace phase that invokes `enum_google_workspace` (all eight
  enumerators). This trailing phase is driven by the cross-project orchestrator.
- **`enum_gcp`** is identical to `enum_all` but **omits** the trailing Workspace
  phase (`include_workspace=False`) — use it when you want GCP only.
- `enum_all` also exposes a `--workspace-cloud-identity` flag that runs just the Cloud
  Identity enumerator as part of a GCP run.

Because Workspace runs once and degrades gracefully, running `enum_all` with plain GCP
credentials that lack Workspace access simply prints `403`/`404` notices for the
Workspace phase and moves on.

### OpenGraph × Workspace

The `workspace_*` tables feed the OpenGraph (BloodHound) export. In stage-1 principal
building:

- `workspace_users` / `workspace_groups` become **`GoogleUser`** / **`GoogleGroup`**
  nodes, and `workspace_group_memberships` become **`GOOGLE_MEMBER_OF`** edges.
- every Workspace **super-admin** (from `workspace_admin_roles` +
  `workspace_role_assignments`) emits **`CAN_IMPERSONATE`** and **`CAN_RESET_PASSWORD`**
  edges to every other Workspace user in the tenant.
- a service account proven to hold **domain-wide delegation** (from
  `workspace_delegations`) emits a **`GoogleWorkspaceTenant`** hub node and
  **`DOMAIN_WIDE_DELEG`** edges to every user it can impersonate — a GCP→Workspace
  takeover path invisible to normal IAM enumeration.
- **self-join-open groups** (from `workspace_group_settings`) emit **`CAN_JOIN`** edges
  from `GCPAllUsers` (anyone-can-join) or a per-tenant **`PrincipalsInOrg`** node
  (all-in-domain-can-join).
- **public / anyone-with-link Drive files** (from `enum_drive`) emit a
  **`GoogleDriveFile`** node with a **`CAN_READ`** edge from `GCPAllUsers`.

This is purely additive: with no Workspace data, no such nodes/edges are emitted (no-op).
The OpenGraph output is a frozen, golden-tested contract — see
[OpenGraph Overview](OpenGraph-Overview-and-Usage) and
[OpenGraph Node/Edge Tables](OpenGraph-Node-Edge-Tables).

### Coming soon (not yet implemented)

The following Workspace surfaces are planned but **not** shipped yet:

- Data-scope enumeration of **Gmail / Calendar** (mailbox and calendar sharing/exposure)
  — Drive is already shipped (`enum_drive`).
- Deeper Workspace → GCP OpenGraph bridging beyond the current principal/membership,
  super-admin impersonation, and domain-wide-delegation edges.

These are documented here only so you know they are on the roadmap; they are not
callable today.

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
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output.json
```

### Export reporting artifacts

```bash
data export json
data export excel
data export treeimage
```
