# Downloads to Disk

`--download` enables artifact/content collection for modules that support it.

## Common Download Workflow

```bash
modules run enum_all --iam --download
```

For targeted collection:

```bash
modules run enum_cloudstorage --download
modules run enum_secretsmanager --download
modules run enum_cloudfunctions --download
```

## `enum_all` Download Token Scoping

`enum_all` supports scoped download tokens:

```bash
modules run enum_all --download
modules run enum_all --download metadata
modules run enum_all --download content
modules run enum_all --download buckets,secrets,bigquery_tables
modules run enum_all --download --dont-download buckets,secrets
```

## Download Token Categories

| Category | Tokens |
| --- | --- |
| Metadata-oriented | `function_env`, `cloudbuild_builds`, `composer_configs`, `cloudtasks_requests`, `cloudrun_revision_env`, `clouddns_record_sets` |
| Content-oriented | `buckets`, `function_source`, `secrets`, `firestore_data`, `bigquery_tables`, `compute_serial`, `compute_screenshot`, `artifactregistry_files`, `batch_scripts`, `apikeys_content` |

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

## Notes

- Some modules let you override output location with module-specific flags (for example `--output` on some modules).
- If a module cannot resolve a project context, it may use `global` instead of a project ID in the path.
- Folder names are normalized/sanitized automatically (workspace name, service name, and filenames).

## Useful Companion Exports

After downloads:

```bash
data export csv
data export json
data export excel
```

This gives table data plus downloaded artifacts for reporting.
