SQLite Workflow Manager is a small sql-ish [ETL tool](https://en.wikipedia.org/wiki/Extract,_transform,_load) to run parametrized queries.<br><br>
Typical usage
1. Load csv files from folder (or anything else) to SQLite database
2. Make some sql transformations e.g. join, filter or pivot 
3. Export result to Access.<br>

## Basic
To start create workflow. Workflow is a sequence of task to do. Then add tasks.<br>
There are only 4 types of task.
* SQL - king of tasks: run sql queries, execute external commands, export/import data via ODBC, etc
* VAR: set/update local worflow variables
* ROUTER: route a flow execution
* SUB: run another workflow

Links defines how a flow will be executing. Unlike other tools Workflow Manager allows to make cyclic graph.<br>
On start the app collect tasks without input links, then execute them one by one, move by links and add tasks to the collection.
Further get any task from the collection (tasks with fewer input links has a higher priority), execute him and add linked task to the collection. If there is no more task to execute then workflow stopped.

## Command line support
```
sqlite-wf <workflow-name> <database-path> <arg1> <arg2> ...
```
`Workflow-name` and `database-path` are mandatory arguments.<br>
Use quotes to pass arguments with spaces e.g. `"2020-03-12 11:00"`.
