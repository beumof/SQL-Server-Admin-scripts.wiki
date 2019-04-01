# Determine if CPU high usage is due to SQL services
First check if the issue is due to SQL server: [SQLProcesses_SQLPercentage.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_SQLPercentage.sql)
# Find which SQL process is causing the issue
Use: [SQLProcesses_ActiveProcesses+QueryPlan.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_ActiveProcesses%2BQueryPlan.sql)  
Or use this other one: [SQLProcesses_ActiveProcesses.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_ActiveProcesses.sql)  
Other option: [SQLProcesses_MostCPUbyHandle.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_MostCPUbyHandle.sql)
# Recommened readings
* [LogicalRead website](https://logicalread.com/troubleshoot-high-cpu-sql-server-pd01/#.XHUstohKiM8)
* [Don Castelino: SQL High CPU troubleshooting checklist](https://blogs.msdn.microsoft.com/docast/2017/07/30/sql-high-cpu-troubleshooting-checklist/)