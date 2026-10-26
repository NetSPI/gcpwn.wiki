# GCPwn Wiki

GCPwn is a Google Cloud offensive security assessment framework for workspace-driven credential handling, service enumeration, artifact collection, and graph-based attack-path analysis. It covers 65 GCP services plus Google Workspace (Cloud Identity + Admin SDK Directory), with a Cloud Asset Inventory pipeline and a BloodHound OpenGraph generator.

## Getting Started

1. [Getting Started](Getting-Started)
2. [Authentication Reference](Authentication-Reference)
3. [Common Use Cases](Common-Use-Cases)
4. [Workspace Instructions](Workspace-Instructions)

## Module References & Flags

- [CLI Module Reference](CLI-Module-Reference) — runner commands, runner flags, and high-value orchestrator modules
- [Enumeration Module Reference](Enumeration-Module-Reference) — all `enum_*`, workspace, and unauthenticated modules
- [Process Module Reference](Process-Module-Reference) — `process_gcp_iam_bindings`, `process_og_gcpwn_data`, `process_og_node_color_images`, `process_og_attack_paths`
- [Exploit Module Reference](Exploit-Module-Reference) — all `exploit_*` modules with flag tables and examples
- [Google Workspace Enumeration](Google-Workspace-Enumeration) — Workspace-specific module details

## Downloads & Logging

- [Downloads to Disk](Downloads-to-Disk)
- [Data View/Export](Data-View-Export)
- [Logging and Verbosity](Logging-and-Verbosity)

## IAM + OpenGraph Workflows

- [IAM Enumeration and Analysis Workflow](IAM-Enumeration-and-Analysis-Workflow)
- [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage)
- [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- [OpenGraph - Default Priv Escalation Mode](OpenGraph-Default-Priv-Escalation-Mode)
- [OpenGraph - IAM Conditionals](OpenGraph-IAM-Conditionals)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)
- [OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content)
- [OpenGraph - Developer Reference](OpenGraph-Developer-Reference)

## Development and Operations

- [Module Development Guide](Module-Development-Guide)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Module Layout

Modules live under `gcpwn/modules/`, organized into four top-level areas:

- `gcp/` — per-service `enumeration`/`exploit`/`unauthenticated` modules
- `workspace/` — Cloud Identity + Admin SDK Directory, split by API
- `everything/` — cross-cutting runners like `enum_all`/`enum_gcp`/`process_gcp_iam_bindings`
- `opengraph/` — the BloodHound graph generator + text attack-path analysis

These are Python namespace packages, and the authoritative module list lives in
`gcpwn/mappings/module_mappings.json`. For the full layout and dotted-path conventions,
see the [Module Development Guide](Module-Development-Guide).

## Service Coverage

65 GCP services plus Google Workspace — see the [Enumeration Module Reference](Enumeration-Module-Reference)
for the full list. Cloud Asset Inventory is available as an opt-in pull that upserts into
the shared workspace tables (force-multiplier + fallback).

## Quick Start

Launch gcpwn (`python -m gcpwn`), create a workspace, and load a credential, then run a
baseline enumeration → IAM processing → OpenGraph build. The full step-by-step is on
[Getting Started](Getting-Started#user-content-first-interactive-session). If your goal is
custom attack-path modeling, go directly to
[OpenGraph - Add Your Own Content](OpenGraph-Add-Your-Own-Content).
