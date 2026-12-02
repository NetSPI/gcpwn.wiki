# Downloads to Disk

Add `--download` to any enumeration to pull the actual file **contents** — bucket objects, secret values, function source, BigQuery rows, and more — onto your local disk. Without it, enumeration only lists *what exists*, never the data inside.

```bash
modules run enum_all --iam --download    # enumerate everything, and pull every artifact it finds
```

**On this page:** [Common workflow](#user-content-common-download-workflow) · [Cloud Logging](#user-content-cloud-logging-downloads-capped-per-log) · [token scoping](#user-content-enum_all-download-token-scoping) · [`--download-timeout`](#user-content-capping-download-time---download-timeout) · [`--max-blobs`](#user-content-capping-cloud-storage-blob-count---max-blobs) · [Google Drive](#user-content-google-drive-content---download-google-drive) · [token categories](#user-content-download-token-categories) · [output location](#user-content-output-location) · [folder layout](#user-content-folder-layout-what-you-will-see) · [paths by token](#user-content-common-download-paths-by-token)

## Common Download Workflow

Add `--download` to a broad run and every module that supports it pulls its artifacts:

```bash
modules run enum_all --iam --download
```

To collect from just one service, run that module with the same flag:

```bash
modules run enum_cloudstorage --download
modules run enum_secretsmanager --download
modules run enum_cloudfunctions --download
```

## Cloud Logging Downloads (capped per log)

```bash
modules run enum_logging --download                  # pull recent log entries to JSON
modules run enum_logging --download --download-limit 250
```

Normally `enum_logging` lists only the log "groups" (sinks, buckets, log names, metrics). `--download` also pulls recent log **entries** to JSON, capped **per log** by `--download-limit` (default `1000`) so a project with many logs stays bounded.

```bash
# only specific logs, or a custom output directory
modules run enum_logging --download --logs cloudaudit.googleapis.com/activity,cloudaudit.googleapis.com/data_access
modules run enum_logging --download --output ./exports/logs
```

- `--logs` — comma-separated log names to fetch (default: all discovered).
- `--output` — output directory for the entry files.

## `enum_all` Download Token Scoping

On `enum_all`, give `--download` an argument to pull only *part* of the data instead of everything:

```bash
modules run enum_all --download                       # bare flag == "all"
modules run enum_all --download metadata              # a whole category (see table below)
modules run enum_all --download content               # the other category
modules run enum_all --download buckets,secrets,bigquery_tables   # just these downloads
modules run enum_all --download --dont-download buckets,secrets   # everything except these
```

The argument is a **comma-separated** list. Each value is either a **category keyword** (runs that whole group) or an **individual token** (runs that one download) — all listed in [Download Token Categories](#user-content-download-token-categories) below. An unrecognized value errors out and prints the full accepted set.

## Capping Download Time (`--download-timeout`)

Stops one slow target (a bucket with thousands of objects, serial-port logs) from stalling the run:

```bash
modules run enum_all --download --download-timeout 120   # 120s max per unit, then skip and move on
```

`--download-timeout <seconds>` caps each **unit** of download. When a unit runs over, gcpwn prints a one-time notice, skips the rest of that unit, and continues to the next. `0`/unset (default) = unlimited.

```bash
modules run enum_all --download metadata --download-timeout 30   # scope + time-box together
modules run enum_all --download content --download-timeout 60
```

<details>
<summary>What counts as one "unit" (per bucket vs. per type)</summary>

- **Cloud Storage** — the budget is **per bucket**. Each bucket gets its own fresh `<seconds>`; hitting the cap on one bucket skips that bucket's remaining objects, but the next bucket starts with a full budget.
- **Every other download type** (secrets, function source, BigQuery table data, serial output, screenshots, compute artifacts, Cloud Build logs, Composer configs, Cloud Run revision env, Cloud Tasks requests, Firestore data, Artifact Registry files, Batch scripts, API-key content, log entries, …) — the budget is **per download type, per project**. The clock resets for each type, so a slow type doesn't eat another type's time.

</details>

`--download-timeout` is a top-level `enum_all` / `enum_gcp` flag: set it once and it applies to **every** download type the run touches. It composes with `--download`/`--dont-download` scoping and with per-service caps like Cloud Logging's `--download-limit`.

## Capping Cloud Storage Blob Count (`--max-blobs`)

Controls how many objects gcpwn **lists** per bucket (independent of `--download`):

```bash
modules run enum_all --max-blobs 10000     # stop listing each bucket after 10,000 objects
modules run enum_all --max-blobs 0         # no limit — enumerate every object in every bucket
modules run enum_cloudstorage --blobs --max-blobs 0
```

The default is **40,000 objects per bucket**. When a bucket hits the cap, gcpwn prints a yellow warning and moves on to the next bucket. The cap applies to both the standard GCS API path and the HMAC/XML-API path.

This is distinct from `--download-timeout` (which limits *download time* after listing) — `--max-blobs` limits *how many objects are listed* in the first place. Both can be combined:

```bash
# List at most 5,000 objects per bucket AND spend at most 60s downloading each bucket
modules run enum_all --download --max-blobs 5000 --download-timeout 60
```

## Google Drive Content (`--download-google-drive`)

Google Drive files live in Google **Workspace**, not in a GCP project — so they are a separate opt-in and are **never** pulled by the `--download` tokens below:

```bash
modules run enum_all --download-google-drive    # adds a Workspace phase: enum_drive --all-users --download
```

This lists *and* downloads Drive file content for every cached user — heavy and noisy, hence opt-in. Omit it and no Drive files are touched. For finer control (public-only, exposure/owner filters, secret-scan, downloading as a specific credential), run `enum_drive` directly — see [Google Workspace Enumeration](Google-Workspace-Enumeration).

## Download Token Categories

The three category keywords: `all` (everything in both groups below), `metadata`, and
`content`.

| Category | Tokens |
| --- | --- |
| `metadata` | `function_env`, `cloudbuild_builds`, `composer_configs`, `cloudtasks_requests`, `cloudrun_revision_env`, `clouddns_record_sets`, `clouddomains_contacts` |
| `content` | `buckets`, `function_source`, `secrets`, `firestore_data`, `bigquery_tables`, `compute_serial`, `compute_screenshot`, `compute_user_data`, `artifactregistry_files`, `batch_scripts`, `apikeys_content`, `datastream_connection_profiles` |
| explicit-only | `compute_artifacts` — a heavy full compute-instance artifact dump, intentionally **excluded** from `all`/`content`; request it by name to run it. |

## Output Location

Downloads are written under:

```text
./gcpwn_output/<workspace_id>_<workspace_name_slug>/downloads/
```

GCPwn builds download paths from the current working directory (`Path.cwd()`), then appends:

```text
downloads/<service_name>/<project_id_or_global>/<optional_subdirs>/<filename>
```

## Folder Layout (What You Will See)

```text
gcpwn_output/
└── <workspace_id>_<workspace_name_slug>/
    └── downloads/
        ├── storage/
        │   └── <project_id>/
        ├── cloudfunctions/
        │   └── <project_id>/function_sources/
        ├── secretmanager/
        │   └── <project_id>/
        ├── bigquery/
        │   └── <project_id>/tables/
        ├── cloudrun/
        │   └── <project_id>/revisions/
        ├── compute/
        │   └── <project_id>/
        └── ...
```

## Common Download Paths by Token

| Token (from `enum_all --download ...`) | Typical service folder | Typical path pattern |
| --- | --- | --- |
| `buckets` | `storage` | `.../downloads/storage/<project_id>/<bucket>/<object_path>` |
| `function_source` | `cloudfunctions` | `.../downloads/cloudfunctions/<project_id>/function_sources/<function>_<gen>_source.zip` |
| `function_env` | `cloudfunctions` | `.../downloads/cloudfunctions/<project_id>/...` |
| `secrets` | `secretmanager` | `.../downloads/secretmanager/<project_id>/<secret>_<version>_value.txt` |
| `firestore_data` | `firestore` | `.../downloads/firestore/<project_id>/collections/...` |
| `bigquery_tables` | `bigquery` | `.../downloads/bigquery/<project_id>/tables/<project_dataset>/<table>.jsonl` |
| `compute_serial` | `compute` | `.../downloads/compute/<project_id>/serial/...` |
| `compute_screenshot` | `compute` | `.../downloads/compute/<project_id>/screenshots/...` |
| `artifactregistry_files` | `artifactregistry` | `.../downloads/artifactregistry/<project_id>/Files/...` |
| `batch_scripts` | `batch` | `.../downloads/batch/<project_id>/...` |
| `apikeys_content` | `apikeys` | `.../downloads/apikeys/<project_id>/keys/api_key_<id>.txt` |
| `cloudrun_revision_env` | `cloudrun` | `.../downloads/cloudrun/<project_id>/revisions/..._env.yaml` |
| `cloudtasks_requests` | `cloudtasks` | `.../downloads/cloudtasks/<project_id>/...` |
| `clouddns_record_sets` | `clouddns` | `.../downloads/clouddns/<project_id>/...` |
| `cloudbuild_builds` | `cloudbuild` | `.../downloads/cloudbuild/<project_id>/...` |
| `composer_configs` | `cloudcomposer` | `.../downloads/cloudcomposer/<project_id>/...` |
| `datastream_connection_profiles` | `datastream` | `.../downloads/datastream/<project_id>/...` |
| `clouddomains_contacts` | `clouddomains` | `.../downloads/clouddomains/<project_id>/...` |

## Notes

- Some modules let you override the output location with `--output`, e.g. `modules run enum_logging --download --output ./exports/logs`.
- If a module cannot resolve a project context, it may use `global` instead of a project ID in the path.
- Folder names are normalized/sanitized automatically (workspace name, service name, and filenames).

## Useful Companion Exports

After downloads, export the collected table data alongside the artifacts with `data export csv|json|excel` — see [Data View/Export](Data-View-Export#user-content-export-data) for the full export reference.
