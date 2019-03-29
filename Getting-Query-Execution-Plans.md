# Getting Query plans
To get the **ACTUAL** query execution plan, the query must be running.
Else you will only be able to get an **ESTIMATED** execution plan by querying the *SQL query plan cache*.
## Actual query execution plan
### How-to get the execution plan of already running processes
[QEP_AlreadyRunningProcesses.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/QEP_AlreadyRunningProcesses.txt)

### How-to get the execution plan of a query not running
You must be able to execute the query.
Activate the option "Include Actual Execution Plan" in SSMS (Query menu) or just press Ctrl+M
Execute the query and get to the "Execution plan" tab.
From there it can also be exported in sqlplan format or XML.

## Estimated query execution plans
### How-to get the Estimated execution plan
[QEP_EstimatedExecutionPlans.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/QEP_EstimatedExecutionPlans.sql)

# Recommended Readings
* [StackOverflow's How do I obtain a Query Execution Plan](https://stackoverflow.com/questions/7359702/how-do-i-obtain-a-query-execution-plan)