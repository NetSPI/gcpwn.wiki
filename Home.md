# GCPwn Wiki

GCPwn is an offensive-security framework for Google Cloud. Load a credential, enumerate what it can access across 65+ GCP services (plus Google Workspace), and map privilege-escalation paths — as a BloodHound graph or as plain text in your terminal.

## Install

```bash
# From PyPI (add extras for table/excel output: "gcpwn[table,excel]")
pip install gcpwn

# ...or from source
git clone https://github.com/NetSPI/gcpwn.git && cd gcpwn
pip install -r requirements.txt
```

Requires Python 3.11+. Full options (venv, Docker, where the database lives) are in [Getting Started](Getting-Started#user-content-install-options).

## Your first run

Launch the interactive shell — it prompts you for a workspace name the first time:

```bash
python -m gcpwn
```

Then, at the `gcpwn>` prompt, load a credential and see what it can reach:

```bash
# Load a service-account key (for other auth types, see Authentication Reference)
creds add my-cred --type service --service-file /path/to/key.json
creds info                      # confirm the identity, project, and scopes

# Enumerate a project — its resources and the permissions you hold on them
projects add PROJECT_ID
projects set PROJECT_ID
modules run enum_gcp --iam

creds info --csv                # review exactly what the credential can do
```

That's the core loop: **load → enumerate → review**. From there you can build an attack-path graph, brute-force the full permission set, or dump data to disk — all covered below.

## Where to go next

- **New here?** Walk through install → auth → first enumeration → attack-path graph in [Getting Started](Getting-Started).
- **Found a service-account key?** Jump to [the quick-start for that](Common-Use-Cases#user-content-found-a-service-account-key-start-here).
- **Want attack paths?** See [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage) (BloodHound graph + text pathfinding).

## Documentation

**Start here:** [Getting Started](Getting-Started) · [Authentication Reference](Authentication-Reference) · [Workspace Instructions](Workspace-Instructions) · [Common Use Cases](Common-Use-Cases) · [Troubleshooting & FAQ](Troubleshooting-and-FAQ)

**Module references:** [CLI / runner](CLI-Module-Reference) · [Enumeration](Enumeration-Module-Reference) · [Process](Process-Module-Reference) · [Exploit](Exploit-Module-Reference) · [Google Workspace](Google-Workspace-Enumeration)

**Data handling:** [Downloads to Disk](Downloads-to-Disk) · [Data View/Export](Data-View-Export) · [Logging & Verbosity](Logging-and-Verbosity)

**OpenGraph (attack-path graph):** [Overview & Usage](OpenGraph-Overview-and-Usage) · [Node/Edge Tables](OpenGraph-Node-Edge-Tables) · [Default Priv-Esc Mode](OpenGraph-Default-Priv-Escalation-Mode) · [IAM Conditionals](OpenGraph-IAM-Conditionals) · [Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All) · [Add Your Own Content](OpenGraph-Add-Your-Own-Content) · [Developer Reference](OpenGraph-Developer-Reference)

**Contributing / internals:** [Module Development Guide](Module-Development-Guide) · [IAM Enumeration & Analysis Workflow](IAM-Enumeration-and-Analysis-Workflow)
