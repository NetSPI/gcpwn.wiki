# Getting Started

Install gcpwn, load a credential, run your first enumeration, and build an attack-path graph. Your whole first session is below — copy-paste as you go.

## Requirements

Only two things are required; everything else is optional.

- **Python 3.11+**
- **pip**

Optional extras — install a line only if you want that feature:

| Install this | To get |
|---|---|
| `gcloud` CLI (via your OS package manager) | ADC login auth, e.g. `gcloud auth login` |
| `pip install prettytable==3.18.0` | table-formatted terminal output (instead of plain text) |
| `pip install xlsxwriter==3.2.9` | Excel export, e.g. `data export excel` |

## Install Options

Pick **one** option. All four end at the same gcpwn prompt. Collected data lands in a local SQLite database whose path depends on the option — see [Database locations](#user-content-database-locations) below.

### Option 1: Clone + venv (recommended for contributors)

```bash
git clone https://github.com/NetSPI/gcpwn.git
cd gcpwn
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m gcpwn
```

Optional extras: `pip install prettytable==3.18.0` and/or `pip install xlsxwriter==3.2.9`.

### Option 2: PyPI install

```bash
pip3 install gcpwn
gcpwn
```

With extras: `pip3 install "gcpwn[table]"`, `"gcpwn[excel]"`, or `"gcpwn[table,excel]"`.

If your shell can't find `gcpwn`, run it as a module instead:

```bash
python -m gcpwn
```

### Option 3: Release Download

Grab the binary for your OS + CPU (Linux/macOS/Windows, `amd64` vs `arm64`) from https://github.com/NetSPI/gcpwn/releases, then:

```bash
chmod +x ./gcpwn
./gcpwn
```

### Option 4: Docker

```bash
docker build -t gcpwn .
docker run --rm -it gcpwn
```

<details><summary>Docker: build with extras, or persist data/output to the host</summary>

Build with optional extras:

```bash
docker build --build-arg GCPWN_EXTRAS=table -t gcpwn .          # prettytable
docker build --build-arg GCPWN_EXTRAS=excel -t gcpwn .          # xlsxwriter
docker build --build-arg GCPWN_EXTRAS=table,excel -t gcpwn .    # both
```

Keep the database and downloads on the host with volume mounts:

```bash
docker run --rm -it \
  -v "$(pwd)/databases:/opt/gcpwn/databases" \
  -v "$(pwd)/gcpwn_output:/opt/gcpwn/gcpwn_output" \
  gcpwn
```
</details>

### Database locations

GCPwn saves everything it collects to a local SQLite database. Where it lives depends on your install:

| Install method | Database location |
|---|---|
| Option 1: Clone + venv | `./databases/gcpwn.db` (inside the cloned `gcpwn` folder) |
| Option 2: PyPI | `~/.gcpwn/databases/gcpwn.db` (site-packages is read-only, so GCPwn writes to your home dir) |
| Option 3: Release binary | `~/.gcpwn/databases/gcpwn.db` (the binary cannot write next to itself) |
| Option 4: Docker | `/opt/gcpwn/databases/` in-container; host `$(pwd)/databases/` with the volume mount above |

Check your exact path: `python -c "from gcpwn.core.db import DataController as D; print(D.database_path)"`. To start clean, delete the `databases/` directory for your install. Downloads and exports go under `gcpwn_output/` (or the mounted output path in Docker).

## First Interactive Session

Launch gcpwn and you land at an **interactive prompt** (e.g. `(PROJECT:CRED)>`). Type every `creds`, `projects`, `modules`, and `data` command **at that prompt** — not in your OS shell. (Only `gcloud` commands run in your shell.)

Here is a complete first run — load a service-account key, enumerate, review:

```bash
python -m gcpwn                                                   # or: gcpwn

# You'll be asked to name a workspace the first time — just type one.

creds add CRED_NAME --type service --service-file /path/to/key.json
creds info                                                        # who am I?
modules run enum_all --iam                                        # find resources + my permissions
creds info --csv                                                  # what can I do?
data export excel                                                 # what can I see?
```

That's the core loop: **load → enumerate → review**. Each step is explained below.

### 1. Workspace

A *workspace* is just a named box that holds the credentials you load and everything gcpwn collects. You name one the first time you launch; it is local to gcpwn and has nothing to do with Google Workspace.

### 2. Load a credential

Add the credential you want to use with `creds add`:

```bash
# A service-account JSON key (most common)
creds add CRED_NAME --type service --service-file /path/to/key.json

# ...or Application Default Credentials (what gcloud set up)
creds add CRED_NAME --type adc
```

Other auth types and every flag are in [Authentication Reference](Authentication-Reference). If you used ADC, set your active project in your **OS shell** first: `gcloud config set project PROJECT_ID`.

### 3. Enumerate

`enum_all` walks the full catalog of supported GCP services, then runs a one-time Google Workspace phase.

```bash
modules run enum_all                      # minimal first pass
modules run enum_all --iam                # day-one default: also check your permissions
modules run enum_all --iam --filter-enabled-services --parallel-services 4   # faster
```

`enum_gcp` is the same but skips Workspace; `enum_google_workspace` runs only the Workspace enumerators. See the full catalog anytime with `modules run enum_all --list-modules`.

The flags you'll reach for most:

| Flag | What it does |
|---|---|
| `--iam` | Also run the per-module IAM permission checks (what you can *do*, not just what exists). |
| `--filter-enabled-services` | Probe `serviceusage` first and run only services whose API is on (falls back to all if the probe is denied/empty). |
| `--parallel-services N` | Run N services at once (default 1 = one at a time), e.g. `--parallel-services 4`. |
| `--modules <tokens>` | Run only these services, e.g. `--modules iam,storage gke`; omit to run all. |
| `--dont-modules <tokens>` | Run everything *except* these (alias `--exclude-modules`), e.g. `--dont-modules compute`. |
| `--download [token]` | Also pull artifacts to disk. Tune with `--dont-download` / `--download-timeout`; token matrix in [Downloads to Disk](Downloads-to-Disk#user-content-download-token-categories). |
| `--all-permissions` | Brute-force the entire permission catalog (slow). See [Use Case 3](Common-Use-Cases#user-content-use-case-3-brute-force-permissions-path). |
| `--modules asset-inventory` | Add the opt-in Cloud Asset Inventory pull (additive; bare `enum_all` skips it). |
| `--no-enum-resources` | Reuse the cached project/folder/org hierarchy instead of re-discovering it. |
| allowlist flags | Scope the run to specific resources, e.g. `--project-allowlist PROJECT_ID`; omit all to cover everything found. See collapsible below. |

<details><summary>Google Workspace needs admin / domain-wide-delegation creds</summary>

GCP credentials do **not** grant Workspace access. The Workspace enumerators call the Cloud Identity / Admin SDK Directory APIs, which need a principal Workspace recognizes as an admin — either an **admin user** credential or a **service account with domain-wide delegation** that impersonates an admin via `--impersonate <admin@domain>`. Directory scoping uses a `directoryCustomerId` (`C0xxxxxxx`) from `--customer-id`, the `workspace_customer_id` config, or derived from the GCP org (`--org-id`). Full details: [Authentication Reference → Google Workspace (Domain-Wide Delegation)](Authentication-Reference#google-workspace-domain-wide-delegation) and [Google Workspace Enumeration](Google-Workspace-Enumeration).
</details>

<details><summary>Cloud Asset Inventory is opt-in</summary>

A bare `enum_all` SKIPS it; opt in with the `--modules asset-inventory` token (aliases `cai`, `asset`) — there is no `--asset-inventory` flag. Because it is additive, selecting only its token still runs every other service PLUS it. It `list_assets` (RESOURCE + IAM_POLICY) at project/folder/org scope and UPSERTS into the shared workspace tables as a force-multiplier and fallback. See [Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).
</details>

<details><summary>Allowlist scoping (limit the run to certain projects/folders/orgs)</summary>

Omit all allowlist flags to run against every discovered resource; supply any allowlist to restrict non-RM modules to the in-scope projects. Direct flags accept inline IDs (e.g. `--project-allowlist PROJECT_ID`), `--*-allowlist-file` variants take a file (one ID per line), and `--parent-allowlist-folder*`/`--parent-allowlist-org*` scope to all descendants (intersected with direct allowlists). `enum_gcp_policy_bindings` always runs once at the end over all cached resources regardless of allowlists. Full list in [CLI Module Reference](CLI-Module-Reference).
</details>

### 4. Review and export

Three questions, three commands:

```bash
creds info          # What are my permissions?  (add --csv for a file)
creds info --csv
data export excel   # What data/services can I see?  (or: data export csv)
data export csv
```

Anything downloaded to disk lands here:

```text
./gcpwn_output/<workspace_id>_<workspace_name_slug>/
```

### 5. Build the attack-path graph (OpenGraph → BloodHound)

This turns what you collected into a privilege-escalation graph you can open in BloodHound.

```bash
modules run process_og_gcpwn_data --expand-inherited --reset --out Bloodhound_Output
```

Run this first. `--expand-inherited` is recommended so org/folder IAM bindings fan down to every project under them. `-o/--out` is an **output directory**; files are written into it as `opengraph_<folder_name>.json`.

By default this builds a **high-signal privilege-escalation graph** — it keeps the edges that matter most for escalation (service-account impersonation, IAM modification, and code-execution-as-a-service-account), collapses `ROLE_OWNER`/`ROLE_EDITOR`, and adds `CAN_READ_SECRET_DATA`. Everything else is opt-in via flags like `--edge-categories`, `--include-resource-iam`, and `--include-all`.

- What the default graph contains + which flag to flip: [OpenGraph Overview](OpenGraph-Overview-and-Usage#user-content-tldr-whats-in-the-graph-and-which-flag-to-flip)
- Every `process_og_gcpwn_data` flag: [Process Module Reference](Process-Module-Reference#user-content-process_og_gcpwn_data)
- Install BloodHound CE: https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart

<details><summary>Skip enumeration entirely: build the graph straight from a Cloud Asset Inventory file</summary>

No prior enumeration or SQLite needed:

```bash
modules run process_og_gcpwn_data --cai-file ./assets.ndjson
```

For the full `gcloud asset export` → `--cai-file` recipe see [Common Use Cases → Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).
</details>

### 6. (Optional) Read attack paths as text — no BloodHound UI

Handy when BloodHound isn't set up or the graph is too big for it to load. Reads the exported JSON directly; read-only, no credentials needed.

```bash
# Who can reach roles/owner (shortest path per principal)
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json --to-role roles/owner
```

Scoped queries, combo paths, and sample output: [OpenGraph Overview — Text-Based Path Analysis](OpenGraph-Overview-and-Usage#user-content-text-based-path-analysis-no-bloodhound-ui).

## Where To Go Next

**Core:** [Authentication Reference](Authentication-Reference) · [Workspace Instructions](Workspace-Instructions) · [CLI Module Reference](CLI-Module-Reference) · [Common Use Cases](Common-Use-Cases)

**Data:** [Downloads to Disk](Downloads-to-Disk) · [Data View/Export](Data-View-Export)

**IAM & OpenGraph:** [IAM Enumeration and Analysis Workflow](IAM-Enumeration-and-Analysis-Workflow) · [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage) · [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)

**Contributing:** [Module Development Guide](Module-Development-Guide)
