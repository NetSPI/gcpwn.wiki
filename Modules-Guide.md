# Overview

Modules are, per the name, "modular" components of code that can be run from the python framework. They perform certain actions and most will log/save permission information as you run them. The running tally of permissions are visible by calling `creds info` periodically while using the tool.

To list all modules run:
```
([project_ID]:[credential_name])> modules
```
To run any module, swap out the <module_name> with the module name from the list above, and add the `-h` flag if you want to see all the flags supported.
```
([project_ID]:[credential_name])> modules run <module_name>
```

## Module Categories

Modules are grouped by GCP services. For example, modules dealing with Cloud Storage (S3 Buckets if your from AWS) are under the "CloudStorage" directory in "Modules" folder. 

Modules are also split up into several key categories. At this time this includes: 
* **Enumeration**: Enumerate data. Includes all testIAMPermission API calls via the --iam flag and can download content in some cases if supplied with a --download flag or other similar flag.
* **Exploit**: Perform singular exploit attack such as setIamPolicy, implicit delegation, generate a service account key, etc.
* **Unauthenticated**: Modules that require no credentials (ex. GCPBucketBrute taken from Rhino Security).

## Module Common Flags

Many modules also have the following flags:
* **-h/-v**: help flag to see all options & increased verbosity flag respectively
* **--iam**: Call testIamPermissions on the impacted resource and add whatever permissions are returned to the credential profile (seen via `creds info` in the tool). For example, `modules run enum_buckets --iam` will enumerate buckets AND call testIamPermissions for each bucket from both an authenticated & unauthenticated perspective logging the results. Run `modules run enum_all --iam` to run all enumeration modules with all testIamPermissions calls possible.
* **--download (--take-screenshot/--download-serial for Compute)**: Download/Gather whatever content is being enumerated (ex. blobs for buckets, or source code for functions) to the local file system
* **--output**: Save the downloaded data to a folder other than the default "GatheredData" directory
* **--[resource_name]**: Most enumeration modules will first try to list all resources, then try to get each individual resource (in order to test if the permission is allowed). To target a specific resource and skip the list step, most modules allow you to supply the specific resource name you want to fetch.
* **--minimal-calls**: Just call the LIST APIs and NOT the GET APIs. Faster with less API calls.

## No Module Flags

Most modules should be runnable without any flags specified. If a user calls an exploit module with no flags (ex. `modules run exploit_storage_setiampolicy`), than the tool will pull from its internal databases of data enumerated thus far and walk the user through a wizard for exploitation. An example is given below:
```
([project_ID]:[credential_name])> modules run exploit_storage_setiampolicy
> Choose an existing from below to update it to later invoke and get the sa creds:
> [1] [bucket_name_1]
> [2] [bucket_name_2]
> [3] [bucket_name_3]
> [4] Exit
> Choose an option: 1
> Do you want to use an enumerated SA, or enter a new email?
> [1] Existing SA
> [2] New Member
> [3] Exit
> Choose an option: 2
> Provide the member account email below in the format user:<email> or serviceAccount:<email>: user:[personal_email]
> A list of roles are supplied below. Choose one or enter your own:
> [1] roles/storage.admin (Default)
> [2] roles/storage.objectCreator
> [3] roles/storage.objectViewer
> [4] roles/storage.objectUser
> [5] roles/storage.objectAdmin
> [6] roles/storage.folderAdmin
> [7] roles/storage.hmacKeyAdmin
> [8] roles/storageinsights.admin
> [9] roles/storageinsights.viewer
> [10] roles/storage.insightsCollectorService
> [11] Different Role
> [12] Exit
> Choose an option: 1
[*] Binding Member user:[personal_email] on [bucket_1] to role roles/storage.admin
[*] Successfully added user:[personal_email] to the policy of bucket [bucket_1]
```
# Individual Module Descriptions

[Coming Soon]