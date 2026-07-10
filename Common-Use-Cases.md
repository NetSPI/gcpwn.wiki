# Common Use Cases

This page focuses on the two core workflows most operators use, plus OpenGraph workflows and a couple of targeted recon use cases at the end.

## Table of Contents

- [Use Case 1: Enumerate Everything Path](#use-case-1-enumerate-everything-path)
- [Use Case 2: Brute Force Permissions Path](#use-case-2-brute-force-permissions-path)
- [Use Case 3: OpenGraph Pathing at the End](#use-case-3-opengraph-pathing-at-the-end)
- [Use Case 4: OpenGraph from a Cloud Asset Inventory Export File](#use-case-4-opengraph-from-a-cloud-asset-inventory-export-file)
- [Use Case 5: Cloud Logging Sink and Entry Recon](#use-case-5-cloud-logging-sink-and-entry-recon)

## Use Case 1: Enumerate Everything Path

Use this when you want broad coverage quickly and need to see what your current credentials can access.

1. Identify and load credentials into GCPwn.
   - See [Authentication Reference](Authentication-Reference) for all auth modes.

2. Validate credentials and project context:

```bash
creds info
projects list
projects add <PROJECT_ID>
projects set <PROJECT_ID>
```

3. Run broad enumeration with IAM checks and try to download what you can EXCLUDING buckets (unless you want to cycle through ALL bucket blobs):

```bash
modules run enum_gcp --iam --download --dont-download buckets
```

> `enum_gcp` is GCP-only. To also sweep **Google Workspace** in the same run, use `enum_all` instead — it runs the same GCP enumeration plus a once-only tenant-scoped Workspace phase at the end (needs Workspace admin creds or a service account with domain-wide delegation). See [CLI Module Reference](CLI-Module-Reference) for the `enum_all` vs `enum_gcp` distinction.

4. Review what was collected:

```bash
creds info --csv
data export excel
```

5. If IAM bindings were collected, process them for role/permission summary:

```bash
modules run enum_gcp_policy_bindings --ensure-tree
modules run process_gcp_iam_bindings --txt
```

## Use Case 2: Brute Force Permissions Path

Use this when module-level checks are not enough and you want to test a much larger permission set directly.

1. Run baseline discovery first:

```bash
modules run enum_gcp --iam
```

2. Run deep Resource Manager permission checks (~12000 permissions). Depending on number of projects it has to cycle through each project could take 20-30 minutes:

```bash
modules run enum_resources --iam --all-permissions
```

You can scope this run further if needed depending on project/folder/org targeting.

3. Review newly confirmed permissions:

```bash
creds info
creds info --csv
```

4. Re-run IAM processing for updated output:

```bash
modules run process_gcp_iam_bindings --csv --txt
```

## Use Case 3: OpenGraph Pathing at the End

After either of the two workflows above, generate OpenGraph output for BloodHound CE path analysis.

1. Ensure IAM bindings are present (Note this already would have been called as part of `enum_gcp`):

```bash
modules run enum_gcp_policy_bindings --ensure-tree
```

2. Build OpenGraph JSON (`-o/--out` is an output DIRECTORY; files land in it as `opengraph_<folder_name>.json`):

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

Optional (first-time BloodHound node styling): push custom node attributes to your BloodHound instance. You can get the BLOODHOUND_BEARER_TOKEN by grabbing a bearer token from a logged in BloodHound session (can be found in browser network tab in any HTTP request within Bloodhound in Authorization Bearer header)

```bash
modules run process_og_node_color_images --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes --push-custom-node-attributes-token <BLOODHOUND_BEARER_TOKEN>
```

You can pull the bearer token from an authenticated request in your browser dev tools (Network tab) while logged into BloodHound.

3. Import `BloodHound_Output.json` into BloodHound CE and review:
   - Identity-to-resource relationships
   - Privilege-escalation chains
   - Inherited access paths


![alt text](_images/Opengraph_Example.png)

For CE setup, use the SpecterOps quickstart:
https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart

## Use Case 4: OpenGraph from a Cloud Asset Inventory Export File

Use this when you have (or can produce) a Cloud Asset Inventory export and want a
BloodHound graph WITHOUT running GCPwn enumeration first. No prior enumeration
and no SQLite data are needed — `process_og_gcpwn_data --cai-file` maps the CAI
asset types onto the same tables the OpenGraph pipeline reads and runs the
unchanged pipeline over them.

1. Export assets with `gcloud` (RESOURCE for the resource tree, IAM_POLICY for
   bindings) and gather the export file(s) locally:

```bash
gcloud asset export \
  --project <PROJECT_ID> \
  --content-type resource \
  --output-path "gs://<BUCKET>/assets.json"

gcloud asset export \
  --project <PROJECT_ID> \
  --content-type iam-policy \
  --output-path "gs://<BUCKET>/iam.json"

# Download the resulting NDJSON export object(s) to your working directory.
```

2. Build the graph directly from the export file (NDJSON from `gcloud asset
   export`, or a JSON array of assets):

```bash
modules run process_og_gcpwn_data --cai-file ./assets.json --expand-inherited --out Bloodhound_Output
```

Notes:
- The generated graph is exported but NOT persisted to the workspace's OpenGraph tables.
- `--cai-file` cannot be combined with `--use-existing-opengraph-db`.
- IAM policy assets are required for binding/privilege-escalation edges; include an
  IAM_POLICY export (or assets that carry IAM policy) in the file.

3. Import the resulting `opengraph_<folder_name>.json` into BloodHound CE.

## Use Case 5: Cloud Logging Sink and Entry Recon

Use this to map a project's logging export surface (where logs are shipped and
which service account writes them) and, when needed, pull recent log entries.

1. List sinks, buckets, log names, and metrics (lightweight, default behavior).
   Sinks expose their export destination and writer service account:

```bash
modules run enum_logging
```

2. Download recent log ENTRIES. Entries are capped PER log via `--download-limit`
   (default 1000) so projects with many logs stay bounded:

```bash
modules run enum_logging --download
modules run enum_logging --download --download-limit 250
modules run enum_logging --download --logs "cloudaudit.googleapis.com/activity" --output ./logs_out
```
