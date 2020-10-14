# Basic
SQLite Workflow Manager is a small sql-ish [ETL tool](https://en.wikipedia.org/wiki/Extract,_transform,_load) to run parametrized queries.<br><br>
Typical possible usage
1. Load csv files from folder (or anything else) to SQLite database
2. Make some sql transformations e.g. join, filter or pivot 
3. Export result to Access.<br>

A workflow is a sequence of tasks to do. Each task is one of: `SQL`, `Var`, `Router` and `Sub`(flow). Links defines how a flow will be executing and don't have any implicit data.<br>
On start Workflow manager collects tasks without input links, then executes them one by one, moves by links and adds tasks to the collection.
Further gets any task from the collection (tasks with fewer input links has a higher priority), executes him and adds linked task to the collection. If there is no more task to execute then workflow is stopped. Due to this mechanism Workflow Manager allows to make cyclic graph (e.g. for a looping) unlike other tools.<br>

A workflow requires SQLite database as a context to perform SQL queries. This database is selected on the workflow start. 

# Tasks

### SQL
The king of tasks. This task allows to run SQL queries, execute external commands, export/import data via ODBC and make a data transformation. You can perform multiply queries at once dividing statement by semicolon e.g `drop table if exists t;select odbc_read('DSN=CSV', 'select * from animals.csv', 'animals')`. All operations available throught SQLite extensions (see below).  

### Var
Set or update local worflow variables. Variable values are substituted in SQL statement before execution. If value is `NULL` then empty row takes a place. To avoid unpredictable behaviour, use `$`-prefix (uppercase applied automatically), e.g. `$IS_DONE`, `$DSN_XLS`.<br>
The value or expression of variable should be a valid SQL query (`select` can be omitted). If the query returns multiply rows then dotted variable will be defined. For example, The variable `$ABC` and its expression `select 123 a, 'Steve' person` defines two variables `$ABC.A`(123) and `$ABC.PERSON`(Steve).<br>
> Don't forget to use quotes for string values e.g. `'2020-11-02'`.<br>

There are some internal variables. All of them start by `$$`.
* `$$SID` - Session id. Can be used to create unique tablenames.
* `$$NODE6.STATUS` - Executed earlier task status with `id = 6`: `DONE` or `FAIL`. Used in `Router`-task.
* `$$NODE6.DATA` - If `SQL`-task returns rows then it will be the first column of the first row. For `If`-task it's a array with condition results e.g. `[0, 1, 0]`.
* `$$ARG1`, `$$ARG2`, ... - arguments passed on a workflow start.

Global variables are defined in `prefs.sqlite` > `workflow_globals` and they are read only during a worflow run.<br>

**Example**
Name | Value or condition
------------ | -------------
$LOOPER | $LOOPER + 1
$TBLNAME | '$$NODE6.DATA' || '_' || $$SID
$PERSON | select name, birthdate from persons where id = $$ARG1
$START_DATE | '$$ARG1'

### Router
This a fork for flow execution. A router task can have multiply conditions defines multiply way to flow continue. Each condition should be a valid SQL query and returns `true` or `false`.<br>

**Example**
Name | Condition
------------ | -------------
Loop OK | $LOOPER > 3
Loop Next | $LOOPER <= 3
Load OK | '$$NODE6.STATUS' = 'DONE' and json_extract('$$NODE6.DATA','$.error') is null
Load Fail | '$$NODE6.STATUS' = 'FAIL'
Anyway | 1

### Sub(flow)
Runs another workflow. Arguments should be set as a valid SQL query (`select` can be omitted) e.g. `'2020-10-01', 'Bill', 123`.<br>
Passed arguments will be available in the subflow as `$$ARG1`, `$$ARG2`, ...<br>
If the query returns multiply rows then subflow will be executed for each result row. It's a simplest way to make a loop.

# Extensions
Workflow manager uses SQLite extensions. There are four extensions to implement basic ETL-functionality.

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
`select exec('powershell While (!(Test-Path D:/file.txt -ErrorAction SilentlyContinue)){}') -- Wait for a file`

# Command line support
```
sqlite-wf <workflow-name> <database-path> <arg1> <arg2> ...
```
`Workflow-name` and `database-path` are mandatory arguments.<br>
Use quotes to pass arguments with spaces e.g. `"2020-03-12 11:00"`.
Passed `arg1`, `arg2`, ... will be available as `$$ARG1`, `$$ARG2`, ...
