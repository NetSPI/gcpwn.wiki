# Logging & Verbosity

Four independent controls shape what you see on screen and what gets written to disk. Mix them freely:

```bash
modules run enum_cloudstorage --buckets -v                    # 1. verbosity: add [DEBUG] lines
configs set std_output_format table                           # 2. output format: render as tables
modules run enum_cloudstorage --buckets --log-output run.txt  # 3. file capture: append output to file
```

1. **Verbosity** — the per-run `-v` / `--debug` flag (adds `[DEBUG]` lines).
2. **Output format** — the `std_output_format` config (`text` vs `table`).
3. **File capture** — the per-run `--log-output FILE` flag (appends stdout/stderr to a file).
4. **On-disk records** — an automatic run-history log, plus greppable `[DOWNLOAD]` lines for content pulls (always on, nothing to set).

## Table of Contents
- [Verbosity: `-v` / `--debug`](#user-content-verbosity--v----debug)
- [File capture: `--log-output`](#user-content-file-capture---log-output)
- [Output format: text vs table](#user-content-output-format-text-vs-table)
- [Console line prefixes](#user-content-console-line-prefixes)
- [On-disk run history](#user-content-on-disk-run-history)
- [Download audit records](#user-content-download-audit-records)
- [Errors and tracebacks](#user-content-errors-and-tracebacks)

## Verbosity: `-v` / `--debug`

```bash
# quiet (default): info/warnings/errors + the end-of-run summary
modules run enum_cloudstorage --buckets

# verbose: the same, plus [DEBUG] lines for each API call / decision point
modules run enum_cloudstorage --buckets -v
```

Add `-v` (or `--debug` — same flag) to any `modules run ...`. It is a **per-run flag**, not a saved setting. `[DEBUG]` lines show per-call detail: the API called, the (sanitized) arguments, page counts, and so on.

What the extra `[DEBUG]` lines look like (fake data):

```text
[DEBUG] Listing buckets for project :: project_id='PROJECT_ID'
[DEBUG] storage.buckets.list returned :: count=42 page_token=None
[DEBUG] testIamPermissions on bucket :: bucket='BUCKET_NAME' permissions=['storage.objects.get', 'storage.objects.list']
[*] PROJECT_ID: 42 bucket(s), 3 externally/publicly exposed
```

`-v` is forwarded automatically to sub-modules — e.g. `enum_all -v` runs every service enumerator (and the trailing Google Workspace phase) in verbose mode.

## File capture: `--log-output`

```bash
# Append everything this module run prints to a file
modules run enum_all --iam --log-output run.txt

# Then grep it after the run
grep '^\[X\]' run.txt   # just the failures
grep '^\[!\]' run.txt   # just the warnings
```

`--log-output FILE` is a **runner-level flag** available on every module. It **appends** stdout and stderr from that module run to FILE (creating it if it doesn't exist). Unlike the automatic history log (which records only `[START_MODULE]` / `[END_MODULE]` timestamps), `--log-output` captures the full output — including per-resource lines, debug output, and summaries.

Combine with `-v` for the most verbose capture:

```bash
modules run enum_cloudstorage --buckets -v --log-output storage_debug.txt
```

## Output format: text vs table

```text
configs set std_output_format table   # render results as ASCII tables
configs set std_output_format text    # plain line output (DEFAULT)
configs list                          # see the current value
configs unset std_output_format       # back to the default (text)
```

`std_output_format` controls how **result tables** render. Unlike `-v`, it is a **saved setting** — set it once and it persists across runs.

- `text` (default) — one resource per line/block; grep-friendly, no extra dependency.
- `table` — aligned ASCII tables; easier to scan. Needs the optional extra `pip install "gcpwn[table]"` (or `pip install prettytable` from a git clone). If it isn't installed, GCPwn falls back to text.

`text` (default) — a `Columns:` / `Rows:` header, then each row as an `- item N` block:

```text
Columns: name | location | public | storage_class
Rows: showing 2 of 2

- item 1
    name: BUCKET_NAME
    location: US
    public: yes
    storage_class: STANDARD

- item 2
    name: BUCKET_NAME_2
    location: EU
    public: no
    storage_class: NEARLINE
```

`table` (after `configs set std_output_format table`) — a bordered ASCII table with capitalized headers:

```text
+--------------+----------+--------+---------------+
|     Name     | Location | Public | Storage_class |
+--------------+----------+--------+---------------+
| BUCKET_NAME |    US    |  yes   |    STANDARD   |
|  BUCKET_NAME_2   |    EU    |   no   |    NEARLINE   |
+--------------+----------+--------+---------------+
```

## Console line prefixes

Live output is prefix-tagged so it is easy to skim or grep:

| Prefix | Meaning |
| --- | --- |
| `[*]` | Info / progress summary |
| `[!]` | Warning (non-fatal — e.g. a download-time budget hit, a skipped region) |
| `[X]` | Error / failure |
| `[***]` | In-line progress counter (e.g. blobs processed) |
| `[DEBUG]` | Verbose detail — **only** with `-v` / `--debug` |
| `[START_MODULE]` / `[END_MODULE]` | Module run boundaries (also written to the history log) |
| `[DOWNLOAD]` | One line per Google Drive file pulled to disk (`enum_drive`) |

Grep examples:

```bash
modules run enum_all --iam 2>&1 | tee run.txt
grep '^\[X\]' run.txt      # just the failures
grep '^\[!\]' run.txt      # just the warnings
```

## On-disk run history

Every module run is appended, **automatically and timestamped**, to a per-workspace log:

```text
gcpwn_output/<workspace>/tool_logs/history_log.txt
```

Each run writes a `[START_MODULE]` / `[END_MODULE]` boundary (with the project id when the module is per-project), so you can reconstruct exactly what you ran and when:

```text
[2026-01-02 14:31:02] [START_MODULE] Entering enum_iam module for PROJECT_ID...
[2026-01-02 14:31:07] [END_MODULE] Exiting enum_iam module for PROJECT_ID...
[2026-01-02 14:31:07] [START_MODULE] Entering enum_cloudstorage module for PROJECT_ID...
[2026-01-02 14:31:44] [END_MODULE] Exiting enum_cloudstorage module for PROJECT_ID...
```

This is GCPwn's own activity trail — useful for reporting ("here is every action the assessment took") and for correlating against the target's Cloud Audit Logs.

## Download audit records

Every Google Drive file pulled to disk (`enum_drive`) emits a single greppable `[DOWNLOAD]` line, so you can enumerate exactly which Drive files left the target. (GCP data-plane downloads — Cloud Storage blobs, secrets, serial output, function source, etc. — are reported with ordinary `[*]` info lines, not `[DOWNLOAD]`.)

```text
[DOWNLOAD] downloader=user@CLIENT_DOMAIN file='q3-financials.xlsx' id=1AbC...xyz exposure=anyone_with_link owner=owner@CLIENT_DOMAIN bytes=48213 -> gcpwn_output/PROD/downloads/drive/user@CLIENT_DOMAIN/q3-financials.xlsx
```

`--throttle <seconds>` (on the download modules, e.g. `enum_drive`) sleeps between pulls so the pattern is **deliberately observable** — handy in a lab to generate detections in the target's Drive/Cloud audit logs and study them:

```bash
modules run enum_drive --all-users --download --throttle 2 | grep '^\[DOWNLOAD\]'
```

See [Downloads to Disk](Downloads-to-Disk) for the full download flag set (including `--download-timeout`, the per-service/per-bucket wall-clock cap).

## Errors and tracebacks

If a module raises, GCPwn prints the full Python traceback — always, regardless of `-v` — then moves on to the next project or module instead of aborting. One service failing never kills a broad `enum_all`. The per-project failure is still collected and reflected in the run's overall exit.

*Expected* API conditions are handled differently. For a 403 denied, a disabled API, or a 404 not found, the shared error handler prints a concise one-line reason instead of a traceback — so a wall of 403s does not bury the real signal.
