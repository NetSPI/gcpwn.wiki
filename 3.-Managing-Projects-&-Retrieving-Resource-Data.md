## Project Listing/Addition

Projects and their corresponding Project IDs are used throughout the tool. Project IDs can be added, removed, and dictate how a module might behave:
* GCPwn starts each line with the current project ID: `([Project_ID]:[credname])>`
* All Project IDs can be listed via the `projects` command. `projects add` adds a project to the global project list. `projects set` changes the current default project ID to the newly specified project ID, and also creates the project ID if it does not already exist.
* The global list of project IDs shown with `projects` is not specific to a credname but is a simple growing list whenever anyone adds a project.
* GCPwn will prompt the user to specify the current project or all projects if the global project list has more than 1 project ID.
* If a project ID has been identified through reconnaissance, its usually a good strategy to add it via `projects set <project_ID>` and then run a enumeration module like `modules run enum_all` to run the associated modules on the newly added project ID. Note if the project ID does not exist you might see some 400 responses from the tool due to bad API calls.

```
([project1]:webbinroot)> projects
[*] Current projects known for all credentials: 
  [project1]

([project1]:webbinroot)> projects add [project2]
([project1]:webbinroot)> projects
[*] Current projects known for all credentials: 
  [project1]
  [project2]

([project1]:webbinroot)> projects set [project2]
([project2]:webbinroot)> projects set [project3]
[X] [project3] is not in the list of project_ids. Adding...
([project3]:webbinroot)> projects
[*] Current projects known for all credentials: 
  [project1]
  [project2]
  [project3]

([project3]:webbinroot)> projects set [project1]
([project1]:webbinroot)> projects rm [project3]
([project1]:webbinroot)> projects
[*] Current projects known for all credentials: 
  [project1]
  [project2]
```

## Resource Data Retrieval

GCPwn enumeration modules store resource data and metadata in SQLite tables as modules are being run. You could access these tables manually outside the tool with `sqlite3`, but GCPwn provides some easy commands to enumerate the data from within the tool:
* Run `data tables` to get all the table names back, 
* Run `data tables <table_name> --column-names` to see column names for the select table
* Run `data tables <table_name> --columns column_name1,column_name2` to get the data back. 
* Run `data tables <table_name> --columns column_name1,column_name2 --csv <output_filename>` to the command to save the output to a CSV file.
```
([Project_ID]:webbinroot)> data tables
[*] The following tables exist and can be queried: 
    [TRUNCATED]
    - cloudstorage-bucketblobs
    - cloudstorage-buckets
    [TRUNCATED]
([Project_ID]:webbinroot)> data tables cloudstorage-bucketblobs --column-names
[*] The following columns exist in cloudstorage-bucketblobs and can be queried: 
    - bucket_name
    [TRUNCATED]
    - name
    - owner
    - project_id
    [TRUNCATED]
([Project_ID]:webbinroot)> data tables cloudstorage-bucketblobs --columns bucket_name,name
bucket_name,name
bucket_name_1,file_path_1
bucket_name_1,file_path_2
bucket_name_1,file_path_3
bucket_name_2,file_path_1
([Project_ID]:webbinroot)> data tables cloudstorage-bucketblobs --columns bucket_name,name --csv /home/kali/Dekstop/myfile.csv
([Project_ID]:webbinroot)> ^C
> cat /home/kali/Desktop/myfile.csv
bucket_name,name
bucket_name_1,file_path_1
bucket_name_1,file_path_2
bucket_name_1,file_path_3
bucket_name_2,file_path_1
```
