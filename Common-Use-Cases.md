# Common Use Cases

Copy-paste recipes for the things people do most: enumerate a project, run without the interactive shell, brute-force permissions, and turn the results into attack paths. Pick the use case that matches your goal and run the commands top to bottom.

## Table of Contents

- [Found a Service Account Key? Start Here](#user-content-found-a-service-account-key-start-here)
- [Use Case 1: Enumerate Everything Path](#user-content-use-case-1-enumerate-everything-path)
- [Use Case 2: Non-Interactive (No REPL) Run](#user-content-use-case-2-non-interactive-no-repl-run)
- [Use Case 3: Brute Force Permissions Path](#user-content-use-case-3-brute-force-permissions-path)
- [Use Case 4: OpenGraph Pathing at the End](#user-content-use-case-4-opengraph-pathing-at-the-end)
- [Use Case 5: OpenGraph from a Cloud Asset Inventory Export File](#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file)
- [Common BloodHound Cypher Queries](#user-content-common-bloodhound-cypher-queries)

## Found a Service Account Key? Start Here

You obtained a service-account key (`.json`) and want to know what it can do. First load it and get oriented:

```bash
# Load the key (gcpwn prompts for a workspace name on first launch)
creds add CRED_NAME --type service --service-file /path/to/key.json

# See who it is — email, project, scopes
creds info

# Point it at a project to probe (the key's own project, or any you can reach)
projects add PROJECT_ID
projects set PROJECT_ID
```

That is the whole loop: **load → enumerate → review → map paths.** Next:

- **Enumerate it:** `modules run enum_gcp --iam` — see [Use Case 1](#user-content-use-case-1-enumerate-everything-path).
- **Review what it holds:** `creds info --csv`.
- **Test every permission (slow, exhaustive):** [Use Case 3](#user-content-use-case-3-brute-force-permissions-path).
- **Map escalation paths:** build the graph and query it — [Use Case 4](#user-content-use-case-4-opengraph-pathing-at-the-end).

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

# Faster: probe enabled APIs first + run 4 services in parallel
modules run enum_gcp --iam --filter-enabled-services --parallel-services 4

# Limit to specific services, or run everything except a few (exclusion wins on overlap)
modules run enum_gcp --iam --modules storage,iam gke
modules run enum_gcp --iam --dont-modules storage,gke

# Collect artifacts to disk (bucket contents, function source, secret values, etc.)
modules run enum_gcp --iam --download
```

You can narrow what `--download` collects (a "token" is just a category name like `buckets` or `metadata`):

```bash
# Only grab certain categories (comma-separated)
modules run enum_gcp --iam --download buckets,secrets

# Grab everything EXCEPT a few categories
modules run enum_gcp --iam --download --dont-download secrets

# Cap the time spent on each download so one giant bucket can't stall the run (seconds)
modules run enum_gcp --iam --download --download-timeout 60

# Cap how many blobs are enumerated per bucket (default 40,000; 0 = no limit)
modules run enum_gcp --iam --download --max-blobs 10000
modules run enum_gcp --iam --download --max-blobs 0        # enumerate all blobs regardless of count
```

> **Blob enumeration cap:** `--max-blobs` limits how many objects gcpwn lists per Cloud Storage bucket (default **40,000**). When a bucket hits the cap, a warning is printed and enumeration moves to the next bucket. Use `--max-blobs 0` to remove the cap entirely. Also accepted by `enum_cloudstorage` and `enum_gcp` directly.

Full category list: [Downloads to Disk → Download Token Categories](Downloads-to-Disk#user-content-download-token-categories).

Google Drive content is a separate opt-in (GCP download tokens never pull it):

```bash
# Needs enum_all + Workspace admin creds or domain-wide delegation
modules run enum_all --download-google-drive
```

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

Use this to script or automate GCPwn runs — from a shell script, CI job, or pipeline — without dropping into the interactive shell (the `gcpwn>` REPL) each time.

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

# Pentesting or limited enum? Add --ignore-prereqs to skip SA pre-condition checks
# and surface all potential paths even when supporting permission data wasn't collected
# gcpwn --module process_og_gcpwn_data --workspace WORKSPACE_NAME --cred CRED_NAME \
#   --expand-inherited --reset --ignore-prereqs --out ./gcpwn_output/opengraph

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

Use this when a normal `--iam` run isn't enough and you want to test the full permission catalog — every permission GCP defines, not just the ones each module cares about.

```bash
# The headline command: brute-force ~12,000 permissions at the project level
modules run enum_resources --iam --all-permissions --projects
```

This is exhaustive but slow (20-30 min per project). Steps below show the full flow and how to scope it.

<details>
<summary>Why it's slow (and what <code>--all-permissions</code> actually does)</summary>

`--all-permissions` calls GCP's `testIamPermissions` API — you hand it a list of permissions and it returns the subset your credential actually holds, **without** needing read access to the IAM policy. A normal `--iam` run only tests each module's small, relevant set. `--all-permissions` tests the **entire** catalog, sent in **batches of 100** (the API's per-call cap) and rate-limited — hence exhaustive but slow.
</details>

1. Run baseline discovery first:

```bash
modules run enum_gcp --iam
```

2. Run deep Resource Manager permission checks (~12000 permissions). Depending on how many projects it has to cycle through, each project can take 20-30 minutes:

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

> Scoping to `--projects` keeps the brute-force from also walking the folder/org levels (expand the box above for why it is slow).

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

After Use Cases 1, 2, or 3, turn your collected data into an attack-path graph. "OpenGraph" is the JSON format that BloodHound CE (a free graph tool for mapping attack paths) imports.

1. Ensure IAM bindings are present (Note this already would have been called as part of `enum_gcp`):

```bash
modules run enum_gcp_policy_bindings --ensure-tree
```

2. Build OpenGraph JSON (`-o/--out` is an output DIRECTORY; files land in it as `opengraph_<folder_name>.json`):

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

By default this builds a high-signal privilege-escalation graph: it keeps the edges that matter for escalation (impersonating a service account, modifying IAM, running code as a service account), collapses the broad owner/editor grants, and adds "who can read secret values." Want more than the defaults? Opt in with flags:

```bash
# Include everything, including the broad/noisy edges hidden by default
modules run process_og_gcpwn_data --expand-inherited --include-all --out Bloodhound_Output
```

**Pentesting or limited enumeration?** Some edges have pre-conditions beyond the basic IAM check — for example, Cloud Functions edges only fire when the target SA is confirmed build-compatible, and Cloud Deploy edges check whether the target SA holds minimum execution permissions. If you ran with limited access or skipped certain modules, those flags may not be populated and paths will be silently dropped. Add `--ignore-prereqs` to emit those edges regardless:

```bash
# Pentest run — skip SA pre-condition checks so no edge is dropped due to missing enum data
modules run process_og_gcpwn_data --expand-inherited --reset --ignore-prereqs --out Bloodhound_Output
```

For example, enabling `--ignore-prereqs` means the tool will NOT check whether the target SA has been confirmed as Cloud Functions build-compatible (`is_cf_build_capable`), or whether it holds the minimum Cloud Deploy execution permission (`storage.objects.get`). Edges that would normally be suppressed due to unmet pre-conditions will appear in the graph — useful when you want to surface all *potential* paths even if some may not be exploitable without the supporting permissions in place.

What each flag changes: [OpenGraph Overview → What's in the Graph](OpenGraph-Overview-and-Usage#user-content-tldr-whats-in-the-graph-and-which-flag-to-flip). Full default set: [Default Priv-Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode#user-content-default-behavior).

Optional (first-time BloodHound node styling): push custom node attributes to your BloodHound instance. You can get the `BLOODHOUND_BEARER_TOKEN` from a logged-in BloodHound session — grab the bearer token from the `Authorization` header of any BloodHound HTTP request, visible in your browser's network tab.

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
pathfinding directly over the exported OpenGraph JSON (`--graph-json` accepts a single JSON file OR a
split-JSON directory; read-only, no credentials needed).

```bash
# Who can reach roles/owner ON THE ORG ITSELF (not owner inherited into child projects):
modules run process_og_attack_paths --graph-json <graph.json | split_json_dir/> \
  --to-role roles/owner --at-scope organizations/ORG_NUMBER --exact-scope --all-paths

# Who can reach a specific service account (exclude Google service agents as noisy sources):
modules run process_og_attack_paths --graph-json <graph.json> \
  --to-sa CRED_NAME@PROJECT_ID.iam.gserviceaccount.com --exclude-service-agents --all-paths
```

For scoped queries, combo paths, progress output, and sample results, see
[OpenGraph Overview → Text-Based Path Analysis](OpenGraph-Overview-and-Usage#user-content-text-based-path-analysis-no-bloodhound-ui).
The [Process Module Reference](Process-Module-Reference#user-content-process_og_attack_paths) has the full flag set.

## Use Case 5: OpenGraph from a Cloud Asset Inventory Export File

Use this to build a BloodHound graph from a Cloud Asset Inventory export (CAI = a GCP-generated dump of your resources and IAM policies) WITHOUT running GCPwn enumeration first. No prior enumeration and no stored data needed — `--cai-file` reads the export directly.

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
