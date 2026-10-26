# Troubleshooting and FAQ

**Setup & output:** [command not found](#user-content-gcpwn-command-not-found) · [table output](#user-content-table-output-not-working) · [Excel export](#user-content-excel-export-fails) · [credential errors](#user-content-could-not-load-credential-) · [common error messages](#user-content-common-error-messages--what-they-mean)
**Enumeration:** [CAI in enum_all](#user-content-why-doesnt-enum_all-run-cloud-asset-inventory) · [no Workspace results](#user-content-workspace-enumeration-returns-no-groupsusersdevices)
**OpenGraph:** [build from CAI export](#user-content-build-the-opengraph-from-a-cai-export-file-no-enumeration--no-sqlite) · [IAM policy missing](#user-content-process_og_gcpwn_data-says-iam-policy-data-is-missing) · [rules skipped](#user-content-opengraph-warns-that-rules-are-skipped) · [conditionals](#user-content-why-are-my-conditional-iam-expressions-not-strictly-evaluated) · [missing KMS/BQ/resource-IAM edges](#user-content-why-are-there-no-kmsbigquerystorageresource-iam-edges-in-my-graph) · [analyze findings](#user-content-how-do-i-analyze-findings)

## `gcpwn` command not found

Run with module entrypoint:

```bash
python -m gcpwn
```

If installed via pip, confirm the Python environment and `PATH`.

## Table output not working

Install optional table dependency:

```bash
pip install prettytable==3.18.0
```

Then:

```bash
configs set std_output_format table
```

## Excel export fails

Install optional dependency:

```bash
pip install xlsxwriter==3.2.9
```

Then rerun:

```bash
data export excel
```

## Why doesn't `enum_all` run Cloud Asset Inventory?

Because Cloud Asset Inventory (CAI — a GCP service that lists resources org-wide) is slow, so it's **opt-in**. Turn it on with a token:

```bash
modules run enum_all --modules asset-inventory   # everything PLUS the CAI scan
modules run enum_asset_inventory                 # just the CAI scan
```

Token aliases: `cai`, `asset`. CAI upserts into the shared tables (IAM allow policies, hierarchy, service accounts/keys/roles, compute instances, WIF), so it also works as a fallback when per-service enumeration is denied but you hold `cloudasset.*`.

## Workspace enumeration returns no groups/users/devices

Workspace APIs need an admin identity to impersonate — a plain GCP credential isn't enough. Point the module at an admin:

```bash
modules run enum_google_workspace --impersonate admin@yourdomain.com
# ...or set it once so you don't repeat the flag:
configs set workspace_admin_subject admin@yourdomain.com
```

This needs a service account with **domain-wide delegation** (a Workspace setting that lets an SA act as your users). Full setup: [Authentication Reference](Authentication-Reference#google-workspace-domain-wide-delegation).

## Build the OpenGraph from a CAI export file (no enumeration / no SQLite)

If you have a Cloud Asset Inventory export (NDJSON from `gcloud asset export`, or a JSON
array of assets), you can build the BloodHound OpenGraph graph directly from that file —
no prior enumeration and no SQLite required:

```bash
modules run process_og_gcpwn_data --cai-file ./cai_export.json -o ./bh_out
```

The graph is exported to the `-o`/`--out` directory but is **not** persisted to the
workspace's opengraph tables.

## `process_og_gcpwn_data` says IAM policy data is missing

Run IAM policy collection first:

```bash
modules run enum_gcp_policy_bindings --ensure-tree
```

## OpenGraph warns that rules are skipped

Cause: required permissions in a rule are not in `gcpwn/mappings/og_permission_to_roles_map.json`.

Fix:

1. Add missing permissions to your permission-role mapping workflow input.
2. Rebuild/update `og_permission_to_roles_map.json`.
3. Re-run OpenGraph.

See [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).

## Why are my conditional IAM expressions not strictly evaluated?

On purpose: by default a conditioned grant (an IAM binding that only applies under a CEL condition) is treated as **unconditional**, so the graph never hides a reachable path — at the cost of maybe over-reporting one. To evaluate conditions instead, add `--cond-eval`:

```bash
modules run process_og_gcpwn_data --cond-eval --out Bloodhound_Output
```

It narrows grants whose `resource.name`/`resource.type` predicates GCPwn can parse; anything it can't fully parse is left un-narrowed, never dropped. Full mechanics: [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals).

## Why are there no KMS/BigQuery/Storage/resource-IAM edges in my graph?

They're opt-in. By default the graph is high-signal privilege-escalation only (plus the one data-read edge `CAN_READ_SECRET_DATA`), so resource-IAM and data-read edges are trimmed. Turn them on:

```bash
modules run process_og_gcpwn_data \
  --edge-categories priv_escalation,sensitive_resource_access \
  --include-resource-iam --out Bloodhound_Output
# (or --edge-categories all for everything)
```

What ships on by default: [Default Behavior](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior). The full edge list: [Edge Categories](OpenGraph-Overview-and-Usage#user-content-edge-categories).

## How do I analyze findings?

There is no single "findings" module — practical analysis today runs through:

- `process_gcp_iam_bindings` (the materialized who-can-do-what report)
- OpenGraph output + BloodHound queries (attack-path modeling)
- `process_og_attack_paths` (text, PMapper-style "who can reach `roles/owner` / this SA / this resource" over an exported OpenGraph JSON — no BloodHound UI needed; scope with `--at-scope`)

## Common error messages — what they mean

Real (obfuscated) output you may see while running modules, and what each one means. Project/org
identifiers below are placeholders (`PROJECT_ID`, `ORG_NUMBER`).

### "API does not appear to be enabled" (a service/API is off)

```text
[*] Target project 1/1: PROJECT_ID
[X] STATUS 403: VMware Engine Private Clouds API does not appear to be enabled for project PROJECT_ID
[*] Region scan: short-circuiting remaining regions (see the reason reported for region '-' above).
[*] No VMware Engine Private Clouds found in project PROJECT_ID.
```

The target API is not enabled on that project (a `403` with reason `SERVICE_DISABLED`). This is
**expected and harmless** — gcpwn reports it, short-circuits the remaining regions for that service,
and moves on. Nothing to fix unless you actually expected that service to be in use; if so, enable the
API (`gcloud services enable <service>.googleapis.com --project PROJECT_ID`) and re-run. In an
`enum_all` run you will see one of these per disabled service — use `--filter-enabled-services` to probe
the enabled set first and skip them.

### "invalid authentication credentials" / `UNAUTHENTICATED` (the credential is bad, revoked, or expired)

```text
[*] Running module: ...enum_resources
[X] STATUS 401 (UNAUTHENTICATED): resourcemanager.projects.get on CURRENT PROJECT was rejected — the credential is invalid, revoked, or expired. Re-add a current credential (creds add / --cred) and retry.
[-] No organizations, projects, or folders were identified. You might be restricted from Resource Manager enumeration.
```

The credential loaded fine but GCP rejected it at call time (`401 UNAUTHENTICATED`). Causes: a
service-account key that was **deleted/disabled**, an **expired or revoked** OAuth2 access token, or a
token missing the needed scopes. Fix: re-add a current credential (`creds add <name> --type service
--service-file <key.json>`, or a fresh `--type oauth2 --token <access_token>`), then `creds swap
<name>`.

### "is an authenticated module. Run it non-interactively with…"

```text
[!] 'enum_resources' is an authenticated module. Run it non-interactively with:  --module enum_resources --workspace <name> --cred <credname>
```

You ran an authenticated module with `--module` but no credential. Pass `--workspace WORKSPACE_NAME
--cred CRED_NAME` (a credential you added during the interactive setup), or run it from the REPL after
`creds swap`.

### "Could not load credential '…'"

```text
[X] Could not load credential 'nope' in workspace 'WORKSPACE_NAME'.
[*] Available credentials in 'WORKSPACE_NAME': CRED_NAME
```

The `--cred`/`creds swap` name does not exist in that workspace. Use one of the names it lists, or add
it first. Credentials are **per-workspace** — a credential added in one workspace is not visible in
another.

### "Credential could not be loaded" (corrupted or wrong key file)

```text
[X] Credential 'CRED_NAME' could not be loaded: ValueError: Could not deserialize key data ... ASN.1 parsing error: invalid length
[!] This usually means the service-account key file is corrupted, incomplete, or not the original JSON key downloaded from GCP. Re-download the key and re-add it.
```

The service-account key JSON has a truncated/corrupted `private_key` (or the file is not the original
downloaded key). Re-download the key from GCP and pass the **unmodified** JSON file to
`--service-file`.

### `403 PERMISSION_DENIED` vs "API not enabled"

A `403` is not always a disabled API. If the message is a `PERMISSION_DENIED` / "caller does not have
permission" (rather than "API … not enabled"), the API is on but **this credential lacks the IAM
permission** for that call — real signal about what the identity can and cannot do. gcpwn records the
attempt; use `--all-permissions` (see [Common Use Cases → Brute Force Permissions](Common-Use-Cases))
to map exactly which permissions the credential holds.

### "No <resource> found in project …" (empty, not an error)

```text
[*] No VMware Engine Clusters found in project PROJECT_ID.
```

A `[*]` line (not `[X]`) saying nothing was found means the call **succeeded and the project genuinely
has none of that resource** — it is not a failure. Only `[X]` (red) lines are errors; `[!]` (yellow)
are warnings; `[*]`/`[+]` are informational.
