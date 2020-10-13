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

## Extensions
Workflow manager uses SQLite extensions to enhance functionality. There are four extensions to implement basic functionality.
### ODBC
This extension uses to export/import any external data.<br>

* **odbc_read(DSN, query, target)**<br>
  Read data via ODBC from external source and write it to SQLite table. If the target table doesn't exist, it'll be created.<br>
  Use `TABLES` as the query to obtain a table list.<br>
  `select odbc_read('Driver={Microsoft Text Driver (*.txt; *.csv)};Dbq=D:/csv/', 'select * from animals.csv', 'animals')`

* **odbc_write(query, DSN, target)**<br>
  Upload an query resultset from SQLite to external database. The target table must exists.<br>
  `select odbc_write('select * from animals where family = "Felidae"', 'DSN=Zoo.mdb', 'cats')`

* **odbc_query(DSN, query)**<br>
  Execute an query on external database e.g. to create or purge a target table.<br>
  `select odbc_query('DSN=Zoo.mdb', 'create table cats (id integer, name varchar2(50))')`

Remarks
* A result of command is a json: `{"result": "ok", ...}` on done and `{"error": "<msg>"}` on error.
* Use 32bit ODBC manager: C:\Windows\SysWOW64\odbcad32.exe
 
### Pivot
There is one function here. Later `unpivot` will be added.<br>

**pivot (query, colA, colB, pivotC, target)**<br>
Calculate a pivot result and put it into a target table. If the target table doesn't exist, it'll be created.<br>
`select pivot('select manager, product, qty from orders', 'manager', 'product', 'sum(qty)')`<br>
`select pivot('select manager, strftime('01-%m-%Y', saledate) date, qty from orders', 'manager', 'date', 'max(qty)')`

### Assert
The special extension to interrupt a flow executing.

**ASSERT(condition, msg = NULL)**<br>
Throw error if the condition returns FALSE<br>
`select ASSERT(1 = 2, 'INEQUALITY')`

### Exec
This extension is used to run any external app and grab its output.<br>
 
**exec(cmd, maxOutputLength = 32000)**<br>
Executes shell command and returns console output as result.<br>
If maxOutputLength less 1 then returns NULL.<br>
`select exec('powershell -nologo "Get-Content C:/data.txt"')`<br>
`select * from exec('powershell -nologo "Get-Content C:/data.txt -Encoding UTF8"')`<br> 

Some snippets<br>
`select exec('powershell Get-ChildItem -Path D:/dir -Name', 32000) -- Get a file list`<br>
`select exec('powershell -nologo "Get-Content D:/1.txt"') -- Read a file`<br>
`select exec('powershell New-Item D:/file.txt -ItemType File', 0) -- Make a file`<br>
`select exec('powershell While (!(Test-Path D:\file.txt -ErrorAction SilentlyContinue)){}') -- Wait for a file`

## Command line support
```
sqlite-wf <workflow-name> <database-path> <arg1> <arg2> ...
```
`Workflow-name` and `database-path` are mandatory arguments.<br>
Use quotes to pass arguments with spaces e.g. `"2020-03-12 11:00"`.
