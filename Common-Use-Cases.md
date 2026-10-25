# Common Use Cases

This page focuses on the two core workflows most operators use, plus OpenGraph workflows and a couple of targeted recon use cases at the end.

## Table of Contents

- [Found a Service Account Key? Start Here](#user-content-found-a-service-account-key-start-here)
- [Use Case 1: Enumerate Everything Path](#user-content-use-case-1-enumerate-everything-path)
- [Use Case 2: Non-Interactive (No REPL) Run](#user-content-use-case-2-non-interactive-no-repl-run)
- [Use Case 3: Brute Force Permissions Path](#user-content-use-case-3-brute-force-permissions-path)
- [Use Case 4: OpenGraph Pathing at the End](#user-content-use-case-4-opengraph-pathing-at-the-end)
- [Use Case 5: OpenGraph from a Cloud Asset Inventory Export File](#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file)
- [Common BloodHound Cypher Queries](#user-content-common-bloodhound-cypher-queries)

## Found a Service Account Key? Start Here

You obtained a service-account key (`.json`) and want to know what it can do. The quick path:

```bash
# 1. Load the key (gcpwn prompts for a workspace name on first launch)
creds add CRED_NAME --type service --service-file /path/to/key.json

# 2. See who it is (email, project, scopes)
creds info

# 3. Point it at a project to probe (the key's own project, or any you can reach)
projects add PROJECT_ID
projects set PROJECT_ID

# 4. Fast pass — enumerate resources + the per-module IAM permission checks
modules run enum_gcp --iam

# 5. Deep pass (optional, slow) — brute-force the FULL permission catalog at the project level
modules run enum_resources --iam --all-permissions --projects

# 6. Review exactly what the key holds
creds info --csv
```

Then map where those permissions can take you — build the graph and query it as text (no BloodHound UI needed):

```bash
modules run process_og_gcpwn_data --reset --expand-inherited -o ./graph
modules run process_og_attack_paths --graph-json ./graph/opengraph_graph.json --to-role roles/owner
```

For more depth: broad enumeration is [Use Case 1](#user-content-use-case-1-enumerate-everything-path), the full permission brute-force is [Use Case 3](#user-content-use-case-3-brute-force-permissions-path), and attack-path analysis is [Use Case 4](#user-content-use-case-4-opengraph-pathing-at-the-end).

## Use Case 1: Enumerate Everything Path

Use this when you want broad coverage quickly and need to see what your current credentials can access.

1. Identify and load credentials into GCPwn.
   - See [Authentication Reference](Authentication-Reference) for all auth modes.

2. Validate credentials and project context:

```bash
creds info
projects list
projects add PROJECT_ID
projects set PROJECT_ID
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

# Limit to specific services, or run everything except a few (exclusion wins on overlap)
modules run enum_gcp --iam --modules storage,iam gke
modules run enum_gcp --iam --dont-modules storage,gke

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
creds add CRED_NAME --type service --service-file /path/to/key.json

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

# Analyze attack paths as TEXT (no BloodHound UI needed) — e.g. who can reach roles/owner
gcpwn --module process_og_attack_paths \
  --graph-json ./gcpwn_output/opengraph/opengraph_opengraph.json --summary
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

# Optional: dump a text attack-path summary alongside the BloodHound JSON
gcpwn --module process_og_attack_paths \
  --graph-json ./gcpwn_output/opengraph/opengraph_opengraph.json --summary \
  > ./gcpwn_output/attack_paths_summary.txt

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

By default `enum_resources` brute-forces every hierarchy level it can see (organizations, folders, **and** projects). Scope it to a single level with the component flags — pass one (or more) and only those run:

```bash
# Brute-force the full permission catalog at the PROJECT level only (the most common case)
modules run enum_resources --iam --all-permissions --projects

# Folders only, or organizations only
modules run enum_resources --iam --all-permissions --folders
modules run enum_resources --iam --all-permissions --organizations

# Project level across every known project, via enum_all (passes --all-permissions through to Resource Manager)
modules run enum_all --iam --all-permissions
```

> `--all-permissions` checks the **entire** ~12,000-permission catalog in batches of 100 (the `testIamPermissions` per-call cap), so a project-level run can take 20–30 minutes per project. Scoping to `--projects` keeps it from also walking the folder/org levels.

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

#### What's in the default graph (TLDR)

By default a bare `process_og_gcpwn_data` builds a high-signal PRIVILEGE-ESCALATION graph:
all `priv_escalation` rule edges (SA impersonation, IAM-modification on identity scopes, and the
compute/serverless/ML code-execution-as-SA combos), the collapsed `ROLE_OWNER`/`ROLE_EDITOR` edges,
plus the single data-read edge `CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges
(bucket/compute/KMS/Cloud Run) and the owner/editor fan-out to non-identity resources are trimmed by
default. Everything else is opt-in.

| Flag | What it adds / changes vs the default graph |
|---|---|
| *(no flag)* | priv_escalation edges + `ROLE_OWNER`/`ROLE_EDITOR` (fanning out only to service accounts + org/folder/project scopes) + `CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges hidden. |
| `--edge-categories priv_escalation,sensitive_resource_access` | Adds the other data-read edges: KMS decrypt/sign, BigQuery export + Storage-Read-API exfil, Cloud SQL connect + SSL cert, API-key strings, Workstation tokens, DeveloperConnect git tokens. |
| `--edge-categories all` | Everything above PLUS `storage_read_access` (`CAN_READ_STORAGE_OBJECT` — high edge volume). |
| `--include-resource-iam` | Reveals the hidden resource-only setIamPolicy edges (`CAN_MODIFY_BUCKET_IAM`, `_COMPUTE_INSTANCE_`, `_KMS_CRYPTOKEY_`, `_CLOUD_RUN_SERVICE/_JOB/_FUNCTION_IAM`) and the ROLE_OWNER/EDITOR fan-out to VMs/buckets/KMS/etc. |
| `--include-all` | Keeps generic (non-escalation) IAM binding edges and the `include_all_only` rules (currently just CAN_CREATE_SA_OIDC_TOKEN). Does NOT by itself reveal resource-only setIamPolicy edges. |
| `--expand-inherited` | Fans org/folder bindings DOWN to every descendant folder/project. |
| `--cond-eval` | Narrows conditioned grants using recognised resource.name/resource.type CEL predicates (conservative; never drops a half-understood condition). |
| `--deny-policies` | Applies IAM v2 Deny Policies as allow-minus-deny (needs deny policies collected by enum_gcp_policy_bindings). |
| `--low-memory` | Streams the multi-permission (combo) edge pass rule-by-rule for lower peak RAM on very large graphs. Byte-identical output. |
| `--exclude-service-agents` | Drops Google-managed service-agent nodes + their edges. |

Optional (first-time BloodHound node styling): push custom node attributes to your BloodHound instance. You can get the BLOODHOUND_BEARER_TOKEN by grabbing a bearer token from a logged in BloodHound session (can be found in browser network tab in any HTTP request within Bloodhound in Authorization Bearer header)

```bash
modules run process_og_node_color_images --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes --push-custom-node-attributes-token <BLOODHOUND_BEARER_TOKEN>
```


3. Import the `opengraph_<folder_name>.json` file(s) from the `Bloodhound_Output` directory into BloodHound CE and review:
   - Identity-to-resource relationships
   - Privilege-escalation chains
   - Inherited access paths


![alt text](_images/Opengraph_Example.png)

For CE setup, use the SpecterOps quickstart:
https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart

### Text attack paths without BloodHound

On graphs too large for the BloodHound CE UI, `process_og_attack_paths` does PMapper-style text
pathfinding directly over the exported OpenGraph JSON. `--graph-json` accepts a single JSON file OR a
split-JSON directory.

```bash
# Every way any principal can reach roles/owner ON THE ORG ITSELF (not owner inherited into child projects):
modules run process_og_attack_paths --graph-json <graph.json | split_json_dir/> \
  --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --all-paths

# Owner on a specific project AND everything under it (inherited targets included; drop --exact-scope):
modules run process_og_attack_paths --graph-json <graph.json> --to-role roles/owner --at-scope projects/PROJECT_ID

# Who can reach a specific service account (exclude Google service agents as noisy sources):
modules run process_og_attack_paths --graph-json <graph.json> \
  --to-sa CRED_NAME@PROJECT_ID.iam.gserviceaccount.com --exclude-service-agents --all-paths

# Confirm what a selector matched before searching, and inspect the graph:
modules run process_og_attack_paths --graph-json <graph.json> --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --list-targets
modules run process_og_attack_paths --graph-json <graph.json> --stats
```

On large graphs this prints stderr progress (`[*] Loading graph...`, `[*] Enumerating all paths...`,
`    searching: N/BUDGET expansions`) so a long run is visibly working, not stuck. `--json` keeps stdout
a single parseable document (progress stays on stderr).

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

# Download the resulting NDJSON export objects to your working directory, then
# concatenate them into one file (the loader parses NDJSON line-by-line, so both
# the resource records and the IAM-policy records can live in a single file).
cat assets.json iam.json > combined.json
```

2. Build the graph directly from the export file (NDJSON from `gcloud asset
   export`, or a JSON array of assets):

```bash
modules run process_og_gcpwn_data --cai-file ./combined.json --expand-inherited --out Bloodhound_Output
```

Notes:
- The generated graph is exported but NOT persisted to the workspace's OpenGraph tables.
- `--cai-file` cannot be combined with `--use-existing-opengraph-db`.
- IAM policy assets are required for binding/privilege-escalation edges; include an
  IAM_POLICY export (or assets that carry IAM policy) in the file.

3. Import the resulting `opengraph_<folder_name>.json` into BloodHound CE — or analyze it as text without the UI:

```bash
# Who can reach roles/owner / roles/editor, straight from the CAI-built graph
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json --summary
```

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

Returns every path reachable from a known starting identity, up to 6 hops. Match on `objectid` — the property BloodHound derives from each OpenGraph node's id. The id values match how GCPwn sets node identities — examples: `user:attacker@example.com`, `serviceAccount:sa@project.iam.gserviceaccount.com`.

```cypher
MATCH p=(n {objectid: "user:attacker@example.com"})-[*1..6]->(m)
RETURN p
```

To start from a service account:

```cypher
MATCH p=(n {objectid: "serviceAccount:my-sa@my-project.iam.gserviceaccount.com"})-[*1..6]->(m)
RETURN p
```

### Find All Service Accounts Reachable From Any Starting Node

Returns all `GCPServiceAccount` nodes reachable within 6 hops from any node in the graph — useful for surveying the full escalation surface.

```cypher
MATCH p=(n)-[*1..6]->(m:GCPServiceAccount)
WHERE n <> m
RETURN p
```

### Find `actAs`-Based SA Takeover Paths

GCPwn does not emit a single `actAs` edge. An `iam.serviceAccounts.actAs` grant only becomes an escalation when it is paired with a resource-creation/update capability, so it is modelled as a **combo binding**: `principal → HAS_COMBO_BINDING → GCPIamMultiBinding → … → GCPServiceAccount`. To list every principal that can reach a service account through a combo binding:

```cypher
MATCH p=(n)-[:HAS_COMBO_BINDING]->(:GCPIamMultiBinding)-[*1..2]->(m:GCPServiceAccount)
RETURN p
```

### Tips

- The Raw Query tab is in the BloodHound CE sidebar under **Analysis → Raw Query**.
- Use `LIMIT 50` at the end of any query to avoid browser slowdowns on large graphs.
- Node types in GCPwn graphs include `GCPServiceAccount`, `GCPProject`, `GCPBucket`, `GoogleUser`, `GoogleGroup`, and others — see [OpenGraph Node/Edge Tables](OpenGraph-Node-Edge-Tables) for the full schema.
