# Getting Started

## Requirements

### Core (required)

- Python `3.11+`
- `pip`

### Common optional tools

- `gcloud` CLI  
  Used for ADC-based authentication workflows (ex. `gcloud auth login`).

- `prettytable`  
  Enables table-formatted terminal output mode rather than just txt stdout.

- `xlsxwriter`  
  Enables Excel (`.xlsx`) export support (ex. `data export excel`).

## Install Options

Choose the install option that fits your workflow. GCPwn stores collected data in local SQLite databases, and the database path depends on how you installed the tool.

If you want a clean reset, remove the `databases/` directory (ex. `rm -r databases`) for your install location.

Downloaded artifacts and exports are written under `gcpwn_output/` in the runtime location (or the mounted output path in Docker).

### Option 1: Clone + venv (recommended for contributors)

```bash
git clone https://github.com/NetSPI/gcpwn.git
cd gcpwn
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Optional extras:

```bash
pip install prettytable==3.18.0
pip install xlsxwriter==3.2.9
```

Run:

```bash
python -m gcpwn
```

Database location for this option:

- `./databases/` (inside the cloned `gcpwn` folder)
- Example: `./databases/gcpwn.db`

### Option 2: PyPI install

```bash
pip3 install gcpwn
```

Optional extras:

```bash
pip3 install "gcpwn[table]"
pip3 install "gcpwn[excel]"
pip3 install "gcpwn[table,excel]"
```

Run:

```bash
gcpwn
```

If the shell cannot find `gcpwn`:

```bash
python -m gcpwn
```

Database location for this option:

- Under your home directory at `~/.gcpwn/databases/` (site-packages is read-only, so GCPwn writes its data there)
- Quick path check:

```bash
python -c "from gcpwn.core.db import DataController as D; print(D.database_path)"
```

### Option 3: Release Download

Download a release binary from GitHub Releases:

- https://github.com/NetSPI/gcpwn/releases

Use the binary asset that matches your OS and CPU architecture (for example, Linux/macOS/Windows and `amd64` vs `arm64`).

Example (Linux/macOS):

```bash
chmod +x ./gcpwn
./gcpwn
```

Database location for this option:

- `~/.gcpwn/databases/gcpwn.db` (same as the PyPI path — the binary cannot write next to itself)

### Option 4: Docker

```bash
docker build -t gcpwn .
docker run --rm -it gcpwn
```

Build with optional extras:

```bash
# prettytable extra
docker build --build-arg GCPWN_EXTRAS=table -t gcpwn .

# xlsxwriter extra
docker build --build-arg GCPWN_EXTRAS=excel -t gcpwn .

# both extras
docker build --build-arg GCPWN_EXTRAS=table,excel -t gcpwn .
```

With output/data persistence:

```bash
docker run --rm -it \
  -v "$(pwd)/databases:/opt/gcpwn/databases" \
  -v "$(pwd)/gcpwn_output:/opt/gcpwn/gcpwn_output" \
  gcpwn
```

Database location for this option:

- In-container default: `/opt/gcpwn/databases/`
- If you use the volume mount above, host path: `$(pwd)/databases/`

## First Interactive Session

Launch gcpwn (`python -m gcpwn` or `gcpwn`) and you land at its **interactive prompt**
(e.g. `(PROJECT:CRED)>`). The `modules run`, `creds`, and `data` commands below are
typed **there**, not in your OS shell. (`gcloud` commands are the exception — run those
in your shell before/while gcpwn runs.)

1. **Create or select a workspace at startup.** A *workspace* is a named container that
   stores the credentials you load and all data gcpwn collects — you name one the first
   time you launch (it is local to gcpwn and unrelated to Google Workspace).
2. **Add or select a credential** with `creds add` — for example
   `creds add CRED_NAME --type service --service-file /path/to/key.json`, or
   `creds add CRED_NAME --type adc`. Full flag list in
   [Authentication Reference](Authentication-Reference).
3. If using ADC, set your active project context when needed (in your OS shell):

```bash
gcloud config set project <PROJECT_ID>
```

4. Run baseline collection (at the gcpwn prompt):

```bash
# Minimal first pass
modules run enum_all

# Common day-one run: enumerate with IAM checks
modules run enum_all --iam

# Speed: probe enabled APIs first; skip services not enabled in this project
modules run enum_all --iam --filter-enabled-services

# Speed: run N services in parallel across projects (default is 1 = sequential)
modules run enum_all --iam --parallel-services 4

# Both speed flags together
modules run enum_all --iam --filter-enabled-services --parallel-services 4

# Download everything supported (bucket contents, secrets, function source, etc.)
modules run enum_all --iam --download

# Download lightweight metadata only (IAM policies, configs, small descriptors)
modules run enum_all --iam --download metadata

# Download a specific resource type only
modules run enum_all --iam --download buckets

# Download everything EXCEPT specific types (e.g. skip large bucket blobs)
modules run enum_all --iam --download --dont-download buckets
modules run enum_all --iam --download --dont-download buckets,secrets

# Download everything but cap time per unit (seconds) to avoid getting stuck
modules run enum_all --iam --download --download-timeout 120

# Deeper pass (large Resource Manager permission sets)
modules run enum_all --iam --all-permissions --download

# Run only a subset of services (comma/space separated tokens; omit to run all)
modules run enum_all --modules iam,storage gke

# Run everything EXCEPT a few services (inverse of --modules; exclusion wins on overlap)
modules run enum_all --iam --dont-modules storage,gke

# Only enumerate services whose API is actually ENABLED (probes serviceusage first,
# then runs just those; falls back to all if the probe is denied/empty)
modules run enum_all --iam --filter-enabled-services

# Include the opt-in Cloud Asset Inventory pull (additive: bare enum_all skips it)
modules run enum_all --iam --modules asset-inventory

# Reuse the cached hierarchy instead of re-discovering projects/folders/orgs
modules run enum_all --iam --no-enum-resources

# Scoped Resource Manager deep-dive while still discovering broadly
modules run enum_all --modules resource-manager --iam --get --project-allowlist-file projects.txt --folder-allowlist 123456789012 --org-allowlist-file org_ids.txt
```

`enum_all` covers the full catalog of supported GCP services. Choose which ones
to run with `--modules` (comma/space separated tokens) — omit it to run everything —
or run everything *except* a few with `--dont-modules` (alias `--exclude-modules`);
exclusion wins if a service is named in both. Tokens accept short
names (`storage`, `iam`, `bq`, `gke`, `secrets`, `compute`, …) or full names
(`cloud-storage`); run `modules run enum_all --list-modules` for the full list.
`enum_all` also runs a once-only Google Workspace phase; `enum_gcp` is identical
but skips Workspace, and `enum_google_workspace` runs only the Workspace enumerators.

Google Workspace note:
- **GCP credentials do not grant Workspace access.** The Workspace enumerators call the
  Cloud Identity / Admin SDK Directory APIs, which need a principal Workspace recognizes as
  an admin — either an **admin user** credential (works directly) or a **service account with
  domain-wide delegation** that impersonates an admin via `--impersonate <admin@domain>`.
- Directory scoping uses a `directoryCustomerId` (`C...`), resolved from `--customer-id`,
  the `workspace_customer_id` config, or derived + auto-persisted from the GCP org
  (`--org-id`). Full details in
  [Authentication Reference → Google Workspace (Domain-Wide Delegation)](Authentication-Reference#google-workspace-domain-wide-delegation).

Cloud Asset Inventory note:
- Cloud Asset Inventory is opt-in. A bare `enum_all` SKIPS it; opt in by passing it as a
  `--modules` token: `enum_all --modules asset-inventory` (aliases `cai`, `asset`). There is
  no dedicated `--asset-inventory` flag — services are selected only through `--modules`.
  Because it is an additive opt-in service, selecting only its token still runs every other
  (non-opt-in) service PLUS it. It list_assets (RESOURCE + IAM_POLICY) at project/folder/org
  scope and UPSERTS into the shared workspace tables (IAM policies, the resource tree,
  service accounts/keys/roles, compute instances, Workload Identity) as a
  force-multiplier and fallback.

Allowlist note:
- Omit all allowlist flags to run against every discovered resource. Supply any allowlist to restrict non-RM modules to only the in-scope projects.
- Direct flags (`--project-allowlist`, `--folder-allowlist`, `--org-allowlist`) accept inline IDs; `--*-allowlist-file` variants accept a file (one ID per line).
- `--parent-allowlist-folder*` / `--parent-allowlist-org*` scope to all descendants at any depth; combined with direct allowlists the effective scope is their intersection.
- `enum_gcp_policy_bindings` always runs once at the end regardless of allowlists, and it operates on all cached resources — including any enumerated in prior runs outside the current scope.

5. Analyze and export what was collected:

- Review permissions enumerated for the credentials used (What are my permissions?)

```bash
creds info
creds info --csv
```

- Review the data enumerated in Excel or CSV (What data/services can I see?)

```bash
data export excel
data export csv
```

- Review the data written to disk or downloaded (What can I download?)

```text
./gcpwn_output/<workspace_id>_<workspace_name_slug>/
```

6. Build OpenGraph JSON for BloodHound import:

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

The command above is the recommended first run (`--expand-inherited` is recommended so
org/folder bindings fan down to every descendant project).

**What's in the graph:** By default a bare `process_og_gcpwn_data` builds a high-signal
PRIVILEGE-ESCALATION graph: all `priv_escalation` rule edges (SA impersonation,
IAM-modification on identity scopes, and the compute/serverless/ML code-execution-as-SA
combos), the collapsed `ROLE_OWNER`/`ROLE_EDITOR` edges, plus the single data-read edge
`CAN_READ_SECRET_DATA`. Resource-only setIamPolicy edges (bucket/compute/KMS/Cloud Run)
and the owner/editor fan-out to non-identity resources are trimmed by default. Everything
else is opt-in.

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

`-o/--out` is an OUTPUT DIRECTORY; files are written into it as
`opengraph_<folder_name>.json`. Import that JSON into BloodHound CE to review
privilege-escalation paths.

7. (Optional) Analyze the attack paths as **text**, without the BloodHound UI — handy when BloodHound isn't set up or the graph is too large for it to load:

```bash
# Who can reach roles/owner or roles/editor (shortest path per principal; the default)
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json --to-role roles/owner
```

`process_og_attack_paths` reads the exported JSON directly (read-only, no credentials needed). See [OpenGraph Overview — Text-Based Path Analysis](OpenGraph-Overview-and-Usage#user-content-text-based-path-analysis-no-bloodhound-ui) for scoped queries, combo paths, and sample output.

Alternatively, build the graph directly from a Cloud Asset Inventory export file with no prior enumeration or SQLite needed:

```bash
# Export assets first (RESOURCE + IAM_POLICY) via gcloud asset export, then:
modules run process_og_gcpwn_data --cai-file ./assets.ndjson --expand-inherited --out Bloodhound_Output
```

`--cai-file` accepts NDJSON from `gcloud asset export` or a JSON array of assets. The generated graph is exported but not persisted to the workspace and cannot be combined with `--use-existing-opengraph-db`.

BloodHound CE installation/quickstart:
https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart

## Where To Go Next

- Auth mode details and startup syntax:
  [Authentication Reference](Authentication-Reference)
- Workspace commands (credential/project/config/data menus):
  [Workspace Instructions](Workspace-Instructions)
- Module flags, categories, and orchestrator flows:
  [CLI Module Reference](CLI-Module-Reference)
- Goal-driven operator workflows:
  [Common Use Cases](Common-Use-Cases)
- Artifact/content collection patterns with `--download`:
  [Downloads to Disk](Downloads-to-Disk)
- SQL querying, export formats, and safe wipe operations:
  [Data View/Export](Data-View-Export)
- End-to-end IAM processing workflow from enumeration to analysis:
  [IAM Enumeration and Analysis Workflow](IAM-Enumeration-and-Analysis-Workflow)
- OpenGraph generation behavior and operational run patterns:
  [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage)
- Custom single-permission and multi-permission edge authoring:
  [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
- Developer extension path for writing/updating modules:
  [Module Development Guide](Module-Development-Guide)
