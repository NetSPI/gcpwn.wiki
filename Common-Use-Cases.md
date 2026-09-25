# Common Use Cases

This page focuses on the two core workflows most operators use, plus OpenGraph workflows and a couple of targeted recon use cases at the end.

## Table of Contents

- [Use Case 1: Enumerate Everything Path](#user-content-use-case-1-enumerate-everything-path)
- [Use Case 2: Non-Interactive (No REPL) Run](#user-content-use-case-2-non-interactive-no-repl-run)
- [Use Case 3: Brute Force Permissions Path](#user-content-use-case-3-brute-force-permissions-path)
- [Use Case 4: OpenGraph Pathing at the End](#user-content-use-case-4-opengraph-pathing-at-the-end)
- [Use Case 5: OpenGraph from a Cloud Asset Inventory Export File](#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file)
- [Common BloodHound Cypher Queries](#user-content-common-bloodhound-cypher-queries)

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

3. Run broad enumeration with IAM checks. Choose one of the following:

```bash
# Baseline: enumerate all services with IAM checks (no downloads)
modules run enum_gcp --iam

# Faster: probe enabled APIs first; skip services whose API is not enabled
modules run enum_gcp --iam --filter-enabled-services

# Faster: run N services in parallel across projects (default is 1 = sequential)
modules run enum_gcp --iam --parallel-services 4

# Both speed flags together
modules run enum_gcp --iam --filter-enabled-services --parallel-services 4

# Download everything supported (bucket contents, function source, secret values, etc.)
modules run enum_gcp --iam --download

# Download lightweight metadata only (configs, IAM policies, small descriptors)
modules run enum_gcp --iam --download metadata

# Download a specific resource type only (e.g. Cloud Storage blobs or Cloud Run revision env)
modules run enum_gcp --iam --download buckets
modules run enum_gcp --iam --download cloudrun_revision_env

# Download everything EXCEPT a specific type (e.g. skip large bucket blobs)
modules run enum_gcp --iam --download --dont-download buckets

# Download everything EXCEPT multiple types
modules run enum_gcp --iam --download --dont-download buckets,secrets

# Download everything but cap time per unit to avoid getting stuck on large buckets/services
modules run enum_gcp --iam --download --download-timeout 120

# Google Drive content is opt-in and separate from --download above.
# --download-google-drive runs enum_drive --all-users --download in the Workspace phase.
# Requires enum_all (not enum_gcp) and Workspace admin creds or domain-wide delegation.
modules run enum_all --iam --download --download-google-drive
```

See [Downloads to Disk](Downloads-to-Disk) for the full token list.

4. Review what was collected:

```bash
creds info --csv
data export csv
data export json
data export excel   # requires optional dependency: pip install xlsxwriter
```

> **Excel export:** `data export excel` requires the `xlsxwriter` package, which is not installed by default. Run `pip install xlsxwriter` (or `pip install gcpwn[excel]`) if the command errors out. CSV and JSON exports work without it.

5. If IAM bindings were collected, process them for role/permission summary:

```bash
modules run enum_gcp_policy_bindings --ensure-tree
modules run process_gcp_iam_bindings --txt
```

## Use Case 2: Non-Interactive (No REPL) Run

Use this when you want to script or automate GCPwn module runs — for example, from a shell script, CI job, or chained pipeline — without dropping into the interactive REPL each time.

> **Two-phase model:** Workspace and credential setup must be done interactively once (Phase 1). After that, any number of module runs can be scripted non-interactively (Phase 2). GCPwn has no CLI flags to create workspaces or add credentials outside the REPL.

### Phase 1 — One-time interactive setup

Start GCPwn interactively to create the workspace and load credentials:

```bash
gcpwn
```

Inside the REPL:

```bash
# Create a workspace and load credentials
# (gcpwn prompts for workspace name on first launch)

# Add a service account key credential
creds add CRED_NAME --type service --service-account-file /path/to/key.json

# Or add an ADC credential (uses Application Default Credentials)
creds add CRED_NAME --type adc

# Set the working project
projects add PROJECT_ID
projects set PROJECT_ID

# Confirm setup is correct
creds info
projects list

# Exit the REPL — workspace and credentials are now persisted to disk
exit
```

The workspace name and credential name are stored in GCPwn's SQLite database. They survive restarts.

### Phase 2 — Scripted non-interactive runs

With the workspace and credential already set up, pass `--module`, `--workspace`, and `--cred` on the command line to run any module without entering the REPL:

```bash
# Run enum_all against a specific project
gcpwn --module enum_all --workspace WORKSPACE_NAME --cred CRED_NAME --project-id PROJECT_ID --iam

# Faster run with speed flags
gcpwn --module enum_all --workspace WORKSPACE_NAME --cred CRED_NAME \
  --project-id PROJECT_ID --iam --filter-enabled-services --parallel-services 4

# Run against all known projects in the workspace
gcpwn --module enum_all --workspace WORKSPACE_NAME --cred CRED_NAME --all-projects --iam

# Collect IAM policy bindings
gcpwn --module enum_gcp_policy_bindings --workspace WORKSPACE_NAME --cred CRED_NAME \
  --project-id PROJECT_ID --ensure-tree

# Generate the IAM report
gcpwn --module process_gcp_iam_bindings --workspace WORKSPACE_NAME --cred CRED_NAME \
  --txt --csv --output ./gcpwn_output/reports

# Build OpenGraph for BloodHound
gcpwn --module process_og_gcpwn_data --workspace WORKSPACE_NAME --cred CRED_NAME \
  --expand-inherited --reset --out ./gcpwn_output/opengraph
```

### Full end-to-end shell script example

```bash
#!/usr/bin/env bash
# Phase 2 only — assumes WORKSPACE_NAME and CRED_NAME already exist from Phase 1

set -e

gcpwn --module enum_all --workspace WORKSPACE_NAME --cred CRED_NAME \
  --all-projects --iam --filter-enabled-services --parallel-services 4

gcpwn --module enum_gcp_policy_bindings --workspace WORKSPACE_NAME --cred CRED_NAME \
  --all-projects --ensure-tree

gcpwn --module process_gcp_iam_bindings --workspace WORKSPACE_NAME --cred CRED_NAME \
  --csv --txt --output ./gcpwn_output/reports

gcpwn --module process_og_gcpwn_data --workspace WORKSPACE_NAME --cred CRED_NAME \
  --expand-inherited --reset --out ./gcpwn_output/opengraph

echo "Done. Import ./gcpwn_output/opengraph/*.json into BloodHound CE."
```

See [Authentication Reference — Non-Interactive Runs](Authentication-Reference#non-interactive-runs---module) for the full flag reference.

## Use Case 3: Brute Force Permissions Path

Use this when module-level checks are not enough and you want to test a much larger permission set directly.

> **Tip — what this is doing:** `testIamPermissions` is a GCP API that answers *"which of these permissions does my current credential have on this resource?"* — you hand it a list and it returns the subset you actually hold, **without** needing read access to the IAM policy (`getIamPolicy`). A normal `--iam` run only tests each module's small, relevant permission set. `--all-permissions` instead tests the **entire** permission catalog, which represents a lot of permissions for projects/folders/orgs, sent in **batches of 100** (the API's per-call cap) and rate-limited — which is why it is exhaustive but slow.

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

## Use Case 4: OpenGraph Pathing at the End

After Use Cases 1, 2, or 3, generate OpenGraph output for BloodHound CE path analysis.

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

## Use Case 5: OpenGraph from a Cloud Asset Inventory Export File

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

## Common BloodHound Cypher Queries

After importing the GCPwn OpenGraph output into BloodHound CE, use these Cypher queries in the **Raw Query** tab to find attack paths.

### Find All Paths to a Target Service Account (up to 6 hops)

Returns every path in the graph that ends at a specific target SA, up to 6 relationship hops away. Replace `TARGET_SA_EMAIL` with the SA you want to reach (e.g. `admin-sa@my-project.iam.gserviceaccount.com`).

```cypher
MATCH p=shortestPath((n)-[*1..6]->(m:GCPServiceAccount {email: "TARGET_SA_EMAIL"}))
WHERE n <> m
RETURN p
```

To see **all** paths instead of just shortest paths (can be slow on large graphs):

```cypher
MATCH p=(n)-[*1..6]->(m:GCPServiceAccount {email: "TARGET_SA_EMAIL"})
WHERE n <> m
RETURN p
```

### Find All Paths Originating From a Starting Node

Returns every path reachable from a known starting identity, up to 6 hops. The `node_id` format matches how GCPwn sets node identities — examples: `user:attacker@example.com`, `serviceAccount:sa@project.iam.gserviceaccount.com`.

```cypher
MATCH p=(n {node_id: "user:attacker@example.com"})-[*1..6]->(m)
RETURN p
```

To start from a service account:

```cypher
MATCH p=(n {node_id: "serviceAccount:my-sa@my-project.iam.gserviceaccount.com"})-[*1..6]->(m)
RETURN p
```

### Find All Service Accounts Reachable From Any Starting Node

Returns all `GCPServiceAccount` nodes reachable within 6 hops from any node in the graph — useful for surveying the full escalation surface.

```cypher
MATCH p=(n)-[*1..6]->(m:GCPServiceAccount)
WHERE n <> m
RETURN p
```

### Find Direct `actAs` Relationships

Lists every edge of type `CAN_ACT_AS` (caller → target SA), which represents direct `iam.serviceAccounts.actAs` grants.

```cypher
MATCH p=(n)-[:CAN_ACT_AS]->(m:GCPServiceAccount)
RETURN p
```

### Tips

- The Raw Query tab is in the BloodHound CE sidebar under **Analysis → Raw Query**.
- Use `LIMIT 50` at the end of any query to avoid browser slowdowns on large graphs.
- Node types in GCPwn graphs include `GCPServiceAccount`, `GCPProject`, `GCPBucket`, `GCPUser`, `GCPGroup`, and others — see [OpenGraph Node/Edge Tables](OpenGraph-Node-Edge-Tables) for the full schema.
