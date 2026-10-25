# Troubleshooting and FAQ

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

`enum_asset_inventory` is **opt-in**. A bare `modules run enum_all` deliberately skips it
because org-wide CAI scans are slow. It is additive: run `modules run enum_all --modules asset-inventory`
(aliases: `cai`, `asset`) to do everything PLUS the CAI scan, or run `modules run enum_asset_inventory` on its own.
When it runs it upserts into the shared tables (IAM allow policies, hierarchy, service
accounts/keys/roles, compute instances, WIF), so it doubles as a fallback when per-service
enumeration is denied but `cloudasset.*` is granted.

## Workspace enumeration returns no groups/users/devices

The Google Workspace modules need a service account with **domain-wide delegation** and an
**admin subject** to impersonate. Set it once with `configs set workspace_admin_subject
admin@yourdomain.com`, or pass `--impersonate admin@yourdomain.com` on the module. See
[Authentication Reference](Authentication-Reference#google-workspace-domain-wide-delegation).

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

Condition metadata is always preserved and propagated. A conditioned binding gets a
deterministic node-id suffix `#cond:<10-hex-hash>` plus `conditional=true`,
`condition_expr_raw`, and `condition_hash` properties. The same expression always hashes to
the same node (dedup); distinct expressions become distinct nodes.

- **By default** a conditioned grant is treated as **unconditional** — the edge is emitted as
  though the condition always holds. This is a deliberate over-grant: it never hides a path
  that could be reachable, at the cost of possibly over-reporting one.
- `--cond-eval` **does narrow** conditioned grants using the recognised CEL predicates it can
  parse (chiefly `resource.name` / `resource.type` comparisons). It is conservative: a
  condition it can't fully parse is left **un-narrowed** (treated as unconditional), never
  dropped — so `--cond-eval` only ever removes edges it can prove don't apply.

Use condition fields as context; enable `--cond-eval` to prune grants whose
`resource.name`/`resource.type` predicates are understood.

## Why are there no KMS/BigQuery/Storage/resource-IAM edges in my graph?

Because they are opt-in. By default a bare `process_og_gcpwn_data` builds a high-signal
PRIVILEGE-ESCALATION graph: all `priv_escalation` rule edges (SA impersonation,
IAM-modification on identity scopes, and the compute/serverless/ML code-execution-as-SA
combos), the collapsed `ROLE_OWNER`/`ROLE_EDITOR` edges, plus the single data-read edge
`CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges (bucket/compute/KMS/Cloud Run) and
the owner/editor fan-out to non-identity resources are trimmed by default. Everything else is
opt-in — turn it on with:

- `--edge-categories priv_escalation,sensitive_resource_access` — adds the other data-read
  edges: KMS decrypt/sign, BigQuery export + Storage-Read-API exfil, Cloud SQL connect + SSL
  cert, API-key strings, Workstation tokens, DeveloperConnect git tokens.
- `--edge-categories all` — everything above PLUS `storage_read_access`
  (`CAN_READ_STORAGE_OBJECT` — high edge volume).
- `--include-resource-iam` — reveals the hidden resource-only setIamPolicy edges
  (`CAN_MODIFY_BUCKET_IAM`, `_COMPUTE_INSTANCE_`, `_KMS_CRYPTOKEY_`,
  `_CLOUD_RUN_SERVICE/_JOB/_FUNCTION_IAM`) and the ROLE_OWNER/EDITOR fan-out to
  VMs/buckets/KMS/etc.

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
