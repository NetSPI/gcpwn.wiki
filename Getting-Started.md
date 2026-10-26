# Getting Started

This page gets gcpwn installed and walks you through your first session — loading a
credential, running a baseline enumeration, and building an OpenGraph export.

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

Choose the install option that fits your workflow. The four options and where each one
writes its SQLite database are summarized in [Database locations](#user-content-database-locations)
at the end of this section. Downloaded artifacts and exports are written under `gcpwn_output/`
in the runtime location (or the mounted output path in Docker).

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

### Option 3: Release Download

Download a release binary from GitHub Releases:

- https://github.com/NetSPI/gcpwn/releases

Use the binary asset that matches your OS and CPU architecture (for example, Linux/macOS/Windows and `amd64` vs `arm64`).

Example (Linux/macOS):

```bash
chmod +x ./gcpwn
./gcpwn
```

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

### Database locations

GCPwn stores collected data in local SQLite databases; the path depends on how you installed:

| Install method | Database location |
|---|---|
| Option 1: Clone + venv | `./databases/gcpwn.db` (inside the cloned `gcpwn` folder) |
| Option 2: PyPI | `~/.gcpwn/databases/gcpwn.db` (site-packages is read-only, so GCPwn writes to your home dir) |
| Option 3: Release binary | `~/.gcpwn/databases/gcpwn.db` (the binary cannot write next to itself) |
| Option 4: Docker | `/opt/gcpwn/databases/` in-container; host `$(pwd)/databases/` with the volume mount above |

Quick path check: `python -c "from gcpwn.core.db import DataController as D; print(D.database_path)"`.
For a clean reset, remove the `databases/` directory for your install location.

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

# Faster: probe enabled APIs first + run 4 services in parallel
modules run enum_all --iam --filter-enabled-services --parallel-services 4
```

`enum_all` covers the full catalog of supported GCP services, then runs a once-only
Google Workspace phase. (`enum_gcp` is identical but skips Workspace;
`enum_google_workspace` runs only the Workspace enumerators.) The common flags:

| Flag | What it does |
|---|---|
| `--iam` | Run the per-module IAM permission checks alongside enumeration. |
| `--filter-enabled-services` | Probe `serviceusage` first; run only services whose API is enabled (falls back to all if the probe is denied/empty). |
| `--parallel-services N` | Run N services in parallel across projects (default 1 = sequential). |
| `--modules <tokens>` | Run only these services (comma/space separated short or full names, e.g. `iam,storage gke`); omit to run all. `--list-modules` prints the catalog. |
| `--dont-modules <tokens>` | Run everything *except* these (alias `--exclude-modules`); exclusion wins on overlap. |
| `--download [token]` | Collect artifacts to disk; `--dont-download <tokens>` and `--download-timeout <sec>` tune it. See [Downloads to Disk → Download Token Categories](Downloads-to-Disk#user-content-download-token-categories) for the full token matrix. |
| `--all-permissions` | Brute-force the full permission catalog (slow). See [Use Case 3](Common-Use-Cases#user-content-use-case-3-brute-force-permissions-path). |
| `--modules asset-inventory` | Add the opt-in Cloud Asset Inventory pull (additive; a bare `enum_all` skips it). |
| `--no-enum-resources` | Reuse the cached hierarchy instead of re-discovering projects/folders/orgs. |
| allowlist flags | `--project-/--folder-/--org-allowlist[-file]` and `--parent-allowlist-*` scope the run; omit all to cover every discovered resource. See [Authentication Reference](Authentication-Reference) and [CLI Module Reference](CLI-Module-Reference). |

> **Workspace & Cloud Asset Inventory setup** (edge cases most first runs skip):
>
> <details><summary>Google Workspace needs admin / domain-wide-delegation creds</summary>
>
> GCP credentials do **not** grant Workspace access. The Workspace enumerators call the
> Cloud Identity / Admin SDK Directory APIs, which need a principal Workspace recognizes as
> an admin — either an **admin user** credential or a **service account with domain-wide
> delegation** that impersonates an admin via `--impersonate <admin@domain>`. Directory
> scoping uses a `directoryCustomerId` (`C...`) from `--customer-id`, the `workspace_customer_id`
> config, or derived from the GCP org (`--org-id`). Full details:
> [Authentication Reference → Google Workspace (Domain-Wide Delegation)](Authentication-Reference#google-workspace-domain-wide-delegation)
> and [Google Workspace Enumeration](Google-Workspace-Enumeration).
> </details>
>
> <details><summary>Cloud Asset Inventory is opt-in</summary>
>
> A bare `enum_all` SKIPS it; opt in with the `--modules asset-inventory` token (aliases
> `cai`, `asset`) — there is no `--asset-inventory` flag. Because it is additive, selecting
> only its token still runs every other service PLUS it. It `list_assets` (RESOURCE +
> IAM_POLICY) at project/folder/org scope and UPSERTS into the shared workspace tables as a
> force-multiplier and fallback. See [Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).
> </details>
>
> <details><summary>Allowlist scoping</summary>
>
> Omit all allowlist flags to run against every discovered resource; supply any allowlist to
> restrict non-RM modules to the in-scope projects. Direct flags accept inline IDs, `--*-allowlist-file`
> variants a file (one ID per line), and `--parent-allowlist-folder*`/`--parent-allowlist-org*`
> scope to all descendants (intersected with direct allowlists). `enum_gcp_policy_bindings` always
> runs once at the end over all cached resources regardless of allowlists.
> </details>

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
org/folder bindings fan down to every descendant project). `-o/--out` is an OUTPUT
DIRECTORY; files are written into it as `opengraph_<folder_name>.json`.

**What's in the graph:** by default, a bare `process_og_gcpwn_data` builds a high-signal
privilege-escalation graph. It keeps the edges that matter most for escalation — service-account
impersonation, IAM modification, and code-execution-as-a-service-account. It also collapses
`ROLE_OWNER` and `ROLE_EDITOR`, and adds `CAN_READ_SECRET_DATA`. Everything else is opt-in,
through knobs like `--edge-categories`, `--include-resource-iam`, and `--include-all`.

For what the default graph contains and what each knob adds, see the
[OpenGraph Overview](OpenGraph-Overview-and-Usage#user-content-tldr-whats-in-the-graph-and-which-knob-to-flip).
The complete `process_og_gcpwn_data` flag reference is in the
[Process Module Reference](Process-Module-Reference#user-content-process_og_gcpwn_data).

7. (Optional) Analyze the attack paths as **text**, without the BloodHound UI — handy when BloodHound isn't set up or the graph is too large for it to load:

```bash
# Who can reach roles/owner or roles/editor (shortest path per principal; the default)
modules run process_og_attack_paths --graph-json ./Bloodhound_Output/opengraph_Bloodhound_Output.json --to-role roles/owner
```

`process_og_attack_paths` reads the exported JSON directly (read-only, no credentials needed). See [OpenGraph Overview — Text-Based Path Analysis](OpenGraph-Overview-and-Usage#user-content-text-based-path-analysis-no-bloodhound-ui) for scoped queries, combo paths, and sample output.

Alternatively, build the graph directly from a Cloud Asset Inventory export file with no
prior enumeration or SQLite needed (`process_og_gcpwn_data --cai-file ./assets.ndjson`). For
the full `gcloud asset export` → `--cai-file` recipe see
[Common Use Cases → Use Case 5](Common-Use-Cases#user-content-use-case-5-opengraph-from-a-cloud-asset-inventory-export-file).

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
