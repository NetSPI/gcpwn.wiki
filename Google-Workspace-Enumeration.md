# Google Workspace Enumeration

Enumerate a **Google Workspace tenant** (your org's Gmail / Drive / Groups / admin side — a separate world from GCP) from GCPwn: its groups, users, admin roles, org units, domains, mobile devices, and 3rd‑party OAuth grants. The same run also surfaces the **GCP → Workspace takeover path** in OpenGraph.

## Quick start

Run all eight Workspace enumerators in one shot:

```
modules run enum_google_workspace --customer-id C0xxxxxxx --impersonate admin@DOMAIN
```

- `--customer-id C0xxxxxxx` — your tenant's **Directory Customer ID** (the ID for your whole Workspace org). Usually auto‑resolved — omit it and let GCPwn try.
- `--impersonate admin@DOMAIN` — the Workspace admin to act **as** (only needed for the service‑account path; see [Access model](#user-content-access-model--pick-one)).

Then read the results — they land in `workspace_*` tables:

```
data sql --db service "SELECT * FROM workspace_admin_roles LIMIT 20"
```

> **First time?** A service account almost always needs **domain‑wide delegation (DWD)** set up in the Workspace Admin console before any of this works. Jump to [Setting up DWD](#user-content-setting-up-service-account-domain-wide-delegation).

> **Why a separate page from GCP?** Workspace and GCP IAM are two independent privilege systems — a GCP role like `roles/viewer` grants *nothing* in Workspace. So a service account that is only a GCP viewer can, via DWD, act as a Workspace **super‑admin** (full‑tenant control) — a takeover path GCP IAM enumeration never shows. Workspace is **tenant‑scoped** (one `directoryCustomerId` like `C0xxxxxxx`), not per‑project, so these modules run **once**, not per project.

> **Naming note:** GCPwn's own *workspace* is your local session/credential container (see [Workspace Instructions](Workspace-Instructions)). This page is about **Google Workspace**, the SaaS tenant — a different thing that shares the word.

---

## Access model — pick one

You need one of these three ways in. The service‑account path is the common offensive case.

| Path | Credential | Setup |
| --- | --- | --- |
| **Admin user** | OAuth creds for a Workspace **super‑admin** user | None — works directly |
| **Service account + DWD** | A service account authorized for domain‑wide delegation | [The steps below](#user-content-setting-up-service-account-domain-wide-delegation) |
| **A Workspace user's own OAuth** | Any user's own token (even a Workspace‑only user with no GCP access) | `creds add --type oauth2 --token-file …` |

What a DWD service account can reach = `(the OAuth scopes you authorized for it) × (the privileges of the user it impersonates)`. Read‑only scopes ⇒ read‑only; impersonate a super‑admin ⇒ full‑tenant reach.

**Using a user's own token (no service account):**

```
creds add CRED_NAME --type oauth2 --token-file token.json   # authorized-user json (refresh token, auto-renews)
creds add CRED_NAME --type oauth2 --token ya29.REDACTED     # bare access token (expires ~1h, no refresh)
```

Whatever scopes the token consented to are what you get — request the Drive / Directory / Groups scopes when you mint it if you plan to run those modules.

<details>
<summary>Why there's no username/password login</summary>

Google has **no username/password API** — you cannot POST an email+password and get a token (ClientLogin/ROPC don't exist for Google identities). A built‑in interactive `creds login` browser flow is **planned but not currently shipped**. For now, mint an `authorized_user` token out‑of‑band (e.g. `gcloud auth application-default login` in a browser) and load it with `creds add --type oauth2 --token-file` as shown above. This is the path for a **Workspace‑only** identity (e.g. a super‑admin with no GCP roles).
</details>

---

## Setting up service-account domain-wide delegation

Do this once in the **Google Workspace Admin console** (only a Workspace super‑admin can). GCPwn cannot do it for you.

1. **Get the service account's OAuth client ID** — the numeric `client_id` in the SA key JSON (`"client_id"` field), or GCP Console → IAM & Admin → Service Accounts → the SA → **Unique ID**.

2. **Authorize that client ID** at **admin.google.com → Security → Access and data control → API controls → Domain‑wide delegation → Manage Domain Wide Delegation → Add new**:
   - **Client ID:** the numeric client ID from step 1
   - **OAuth scopes** (comma‑separated — the read‑only scopes GCPwn's modules request):
     ```
     https://www.googleapis.com/auth/cloud-identity.groups.readonly,
     https://www.googleapis.com/auth/admin.directory.user.readonly,
     https://www.googleapis.com/auth/admin.directory.group.readonly,
     https://www.googleapis.com/auth/admin.directory.group.member.readonly,
     https://www.googleapis.com/auth/admin.directory.rolemanagement.readonly,
     https://www.googleapis.com/auth/admin.directory.domain.readonly,
     https://www.googleapis.com/auth/admin.directory.orgunit.readonly,
     https://www.googleapis.com/auth/admin.directory.device.mobile.readonly,
     https://www.googleapis.com/auth/admin.directory.user.security,
     https://www.googleapis.com/auth/apps.groups.settings,
     https://www.googleapis.com/auth/admin.datatransfer.readonly,
     https://www.googleapis.com/auth/drive.readonly
     ```

3. **Enable the APIs** in the service account's GCP project: **Cloud Identity API** and **Admin SDK API**.

4. **Choose a Workspace admin to impersonate** (the *subject*). DWD makes the SA act **as** this user, so for tenant‑wide listing it must be an admin — a **super‑admin** covers everything. Find one at **admin.google.com → Directory → Users**, filter by **Admin role → Super Admin**.

> **Authorize the whole scope list.** DWD is all‑or‑nothing on each token request: if GCPwn requests a scope you did **not** authorize, that call fails. Each directory sub‑API needs its own scope (e.g. domains ⇒ `admin.directory.domain.readonly`). `drive.readonly` is only for the Drive module (`enum_drive`) and also needs the **Drive API** enabled in step 3 — omit it if you're not touching Drive.

---

## Configuring GCPwn

Load the SA key with `creds add` (see [Authentication Reference](Authentication-Reference)), then persist the two Workspace settings so you don't retype them:

```
configs set workspace_admin_subject admin@DOMAIN       # the admin to impersonate (SA DWD)
configs set workspace_customer_id   C0xxxxxxx          # optional — GCPwn auto-resolves it from the org
```

- **`workspace_admin_subject`** — the DWD subject. Per‑run equivalent: `--impersonate admin@DOMAIN` (every Workspace module accepts it; overrides the config for that run). For a **user** credential this is a no‑op — an admin user already works directly.
- **`workspace_customer_id`** — the `directoryCustomerId`. Auto‑resolved from the GCP org (`organizations.get`) when the SA has `resourcemanager.organizations.get`; set it explicitly if it can't be derived.

Subject resolution order: **`--impersonate` → `configs set workspace_admin_subject` → none**.

---

## Running it

Run all eight modules once (after config above, no flags needed):

```
modules run enum_google_workspace
```

It prints a status line (`customer=..., impersonating=...`) and a **resume token** — interrupt‑safe, resume with `--resume <token>`. If no tenant resolves, it prints one actionable pointer instead of a wall of 403s.

Add Google Drive as an extra phase (opt‑in, off by default — it's per‑user and can be large):

```
modules run enum_google_workspace --download-google-drive   # 8 modules + enum_drive --all-users --download
```

### Run modules individually

| Module | Surfaces | Attack‑path value |
| --- | --- | --- |
| `enum_cloud_identity` | Groups, group memberships, users | Membership graph; who's in privileged groups |
| `enum_admin_roles` | Admin roles + **who holds each** | **Highest** — finds super‑admins (full‑tenant control) |
| `enum_oauth_tokens` | Per‑user 3rd‑party OAuth app grants | Over‑privileged apps (e.g. Gmail/Drive scopes = data exfil) |
| `enum_group_settings` | Per‑group access/posting settings | Externally‑open / anyone‑can‑post / anyone‑can‑join groups |
| `enum_data_transfers` | Data‑ownership transfer requests | Who inherited a departed user's data |
| `enum_org_units` | Organizational units | Tenant structure / policy scoping |
| `enum_domains` | Verified domains | Tenant footprint |
| `enum_mobile_devices` | Enrolled mobile devices | Device inventory |

Useful flags:

```
modules run enum_cloud_identity --groups --memberships --users        # pick components
modules run enum_cloud_identity --query "name:eng*" --transitive      # groups.search + nested memberships
modules run enum_admin_roles                                          # roles + assignments
modules run enum_oauth_tokens --user-key user@DOMAIN                   # one user (default: all cached users)
modules run enum_google_workspace --impersonate admin@DOMAIN             # per-run subject override
```

**Order matters:** run `enum_cloud_identity --users` first. `enum_oauth_tokens` scans the cached `workspace_users` table (or pass `--user-key`), and `enum_admin_roles` resolves assignee IDs to emails from it — so "who holds super‑admin" is readable only after users are cached.

Results land in `workspace_groups`, `workspace_users`, `workspace_admin_roles`, `workspace_role_assignments`, `workspace_domains`, `workspace_org_units`, `workspace_mobile_devices`, and `workspace_oauth_tokens` — query/export them via the `data` commands.

---

## Google Drive: enumerate exposure, then exfiltrate content

Drive is a **per‑user data plane** — you read one user's Drive at a time. `enum_drive` is deliberately **not** part of `enum_google_workspace`; run it explicitly. Needs the `drive.readonly` scope and the **Drive API** enabled.

### Enumerate exposure

`enum_drive` records file metadata and an exposure label (`public` / `anyone_with_link` / `external` / `domain` / `private`) to `workspace_drive_files`, and every ACL entry to `workspace_drive_permissions`:

```
modules run enum_drive --caller-email user@DOMAIN            # one user's Drive
modules run enum_drive --all-users                           # every cached user (run enum_cloud_identity --users first)
modules run enum_drive --caller-email user@DOMAIN --query "mimeType!='application/vnd.google-apps.folder'" --max-files 500
```

With a service account, `--caller-email` **is** the DWD subject (DWD impersonates the *target user directly*, not an admin). With a user's own OAuth credential you read that user's own Drive.

### Download content

`enum_drive --download` is a modern, **logged** take on GD‑Thief. The same run lists the Drive(s) then downloads from what it cached, so you target by exposure. Two switches:

- `--download-public` — download **only** public / anyone‑with‑link files (any identity can read them).
- `--download` — download every listed candidate file.

Three download tiers (with `--download`):

| Tier | Flag | Behavior |
| --- | --- | --- |
| Everything | *(none)* | download every candidate file |
| Focused | `--focused` | only interesting extensions/types by NAME (docs, configs, keys, archives, …) |
| Secret‑scan | `--secret-regex [PATTERN…]` | download, scan **content**, keep **only** files that hit a secret pattern — no value = built‑in set (AWS/GCP/Slack/GitHub keys, private keys, `password=` …); values add custom patterns |

Candidate filters: `--only-external`, `--exposure <level>`, `--owner <email>`, `--limit <n>`.

```
modules run enum_drive --caller-email user@DOMAIN --download-public          # only anyone/anyone-with-link files
modules run enum_drive --all-users --download --focused --limit 50
modules run enum_drive --caller-email user@DOMAIN --download --secret-regex   # keep only files containing a secret
modules run enum_drive --caller-email user@DOMAIN --download --secret-regex "AcmeCorp-[A-Z0-9]{20}"   # + a custom pattern
```

**Download as a different user.** By default files are pulled *as the identity you listed under*. To use another stored credential instead:

```
modules run enum_drive --all-users --download --downloader-cred CRED_NAME     # download AS one stored credential
modules run enum_drive --all-users --download --downloader-creds-all          # try EVERY stored credential per file
```

`--downloader-creds-all` tries every stored credential per file until one can read it (the `[DOWNLOAD]` line reports which worked). Need a raw token first? `creds add CRED_NAME --type oauth2 --token ya29.REDACTED`, then reference it.

<details>
<summary>Blue‑team / detection note</summary>

Every download emits a greppable `[DOWNLOAD] downloader=… file=… id=… exposure=… bytes=… -> <path>` line, and `--throttle <seconds>` paces requests so the Drive audit‑log pattern (a burst of `drive.file.download` / `view` events from one actor) is easy to spot. Files land under the workspace `downloads/drive/…` output directory. Use this in a lab to generate and study those detections.
</details>

---

## OpenGraph: the DWD attack path

This is where the Workspace data pays off: the takeover path stops being a hunch and becomes a drawable edge in BloodHound.

Build the graph after enumerating:

```
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

When a **service account successfully impersonates an admin**, GCPwn records it as domain‑wide delegation (the `workspace_delegations` table), and OpenGraph seeds a tenant hub node plus the delegation edges linking the SA to every user it can impersonate. The resulting path:

> **service account (maybe only a GCP viewer) → `DomainWideDelegateTo` → super‑admin user → GCP resources**

Two more Workspace exposures land in the same graph:

- **Self‑join‑open groups** (`enum_group_settings`) get a join edge from the broadest principal allowed to join — a self‑joiner inherits everything the group holds.
- **Public / anyone‑with‑link Drive files** (`enum_drive`) each become a node any identity can read.

These additions are purely additive and only appear once a delegation is proven — graphs without Workspace data are unchanged. Each node/edge is defined in full on the [Node/Edge Tables](OpenGraph-Node-Edge-Tables) page.

---

## Troubleshooting

- **Every module 403s / empty tables** — the SA isn't authorized for DWD (or wrong subject). Re‑check step 2 (client ID + scopes) and that the subject is a real admin.
- **`unauthorized_client` on the token request** — a requested scope isn't authorized for the client ID; authorize the full scope list in step 2.
- **Some modules work, others 403** — partial scope set; each directory sub‑API needs its own `admin.directory.*.readonly` scope.
- **`No directoryCustomerId`** — set it explicitly: `configs set workspace_customer_id C0xxxxxxx`.
- **Admin‑role assignees show numeric IDs** — run `enum_cloud_identity --users` first so IDs resolve to emails (group/SA assignees stay numeric).
- **OAuth tokens denied for every user** — `admin.directory.user.security` is a separately elevated scope; authorize it for the DWD client.

See also: [Authentication Reference](Authentication-Reference) · [CLI Module Reference](CLI-Module-Reference) · [OpenGraph Overview](OpenGraph-Overview-and-Usage)
