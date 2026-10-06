# Process Module Reference

If you are new to GCPwn, read [Getting Started](Getting-Started) first.

This page covers the four `process_*` modules — post-enumeration processing that transforms collected data into reports, BloodHound OpenGraph output, and text-based attack-path analysis. Run these after enumeration, not during it.

For the full per-module flag reference for enumeration modules, see [Enumeration Module Reference](Enumeration-Module-Reference).

## Table of Contents

- [process_gcp_iam_bindings](#user-content-process_gcp_iam_bindings)
- [process_og_gcpwn_data](#user-content-process_og_gcpwn_data)
- [process_og_node_color_images](#user-content-process_og_node_color_images)
- [process_og_attack_paths](#user-content-process_og_attack_paths)

---

<a id="process_gcp_iam_bindings"></a>
### `process_gcp_iam_bindings`

- **Category:** `Processing`
- **Service Group:** `Everything`
- **What It Does:**
  - Processes enumerated IAM role/binding data for risky permission patterns.
  - Supports both convenience and custom roles alongside predefined GCP roles.
  - Exports findings to CSV or TXT formats.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--force-refresh-bindings` | Re-enumerate IAM bindings before processing. | `store_true`; useful after new enumeration data |
| `--csv` | Write CSV output report. | `store_true` |
| `--txt` | Write TXT output report. | `store_true` |
| `--output` | Output directory for report files. | optional path |
| `--silent` | Suppress stdout summary output. | `store_true` |
| `-v`, `--debug` | Enable verbose processing logs. | `store_true` |

**Example Module Commands**

```bash
# TLDR: Process existing IAM bindings with default console output
modules run process_gcp_iam_bindings

# TLDR: Force refresh IAM bindings first, then export CSV report
modules run process_gcp_iam_bindings --force-refresh-bindings --csv --output ./gcpwn_output/reports

# TLDR: Produce TXT output quietly for file-only workflows
modules run process_gcp_iam_bindings --txt --silent --output ./gcpwn_output/reports
```

---

<a id="process_og_gcpwn_data"></a>
### `process_og_gcpwn_data`

- **Category:** `Processing`
- **Service Group:** `OpenGraph`
- **What It Does:**
  - Builds OpenGraph-oriented IAM/resource context from collected workspace data.
  - Exports BloodHound-compatible GCP OpenGraph JSON.
  - Can build the graph **directly from a Cloud Asset Inventory export file** (`--cai-file`) with no prior enumeration and no SQLite tables.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `-o`, `--out` | Output **directory** for OpenGraph JSON exports (files written as `opengraph_<folder_name>.json`). | optional dir path |
| `--reset` | Delete existing OpenGraph rows for this workspace before rebuilding. | `store_true` |
| `--use-existing-opengraph-db` | Skip the rebuild and re-export the existing `opengraph_nodes`/`opengraph_edges`. | `store_true`; cannot combine with `--cai-file` |
| `--cai-file` | Build the graph directly from a Cloud Asset Inventory export FILE (NDJSON from `gcloud asset export`, or a JSON array of assets) INSTEAD of the SQLite tables. No prior enumeration needed; the generated graph is exported but **NOT persisted** to the workspace. | path to export file |
| `--split-json-output` | Additionally write sectioned/chunked JSON files for easier BloodHound uploads. | `store_true` |
| `--include-all` | Include generic IAM binding edges, not only collapsed dangerous built-in edges. Default mode collapses dangerous `CAN_*` into `ROLE_OWNER`/`ROLE_EDITOR`. | `store_true` |
| `--expand-inherited` | Fan ancestor (org/folder) bindings DOWN to every descendant scope; each descendant binding node gets a `@<scope>#src:<source>` provenance suffix and its own dangerous edges. Without it, an ancestor binding stays attached to the ancestor only. | `store_true` |
| `--cond-eval` | Conditional-evaluation pass-through mode. Conditioned bindings already get a `#cond:<hash>` node suffix and `conditional`/`condition_expr_raw`/`condition_hash` properties; this flag does **not** evaluate the CEL or narrow resources yet (output is identical on or off). | `store_true`; no-op filtering |
| `--groups` | Run only the users/groups mapping step. | `store_true`; step selector |
| `--iam-bindings` | Run only the IAM bindings graph step. | `store_true`; step selector |
| `--inferred-permissions` | Run only the inferred credential-permissions graph step. | `store_true`; step selector |
| `--resource-expansion` | Run only the resource expansion graph step. | `store_true`; step selector |
| `-v`, `--debug` | Enable verbose graph-build logging. | `store_true` |

**Example Module Commands**

```bash
# TLDR: Full OpenGraph build and export to a directory
modules run process_og_gcpwn_data --reset --out ./gcpwn_output/opengraph

# TLDR: Expand inherited IAM edges and include broader IAM edge set
modules run process_og_gcpwn_data --expand-inherited --include-all --out ./gcpwn_output/opengraph

# TLDR: Run only targeted graph stages
modules run process_og_gcpwn_data --iam-bindings --resource-expansion --out ./gcpwn_output/opengraph

# TLDR: Build the graph straight from a Cloud Asset Inventory export file (no enumeration / no DB)
modules run process_og_gcpwn_data --cai-file ./cai_export.ndjson --out ./gcpwn_output/opengraph
```

---

<a id="process_og_node_color_images"></a>
### `process_og_node_color_images`

- **Category:** `Processing`
- **Service Group:** `OpenGraph`
- **What It Does:**
  - Pushes OpenGraph/BloodHound custom node-type metadata to a BloodHound custom-node endpoint.
  - Useful as a standalone styling step after graph generation.

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--push-custom-node-attributes-url` | BloodHound custom-node endpoint URL for node-attribute push. | default `http://127.0.0.1:8080/api/v2/custom-nodes` |
| `--push-custom-node-attributes-token` | Bearer token used for custom-node push. | optional string token |
| `--custom-node-auth-mode` | Auth mode for style sync (`bearer` or `signature`). | default `bearer` |
| `--push-custom-node-attributes-token-id` | API token ID for signature auth mode. | optional string token ID |
| `--push-custom-node-attributes-token-key` | API token key/secret for signature auth mode. | optional string token key |
| `--prompt-custom-node-token` | Prompt for bearer token if none is supplied. | `store_true`; interactive |
| `--prompt-custom-node-signature-creds` | Prompt for API token ID/key if none is supplied (signature mode). | `store_true`; interactive |

**Example Module Commands**

```bash
# TLDR: Push custom node metadata directly
modules run process_og_node_color_images \
  --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes \
  --push-custom-node-attributes-token <BLOODHOUND_BEARER_TOKEN>

# TLDR: Signature auth direct flags
modules run process_og_node_color_images \
  --custom-node-auth-mode signature \
  --push-custom-node-attributes-token-id <TOKEN_ID> \
  --push-custom-node-attributes-token-key <TOKEN_KEY>
```

Interactive walkthrough example output:

```text
(None:None)> modules run process_og_node_color_images
[*] No arguments supplied. Launching BloodHound custom-node sync setup.
[*] BloodHound custom-node URL (press Enter to use default: http://127.0.0.1:8080/api/v2/custom-nodes):
> Custom-node sync: choose auth mode
>> [1] Bearer JWT
>> [2] API key signature
> [3] Exit
> Choose an option: 2
> Choose a saved BloodHound API token or enter a new one:
>> [1] Saved Token ID: <TOKEN_ID> (http://127.0.0.1:8080/api/v2/custom-nodes)
>> [2] Enter a new API token ID/key
> [3] Exit
> Choose an option: 1
[*] custom-nodes sync complete: unchanged=46, updated=0, created=0
```

---

<a id="process_og_attack_paths"></a>
### `process_og_attack_paths`

- **Category:** `Processing`
- **Service Group:** `OpenGraph`
- **Requires credentials:** No — it reads an exported JSON file, so it runs offline against a graph collected earlier (or handed to you by someone else).
- **What It Does:**
  - Answers BloodHound pathfinding questions as **text**, PMapper-style, for when the BloodHound UI is too slow or the graph JSON is too large to load.
  - Consumes the JSON that [`process_og_gcpwn_data`](#user-content-process_og_gcpwn_data) already emits. It never rebuilds or mutates the graph, so the BloodHound output contract is untouched.
  - Reports **who can reach** a privileged role, a service account, or a resource — ordered **shortest path first**.
  - Prints the graph's generation settings up front (inheritance expanded? conditional bindings? cross-project actAs?) inferred from the graph's own contents.

**Generate the graph first**

Always build with `--reset` so you are analysing only fresh data, not a graph merged into stale rows:

```bash
modules run process_og_gcpwn_data --reset --expand-inherited -o ./OUTPUT_DIR
```

**Supported Flags**

| Flag(s) | Description | Details |
| --- | --- | --- |
| `--graph-json` | Exported OpenGraph JSON file, **or** a directory of `--split-json-output` parts. | required; a directory merges every part and skips the split manifest |
| `--to-role` | Target a role, e.g. `roles/owner`. | repeatable / comma-separated; matches full name or short name |
| `--to-sa` | Target service accounts matching a substring. | repeatable |
| `--to-kind` | Target every node of a kind, e.g. `GCPBucket`, `GCPSecret`. | repeatable |
| `--to-node` | Target an exact node id. | repeatable |
| `--at-scope` | Restrict targets to a scope subtree, e.g. `projects/PROJECT_ID`, `folders/FOLDER_ID`, `organizations/ORG_ID`. | optional |
| `--from` | Only start paths at principals matching a substring. | repeatable; default is every principal |
| `--all-paths` | Enumerate **every** path, not just the shortest per principal. | `store_true`; slower, budgeted |
| `--max-depth` | Max hops to follow. | default `12` (shortest mode) / `8` (`--all-paths`) |
| `--max-paths` | Cap on paths shown; also the detail cap in the default mode. | default `250` |
| `--max-expansions` | Search budget for `--all-paths`. | default `400000` |
| `--include-containment` | Also follow `ExistsInProject` (project → contained resource). | `store_true`; greatly increases path counts |
| `--exclude-service-agents` | Skip Google-managed service agents as path sources. | `store_true`; cuts a lot of expected-by-design noise |
| `--summary` | Print only the per-target rollup, no individual paths. | `store_true`; the right first call on a big org |
| `--compact` | One line per path instead of an indented hop list. | `store_true` |
| `--json` | Emit machine-readable JSON instead of text. | `store_true`; includes both collapsed hops and `raw_nodes` |
| `--list-targets` | List the nodes the target selector matched, then exit. | `store_true` |
| `--stats` | Print graph configuration and edge-kind histogram, then exit. | `store_true` |
| `--output` | Write the report to a file instead of stdout. | optional path |
| `-v`, `--debug` | Verbose output. | `store_true` |

**Example Module Commands**

```bash
# TLDR: Default question -- who can reach roles/owner or roles/editor anywhere
modules run process_og_attack_paths --graph-json ./OUTPUT_DIR/opengraph_OUTPUT_DIR.json

# TLDR: Start here on a large org -- per-target rollup only, no individual paths
modules run process_og_attack_paths --graph-json ./OUTPUT_DIR/opengraph_OUTPUT_DIR.json --summary

# TLDR: Who can take over this specific service account
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-sa SA_EMAIL

# TLDR: Owner paths scoped to one project, ignoring Google service-agent noise
modules run process_og_attack_paths --graph-json ./GRAPH.json \
  --to-role roles/owner --at-scope projects/PROJECT_ID --exclude-service-agents

# TLDR: Every path (not just shortest) from one principal, one line each
modules run process_og_attack_paths --graph-json ./GRAPH.json \
  --from PRINCIPAL_SUBSTRING --all-paths --compact

# TLDR: Who can reach secrets, following project containment
modules run process_og_attack_paths --graph-json ./GRAPH.json \
  --to-kind GCPSecret --include-containment

# TLDR: Machine-readable output for your own tooling
modules run process_og_attack_paths --graph-json ./GRAPH.json --json --output ./paths.json

# TLDR: Explore the graph before querying it
modules run process_og_attack_paths --graph-json ./GRAPH.json --stats
modules run process_og_attack_paths --graph-json ./GRAPH.json --to-role roles/owner --list-targets

# TLDR: A split-JSON export -- point at the directory, not a file
modules run process_og_attack_paths --graph-json ./OUTPUT_DIR/split_json/
```

**How to read the output**

The report opens with the graph's configuration, then a target rollup, then the paths:

```text
GRAPH CONFIGURATION
  Nodes / Edges                : 489 / 2251
  Inheritance Expanded         : True
  Conditional Bindings Present : False
  Deny Policies Present        : False
  Cross-Project ActAs Observed : False
  Containment Traversal        : False  (ExistsInProject not followed)
  Principals                   : 88  (42 Google service agent(s))

------------------------------------------------------------------------------
 TARGET SUMMARY
------------------------------------------------------------------------------
 Shortest  Principals   Paths  Target
        1          27      27  roles/owner on folders/FOLDER_ID (FOLDER_NAME)
        1          11      11  roles/editor on projects/PROJECT_NUMBER (PROJECT_NAME)

------------------------------------------------------------------------------
 TARGET  roles/owner on projects/PROJECT_NUMBER (PROJECT_NAME)
------------------------------------------------------------------------------
 6 principal(s) can reach this via 6 path(s); shortest = 1 hop(s)

 [1 hop ] user:USER_EMAIL
        └─[HAS_IAM_BINDING]─> ACQUIRES roles/owner on projects/PROJECT_NUMBER   [inherited from organizations/ORG_ID]

 [2 hops] serviceAccount:ATTACKER_SA@OTHER_PROJECT
        └─[CREATE_CLOUDBUILD_AS_SA]─> serviceAccount:VICTIM_SA@PROJECT_ID  (via combo:CREATE_CLOUDBUILD_AS_SA on projects/PROJECT_NUMBER)
        └─[HAS_IAM_BINDING]─> ACQUIRES roles/owner on projects/PROJECT_NUMBER   [inherited from organizations/ORG_ID]
```

Reading the 2-hop path above: `ATTACKER_SA` cannot touch the project directly, but it can deploy a Cloud Build job that runs **as** `VICTIM_SA`, and `VICTIM_SA` holds `roles/owner` — inherited from the org, so the binding to fix lives at `organizations/ORG_ID`, not on the project.

**Hop counting.** A hop is an identity transition. IAM binding nodes and synthetic `CAP:` capability nodes are graph plumbing that preserve authorization fidelity, so they are folded into the hop they enable and shown as the `(via ROLE on SCOPE)` annotation rather than counted as steps of their own.

**Performance.** The default mode runs one reverse breadth-first search from the whole target set, so it stays fast on graphs that stall the BloodHound UI. On a synthetic 1,000,000-node / 1,600,000-edge graph (843 MB of JSON), analysis completed in about 6 seconds; the dominant cost at that size is parsing the JSON itself. `--all-paths` is bounded by `--max-paths` and `--max-expansions` and reports when a budget truncated the results.

**Notes**

- `--to-kind GCPBucket` may legitimately return nothing: buckets are often only reachable through project containment. Add `--include-containment` to follow `ExistsInProject`.
- Google service agents are real principals and real paths, but they are usually expected by design. `--exclude-service-agents` removes them as path *sources* so the human-owned identities stand out.
- `Cross-Project ActAs Observed` only counts project ids that actually exist in the graph, so a project *number* (the same project spelled differently) or a Google-owned service-agent tenant such as `gcp-sa-aiplatform` is never reported as a separate project.
