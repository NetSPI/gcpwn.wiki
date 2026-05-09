# Common Use Cases

This page focuses on the two core workflows most operators use, plus an OpenGraph workflow at the end.

## Table of Contents

- [Use Case 1: Enumerate Everything Path](#use-case-1-enumerate-everything-path)
- [Use Case 2: Brute Force Permissions Path](#use-case-2-brute-force-permissions-path)
- [Use Case 3: OpenGraph Pathing at the End](#use-case-3-opengraph-pathing-at-the-end)

## Use Case 1: Enumerate Everything Path

Use this when you want broad coverage quickly and need to see what your current credentials can access.

1. Identify and load credentials into GCPwn.
   - See [Authentication Reference](Authentication-Reference) for all auth modes.

2. Validate credentials and project context:

```bash
creds info
projects list
projects add <PROJECT_ID>
projects set <PROJECT_ID>
```

3. Run broad enumeration with IAM checks and try to download what you can EXCLUDING buckets (unless you want to cycle through ALL bucket blobs):

```bash
modules run enum_all --iam --download --dont-download buckets
```

4. Review what was collected:

```bash
creds info --csv
data export excel
```

5. If IAM bindings were collected, process them for role/permission summary:

```bash
modules run enum_policy_bindings --ensure-tree
modules run process_iam_bindings --txt
```

## Use Case 2: Brute Force Permissions Path

Use this when module-level checks are not enough and you want to test a much larger permission set directly.

1. Run baseline discovery first:

```bash
modules run enum_all --iam
```

2. Run deep Resource Manager permission checks (~12000 permissions). Depending on number of projects it has to cycle through each project could take 20-30 minutes:

```bash
modules run enum_resources --iam --all-permissions
```

You can scope this run further if needed depending on project/folder/org targeting.

3. Review newly confirmed permissions:

```bash
creds info
creds info --csv
```

4. Re-run IAM processing for updated output:

```bash
modules run process_iam_bindings --csv --txt
```

## Use Case 3: OpenGraph Pathing at the End

After either of the two workflows above, generate OpenGraph output for BloodHound CE path analysis.

1. Ensure IAM bindings are present (Note this already would have been called as part of `enum_all`):

```bash
modules run enum_policy_bindings --ensure-tree
```

2. Build OpenGraph JSON:

```bash
modules run enum_gcp_cloud_hound_data --expand-inherited --reset --out Bloodhound_Output.json
```

Optional (first-time BloodHound node styling): push custom node attributes to your BloodHound instance. You can get the BLOODHOUND_BEARER_TOKEN by grabbing a bearer token from a logged in BloodHound session (can be found in browser network tab in any HTTP request within Bloodhound in Authorization Bearer header)

```bash
modules run enum_gcp_cloud_hound_data --expand-inherited --reset --out Bloodhound_Output.json --push-custom-node-attributes-url http://127.0.0.1:8080/api/v2/custom-nodes --push-custom-node-attributes-token <BLOODHOUND_BEARER_TOKEN>
```

You can pull the bearer token from an authenticated request in your browser dev tools (Network tab) while logged into BloodHound.

3. Import `BloodHound_Output.json` into BloodHound CE and review:
   - Identity-to-resource relationships
   - Privilege-escalation chains
   - Inherited access paths


![alt text](_images/Opengraph_Example.png)

For CE setup, use the SpecterOps quickstart:
https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart
