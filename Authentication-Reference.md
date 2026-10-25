# Authentication Reference

If you are new to GCPwn, read [Getting Started](Getting-Started) first.

This page is the canonical authentication reference for GCPwn. It covers each auth mode, setup patterns, startup syntax, and in-workspace credential operations.

> **Quickest start (ADC).** If you just want to get going with your own `gcloud` login:
> ```bash
> gcloud auth application-default login      # in your OS shell
> gcloud config set project PROJECT_ID
> ```
> then launch gcpwn and, at its prompt, run `adc CRED_NAME` (or `creds add CRED_NAME --type adc`).
> The other modes below cover harvested tokens, SA keys, impersonation chains, and Workspace DWD.

Acronyms used below: **ADC** = Application Default Credentials; **IMDS** = instance metadata
service; **SSRF** = server-side request forgery; **DWD** = domain-wide delegation.

## Table of Contents

- [Auth Modes at a Glance](#user-content-auth-modes-at-a-glance)
- [GCPwn Startup Commands](#user-content-gcpwn-startup-commands)
- [After Startup](#user-content-after-startup)
- [Non-Interactive Runs (`--module`)](#user-content-non-interactive-runs---module)
- [Tokeninfo Quick Note](#user-content-tokeninfo-quick-note)
- [Application Default Credentials (ADC)](#user-content-application-default-credentials-adc)
  - [ADC Overview](#user-content-adc-overview)
  - [ADC TLDR Setup](#user-content-adc-tldr-setup)
  - [ADC Field Mapping](#user-content-adc-field-mapping)
  - [ADC Deep Dive/Setup](#user-content-adc-deep-divesetup)
- [OAuth2 Token](#user-content-oauth2-token)
  - [OAuth2 Overview](#user-content-oauth2-overview)
  - [OAuth2 TLDR Setup](#user-content-oauth2-tldr-setup)
  - [OAuth2 Field Mapping](#user-content-oauth2-field-mapping)
  - [OAuth2 Deep Dive/Setup](#user-content-oauth2-deep-divesetup)
- [Service Account Key](#user-content-service-account-key)
  - [Service Account Key Overview](#user-content-service-account-key-overview)
  - [Service Account Key TLDR Setup](#user-content-service-account-key-tldr-setup)
  - [Service Account Key Field Mapping](#user-content-service-account-key-field-mapping)
  - [Service Account Key Deep Dive/Setup](#user-content-service-account-key-deep-divesetup)
- [Implicit Delegation (Impersonation Chains)](#user-content-implicit-delegation-impersonation-chains)
  - [Implicit Delegation Overview](#user-content-implicit-delegation-overview)
  - [Implicit Delegation gcpwn Setup](#user-content-implicit-delegation-gcpwn-setup)
  - [Implicit Delegation Commands](#user-content-implicit-delegation-commands)
  - [How Chains Work](#user-content-how-chains-work)
- [Google Workspace (Domain-Wide Delegation)](#user-content-google-workspace-domain-wide-delegation)
  - [Google Workspace Overview](#user-content-google-workspace-overview)
  - [Google Workspace gcpwn Setup](#user-content-google-workspace-gcpwn-setup)
  - [Google Workspace Module Flags](#user-content-google-workspace-module-flags)
  - [Credential Paths](#user-content-credential-paths)
- [Add Credentials Post-Startup (`creds add`)](#user-content-add-credentials-post-startup-creds-add)
- [Replace Credentials Post-Startup (`creds replace`)](#user-content-replace-credentials-post-startup-creds-replace)
- [Update Credentials Post-Startup (`creds update`)](#user-content-update-credentials-post-startup-creds-update)
- [Auth Operational Notes](#user-content-auth-operational-notes)
- [Common Auth Errors](#user-content-common-auth-errors)
- [Source References](#user-content-source-references)

## Auth Modes at a Glance

| Auth Type | Supported in GCPwn | Typical Credential Source | Rotation Model | Common Use |
| --- | --- | --- | --- | --- |
| ADC (`adc`) | Yes | Local `gcloud auth application-default login` ADC file | Refresh-token backed, auto-renews | Standard operator workflow with `gcloud` |
| OAuth2 bare token (`oauth2 --token`) | Yes | Harvested access token (`ya29.…`) | Short-lived bearer token, no refresh | Testing standalone/harvested tokens from SSRF, IMDS, gcloud token cache |
| OAuth2 token file (`creds add --token-file`) | Yes | `authorized_user`-shaped `token.json` with a refresh token | Refresh-token backed, auto-renews (credtype `adc-file`) | Loading a pre-obtained user credential recovered from a compromised host or exported from another tool |
| Service account key (`service-acc-key`) | Yes | Service account JSON key file | Long-lived key until rotated | Service-account identity operations |
| Implicit delegation chain (`creds update --delegates`) | Yes | Any loaded credential + chain of SA emails | Same as the base credential | Hopping through one or more intermediate SAs to a final target SA |
| Google Workspace / DWD | Yes | Admin user credential or SA with DWD configured | Same as the base credential | Cloud Identity / Admin SDK enumeration as a Workspace admin |

## GCPwn Startup Commands

At startup, add credentials with one of the following patterns:

- `adc`
```text
adc <credential_name> [--filepath-to-adc <adc_json_path>] [--tokeninfo]
```
- `oauth2`
```text
oauth2 <credential_name> --token <access_token> [--tokeninfo]
```
- `service-acc-key`
```text
service-acc-key <credential_name> --service-file <service_account_json_path>
```

Quick startup examples:

```text
adc corp-adc --filepath-to-adc ~/.config/gcloud/application_default_credentials.json
```

```text
oauth2 redteam-token --token ya29.a0AfH6SM...
```

```text
service-acc-key app-sa --service-file /tmp/app-sa.json
```

You can also select an existing credential by name/index, or press Enter to continue without loading credentials.

> **Tip:** To load an `authorized_user`-shaped `token.json` (with refresh material and
> auto-renew), use `creds add CRED_NAME --type oauth2 --token-file token.json --assume`
> in-workspace. This stores as credtype `adc-file` and auto-renews via the embedded refresh token.

## After Startup

- `creds list`
- `creds swap [<credname>]`
- `creds info [<credname>] [--csv]`
- `creds tokeninfo [<credname>]`
- `creds update [<credname>] [--email <email>] [--project-id <id>] [--delegates <sa1,...>]`
- `creds add <credname> --type <adc|oauth2|service> [credential flags...] [--assume]`
- `creds replace [<credname>] --type <adc|oauth2|service> [credential flags...] [--assume]`

Add new credentials at startup (`adc`, `oauth2`, `service-acc-key`), or in-workspace via `creds add`,
then use `creds replace` to swap the underlying token/key in place. Use `creds update` to update stored metadata
(email, project, or delegation chain) without replacing the credential.

For full workspace command coverage, see [Workspace Instructions](Workspace-Instructions).

## Non-Interactive Runs (`--module`)

Some workflows (CI, scripting, scheduled scans) need to run a single module without
dropping into the interactive REPL. GCPwn supports two non-interactive "passthrough"
modes from the shell.

### Unauthenticated passthrough

Run an unauthenticated module directly — no workspace or credential needed:

```bash
gcpwn --module unauth_apikey_enum_all_scopes --api-key AIza...
# Brute-force bucket names from a keyword, OR check a single named bucket — not both
# (--keyword / --check / --wordlist / --check-list are mutually exclusive):
gcpwn --module unauth_bucketbrute --keyword COMPANY_KEYWORD
gcpwn --module unauth_bucketbrute --check TARGET_BUCKET
```

Only unauthenticated modules (the `unauth_*` family) are allowed here. `--project-id`
optionally supplies a project context for modules that derive target URLs from it.

### Authenticated drive-through

Run an **authenticated** module against a **stored credential** by supplying the
workspace and credential *names* as flags — the credential must already have been added
to that workspace via a previous interactive session (see
[GCPwn Startup Commands](#user-content-gcpwn-startup-commands)):

```bash
# Enumerate IAM against the credential's own project
gcpwn --module enum_iam --workspace WORKSPACE_NAME --cred CRED_NAME --current-project

# Target a specific project (or a comma list)
gcpwn --module enum_iam --workspace WORKSPACE_NAME --cred CRED_NAME --project-id my-project

# Fan out across every project already known to the workspace
gcpwn --module enum_gcp --workspace WORKSPACE_NAME --cred CRED_NAME --all-projects
```

- **`--workspace <name>`** — the workspace that holds the credential (matched by exact name).
- **`--cred <credname>`** — the stored credential to load into the session.
- **Project scope** flows through the normal selectors: `--project-id` / `--project-ids` /
  `--project-id-file`, `--current-project`, or `--all-projects`. If you pass none, the run
  defaults to the credential's own project and **never blocks on a prompt** (drive-through
  mode is non-interactive).
- Everything after the recognized flags is passed straight to the module, so
  `modules run <module> -h` flags work here too.

**Errors are explicit:** an unknown `--workspace` lists the available workspaces; an unknown
or missing `--cred` lists the credentials stored in that workspace; and running an
authenticated module without `--workspace`/`--cred` prints the exact drive-through command
to use.

**Resuming `enum_all` (Ctrl+C / mid-run failure):** token-based resumption is supported in
drive-through mode. When `enum_all` / `enum_gcp` starts, it prints a **resume token** on the
first line (e.g. `[resume token: abc123]`). If a run is interrupted (Ctrl+C) or fails
partway, pass that token to **`--resume <token>`** to continue from where it left off —
completed `(project, service)` units are skipped and only the remaining work runs.

> **A plain re-run (without `--resume`) always starts fresh** — it does not auto-detect a
> prior interrupted run. You must pass `--resume <token>` explicitly. Copy the token from
> the interrupted run's output; GCPwn also reprints it when you press Ctrl+C so it is
> available in your terminal scroll-back.

The default (non-parallel) path writes are idempotent upserts, so a fresh re-run
re-enumerates without duplicating or losing data. For large scans use
`--parallel-services N` to parallelize service enumeration across projects.

> **Note:** Drive-through is designed for **non-prompting** modules (enumeration,
> `enum_all`, policy bindings, OpenGraph). Modules that require interactive selection or
> confirmation (most `exploit_*` modules) will **skip** the prompt rather than hang —
> auto-selecting when there is a single obvious choice, otherwise reporting that the step
> needs the interactive REPL. Run those from a normal session.

## Tokeninfo Quick Note

BOTH user and service account access tokens can exist, but the token string by itself does not clearly identify the principal behind it (you can't base64 decode it like a JWT; it's opaque).  

The `--tokeninfo` flag and `creds tokeninfo` command call Google’s `/tokeninfo` endpoint to return token metadata (for example, email and scopes) given an access token. This helps enrich your session data, details who the token belongs to if you don't have that context, and maps the current credential to the correct IAM identity during enumeration.


**Tokeninfo Endpoint**

```text
https://oauth2.googleapis.com/tokeninfo?access_token=<ACCESS_TOKEN>
```

**GCPwn examples**

```bash
# When adding creds
oauth2 redteam-token --token ya29.a0AfH6SM... --tokeninfo
```

```bash
# While in workspace
creds tokeninfo redteam-token
```

**References**
- https://docs.cloud.google.com/docs/authentication/token-types#user-access-tokens
- https://docs.cloud.google.com/docs/authentication/token-types#sa-access-tokens

## Application Default Credentials (ADC)

### ADC Overview

Application Default Credentials (ADC) is **not** a single credential. It is Google’s credential discovery mechanism used by SDK-backed tooling to automatically locate usable auth material.

In GCPwn, this maps to `google.auth.default()` behavior. The library resolves the active credential source for you (local user ADC, service account material, workload identity config, or metadata-attached identity).

The common ADC lookup order in operator workflows is as follows. We focus on case 2 below, so if `GOOGLE_APPLICATION_CREDENTIALS` is interfering, unset it:

1. `GOOGLE_APPLICATION_CREDENTIALS` environment variable
2. Local ADC file from `gcloud auth application-default login`

If you are operating interactively, "ADC" usually maps to user-backed OAuth credentials (i.e. browser-based user OAuth login) which is what we will consider here.

### ADC TLDR Setup

```bash
# Browser-based user auth + local ADC file
gcloud auth application-default login

# Recommended to avoid project-context confusion
gcloud config set project <project_ID>

# After starting gcpwn choose ADC as your option with your crednmae. Default ADC file location is usually ~/.config/gcloud/application_default_credentials.json but you can specify path to another file if needed
gcpwn> adc <credname> [--filepath-to-adc ~/.config/gcloud/application_default_credentials.json]
```

### ADC Field Mapping

| Field | Required | Source |
| --- | --- | --- |
| `credential_name` | Yes | Operator-defined alias |
| `--filepath-to-adc` | No | ADC JSON file path |
| `--tokeninfo` | No | Query Google tokeninfo metadata endpoint |

### ADC Deep Dive/Setup

#### Use `application-default login`, not `auth login`

Two separate gcloud commands produce two different contexts:

- `gcloud auth login` — authenticates the gcloud CLI user (enables `gcloud` commands to run as you).
- `gcloud auth application-default login` — writes an ADC file consumed by SDKs and GCPwn.

GCPwn uses SDK-backed authentication, so `application-default login` is the required step.

#### Run browser auth and set project context

```bash
gcloud auth application-default login
gcloud config set project PROJECT_ID
```

After the browser flow completes, Google writes an ADC file to:

```
~/.config/gcloud/application_default_credentials.json
```

The file contains a `client_id`, `client_secret`, and `refresh_token`. GCPwn exchanges the refresh token for an access token at runtime and auto-renews it when it expires. The ADC file itself does not encode a project target — set one explicitly with `gcloud config set project` before starting GCPwn.

#### Load into GCPwn and validate

At the startup prompt:

```text
adc CRED_NAME [--filepath-to-adc ~/.config/gcloud/application_default_credentials.json]
```

GCPwn mints and stores an access token. Run `creds tokeninfo` to confirm identity and scopes:

```text
(PROJECT_ID:CRED_NAME)> creds tokeninfo
```

#### Refresh credentials

If the access token expires and auto-refresh fails, or you want to force a token refresh:

```text
(PROJECT_ID:CRED_NAME)> creds replace CRED_NAME --type adc --assume
```

This reloads the ADC file from disk and exchanges the refresh token for a fresh access token.

## OAuth2 Token

### OAuth2 Overview

OAuth2 tokens can come from multiple sources in GCP for **both** users and service accounts. They typically look like `ya29...`. These might be from a local `user:<email>` on the system or a `serviceAccount:<email>` attached to something like a compute instance for example (classic SSRF).

If you recover a standalone OAuth2 token, you can load it directly into GCPwn and begin making API calls immediately.

Important caveat: a standalone access token is short-lived and cannot be auto-refreshed by itself unless you also have refresh material. Review the instructions to refresh the `<credname>` at the end of this section.

### OAuth2 TLDR Setup

```bash
# Obtain a valid OAuth2 access token (ex. `ya29...`)

# Pass the token into GCPwn
oauth2 redteam-token --token ya29.a0AfH6SM...
```

### OAuth2 Field Mapping

| Field | Required | Source |
| --- | --- | --- |
| `credential_name` | Yes | Operator-defined alias |
| `--token` | Yes | OAuth2 bearer token |
| `--tokeninfo` | No | Query Google tokeninfo metadata endpoint |

### OAuth2 Deep Dive/Setup

#### 1. Decide which OAuth2 token source you have

There are a lot of paths that can lead to an OAuth token being recovered. Two common operator paths are:

1. user token via `gcloud auth login` (or recovered local gcloud token cache)
2. service-account token via instance metadata (IMDS)

#### 2a. User path (`gcloud auth login`)

Run login and complete browser auth:

```bash
# gcloud auth login
Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/auth?response_type=code&client_id=3255[REDACTED]

You are now logged in as [REDACTED_EMAIL].
Your current project is [<PROJECT_ID>].  You can change this setting by running:
  $ gcloud config set project PROJECT_ID
```

##### 2b Inspect local gcloud token stores

`gcloud auth login` commonly creates/updates token stores under `~/.config/gcloud`, including:

- `access_tokens.db` (short-lived access tokens)
- `credentials.db` (credential profile material that may include refresh-backed fields)

```text
$ ls -lart /home/user/.config/gcloud/
total 72
[TRUNCATED]
-rw-------  1 user user     5 May  9 01:03 gce
-rw-r--r--  1 user user 12288 May  9 01:03 default_configs.db
-rw-------  1 user user 12288 May  9 01:03 access_tokens.db
-rw-------  1 user user 12288 May  9 01:03 credentials.db
drwxrwxr-x  3 user user  4096 May  9 01:03 legacy_credentials
```

```text
$ sqlite3 /home/user/.config/gcloud/access_tokens.db
SQLite version 3.46.1 2024-08-13 09:16:08
Enter ".help" for usage hints.
sqlite> PRAGMA table_info(access_tokens);
0|account_id|TEXT|0||1
1|access_token|TEXT|0||0
2|token_expiry|TIMESTAMP|0||0
3|rapt_token|TEXT|0||0
4|id_token|TEXT|0||0
sqlite> SELECT * FROM access_tokens;
[REDACTED_EMAIL]|ya29.a0[TRUNCATED]|2026-05-09 06:03:55.997030||eyJhbG[TRUNCATED]
```

`credentials.db` can also contain refresh/token profile material:

```text
$ sqlite3 /home/user/.config/gcloud/credentials.db
SQLite version 3.46.1 2024-08-13 09:16:08
Enter ".help" for usage hints.
sqlite> .tables
credentials
sqlite> SELECT * FROM credentials;
[REDACTED_EMAIL]|{
  "client_id": "32555940559.apps.googleusercontent.com",
  "client_secret": "Zms[REDACTED]",
  "refresh_token": "1//01p9Q[REDACTED]",
  "revoke_uri": "https://oauth2.googleapis.com/revoke",
  "scopes": [
    "openid",
    "https://www.googleapis.com/auth/userinfo.email",
    "https://www.googleapis.com/auth/cloud-platform",
    "https://www.googleapis.com/auth/appengine.admin",
    "https://www.googleapis.com/auth/sqlservice.login",
    "https://www.googleapis.com/auth/compute",
    "https://www.googleapis.com/auth/accounts.reauth"
  ],
  "token_uri": "https://oauth2.googleapis.com/token",
  "type": "authorized_user",
  "universe_domain": "googleapis.com"
}
```

#### 3a. Service-account path (IMDS on compute)

On a compute instance with an attached service account, IMDS can return a service-account OAuth2 token:

```text
user@gcp-instance:~$ curl -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/111122223333-compute@developer.gserviceaccount.com/token
{"access_token":"ya29.c.c0AZ[REDACTED]","expires_in":3599,"token_type":"Bearer"}
```

#### 4. Load OAuth token into GCPwn

Whichever route you followed, plug the OAuth2 credential into GCPwn and set the project after loading the token:

```text
Input: oauth2 my_compute_oauth_token --token "ya29.c.c0AZ4bNpad[REDACTED]"
[*] Project ID of credentials is: Unknown
[*] Credentials successfully added
Loading in OAuth2 token. Note it might be expired based on how long its existed...
[*] Loaded credentials my_compute_oauth_token
(Unknown:my_compute_oauth_token)> modules run enum_cloudstorage
(Unknown:my_compute_oauth_token)> projects set <PROJECT_ID>
(<PROJECT_ID>:my_compute_oauth_token)> modules run enum_cloudstorage
[*] Target project 1/1: <PROJECT_ID>
[**] Reviewing test_[TRUNCATED]
[*] GCPwn found 1 Buckets in project <PROJECT_ID>
[*] TEXT OUTPUT (<PROJECT_ID>)
Resource Type: Buckets
Columns: name | location | blobs
Rows: showing 1 of 1
[TRUNCATED]
```

#### 5. Understand refresh behavior

A standalone OAuth2 token cannot be refreshed unless you also have refresh material.  
When a token expires, obtain a new token for the same principal and update the existing credential name:

```bash
creds replace redteam-token --type oauth2 --token ya29.NEWTOKEN... --assume
```

## Service Account Key

### Service Account Key Overview

Service accounts are included in IAM bindings throughout GCP environments. Users can generate long-lasting static JSON API keys for service accounts which can then be used in various tools/SDKs to make API calls as the service account. 

### Service Account Key TLDR Setup

```bash
# Obtain a service account JSON key file
# (usually via IAM -> Service Accounts -> Keys)

# Load the key into GCPwn at startup
service-acc-key app-sa --service-file /tmp/app-sa.json
```

### Service Account Key Field Mapping

| Field | Required | Source |
| --- | --- | --- |
| `credential_name` | Yes | Operator-defined alias |
| `--service-file` | Yes | Service account JSON key file path |

### Service Account Key Deep Dive/Setup

#### 1. Create or recover a service account key file

Service account auth requires a JSON key file. Operators usually obtain this from IAM key-management workflows (or recover it from an accessible host/workspace path).

Typical file shape:

```json
{
  "type": "service_account",
  "project_id": "example-project",
  "private_key_id": "[REDACTED]",
  "private_key": "-----BEGIN PRIVATE KEY-----\n[REDACTED]\n-----END PRIVATE KEY-----\n",
  "client_email": "sa-name@example-project.iam.gserviceaccount.com",
  "client_id": "[REDACTED]",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token"
}
```

#### 2. Secure the key file on disk

Treat this file like a password-equivalent secret.

```bash
chmod 600 /tmp/app-sa.json
```

#### 3. Load the key into GCPwn

At startup:

```text
service-acc-key app-sa --service-file /tmp/app-sa.json
```

#### 4. Set project context and run a quick validation call

The tool should auto-detect the project based off the project_id field in the key. However, depending on the key/project context, explicitly setting the active project might be required:

```text
(Unknown:app-sa)> projects set <PROJECT_ID>
(<PROJECT_ID>:app-sa)> modules run enum_cloudstorage
```

#### 5. Refresh

Service account keys don't auto-refresh like the ADC example. If you recover another key for the same principal, you can update a credname with
```bash
creds replace app-sa --type service --service-file /tmp/app-sa.json --assume
```

## Implicit Delegation (Impersonation Chains)

### Implicit Delegation Overview

GCP's `generateAccessToken` API mints a short-lived access token for a target service account. If your credential has `iam.serviceAccounts.getAccessToken` on a target SA, you can generate a token for it and act with whatever permissions that SA holds. `roles/iam.serviceAccountTokenCreator` grants this permission.

Where it gets interesting is **chained impersonation**: when you don't have direct `getAccessToken` on a high-value target but you have a path through intermediate SAs. Each intermediate SA in the path needs `iam.serviceAccounts.implicitDelegation` granted to the prior SA in the chain, and the last link still needs `getAccessToken` on the final target.

```
YOUR_SA  →  intermediate_1  →  ...  →  target_SA
```

gcpwn uses `google.auth.impersonated_credentials.Credentials` to execute chains automatically once they are stored on the active credential.

### Implicit Delegation gcpwn Setup

```bash
# 1. Enumerate IAM data — impersonation routes come from allow-policy bindings, so you
#    need the policy-binding pass (enum_all includes it; or run enum_gcp_policy_bindings).
#    Bare enum_iam only inventories SAs/keys/custom roles/WIF and will NOT reveal routes.
modules run enum_all        # or: modules run enum_gcp_policy_bindings  (+ enum_iam for the SA inventory)

# 2. See what impersonation paths are reachable from your credential
delegation list

# 3a. Store the chain on the credential (session-wide — all modules run as the target SA)
#     Last entry is the target; everything before it is an intermediate
creds update CRED_NAME --delegates TARGET_SA_EMAIL                        # direct
creds update CRED_NAME --delegates INTERMEDIATE_SA_EMAIL,TARGET_SA_EMAIL  # one hop

# 3b. Or generate a one-off token interactively without storing the chain
delegation routes --target TARGET_SA_EMAIL
```

### Implicit Delegation Commands

| Flag / Command | Where | Purpose |
| --- | --- | --- |
| `creds update --delegates <SA,...>` | In-workspace | Stores the chain on the credential; all subsequent module calls run as the final SA |
| `delegation list` | In-workspace | Show all reachable impersonation routes in the cached IAM graph |
| `delegation routes [--target <SA>]` | In-workspace | Find routes to a target SA; prompts to generate a token at the end |
| `delegation explore [--start <SA>] [-v]` | In-workspace | Step through hops interactively from a starting SA |

### How Chains Work

#### How `creds update --delegates` works

`--delegates` takes a comma-separated list. The **last entry** is the `target_principal` — the SA whose token gcpwn mints. Everything before it is an intermediate delegate. Your loaded credential is the `source_credentials`.

```bash
# Direct — YOUR_SA → SA_C (SA_C is the target, no intermediates)
creds update CRED_NAME --delegates SA_C_EMAIL

# Chained — YOUR_SA → SA_B → SA_C (SA_B is the intermediate, SA_C is the target)
creds update CRED_NAME --delegates SA_B_EMAIL,SA_C_EMAIL
```

When the chain is active, gcpwn confirms it at load time and all modules run as the final SA:

```text
[*] Implicit delegation active: your-sa@PROJECT_ID.iam.gserviceaccount.com → sa-b@PROJECT_ID.iam.gserviceaccount.com → sa-c@PROJECT_ID.iam.gserviceaccount.com
```

#### Discovering chains with `delegation`

`delegation list`, `delegation routes`, and `delegation explore` all operate on the locally cached IAM graph. Populate it with `enum_all` (or `enum_gcp_policy_bindings` for the allow-policy bindings that define the routes, plus `enum_iam` for the service-account inventory) — bare `enum_iam` alone does not record the impersonation routes.

```bash
# All reachable impersonation routes
delegation list

# Routes to a specific target, then optionally generate a token
delegation routes --target SA_C_EMAIL

# Interactive hop-by-hop walk from a starting SA
delegation explore --start YOUR_SA_EMAIL -v
```

`delegation routes` and `delegation explore` both prompt to generate a short-lived token at the end of the chosen route via `exploit_generate_access_token`.

#### Clearing a stored chain

```text
creds update CRED_NAME --delegates ""
```

## Google Workspace (Domain-Wide Delegation)

### Google Workspace Overview

The Google Workspace modules call two separate Google API families — neither is a GCP project API:

- **Cloud Identity API** (`cloudidentity.googleapis.com`) — groups, group memberships
- **Admin SDK Directory API** (`admin.googleapis.com`) — users, org units, roles, mobile devices, domains, OAuth tokens

> **GCP credentials do not grant Google Workspace access.** A `cloud-platform`-scoped
> ADC/OAuth token or SA key that works perfectly for GCP project APIs still returns
> 403/404 against these APIs. Workspace is a separate tenant with its own admin console
> (`admin.google.com`), identities, and OAuth scopes.

**How OAuth scopes work here:** each Workspace API requires its own specific OAuth scope — `cloud-platform` does not cover any of them. gcpwn attaches the required scopes at client build time for each module. For a service account with DWD, those scopes must also be explicitly authorized in the Workspace Admin console. For a direct admin user credential, the scopes are requested when the credential is built.

| Module | API | Scope required |
| --- | --- | --- |
| `enum_cloud_identity` | Cloud Identity | `cloud-identity.groups.readonly` |
| `enum_admin_roles` | Admin SDK Directory | `admin.directory.rolemanagement.readonly` |
| `enum_org_units` | Admin SDK Directory | `admin.directory.orgunit.readonly` |
| `enum_domains` | Admin SDK Directory | `admin.directory.domain.readonly` |
| `enum_mobile_devices` | Admin SDK Directory | `admin.directory.device.mobile.readonly` |
| `enum_oauth_tokens` | Admin SDK Directory | `admin.directory.user.security` |
| `enum_cloud_identity` (users) | Admin SDK Directory | `admin.directory.user.readonly`, `admin.directory.group.readonly`, `admin.directory.group.member.readonly` |
| `enum_group_settings` | Groups Settings API | `apps.groups.settings` |
| `enum_data_transfers` | Admin SDK Data Transfer | `admin.datatransfer.readonly` |

The eight enumerators above are what `enum_google_workspace` runs. Google Drive is a **separate phase** (run `enum_google_workspace --download-google-drive`, or the standalone `enum_drive`), not one of the eight:

| Module | API | Scope required |
| --- | --- | --- |
| `enum_drive` | Drive API | `drive.readonly` |

For DWD, authorize the SA's OAuth client ID for exactly the scopes you want — the scope list in the Admin console determines what the SA can access.

You still load credentials with `adc`, `oauth2`, or `service-acc-key` as usual. What
matters is *which principal* the credential resolves to.

### Google Workspace gcpwn Setup

**Path 1 — Admin user credential:**
```bash
# Load an ADC/OAuth2 cred that IS a Workspace admin, then run modules directly
adc CRED_NAME
modules run enum_google_workspace --customer-id CUSTOMER_ID
```

**Path 2 — Service account with domain-wide delegation (DWD):**
```bash
# Load the delegated SA, then impersonate an admin subject
service-acc-key wsp-sa --service-file /tmp/wsp-sa.json
modules run enum_google_workspace --customer-id CUSTOMER_ID --impersonate admin@YOUR_DOMAIN
```

### Google Workspace Module Flags

| Flag | Required | Where | Purpose |
| --- | --- | --- | --- |
| `--impersonate <admin@domain>` | Path 2 only | Any Workspace module | Admin subject the SA impersonates via DWD |
| `--customer-id <C0xxxxxxx>` | No (auto-resolved) | Any Workspace module | Directory tenant ID; auto-persisted after first resolution |
| `--org-id <numeric>` | No | Any Workspace module | Force org lookup when auto-resolving customer ID |

### Credential Paths

#### Path 1 — Admin user credential

If the loaded credential is a **user who is a Workspace admin**, the Workspace modules
work directly. Required OAuth scopes are attached automatically at client build time. Just
run the modules.

#### Path 2 — Service account + domain-wide delegation

A service account needs:

1. **DWD configured** in the Workspace Admin console — its OAuth client ID authorized for
   the Directory/Cloud Identity scopes. Done once outside gcpwn by a super admin.
2. **Admin subject at runtime** — gcpwn calls `credentials.with_subject(admin@domain)`;
   supply the admin email via `--impersonate`.

```text
(<PROJECT_ID>:wsp-sa)> modules run enum_cloud_identity --impersonate admin@YOUR_DOMAIN
(<PROJECT_ID>:wsp-sa)> modules run enum_google_workspace --impersonate admin@YOUR_DOMAIN
```

All Workspace modules degrade gracefully (403/404 with a notice) when no subject is resolved.

#### Directory Customer ID

The Workspace tenant is scoped by its **Directory Customer ID** (`C0xxxxxxx`). gcpwn
resolves it in order:

1. Explicit `--customer-id C...` on the module
2. Persistent `workspace_customer_id` config (`configs set workspace_customer_id C...`)
3. Derived from the GCP org via `organizations.get` (auto-persisted on success)

```text
# Explicit for this run
modules run enum_cloud_identity --customer-id CUSTOMER_ID --impersonate admin@YOUR_DOMAIN

# Persist once, then just impersonate
configs set workspace_customer_id CUSTOMER_ID
modules run enum_google_workspace --impersonate admin@YOUR_DOMAIN
```

`enum_all` runs GCP services plus a once-only Workspace phase; `enum_gcp` skips Workspace;
`enum_google_workspace` runs only the Workspace modules.

## Add Credentials Post-Startup (`creds add`)

> **`creds add` vs `creds replace` vs `creds update`**
> - `creds add` — registers a *new* credential from scratch (ADC, OAuth2 token, or service account key).
> - `creds replace` — swaps the underlying token or key material of an *existing* credential in place (same name, new source). Use when a token has expired or you have a new key for the same credential entry.
> - `creds update` — modifies only metadata on an *existing* credential (email, project ID, delegation chain) without touching the token or key.

`creds add` registers a new named credential in the current workspace. Use it any time during a session — at startup when prompted, or mid-session once you have a credential for a different project or identity.

```bash
# Add from Application Default Credentials (gcloud auth application-default login)
creds add CRED_NAME --type adc --assume

# Add from a saved ADC JSON file
creds add CRED_NAME --type adc --filepath-to-adc /path/to/adc.json --assume

# Add a short-lived OAuth2 access token
creds add CRED_NAME --type oauth2 --token ya29.TOKEN... --assume

# Add an OAuth2 authorized-user token.json (carries a refresh token; auto-renews)
creds add CRED_NAME --type oauth2 --token-file /path/to/token.json --assume

# Add a service account key file
creds add CRED_NAME --type service --service-file /path/to/key.json --assume
```

## Replace Credentials Post-Startup (`creds replace`)

> **`creds add` vs `creds replace` vs `creds update`**
> - `creds add` — registers a *new* credential from scratch (ADC, OAuth2 token, or service account key).
> - `creds replace` — swaps the underlying token or key material of an *existing* credential in place (same name, new source). Use when a token has expired or you have a new key for the same credential entry.
> - `creds update` — modifies only metadata on an *existing* credential (email, project ID, delegation chain) without touching the token or key.

`creds replace` takes the same flags as `creds add` but targets an already-stored credential name rather than creating a new entry.

```text
creds replace [<credname>] --type <adc|oauth2|service> [credential flags...] [--assume]
```

**Examples:**

```bash
# Replace an expired ADC credential in place
creds replace CRED_NAME --type adc --assume

# Replace an OAuth2 token after re-authenticating
creds replace CRED_NAME --type oauth2 --token ya29.NEWTOKEN... --assume

# Replace a service account key file
creds replace CRED_NAME --type service --service-file /tmp/new-key.json --assume
```

## Update Credentials Post-Startup (`creds update`)

`creds update` updates stored metadata on an existing credential without replacing the credential itself. Use it after startup — or after pressing Enter to skip credential loading — to configure project context, identity, or a delegation chain before running modules.

```text
creds update [<credname>] [--email <email>] [--project-id <id>] [--delegates <sa1@...,sa2@...>]
```

| Flag | Description |
| --- | --- |
| `--email` | Override the stored identity email |
| `--project-id` | Set or override the default project for this credential |
| `--delegates` | Comma-separated SA emails forming an implicit delegation chain — see [Implicit Delegation](#user-content-implicit-delegation-impersonation-chains) |

**Example — configure a credential immediately after loading:**

```text
# At startup, press Enter to enter the workspace without adding credentials
# (or a credential was already loaded from a previous session)
(Unknown:my-sa)> creds update my-sa --project-id PROJECT_ID
(PROJECT_ID:my-sa)> creds update my-sa --delegates TARGET_SA_EMAIL
[*] Implicit delegation active: my-sa@PROJECT_ID.iam.gserviceaccount.com → TARGET_SA_EMAIL
(PROJECT_ID:my-sa)> modules run enum_iam
```

## Auth Operational Notes

- `creds info` prints current credential summary and discovered permission view.
- `creds info --csv` exports flattened permission rows for review/filtering.
- `creds tokeninfo` works for OAuth-style creds and is metadata enrichment only.
- `creds update [<credname>] [--email] [--project-id] [--delegates]` — updates stored metadata without touching the credential itself; see [Update Credentials Post-Startup](#user-content-update-credentials-post-startup-creds-update).

## Common Auth Errors

| Error Pattern | Meaning | Remediation |
| --- | --- | --- |
| `Must supply token via --token` | OAuth2 mode called without token | Re-run with `--token <access_token>` |
| `File ... does not exist` | ADC/service file path invalid | Verify path and re-run |
| `ADC not setup` | No default ADC available | Run `gcloud auth application-default login` and `gcloud config set project <PROJECT_ID>` before starting gcpwn |
| `Can't perform tokeninfo operations with a service account token` | `tokeninfo` used with service-account creds | Use `tokeninfo` for OAuth-style creds only |
| Credential refresh errors | Expired/invalid refresh state | Your credentials/token are expired. Re-authenticate and run `creds replace` if you have a new token to replace your current expired session with |

## Source References

- [Getting Started](Getting-Started)
- [Workspace Instructions](Workspace-Instructions)
- [Google Cloud ADC docs](https://cloud.google.com/docs/authentication/application-default-credentials)
- [OAuth2 tokeninfo endpoint](https://oauth2.googleapis.com/tokeninfo)
