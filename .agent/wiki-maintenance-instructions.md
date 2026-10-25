# Wiki Maintenance Instructions for AI Agents

This file defines the canonical documentation-maintenance standard for the gcpwn GitHub Wiki.

**Before modifying the GitHub Wiki, read this file and follow its instructions.**

---

## Core Principle: The Codebase Is the Source of Truth

The wiki may be outdated, incomplete, or incorrect. When the wiki and the implementation disagree:

> **The current codebase wins. Update the wiki to match the code.**

Never assume existing documentation is correct simply because it was already written. Never invent behavior that cannot be verified.

---

## Repository Locations

| Repo | Path |
| --- | --- |
| Wiki | `/home/kali/Desktop/TheBench/gcpwn.wiki/` |
| Codebase | `/home/kali/Desktop/TheBench/gcpwn/` |

Key codebase reference files:
- `gcpwn/mappings/module_mappings.json` — authoritative list of all registered modules
- `gcpwn/mappings/og_defined_edges.json` — OpenGraph rule definitions (schema v4)
- `gcpwn/mappings/og_permission_to_roles_map.json` — permission-to-role mappings
- `gcpwn/cli/workspace_instructions.py` — workspace REPL commands and their argument parsers
- `gcpwn/__main__.py` — top-level CLI flags
- `gcpwn/core/session.py` — credential loading and session behavior
- `gcpwn/core/db.py` — database schema and table definitions
- `CLAUDE.md` — module contract and architecture invariants

---

## What to Obfuscate (Mandatory)

Wiki examples must NEVER expose real environment values. Replace all with obvious placeholders:

| Real value type | Placeholder to use |
| --- | --- |
| Project ID | `PROJECT_ID` |
| Workspace/credential name | `WORKSPACE_NAME`, `CRED_NAME` |
| Service account email | `SA_EMAIL` |
| Personal email | `YOUR_EMAIL` |
| Organization ID | `ORG_ID` |
| Customer ID | `CUSTOMER_ID` |
| Access token | `ya29.REDACTED` |
| Burp Collaborator URL | `https://BURP_COLLAB_URL` |
| Any other sensitive value | Obvious `REDACTED_*` placeholder |

---

## Full Audit Process

### Phase 1 — Discovery

1. List all wiki pages: `ls /home/kali/Desktop/TheBench/gcpwn.wiki/`
2. List all registered modules: read `gcpwn/mappings/module_mappings.json`
3. Identify which wiki pages map to which code areas

### Phase 2 — Per-Page Audit

For every wiki page:

1. Read the entire page
2. Identify all technical claims (commands, flags, file paths, behaviors, permissions)
3. Locate the relevant implementation in the repository
4. Compare: does the documentation match what the code actually does?
5. Note: inaccuracies, missing information, obsolete content, excessive verbosity

### Phase 3 — Live Verification

Where practical, run documented commands and capture sanitized output:

```bash
# Check CLI help
python -m gcpwn --help

# Run module help (from gcpwn/ directory)
# Modules are run via the REPL: modules run <module_name> --help

# Run tests
python -m pytest tests/unit tests/module_contracts -q
```

There are three acceptable states for examples:
- **Verified**: command was actually executed, output is real (sanitized)
- **Example**: cannot execute (missing credentials/resources), clearly labeled as example
- **Unable to verify**: missing required environment — say so, don't fabricate

### Phase 4 — Rewrite

Correct inaccuracies, add missing information, remove obsolete content, condense verbosity.

**Style targets:**
- Short paragraphs — no walls of text
- Tables for flags, options, module listings
- Code blocks for all commands and examples
- Clear headings — one thing per section
- Developer-readable: what does it do, how do I use it, what do I need, what output to expect

**Avoid:**
- Repeating information documented on another page (cross-link instead)
- Marketing language
- Multi-paragraph introductions before the useful content
- Examples that are obviously fabricated

### Phase 5 — Consistency Pass

After all individual pages are updated, review the wiki as a whole:
- Same terminology used consistently everywhere
- No conflicting command syntax between pages
- No duplicate explanations that could be consolidated
- Internal links are valid (check `[Page Name](Page-Name)` format)
- No modules mentioned that don't exist in `module_mappings.json`
- **Home.md completeness**: every page listed in the Pages index below must have a link somewhere in `Home.md`. Cross-check the full page list against every link in Home.md and add any missing ones.

### Phase 6 — Final Tests

```bash
cd /home/kali/Desktop/TheBench/gcpwn
python -m pytest tests/unit tests/module_contracts -q --tb=short
```

All tests should pass. If a test fails, determine whether it's a documentation problem, code problem, or environment problem. Do not silently modify application code.

---

## Module Verification Rules

- A module is real if and only if it appears in `gcpwn/mappings/module_mappings.json`
- To verify module flags: read the `run_module` function in the module's source file — it uses `argparse.ArgumentParser`
- Module source paths follow the pattern: `gcpwn/modules/<namespace>/<service>/<category>/<module_name>.py`
- Namespace is one of: `gcp`, `workspace`, `everything`, `opengraph`

### Module categories in module_mappings.json
- `Enumeration` — enum_* modules
- `Exploit` — exploit_* modules
- `Processing` — process_* modules
- `Unauthenticated` — unauth_* modules (no credential needed)

---

## OpenGraph-Specific Rules

The OpenGraph pipeline is a flagship feature. Be careful not to misrepresent it.

- Rule definitions live in `gcpwn/mappings/og_defined_edges.json` (schema version 4)
- The main module is `process_og_gcpwn_data`
- Node types and edge kinds come from `gcpwn/modules/opengraph/utilities/helpers/graph/constants.py`
- IAM conditionals are in `gcpwn/modules/opengraph/utilities/helpers/graph/iam_conditionals.py`
- The `og_defined_edges.json` has two rule shapes: single-permission and combo (with `act_as`)
- Top-level categories in `og_defined_edges.json`: `priv_escalation`, `sensitive_resource_access`, `storage_read_access`, `collapsed_role_edges`

---

## Credential and Authentication Rules

- Three credential types: `adc` (Application Default Credentials), `oauth2` (OAuth2 token), `service` (service account JSON key)
- Workspace REPL credential commands: `creds list/info/tokeninfo/update/add/replace/swap`
- Session-level delegation chain: `creds update --delegates INTERMEDIATE_SA_EMAIL` (stored on credential, applied to all modules)
- Delegation exploration: `delegation list/routes/explore` workspace command
- The `configs set workspace_admin_subject` key sets the Google Workspace admin for DWD

---

## Git Rules

- **NEVER** `git push` to any remote — only commit locally (user pushes)
- **NEVER** commit credential/key files
- **NEVER** add `Co-Authored-By: Claude` lines to commit messages
- Commit message format: one-line summary, then detail paragraph if needed

---

## Pages in This Wiki

| Page | Content |
| --- | --- |
| Home.md | Project overview and navigation |
| Getting-Started.md | Installation and first run |
| Authentication-Reference.md | Credential types and management |
| CLI-Module-Reference.md | Non-interactive CLI flags |
| Workspace-Instructions.md | Interactive REPL commands |
| Enumeration-Module-Reference.md | All enumeration modules |
| Process-Module-Reference.md | Post-enumeration processing modules (process_gcp_iam_bindings, process_og_gcpwn_data, process_og_node_color_images) |
| Exploit-Module-Reference.md | All exploit modules |
| Common-Use-Cases.md | End-to-end workflows |
| Data-View-Export.md | Data export and SQL query |
| Downloads-to-Disk.md | File download behavior |
| Google-Workspace-Enumeration.md | Workspace-specific modules |
| IAM-Enumeration-and-Analysis-Workflow.md | IAM enumeration and analysis |
| Logging-and-Verbosity.md | Output and logging control |
| Module-Development-Guide.md | Adding new modules |
| OpenGraph-Overview-and-Usage.md | BloodHound graph generation overview |
| OpenGraph-Default-Priv-Escalation-Mode.md | Default privilege escalation rules |
| OpenGraph-IAM-Conditionals.md | IAM condition variable support |
| OpenGraph-Inheritance-and-Include-All.md | Inheritance and --include-all |
| OpenGraph-Node-Edge-Tables.md | Node types and edge kinds reference |
| OpenGraph-AI-Agent-Reference.md | AI agent reference |
| OpenGraph-Add-Your-Own-Content.md | Custom rule authoring |
| Troubleshooting-and-FAQ.md | Common issues and fixes |
| _Sidebar.md | Navigation sidebar |
| _Navbar.md | Navigation bar |
| _Footer.md | Footer |

---

## Removed / Deprecated Features

When something is removed from the codebase, **remove it from the wiki too — do not leave behind a note saying it was removed**. Phrases like "this flag no longer works", "this was previously available but…", or "in earlier versions…" clutter the docs and are not useful to readers. The wiki describes what currently exists and how to use it. If a feature was removed, its section simply disappears — no obituary needed.

---

## Things That Should Never Appear in the Wiki

- Real GCP project IDs, organization IDs, or customer IDs
- Real service account emails or personal emails
- Real access tokens, refresh tokens, or API keys
- Real Burp Collaborator URLs
- Real IP addresses
- Module names that don't exist in `module_mappings.json`
- References to `og_privilege_escalation_paths.json` (old filename — the current file is `og_defined_edges.json`)
- References to `single_permission_rules`, `multi_permission_rules`, `combo_hop`, `requires_groups` fields (old schema — replaced by the current schema v4)
- The "Not Yet Released" modules `exploit_vertex_deployment_resource_pool_as_sa` and `exploit_vertex_tuning_job_as_sa`

---

## Update This File

If the documentation methodology evolves, update this file so future agents inherit the improved process. Keep it general and reusable — no environment-specific values, credentials, or one-off task details.
